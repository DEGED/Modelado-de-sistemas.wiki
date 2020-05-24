# Ejemplo
Una pizzería vende pizzas de diferentes estilos, tiene empleados, recibe ordenes de domicilio. Si se quiere modelar su información se debe tener en cuenta de que la pizzería tiene diferentes datos como la ubicación, métodos de contacto, y encargado; en ella se hacen pizzas de diferentes estilos como hawaiana, pepperoni, y jamón.Tiene ordenes las cuales almacenan la dirección a donde se debe llevar el pedido, el contenido del domicilio(pizzas), el costo, la fecha de orden, etc. Ahora el sistema esta detallado con toda la información necesaria podemos utilizar la notación MER para visualizarla mejor. La pizzeria cuenta varios empleados,  uno de ellos es un supervisor. De cada empleado se debe tener su numero de documento, su numero telefonico (puede ser opcional), su edad y su nombre completo. 

1. Como paso incial se recomienda iniciar con las entidades que no tengan llaves foraneas, en otras palabras no dependen de otras entidades, este es el caso de empleado, orden y pizza.
* Cada atributo representará una columna en la tabla, la primer fila se reserva para el nombre de la tabla, la segunda fila para los atributos, y a partir de allí se escriben las entradas de las tablas. A continuación se muestan las tablas empleado, orden, pizza y pizzeria con algunas entradas.

![Modelo](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/empleado-conceptualTablas.png)

![Modelo](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/orden-conceptualTablas.png)

![Modelo](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/pizza-conceptualTablas.png)

![Modelo](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/pizzeriaEmpleado-conceptualTablas.png)

2. Una vez realizadas las tablas, se puede proceder a representar las tablas como un diagrama, en este caso se usa la notación pata de gallina y se utilizará datamodeler como lenguaje de modelado.

![Modelo](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/pizzeria-modeloConceptual.png)
