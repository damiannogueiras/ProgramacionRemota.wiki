# Express

Lado servidor desarrollado en [Express](https://expressjs.com/es/)

Utilizamos [pm2 para lanzarlo como daemon](https://dev.to/bogdaaamn/run-your-nodejs-application-on-a-headless-raspberry-pi-4jnn)

Si lo queremos lanzar el servidor en el puerto 4100, desde la consola, en el dir de instalación:

```$node ./node_modules/nodemon/bin/nodemon.js express/server.js```

Debidos a los problemas de los sockets, no embebemos el Node-RED en el servidor.

Cada instancia la 'levantaremos' con comandos desde el express usando el módulo _child_process_.

Tareas realizadas:

* Lanzar instancia de node-RED (`pm2 start`)
* Parar instancia (`pm2 delete`)

## Documentación

[Ejecutar comando desde nodejs](https://nodejs.org/api/child_process.html#child_process_child_process_exec_command_options_callback)

[Embeber node-RED](https://nodered.org/docs/user-guide/runtime/embedding)
