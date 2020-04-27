# Base de datos Firebase

Los datos de los bancos y de los usuarios logueados se guardaran en Firebase.

Nombre del proyecto: "ProgramacionRemota"

Habilitada la autenticación por Google.

## Datos guardados

Esquema de los bancos

Por cada banco/`workbenchs` que tiene su `id`:

* `userNode` (usario único del banco, podría ser siempre el mismo, este podría ser el `id`)
* `pass` (contraseña, generada aleatoriamente cada vez que se cierra una sesión)
* `t_remaining` (tiempo que falta para caducar la sesion)
* `status` (libre,ocupado,cargando,error)
* `userLog` (email del user logueado)
* `URL` (URL de acceso al Node-RED, incluyendo puerto)
* `descr`(breve descripción)
* `UD`(URL de la Unidad Didáctica)

Esquema de los usuarios. 

Por cada usuario/`users` que se loguea que tiene su email como `id`

* `t_remaining`(tiempo que le queda de sesión)

Este último esquema se podrá leer públicamente para que podamos acceder desde dentro del Node-RED con un nodo, y asi poder mostrar el tiempo que nos queda en el 'dashboard'.

## Documentación

[Nodo de firebase](https://flows.nodered.org/node/node-red-contrib-firebase)




