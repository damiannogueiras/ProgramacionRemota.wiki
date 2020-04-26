# Lanzador de cada Node-RED

Cuando el usuario se loguea con éxito y selecciona un banco de trabajo libre, se lanza el Node-RED correspondiente mediante un script en Python.

* Cambia el estado a 'cargando' (`state = 'laod`)
* Lanza con los scripts de arranque el Node-RED correspondiente
* Envia un email con:
  - Usuario y contraseña para entrar en el Editor
  - Enlaces al editor y al 'dashboard'
  - Tiempo de sesión
  - En caso de error en el Node o que el banco esté ocupado lo comunica
* Cambia el estado a 'ocupado' (`state = 'busy`)




## Documentación

[Lanzar Node](https://nodered.org/docs/getting-started/raspberrypi)

[Enviar email en python](https://medium.com/@williamr/how-to-send-an-email-from-a-gmail-account-with-python-b5b6e44c27b6)