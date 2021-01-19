# Base de datos Firebase

Los datos de los bancos y de los usuarios logueados se guardaran en Firebase.

Nombre del proyecto: ["ProgramacionRemota"](https://console.firebase.google.com/project/programacionremota)


Habilitada la autenticación por Google.

## Datos guardados

Esquema de los bancos

Por cada banco/`workbenchs` que tiene su `id` (AA00, AA01, etc.):


* `descr`(breve descripción, con hashtags para poder hacer filtros)
* `UD`(URL de la Unidad Didáctica)
* `URL` (URL de acceso al Node-RED, incluyendo puerto)
* `avatar` (avatar random si el banco no está ocupado, si está ocupado avatar del usuario que lo ocupa)
* `components` (componentes utilizados en el banco)
* `descr` (descripción del banco)
* `nombre` (nombre identificativo del banco)
* `pass` (contraseña, generada aleatoriamente cada vez que se cierra una sesión)
* `photo`(imagen identificativa del banco)
* `status` (libre, ocupado, cargando, error)
* `t_total` (tiempo total de uso del banco, depende de la Unidad Didáctica del banco)
* `t_remaining` (tiempo que falta para caducar la sesion)
* `userLogueado` (email del user que esta ocupando el banco)
* `userNodeRED` (usario único del banco, siempre el mismo)

Esquema de los usuarios (`users`) 

Por cada usuario/`user` que se loguea que tiene su token de acceso como `id`

* `t_remaining`(tiempo que le queda de sesión)
* mail (correo del usuario)

Este último esquema se podrá leer públicamente para que podamos acceder desde dentro del Node-RED con un nodo, y asi poder mostrar el tiempo que nos queda en el 'dashboard'.

Esquema de los Servidores (`servers`)

Por cada servidor/`server` que tiene su `id`:

* descr: datos del servidor, como a quien pertenece, donde está, etc, todo en el mismo valor
* URL: dirección para acceder al servidor

***

## Documentación

[Nodo de firebase](https://flows.nodered.org/node/node-red-contrib-firebase)
