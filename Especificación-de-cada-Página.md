Para iniciar se utilizaran los mockups como guia para mencionar las funcionalidades de cada pagina, se planea a futuro cambiar a las paginas con las hojas de estilo ya implementadas correctamente para que se observe correctamente estos aspectos. 

##Inicio

###Imagen

![MockUp1](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/1.png)

###Especificacion
La pagina de inicio es la que se muestra a todos los usuarios cuando acceden aL URL. Esta es bastante simple y se enfocara para que sea la mas llamativa de todas, esto con el fin de que el usuario se sienta agusto con la primera impresion.

La pagina presentara un slideshow de imagenes relevantes a paradas, empresas de buses, avisos importantes. Además la pagina muestra una breve descripcion de lo que hace la pagina en caso de que los usuarios no sepan o ingresen sin alguna informacion. Tambien tiene una seccion en la cual se mostraran los links para adquirir la aplicacion, esto se encuentra en la pagina principal ya que el fin de la empresa es que utilizen la aplicacion. 

En especifico:
* Captar la atencion del usuario
* Informar al usuario sobre el proposito de la pagina
* Presentarle al usuario rapidamente la aplicacion y sus servicios

##Buscador

###Imagen

![MockUp2](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/2.png)

###Especificacion
La funcion principal de la pagina es brindar la posibilidad al usuario de que busque las rutas y/o paradas asociadas a rutas segun los terminos que el brinde. En el lado izquierdo se presenta la barra de busqueda, donde se pueden aplicar diferentes filtros para modificar la manera en que se busca. Al realizar la busqueda, se refresca el lado derecho de la pagina, por lo tanto no es necesario volver a cargarla totalmente. El lado derecho mostrara las rutas buscadas o las rutas que contengan las paradas buscadas. Se manejara un scrollbar para mostrar todas estas. De cada resultado se mostrara una pequeña descripcion con datos importantes, pero se dara la opcion de que los usuarios seleccionen el boton de ver mas para obtener mas informacion al respecto.

En especifico:
* Brindarle al usuario la manera de encontrar los datos de paradas o rutas que desee
* Resumirle al usuario informacion basica de cada resultado obtenido.

##Informacion de Paradas por ruta

###Imagen
![MockUp3](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/3.png)

###Especificacion
Esta pagina es la primera que se carga cuando el usuario desee ver mas informacion de los resultados obtenidos en la pagina anterior. Cabe destacar que esta y las siguientes dos paginas tienen a su derecha un menu interno para navegar por estas secciones, ademas de una imagen en caso de ser posible de la ruta, con la tarifa actual. Esta seccion en especifico mostrara primero los horarios de salida desde la primer parada, a futuro se planea que estos tiempos se modifiquen en caso de demoras. A la par se encuentra una lista que mostrara el recorrido del autobus siendo el primer item la primer parada y el utlimo la ultima parada, junto a cada item de la lista se presenta un "+ tiempo" el cual simboliza el tiempo que se le debe sumar desde la salida del bus desde su primer parada para calcular en cuanto tiempo llega a cada parada.

En especifico:
* Mostrar las paradas y horas de salida que tiene la ruta
* Brindar tiempos aproximados que se tardan desde una parada a otra.
* Visualizacion del tipo de bus que se utiliza en la ruta
* Informar la tarifa actual 

##Informacion de Avisos por ruta

###Imagen
![MockUp4](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/4.png)

###Especificacion
Esta es la segunda seccion de la division interna de rutas dentro de la pagina. Esta pagina es bastante versatil, ya que muestra informacion que puede ser de diferntes tipos. La pagina muestra en un texto los avisos que la empresa de buses desee hacer. Por ejemplo, es posible informar a los usuarios sobre la fecha en donde se cambiara el precio de la tarifa, perdida de unidades por fallas tecnicas, atrasos debido a eventos externos, nuevos horarios, horarios por feriados, etc.

