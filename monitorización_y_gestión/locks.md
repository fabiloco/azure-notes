# Locks de Azure (Candados)

Los Locks protegen los recursos de Azure evitando us eliminación accidental o modificación. Hay dos tipos de Locks que podemos aplicar sobre los recursos de Azure:

- Read-only: Bloquea modificaciones
- Delete: Bloquea eliminaciones


Los Locks se pueden aplicar a nivel de recurso, grupo de recurso y hasta incluso a nivel de subscripción.

## Jerarquía

La Jerarquía de aplicación se puede configurar a nivel de grupo de recursos, recurso especifico y también a nivel de subscripción completa. Si un grupo de recursos de tiene un lock y se intenta eliminar o modificar cualquier recurso dentro de ese grupo, la operación será bloqueada.