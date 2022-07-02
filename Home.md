# Arquitectura de Roar

La red social Roar está compuesta por los siguientes tipos de servidores:

- Servidor Backend: Este tipo de servidor se encarga del almacenamiento de la información en Roar.
- Servidor API: Ese tipo de servidor implementa la lógica del negocio de la aplicación. Conecta el frontend de la red social con el backend de la misma
- Sevidor Frontend: Implementa la interfaz visual.

# Protocolo utilizado

El protocolo utilizado para la implementación de este proyecto es una adaptación del protocolo ActivityPub que es un protocolo de red social descentralizado basado en el formato de datos [ [ActivityStreams](https://www.w3.org/TR/activitypub/#bib-ActivityStreams) ] 2.0. Proporciona una API de cliente a servidor para crear, actualizar y eliminar contenido, así como una API federada de servidor a servidor para enviar notificaciones y contenido.

ActivityPub proporciona dos capas:

- Un protocolo de federación de servidor a servidor (para que los sitios web descentralizados puedan compartir información)
- Un protocolo de cliente a servidor (para que los usuarios, incluidos los usuarios del mundo real, los bots y otros procesos automatizados, puedan comunicarse con ActivityPub usando sus cuentas en servidores, desde un teléfono, escritorio, aplicación web o lo que sea)

# Objetos

Cada objeto en Roar es una instancia de la clase RObject, la cual tiene dos atributos: id y tipo, ambas cadenas de caracteres. El id es un identificador único para cada objeto y el tipo se referiere al tipo del objeto. 

## Colecciones

Una colección es un RObject que permite guardar otros RObjects de forma distrbuida entre los diferentes servidores backend. Los objetos de este tipo cuentan con métodos para agregar y remover objetos y una propiedad para listar los objetos guardados en la colección.

### DHT
Una de las colecciones implementadas fue un DHT (un diccionario distribuido). Esta estructura fue implementada según la bibliografia suministrada por los profesores.

Cada nodo de esta estructura tiene un diccionario en el cual se guardan sus elementos, ademas de otro diccionario en el que guarda los elementos de su predecesor. Además contiene los id de su predecesor, sucesor y su segundo sucesor. Cuando un nodo no puede acceder a su sucesor tratara de contactar con su segundo sucesor. En caso de tampoco ser posible comenzará a iterar por su tabla de fingers tratando de conectarse a uno de esos nodos. Si el nodo pudo hacer contacto con su sucesor entonces se actualiza su segundo sucesor (pues este podría haber cambiado). El resto del funcionamiento de esta estructura, es fundalmente similar a como se describe en la bibliografía.

La replicación funciona de la sigueinte forma:

Cada 

### Lista distribuida

La lista distribuida es una variante de lista la cual distribuye sus elementos por los servidores disponibles en el sistema. Esta se utiliza funadalmente para la bandeja de entrada, la bandeja de salida y la lista de publicaciones que le gustaron a un usuario. La bandeja de salida contiene todas las actividades que ha realizado un usuario en el sistema y la bandeja de entrada contiene las actividaedes que le han llegado al usuario por parte de los usuarios a los que sigue.

La idea de tener una lista es para conservar el orden en que las actividades 