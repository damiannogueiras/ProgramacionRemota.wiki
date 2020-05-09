# Lanzador de cada Node-RED

Cuando el usuario se loguea con éxito y selecciona un banco de trabajo libre, se lanza el Node-RED correspondiente.

Utilizaremos la herramienta pm2

* Cambia el estado a 'cargando' (`state = 'load`)
* Lanza el Node-RED correspondiente
* Avisa al frontend:
  - Usuario y contraseña para entrar en el Editor
  - Enlaces al editor y al 'dashboard'
  - Tiempo de sesión
  - En caso de error en el Node o que el banco esté ocupado lo comunica
* Cambia el estado a 'ocupado' (`state = 'busy`)


## Documentación

[Lanzar Node](https://nodered.org/docs/getting-started/raspberrypi)

[PM2](https://github.com/Unitech/pm2)
