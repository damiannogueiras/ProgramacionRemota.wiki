# Control del tiempo de la sesión

Gestionará el tiempo que queda para finalizar la sesión (almacenado en la base de datos).

El Servidor correrá por medio de `cron` un script en Python cada minuto:

`# descontamos un minuto cada minuto de los bancos ocupados`

`*/1 * * * * python /home/pi/ProgramacionRemota/python/cronometro.py`


Ciclo del script:
* Recorrerá todos los bancos de trabajo
* Entre los que están ocupados (`state == 'busy'`)
  - Descontará 1min. al `t_remaining`
  - Comprobar si es menor que 10 minutos, enviar un recordatorio al usuario (esto se podría hacer desde el propio 'flow')
  - Si es menor que cero, es que acabó
    - Cierra la instancia de Node-RED
    - Genera una nueva contraseña para el banco, la guarda en la base de datos
    - Cambia el estado a libre (`status ='free'`)
    - resetea el tiempo (`t_remaining = t_total`)
    - pone un avatar aleatorio
