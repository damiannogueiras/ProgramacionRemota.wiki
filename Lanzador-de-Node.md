# Lanzador de cada Node-RED

Cuando el usuario se loguea con éxito y selecciona un banco de trabajo libre, se lanza el Node-RED correspondiente desde el servidor express.

Fichero involucrado: `express/server.js`

* Cambia el estado a 'cargando' (`state = 'load'`)
* Lanza el Node-RED correspondiente
* Avisa al frontend:
  - Usuario y contraseña para entrar en el Editor
  - Enlaces al editor y al 'dashboard'
  - Tiempo de sesión
  - En caso de error en el Node o que el banco esté ocupado lo comunica
* Cambia el estado a 'ocupado' (`state = 'busy`)

Para esto utilizaremos la herramienta pm2 ~~con ecosystem~~

Lanzamos el comando con [spawnSync](https://nodejs.org/api/child_process.html#child_process_child_process_spawnsync_command_args_options).

Esperamos el resultado (por eso Sync) y recojemos si hay error. Este comando devuelve un objeto con todo lo que neceitamos.

`$ pm2 start ~~ecosystem.config.js --only AAXX~~

~~Configuraremos un ecosistema (fichero `ecosystem.config.js`), cada entrada se corresponde con un banco~~

Montamos el comando en el express

  `script: 'node-red',`

  `args: ` _ver código descripcion_

  `watch: 'true'`

  `name: 'AAXXX'`
  
  Monitorizamos los procesos con:
  
  `$ pm2 monit`


## Documentación

[Lanzar Node](https://nodered.org/docs/getting-started/raspberrypi)

[PM2](https://github.com/Unitech/pm2)
