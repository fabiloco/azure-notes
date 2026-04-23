# Azure Virtual Network (VNet)

Azure Virtual Network proporciona un red privada aislada en el Cloud y altamente configurable para ejecutar recursos y servicios de Azure de manera segura. 

Permite la creación y gestión de subredes dentro de la red virtual para organizar y segmentar recursos de manera efectivas.

Tenemos la posibilidad de utilizar filtros de red y servicios de seguridad muy avanzados para proteger los recursos ydatos dentro de la red virtual contra amenazas y ataques.

Permite la asignación y gestión de bloques de direcciones IP privadas, ofreciendo felxibilidad para diseñar e implementar arquitectura de red según las necesidades del negocio.

## Subredes

Las subredes te permiten particionar tu red dentro de tu Azure Virtual Network.

- Una subred pública es una subred accesible desde internet
- Una subred privada es una subred a la que no se puede acceder desde internet

Cada subred debe tener un intervalo de direcciones único, especificado en formato CIDR, en el espacio de direcciones de la red virtual.

- Este intervalo de direcciones no puede superponerse con otras subredes de la red virtual.

## VNet Peering (emparejamiento)

Este sistema se utiliza para conectar dos VNet, de forma privada, utilizando la red de Azure.

Ofrece una conexión directa y rápida entre redes, sin necesidad de atrevesar la red pública de internet (comportamiento como si estuviera en la misma red).

No deben tener un CIDR (rango de direcciones IP) superpuesto

La conexión VNet Peering no es transitiva (Debe establecerse para cada VNet que necesite comunicarse entre sí)

![alt text](images/image.png)