
# RBAC - Control de Acceso Basado en Roles

El RBAC ayuda adminsitrar quén tiene acceso a los recursos de Azure, qué puede hacer con esos recursos y a qué áreas puede acceder.

Para controlar el acceso a los recursos que usa Azure RBAC hay que utilizar las asignaciones de roles de Azure.  

Es decir, una asignación de roles consta de tres elementos:

- Entidad de seguridad
- Definición de rol
- Ámbito


## Entidad de seguridad

Cuando hablamos de una entidad de seguridad nos referimientos a un agente o actor dentro del contexto de la seguridad, estos pueden ser:

- Usuario
- Grupo
- Otra entidad de seguridad
- Identidad administrada (Identidad externa que solicita acceso a recursos de Azure)

A todas estas entidades podemos definirle roles en Azure.

## Definición de roles

Una definición de roles en Azure enumera los permisos que se le asignarán a la entidad de seguridad. 

Por ejemplo, una definición de roles para un Grupo de Usuarios A podría ser de Lectura y Escritura, pero no eliminación. Otra definición de rol para una entidad Usuario, que digamos que será el Administrador, podría ser de lectura, escritura y eliminación.

Estas recopilaciones se denominan como *ROL*.

## Ambito

Cuando se asigna un rol a una entidad de seguridad es posible limitar y especificar aún más las acciones permitidas si se define un ámbito de acción para ese rol.

Es decir, digamos un el rol de desarrollador solamente estará trabajando en el ambito de Desarrollo, lo que incluiría un grupo de administración con sus subscripciones, grupos de recursos y recursos. 