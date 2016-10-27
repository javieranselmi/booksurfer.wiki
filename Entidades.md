#Introducción

BookSurfer es una aplicación diseñada para la gestión de libros y préstamos en una biblioteca estándar. Se le permite a un usuario de la biblioteca registrar préstamos, devoluciones y altas/bajas/modificaciones de libros, ejemplares, autores, socios, etc.

##Libro (book) 
Un **libro** (book) es una entidad abstracta que representa un único libro, pero no a un sólo libro físico (**ejemplar**) sino . Por ejemplo, si la biblioteca tiene varios ejemplares del libro *El Aleph*, el sistema se refiere a *El Aleph* como un único libro.
Un libro tiene asociados un número de ejemplares del libro, y las entidades autores (puede tener varios autores).

##Autor (author) 
Un **autor** representa el autor de un libro. Pueden cargarse individualmente o bien a la hora de cargar un libro en el sistema. 

##Ejemplar (sample) 
Un **ejemplar** representa la copia física de un ejemplar. Está relacionado a un libro. Un ejemplar será identificado únicamente por su código de barras. Los ejemplares pueden prestarse y devolverse.

##Préstamo (loan) 
Un **préstamo** es una entidad que representa el préstamo de un ejemplar a un socio. Los préstamos se realizan un día determinado. El préstamo queda abierto (con fecha de devolución nula) hasta que el socio devuelve el ejemplar. Puede ser DOMICILIARIO o LOCAL.

##Socio (member)
Un **socio** es una entidad que representa un socio o miembro de la biblioteca. Un socio puede pedir prestado y devolver ejemplares. 
Nótese aquí la diferencia con usuario: el usuario es el empleado de la biblioteca que utiliza el sistema, el socio es un cliente de la biblioteca que retira y devuelve ejemplares).

##Usuario (user)
Un **usuario** es una entidad que representa al empleado de la biblioteca, que es quien maneja el sistema. Puede crear su usuario y contraseña para utilizar el sistema.