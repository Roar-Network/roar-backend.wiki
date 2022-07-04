# `Daemon API`
Se encuentra en el `puerto 32020`

Se usa el `end_point` `/system_network` y mediante este se le pregunta a cada equipo conectado en la red a qué equipos de la red conoce de esta forma cada equipo va guardando todos los equipos de la red y en caso de desconexión de alguno puede reestablecerse la conexión entre los restantes.

Un equipo se puede conectar a la red de dos formas:
* `unicast` el equipo se conecta directamente a un equipo del cual conoce su `ip`

* `broadcast` se envía un paquete de datos a toda la subred y se guardan los `ip` que responden a este

## Sobre la seguridad
Se utilizó un protocolo `HTTP` y para enviar la información delicada (contraseñas y preguntas de seguridad) se encriptó la misma mediante el algoritmo RSA como se explica a continuación:
 1. Se generaron la llave pública y la privada mediante la biblioteca `pycriptodomex`
 2. Con la llave pública se encripta la información en `javascript` con el uso de `forge` y esta información cifrada se envía al servidor a través de la red.
 3. Con la llave privada, en la `API` se desencripta la información y se guarda el `hash` de esta en los datos de cada usuario. 
La llave privada solo existe de forma local en la `API`

Cuando el usuario inicia sesión se le envía la contraseña a la `API` y se compara su `hash` con el que está guardado, a partir de esto se da un `token` que dura 30 minutos y durante este tiempo el usuario tiene la sesión activa. Una vez transcurrido, deberá iniciar sesión nuevamente.

Si el usuario olvida su contraseña puede cambiarla mediante las preguntas de seguridad que respondió cuando creó la cuenta

# `Daemon de backend`
Se encuentra en el `puerto 8002`
presenta 4 `chord_rings`:
 * `Actors`: `DHT` con todos los usuarios activos de la red social.
 * `Inboxes`: `DHT` de `list collection`. Cada `Chord node` tiene una lista con los `posts` que recibe cada usuario. Esto serían los `posts` publicados y compartidos por los usuarios que dicho usuario sigue.
 * `Outboxes`:`DHT` de `list collection`. Cada `Chord node` tiene una lista con los `posts` que envía y comparte cada usuario. 
 * `Posts`: `DHT` con todos los post que se han creado en la red social.

`Notify_system` Cada equipo de la red pasado determinado tiempo recorre la lista de `ip` que tiene guardada y le pide a los equipos a los que corresponden esas `ip` que den la lista de `ip` conocidos por ellos para unirlos a la suya.

`check_chord_rings` Cada vez que se levanta un servidor recorre cada `chord_node` tratando de conectar un nodo nuevo según las `ip` que se consiguieron por `unicast` o `broadcast`
