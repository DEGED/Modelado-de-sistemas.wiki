## Elementos sintácticos
### Notación
* Entidad: 

![Entidad](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/entidad-PataGallina.png)
* Relaciones, Cardinalidad y participación:
![Relaciones](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/relaciones.png)
## Estandares de nombrado
### Dominios
Un dominio es el universo de nuestro atributo, todos los posibles valores que este puede tomar.
Para una el tamaño de las pizzas una pizzeria puede establecer el siguiente dominio: familiar, mediana y sencilla. Esto hace que sólo se puedan pedir pizzas en esos tamaños.
### Tablas
Una tabla representa una relación ó una entidad con sus atributos. 
* Para las entidades: 
![Entidades](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/tabla2-PataGallina.png)
* Para la relación entre estas:

![Relacion](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/tabla1-PataGallina.png)
### Relaciones
Las caracteristicas de las relaciones son las siguientes: 
* Cada relación en una base de datos tiene un nombre único.
* Cada celda contiene un valor atómico. (Primera forma normal)
* Los atributos tienen nombres únicos.
* Los valores de los atributos pertenecen al mismo dominio.
* No hay tuplas duplicadas.
* El orden de las tuplas y el orden de los atributos no son de importancia.
### Llaves primarias
Una llave primaria es una llave que sirve para identificar tuplas unicas en una relación. La llave primaria para el ejemplo anterior en pizzeria es el Nit: A123. 
### LLaves foráneas
Una llave foránea es una llave primaria de una entidad dentro de otra entidad como atributo en una relación.
### Campos
### Restricciones