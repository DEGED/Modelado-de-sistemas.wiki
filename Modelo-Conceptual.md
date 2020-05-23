# Elementos de un modelo conceptual
## Entidades
Una entidad es una abstracción del mundo; identificamos una entidad en un modelo conceptual cuando esta tiene [atributos](https://github.com/DEGED/Modelado-de-sistemas/wiki/Modelo-Conceptual#atributos). Una entidad tiene una clave primaria también conocida como identificador único, si una entidad no tiene clave primaria es llamada entidad débil. Un ejemplo de entidad puede ser: pizzeria.
## Atributos
Los atributos son características que describen una entidad. Para el caso de la pizzeria, algunos atributos pueden ser: Nit, ubicación, metodo de contacto y encargado. El atributo que representa a la entidad es llamada clave primaria, en este caso puede ser el Nit, puesto que no exiten dos Nit repetidos
## Relaciones
Una relación tiene lugar entre dos entidades o con ella misma. Una relación puede tener atributos. Un ejemplo de relación entre dos entidades distintas puede ser entre pizzería y Orden. Para el caso de una relación entre una misma entidad se presenta a continuación.
### Roles
Un rol se da en una relación de una entidad con ella misma, un ejemplo de rol se puede dar entre los empleados de una pizzeria en donde un empleado supervisa a otro empleado.
### Participación de una entidad en la relación
La participación de una entidad puede ser de dos tipos: 
* Obligatoria: Tambien conocida como total. Para nuestro ejemplo de la pizzeria, esta debe tener un empleado a cargo (Supervisor) la relación es obligatoria del lado de la pizzeria puesto que para crear una tabla de empleado debe existir primero una pizzeria.
* Opcional: Tambien conocida como parcial. continuando con el razonamiento anterior, el empleado es opcional, puesto que se debe poder crear una tabla pizzeria sin que exista un empleado.
### Cardinalidad de una entidad en la relación 
La cardinalidad en una relación puede ser 1 a 1 , 1 a N ó N a N. 
* Para el caso de la pizzeria, podemos identificar facilmente que una pizzeria vende muchas pizzas, ese sería un ejemplo para la cardinalidad 1 a n.
* Una cardinalidad uno a uno podría darse si sólo un empleado supervisara a otro. 
* Para ejemplificar la cardinalidad N a N modificaremos nuestro esquema un poco en este caso, para futuros ejemplos se considerará el planteado inicialmente, consideramos que existen muchas pizzerias y estas tienen muchos pedidos, sería un ejemplo para la cardinad N a N. 
