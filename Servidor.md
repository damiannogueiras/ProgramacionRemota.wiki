# Servidor Node-RED

El servidor puede ser una raspberry o similar.

Tiene instalado:

* Servidor [node.js](https://nodered.org/)
* [Node-Red](https://nodered.org/) (una instancia para cada banco de trabajo)
* [Aplicación web](https://github.com/damiancastelao/ProgramacionRemota/wiki/Acceso-web) (en Angular) para entrar en los bancos de trabajo.
* Punto de acceso para que los esp8266 con [cámara](https://github.com/damiancastelao/ProgramacionRemota/wiki/Visualizaci%C3%B3n-del-banco), manden imágenes al vivo del banco correpondiente. 
* Scripts en Python para:
  + [Gestión del tiempo de la sesión](https://github.com/damiancastelao/ProgramacionRemota/wiki/Control-del-tiempo)
  + [Lanzar las distintas instancias de Node-RED](https://github.com/damiancastelao/ProgramacionRemota/wiki/Lanzador-de-Node)

***

## Cluster

TeleCoding puede ser un cluster de servidores gestionados por una sola aplicación web.

> Lo que es único, es la base de datos firebase.

De esta manera puede haber más de un servidor con sus bancos de trabajo.

Basta con dar de altas las direcciones de estos y los bancos ("workbenchs") que tiene conectados para que los usuarios puedan acceder. 

***

## Documentación

[Instalación de Node-RED](https://nodered.org/docs/getting-started/raspberrypi)

[Punto de acceso raspberry](https://geekytheory.com/tutorial-rasbperry-pi-como-crear-un-punto-de-acceso-wifi)