En especifico:
* Proporcionar un espacio donde los usuarios puedan enterarse sobre aspectos relevantes, que se salen de la estructura, sobre la ruta.
* Proporcionar una manera de comunicacion en general entre la ruta y sus usuarios.

##Informacion de Comentarios por rutas

###Imagen
![MockUp5](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/5.png)
###Especificacion

La funcionalidad de la tercer seccion sirve para que el usuario pueda obtener mas informacion, que provenga de terceros, sobre la ruta y sus choferes. En esta pagina se observan cuales son los choferes de la ruta, ademas de los comentarios que han dejado las personas sobre este chofer. Tambien, se da la opcion para redireccionar al usuario a otra pagina en donde pueda dejar comentarios ya sea del chofer en especifico o de la ruta. Por medio del scrollbar se pueden ver todos los choferes y los comentarios de cada chofer o de la ruta en si.

En especifico:
* Visualizar comentarios sobre la ruta
* Identificar los choferes asociados a la ruta
* Visualizar los coemntarios de cada chofer
* Empezar el proceso de dejar comentarios 


##Dejar Comentarios de rutas o choferes

###Imagen
![MockUp6](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/6.png)

###Especificacion

Esta pagina sirve para que los usuarios puedan expresarse sobre problemas o darle buenas opiniones sobre choferes o las rutas. En el momento en que en la pagian anterior se selecciona "Dejar Comentario", esta pagina se carga y en su titulo muestra el nombre del chofer o la ruta para que el usuario sepa sobre quien esta dejando el comentario. Para dejar el comentario se debera proporcionar el nombre (si se desea), el comentario mismo y presionar enviar. Cabe destacar que a la izqierda de la pagina se mostrara informacion sobre como se trabajan los comentarios. Ya que no se tiene identificacion de usuarios ("register") se debera moderar los comentarios que se dejan por lo tanto no se mostrara de inmediato en los comentarios y podra ser desechado al no ser razonable.

En especifico:
*Dejar comentarios sobre choferes o rutas. 


##Mandar consultas a la empresa
###Imagen
![MockUp7](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/7.png)
###Especificacion

Otra seccion prinipal de la pagina es la de mandar consultas, se debe incluir una forma de contacto valido para que sea posible contactarlo de vuelta. Hay dos opciones de envio, donde puede er por problemas tecnicos por interes de negocio. La primera se envia a los tecnicos de la empresa para que puedan analizar una solucion y contactar al usuario. La otra manera de consulta permite que los usuarios que tengan empresas y se quieran afiliar al servicio puedan contactar a los emprearios de la compañia para que se ponga en contacto. Cabe destacar que estos se mandan al correo de soporte tecnico y de empresarios respectivamente. 

En especifico:
* Consultar a los tecnicos de la empresa por problemas tecnicos dentro de la aplicacion.
* Comunicarse con los empresarios de la empresa para adquirir los servicios.

##Acerca de la empresa
###Imagen
![MockUp8](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/8.png)

###Especificacion
Esta es la ultima seccion de la pagina para los usuarios, en esta se presentan dos tipos de informacion. Una pequeña reseña de la empresa, gena que se dedica y su objetivo ,y una lista de lo que deben cumplir las empresas que quieran adquirir el servicio.

En especifico:
* Informar sobre la empresa a los usuarios
* Establecer las condiciones para poder adquirir el servicio de seguimiento que brinda la empresa.

##Log-in CMS
###Imagen
![MockUp9](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/9.png)
###Especificacion
Es una pagina muy simple donde se busca que el usuario administrador pueda acceder a las paginas de configuracion. Se utiliza usuario y password para que solo los usuarios administrador puedan tener acceso a estas mismas.

En especifico:
*Autentificar a los usuarios administradores

