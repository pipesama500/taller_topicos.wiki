Felipe Martinez y Juan Pablo Mejia
# Punto 1
Repositorio: https://github.com/pipesama500/taller_topicos.git
# Punto 2
## Usabilidad
La usabilidad refiriendose a la facilidad con la que el usuario interactua con el sistema, concluimos que la estructura del proyecto Django es estándar y fácil de entender. Pero, sería útil revisar si las vistas y formularios de la aplicación son realmente intuitivos para el usuario final. Por ejemplo, se podrían incluir mensajes de validación o algún tipo de feedback visual para hacer la experiencia más fluida, ademas la parte estetica tiene potencial de mejora.
## Compatibilidad
La compatibilidad entendida como el funcionamiento del sistema en diferentes entornos (desarrollo, base de datos, etc), el proyecto tiene una configuracion facil de adaptar a los diferentes entornos, por ejemplo aunque el proyecto utilice sqlite el proyecto deberia ser facilmente adaptable a otros entornos de base de datos (MySQL o PostgreSQL) debido a que esto es standar en Djando.
## Rendimiento
El rendimiento del proyecto puede mejorar si utilizamos caché para las vistas que se acceden con más frecuencia. Además, podemos optimizar el uso de las bases de datos mediante consultas más eficientes.
## Seguridad
El proyecto hace uso de django.contrib.auth para manejar la gestión de usuarios, lo que incluye medidas de seguridad básicas como el hashing de contraseñas. Sin embargo, si el proyecto va a estar en producción, es crucial configurar DEBUG=False, definir ALLOWED_HOSTS y asegurarse de que todas las rutas y formularios estén protegidos contra CSRF y XSS.
# Punto 3
Aplicaremos el Principio de Inversión de Dependencias (DIP) a la clase Roles para separar la lógica de negocio de la base de datos.
### Motivacion
El Principio de Inversión de Dependencias nos dice que las clases de alto nivel, como las vistas o los servicios, no deberían depender directamente de las clases de bajo nivel, que son cosas como la base de datos o los detalles de implementación. En cambio, tanto las clases de alto nivel como las de bajo nivel deberían depender de abstracciones, como interfaces o clases abstractas. Esto no solo mejora la flexibilidad del sistema, sino que también hace que sea más fácil realizar pruebas.
### Cambios Realizados
1.  **Creación de la Interfaz RoleManager**: Se creó una interfaz abstracta llamada RoleManager, que establece los métodos clave para manejar los roles de los usuarios. Esta interfaz no indica cómo deben implementarse esos métodos, solo especifica cuáles deben estar presentes.
```
class RoleManager(ABC):
    @abstractmethod
    def create_role(self, nombre: str):
        pass

    @abstractmethod
    def get_role_by_name(self, nombre: str):
        pass

    @abstractmethod
    def assign_role_to_user(self, user_id: int, role_id: int):
        pass
```
2. **Implementación del RoleManager**: se llevó a cabo a través de una clase específica llamada RoleManagerImpl. Esta clase se encarga de toda la lógica relacionada con la creación de roles, la obtención de roles por nombre y la asignación de estos a los usuarios. Además, RoleManagerImpl implementa la interfaz RoleManager y utiliza el modelo Roles para comunicarse con la base de datos.
```
class RoleManagerImpl(RoleManager):
    def create_role(self, nombre: str):
        return Roles.objects.create(nombre=nombre)

    def get_role_by_name(self, nombre: str):
        return Roles.objects.filter(nombre=nombre).first()

    def assign_role_to_user(self, user_id: int, role_id: int):
        user = Usuario.objects.get(id=user_id)  # Relación ManyToMany entre Usuario y Roles
        role = Roles.objects.get(id=role_id)
        user.roles.add(role)
```
3. **Modificacion clase Role**: La clase Roles ahora se basa únicamente en models.Model y ya no se encarga directamente de la lógica de negocio. En su lugar, la gestión de roles se delega a la clase RoleManagerImpl.

```
class Roles(models.Model):
    nombre = models.CharField(max_length=255)
```
4. **Uso de la interfaz RoleManager**: Se hicieron cambios en las vistas para que ahora usen la interfaz RoleManager en lugar de una implementación específica. Así, las clases de alto nivel no dependen de los detalles concretos de la base de datos, sino que interactúan con una abstracción.
```
class RoleService:
    def __init__(self, role_manager: RoleManager):
        self.role_manager = role_manager

    def create_role(self, nombre: str):
        return self.role_manager.create_role(nombre)

    def get_role(self, nombre: str):
        return self.role_manager.get_role_by_name(nombre)

    def assign_role(self, user_id: int, role_id: int):
        self.role_manager.assign_role_to_user(user_id, role_id)
```

# Punto 4

Patron Strategy

## Se aplicó el patrón Strategy para desacoplar la lógica de generación de códigos QR en el modelo Visita.

**Decisión**: Se eligió Strategy porque la generación del QR (que depende de datos dinámicos, como el ID del apartamento y la fecha actual) es una funcionalidad que puede variar en el futuro. Separarla en una clase (DefaultQRCodeStrategy) permite modificar o extender la forma de generar el QR sin afectar la lógica principal de Visita.

**Mejora**: Se centraliza y reutiliza el código de generación (realizando el proceso en un módulo aparte, qr_strategy.py), lo que reduce la duplicación y facilita futuras adaptaciones.

**Documentación**: El cambio esta hecho en usuarios/models.py; class Visita

# Punto 5

## 1. Patrón CRUD con Vistas Genéricas (Django):
## Se aplicó el patrón CRUD usando vistas basadas en clases para el modelo Usuario.

**Decisión**: Se optó por usar las Generic Class-Based Views (ListView, CreateView, UpdateView, DeleteView) porque encapsulan y centralizan la lógica común de validación, redirección y manejo del objeto, lo que reduce el código repetitivo presente en las vistas basadas en funciones originales.

**Mejora**: La aplicación de este patrón organiza las operaciones de creación, lectura, actualización y eliminación de usuarios de forma uniforme y clara. Con ello se logra una URL estructurada (Department Store URLs) y mayor facilidad para mantener y escalar la funcionalidad, ya que solo se deben modificar métodos específicos en caso de cambios en la lógica de negocios.

**Documentación**: El cambio esta hecho en views.py, en el area propia de Usuario


## Department Store URL para las rutas

### 1. Elección del Patrón Department Store

 **Contexto:** La aplicación maneja múltiples áreas (autenticación, dashboards, portero, residente, anuncios, etc.) donde cada rol requiere funcionalidades específicas.
    
**Razones para elegir este patrón:**

**Separación de Responsabilidades:** Permite agrupar rutas y vistas por departamentos (por ejemplo, `portero/` y `residente/`), lo que simplifica la localización y actualización del código.

**Escalabilidad:** Facilita la incorporación de nuevas funcionalidades sin afectar otros departamentos.

**Gestión de Permisos:** Agrupar rutas por rol mejora el control de acceso, permitiendo aplicar políticas de autorización específicas para cada módulo.

### 2. Mejoras en la Implementación

**Modularización:**
Cada "departamento" cuenta con sus propias rutas y vistas, facilitando el mantenimiento y la colaboración entre equipos.

**Aislamiento:** Los cambios en una sección (por ejemplo, dashboard del portero) no impactan otras áreas, reduciendo la posibilidad de errores.
    
**Seguridad:** Las rutas organizadas por roles simplifican la aplicación de controles y decoradores de autorización.
    

### 3. Documentación en el Repositorio

**Comentarios en el Código:** Comentarios que explican la aplicación del patrón en el archivo `urls.py`, aclarando la organización según roles.