
## # 1. **Funciones del servidor**


La función del servidor será mostrar, crear, modificar y borrar los contactos de una lista del cliente.
Cuando el cliente se conecte de alguna manera tendrá que identificarse para ver su lista de propia de contactos ya que el servidor debe ser capaz de atender a varios clientes al mismo tiempo.
La interacción con el usuario podrán ser varias peticiones.


## # 2. **Tecnología de comunicaciones**


Yo utilizaría Sockets Datagram, dado que pienso que la agenda tiene que ser rápida, y no es muy influyente que se pierdan algunos datos.


## # 3. **Protocolo de nivel de aplicación**


(**Quien**)Primera interacción del cliente será identificarse de alguna manera, (**Cuando**) en cualquier momento podrá realizar varias opciones como ver (**Que contiene**) cualquier información de cualquier contacto de su lista, poder crear y borrar contactos o modificar uno ya existente.


(**Quien**) La respuesta del servidor se enviara (**Cuando**) una vez que el cliente realice una petición,
(**Que contiene**) dependerá de lo que pida el cliente, si hace un solo "click" en un contacto se mostrara toda la información de ese contacto, "_Nombre contacto, Número teléfono y el Email_",  si pulsa el botón de crear uno nuevo le saldrán los campos a rellenar vacíos  para registrar uno nuevo, si pulsa el de modificar, le saldrán los campos con la información actual para editar el contacto marcado, y si pulsa el botón borrar, se eliminara toda la información del contacto marcado.

**Peticion 1 -Crear contacto**
Del cliente:
En cualquier momento estando en el menú donde le sale la lista de contactos
Pulsando boton de crear contacto, rellenando los campos, "Nombre: Juan. Número: 628 45 23 65. Email: juanutad@gmail.com", esto se enviará al servidor
Del servidor:
Se responderá cuando el cliente pulse el botón de finalizar, el servidor comprobara que el campo del nombre no está vacío y que el nombre no se repita con ninguno de la lista, si esto esta bien procederá a crear el nuevo contacto.
Si todo esta bien el servidor enviara mensaje de "Contacto nuevo creado", pero si algo esta mal como por ejemplo que el nombre está repetido con otro de la lista, se mostrara mensaje con el error en este caso "Nombre ya existente".

**Peticion 2 -Modificar contacto**
Del cliente:
En cualquier momento estando en el menú donde le sale la lista de contactos
Pulsando boton de modificar contacto, rellenando los campos con los datos actuales, "Nombre: Juan. Número: 628 45 23 65. Email: juanutad@gmail.com", el cliente modificara el campo que quiera, "Nombre: Ramon. Número: 628 45 23 65. Email: ramonutad@gmail.com" y esto se enviará al servidor
Del servidor:
Se responderá cuando el cliente pulse el botón de finalizar, el servidor comprobara que el campo del nombre no está vacío y que el nombre no se repita con ninguno de la lista, si esto esta bien procederá a crear el nuevo contacto.
Si todo esta bien el servidor enviara mensaje de "Contacto modificado", pero si algo esta mal como por ejemplo que el nombre está vacio, se mostrara mensaje con el error en este caso "Rellene el campo Nombre".

**Peticion 3 -Borrar contacto**
Del cliente:
En cualquier momento estando en el menú donde le sale la lista de contactos
Pulsando boton de borrar contacto, se escogerá el contacto marcado para eliminar toda su información y esto se enviará al servidor
Del servidor:
Se responderá cuando el cliente pulse el botón de finalizar, el servidor volvera a enviar un mensaje al cliente de verificación como "Seguro que desea borrar el contacto (Nombre)".
Del cliente
Tendrá dos botones de aceptar , cancelar, para la verificación del borrado del contacto.
Del servidor:
Si pulsa el botón de aceptar el servidor borrará toda la info del contacto y mostrara mensaje de "Borrado con exito".
Si pulsa el boton de cancelar, no mostrará ningún mensaje y se volverá a la lista de contactos.

