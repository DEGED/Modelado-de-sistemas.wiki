# Notación MER
Esta notación permite representar un sistema de información desde el mundo real hacia el mundo lógico, esto facilita la comprensión del sistema para su implementación. Esto permite que se reduzcan los fallos y se tenga una vision más clara sobre lo que sería una base de datos.

## Elementos sintácticos.
1. [Entidades.](https://github.com/DEGED/Modelado-de-sistemas/wiki/Modelo-Entidad-Relaci%C3%B3n#entidades)
2. [Atributos.](https://github.com/DEGED/Modelado-de-sistemas/wiki/Modelo-Entidad-Relaci%C3%B3n#atributos)
3. [Relaciones.](https://github.com/DEGED/Modelado-de-sistemas/wiki/Modelo-Entidad-Relaci%C3%B3n#relaciones)

***

### Entidades.
Representan un objeto o ser viviente mediante un sustantivo, tiene características que lo diferencian de las demás entidades. Se representan mediante un cuadrado con su respectivo nombre en el centro. 
Retomando el ejemplo de la introducción, esta sería una de sus entidades.

||
|:-:|
![EntidadPizzeria](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/EntidadPizzer%C3%ADa.png)

***

### atributos.
Los atributos son representados mediante elipses horizontales y representan una característica de la entidad, pueden ser múltiples y el nivel de relevancia de estas la decide el diseñador en su modelo.
Así es como se representa uno de los atributos de la pizzeria.
||
|:-:|
![AtributoDireccion](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/AtributoDireccion.png)

>Aquí podemos observar la entidad con los atributos más relevantes para el desarrollador de esta wiki. Al principio del algunos de los atributos ejemplos eran ambiguos como "ubicación" o "método de contacto" el ejemplo fue explicado para hacer un panorama al lector, ahora que esta mejor explicado la sintaxis podemos desarrollarla a fondo.

||
|:-:|
![AtributosPizzeria](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/AtributosPizzeria.png)

***

### Relaciones.
Las relaciones son la asociación entre entidades, por ejemplo la pizzeria hace pizzas, a partir de ese momento ya identificamos una relación. Esta es representada mediante un rombo y el nombre de la relación en su centro.
Las relaciones también presenta un grado que indican la cantidad mínima o máxima de entidades que pueden estar presentes, el grado de la entidad se determina por la cantidad establecida al final de la relación. La manera de representarlas es de de 1 a 1(de uno a uno), de 1 a n (de uno a varios), de m a 1(de varios a uno) y por ultimo de m a n(de varios a varios).
>Los atributos también son aplicados para las relaciones, pero eso dependerá de la importancia del desarrolador.

||
|:-:|
![Pizzeria-Pizza](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/Pizzeria-Pizza.png)

***

#### Rol
Un rol es una relación entre una entidad consigo misma, para el caso de empleados que trabajan en una pizzeria puede ser:

![Rol](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/ejemploRol.png)