##CMS del buscador (Agregar/Quitar/Modificar rutas)
###Imagen
![MockUp10](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/10.png)
###Especificacion
Por el momento, cuando se inicie sesion como administrador, se redirecciona a esta pagina. Sigue el mismo formato que el buscador para clientes, pero presenta la opcion de eliminar las rutas buscadas, "modificarlas" en lugar de "ver mas" y agregar nuevas rutas (abajo a la izquierda). La pagina solo proporciona estas tres funcionalidades pero mas adelante se muestran mas.

En especifico:
* Eliminar rutas del sistema
* Inicar el proceso de agregar rutas al sistema
* Iniciar el proceso de modificar rutas del sistema
##CMS Agregar rutas
###Imagen
![MockUp11](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/11.png)

###Especificacion
La funcion principal de la pagina es proporcionar todos los campos que son necesarios para agregar una nueva ruta. El usuaio debe proporcionar toda la informacion requerida, pero sera revisada antes de que se envie por el sistema, el cual informara en caso de errores. A la izquierda se da la opcion de agregar una imagen y la tarifa que se va a utilizar. A la derecha se presenta una seccion horizontal donde se agregan los tiempos de salida, las paradas y su tiempo que se suma entre paradas. Cada vez que se presione agregar en los tiempos de salida o en las paradas, dinamicamente se agregara otra casilla po debajo para dar la opcion de agregar mas, sin embargo, si no se presiona el boton de agregar, el valor de estas casillas no se tomara en cuenta. Dinamicamente, las casillas de los tiempos si se iran generando conforme se agreguen paradas, estos si se deben llenar.

Despues sigue otra seccion horizontal, donde se agregan los choferes asociados a las rutas. Se debe poner el numero de cedula correcto en relacion al nombre, ya que un chofer puede pertenecer a varias rutas, si el numero de cedula no se encuentra en al base de datos entonces se agregara con el nombre que se ingreso. Al igual que las paradas y tiempo de salida, si no se presiona agregar no se tomara en cuenta. 

Al presionar el boton de finalizar la creacion, se hara la validacion y en caso de ser correcta, se creara la ruta.

En especifico:
* Agregar una nueva ruta con todos los valores necesarios 
##CMS Modificar rutas
###Imagen
![MockUp12](https://github.com/bloed/PoryectoWeb/blob/master/Fotos/Diseno/MockUps/12.png)

###Especificacion
Esta pagina se encarga de que se pueda modificar los datos de una ruta existente, sin necesidad de eliminarla y volverla a crear. Como se modifican los datos, la pagina carga todos los valores que ya tiene, y permite cambiar solo un valor establecido, sin modificar los otros. Al lado izquierdo se puede cambiar la imagen que se muestra (o agregar en caso de que no se haya hecho), tambien modificar la tarifa actual. Posteriormente, siguen las estructuras al lado derecho, donde la primer zona horizontal tiene la posibilidad de modificar solo los tiempos o agregar mas, en caso de que queden vacios se eliminan. Los conductores se pueden agregar o eliminar segun sea necesario. Las paradas se pueden modificar o agregar y al igual que los horarios si un valor queda vacio se elimina. Los tiempos no se pueden agregar, pero al agregar o eliminar, pero al agregar o quitar paradas se agregan o eliminan campos segun sea el caso.

Posteriormente, sigue otra seccion donde se presentan todos los comentarios de la ruta y de los choferes, se puede observar cada comentario y se da la opcion de aceptar o rechazar los comentarios.

Finalmente, se tiene una seccion de avisos, donde se puede modificar a gusto para agregar diferentes avisos o eliminar los obsoletos. Al presionar el boton modificar este cambia automaticamente. 

En especifico:
* Se permite modificar horarios de una ruta en especifico
* Se permite modificar paradas de una ruta en especifico
* Se permite modificar tiempos de una ruta en especifico
* Se permite agregar/quitar choferes de una ruta en especifico
* Se permite aceptar/rechazar comentarios de una ruta o chofer en especifico
* Se permite modificar los avisos de una ruta en especifico


##Imagenes
Se recomienda ver la seccion del diseño de la pagina para el uso de imagenes y sus funcionalidades.