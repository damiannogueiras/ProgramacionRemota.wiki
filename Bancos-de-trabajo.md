# Bancos de trabajo

Los bancos de trabajo son maquetas con diferentes sistemas.

Estos sistemas son los que serán programados desde las diferentes instancias de Node-RED.

Cada banco de trabajo tiene asociado un Node-RED (puede tener varios 'flows'), se lanza cada uno en un puerto diferente.

El componente principal del banco de trabajo es un microcontrolador conectado por USB al Servidor.

El microcontrolador correrá un 'Firmata', que se comunicará con los nodos.

Se puede usar los nodos:
* Arduino `node-red-node-arduino`
* Johnny Five `node-red-contrib-johnny5`


Una vez programado el 'flow', con 'Deploy' podemos empezar a interactuar con lo programado.
  
## Documentación

* [Configuración de Node-RED](https://nodered.org/docs/user-guide/runtime/configuration)

* [Varias instancias de Node-RED](https://discourse.nodered.org/t/multiple-nodered-instances-on-different-ports-linux-systemd/9555)

* [Interacción con Arduino](https://nodered.org/docs/faq/interacting-with-arduino)