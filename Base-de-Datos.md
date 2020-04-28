# Base de datos Firebase

Los datos de los bancos y de los usuarios logueados se guardaran en Firebase.

Nombre del proyecto: "ProgramacionRemota"

Habilitada la autenticación por Google.

## Datos guardados

Esquema de los bancos

Por cada banco/`workbenchs` que tiene su `id`:

* `userNodeRED` (usario único del banco, podría ser siempre el mismo, este podría ser el `id`)
* `pass` (contraseña, generada aleatoriamente cada vez que se cierra una sesión)
* `t_total` (tiempo total de uso del banco, depende de la Unidad Didáctica del banco)
* `t_remaining` (tiempo que falta para caducar la sesion)
* `status` (libre,ocupado,cargando,error)
* `userLogueado` (email del user logueado)
* `URL` (URL de acceso al Node-RED, incluyendo puerto)
* `descr`(breve descripción, con hashtags para poder hacer filtros)
* `UD`(URL de la Unidad Didáctica)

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

[Acceder a datos desde Angular](https://blog.nubecolectiva.com/como-integrar-firebase-y-angular-7-listado-de-datos-desde-firebase-parte-2/)