# Bancos de trabajo

Los bancos de trabajo son maquetas con diferentes sistemas.

Estos sistemas son los que serán programados desde las diferentes instancias de Node-RED.

Cada banco de trabajo tiene asociado una instancia de Node-RED (que a su vez puede tener varios 'flows').

Cada instancia se lanza en un puerto diferente.~

Los usuarios tienen su propio directorio con los módulos que instalen y sus flows.

El componente principal del banco de trabajo es un microcontrolador conectado por USB al Servidor.

El microcontrolador correrá un 'Firmata', que se comunicará con los nodos.

Se puede usar los nodos:
* Arduino `node-red-node-arduino`
* Johnny Five `node-red-contrib-johnny5`

El 'flow' inicial tiene los componentes básico de acceso a los dispositivos, con la configuración del puerto serie utilizado (por ejemplo `/dev/ttyUSB0`, `/dev/ttyACM1`, etc.).

Una vez programado el 'flow', con 'Deploy' podemos empezar a interactuar con lo programado.

## Añadir un banco de trabajo

* Añadir entrada en firebase, `/workbenchs`

  Podemos importar un fichero json con solo los bancos bancos, seleccionando la ruta en la importación
  
  Ejemplo en el directorio firebase. 
 
  ~Añadir entrada en el ecosistema pm2, ecosystem.config.js~~
* Crear directorio `/home/pi/ProgramacionRemota/node-red/AAXXX`
* Copiar estructura del nodo AA000, reconfigurar `settings.js`
  
## Documentación

* [Configuración de Node-RED](https://nodered.org/docs/user-guide/runtime/configuration)

* [Varias instancias de Node-RED](https://discourse.nodered.org/t/multiple-nodered-instances-on-different-ports-linux-systemd/9555)

* [Interacción con Arduino](https://nodered.org/docs/faq/interacting-with-arduino)
