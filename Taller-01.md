Felipe Martinez y Juan Pablo Mejia
# Punto 1
Repositorio: https://github.com/pipesama500/taller_topicos.git
# Punto 2
## Usabilidad
La usabilidad refiriendose a la facilidad con la que el usuario interactua con el sistema, concluimos que la estructura del proyecto Django es estándar y fácil de entender. Pero, sería útil revisar si las vistas y formularios de la aplicación son realmente intuitivos para el usuario final. Por ejemplo, se podrían incluir mensajes de validación o algún tipo de feedback visual para hacer la experiencia más fluida, ademas la parte estetica tiene potencial de mejora.
## Compatibilidad
La compatibilidad entendida como el funcionamiento del sistema en diferentes entornos (desarrollo, base de datos, etc), el proyecto tiene una configuracion facil de adaptar a los diferentes entornos, por ejemplo aunque el proyecto utilice sqlite el proyecto deberia ser facilmente adaptable a otros entornos de base de datos (MySQL o PostgreSQL) debido a que esto es standar en Djando.
## Rendimienro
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