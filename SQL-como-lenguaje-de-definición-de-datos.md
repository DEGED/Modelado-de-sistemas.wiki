# ¿Que es?
El lenguaje **SQL** o **Structured Query languaje** , (traducido **lenguaje de consulta estructurada**) es un lenguaje de programacion orientado a bases de datos, diseñado para administrar y recuperar informacion entre grandes cantidades de datos.

Este lenguaje es en base a la *logica relacional* entre conjuntos, de esta manera se establecen las relaciones entre conjuntos de entidades las cuales contienen diferentes tipos de dato en sus atributos.
Cuando ya se tiene el modelo conceptual del sistema de informacion, se procede a implementar el codigo que representara al modelo conceptual. Esta es una buena practica ya que es más facil entender como funciona el sistema desde el modelo conceptual que desde el codigo en crudo.

***

# Sintaxis

La sintaxis de SQL se puede particionar en 3 tipós:
## Definición de datos.
Aqui se define la **estructura basica** de la base de datos en donde posteriormente se emplearan operaciones de busqueda, selección, etc.
### CREATE: 
Tiene la función de **crear** bases de datos y tablas. Esta sentencia crea un objeto dentro del sistema de gestion de base de datos, es la funcion más basica dentro de sql ya que a partir de esta se desarrollan la mayoria. 
Así es la gramatica a la hora de usar CREATE:

      CREATE TABLE [nombre de la tabla] ([definicion de columnas]) [parametro de la tabla];

***

### DROP:
Tiene la funcion de **borrar** los objetos en el sistema de gestion de la base de datos. Con esta sentencia podemos eliminar un tabla con todos sus datos,indices, restricciones, etc.

      DROP TABLE [nombreDebaseDatos.[nombreEsquema].|nombreEsquema.]nombreTabla[,...n][;]

***

### ALTER:
Es utilizada para **agregar**, **modificar** o **borrar** columnas en una tabla ya creada.
Para agregar una columna a una tabla utilizamos la sentencia.

      ALTER TABLE nombreTable

         ADD nombreColumna tipoDatos;

Y para eliminar una columna especifica de una tabla.

      ALTER TABLE nombreTable

         DROP nombreColumna; 

***

## Manipulacion de datos.
Este permite **modificar** o **consultar** datos contenidos en las bases de datos.

### SELECT:
Mediante esta sentencia **referenciamos** o por así decirlo **"seleccionamos"** un objeto en la base de datos.

     select datoColumna from nombreTabla;

en **datoColumna** escribimos el tipo de dato/s que queremos seleccionar, si queremos todos los datos utilizamos un "*". 

**Sentencia de selección multiple.**;

     select  datoColumna, datoColumna2, datoColumna3, ... , datoColumnaN from nombreTabla

**Sentencia de selección total.**

     select * from nombreTabla;

***

### INSERT: 

Mediante esta sentencia es que nosotros ingresamos los valores a las tablas, primero definimos el orden de los atributos para posteriormente insertar los valores de esos atributos.

      insert into nombreTabla ( nombreColumna1, nombreColumna2, ... , nombreColumnaN) values (valor1, valor2, ...,valorN);

***

### DELETE: 

La operación permite **borrar** un o todos los registros de una tabla.

la siguiente linea de codigo limpia todas los registros en la tabla

      delete from nombreTabla;

para borrar un registro especifico:

      delete from nombreTabla where valor;

***

### UPDATE:

Esta operación nos permite modificar o actualizar los valores en los registros.

para modificar todos los valores en los registros de una tabla utilizamos:

      update nombreTabla set datoColumna='nuevoValor';

para hacer lo mismo pero en un registro especifico:

      update nombreTabla set datoColumna='nuevoValor'
       where datoColumnaBuscado = 'valorBuscado';

***
  
# Restricciones

Predefinidas del lenguaje de SQL las cuales se definen en una o varias columnas, estas restricciones son las encargadas de brindar **presicion** y **confiabilidad** en los datos de las columnas donde se definen. Si los datos cumplen con las restricciones declaras los valores se insertaran con exito, en caso de que no lo hagan, se cancelará la instruccion de inserción.

la restricción se puede crear mediante el la sentencia de **CREATE TABLE** al crear o agregar un tabla usando la otra sentencia **ALTER**.

SQL tiene restricciones principales las cuales son:

* **NOT NULL**
* **UNIQUE**
* **PRIMARY KEY**
* **FOREIGN KEY**
* **CHECK**
* **DEFAULT**

## NOT NULL:
Esta restricción nos permite prohibir que campos de las columnas contengan valores **NULL**, su gramatica es la siguiente:

      CREATE TABLE nombreTabla
      {
          nombreColumna tipoDeValor NOT NULL;
      }

esta restriccion tambien se puede anular cuanto lo escribimos de la siguiente manera:

      CREATE TABLE nombreTabla
      {
          nombreColumna tipoDeValor NULL; 
      } 

***
 
## UNIQUE.
Esta restricción se aplica cuando los valores de una columna tiene que ser diferentes entre ellos, en otras palabras unicos, y que no sean **llaves primarias**. Su gramatica es la siguiente:

      CREATE TABLE nombreTabla
      {
          nombreColumna tipoDeValor UNIQUE; 
      }

***

## PRIMARY KEY.
Las **llaves primarias** son los **identificadores unicos** de una tabla. Esta restricción lo que hace es combinar las restricciones **NOT NULL** y **UNIQUE**  de esta manera se asegura que la llave sea unica entre todas las demas en la columna y que esta no sea NULL. 

      CREATE TABLE nombreTabla
      {
          nombreColumna tipoDeValor PRIMARY KEY; 
      }

***

## FOREGEIN KEY.
las **llaves foraneas** son columnas identificadores que funcionan para hacer referencias a otras tablas, de esta manera se establecen las **relaciones** entre tablas.

      CREATE TABLE Tabla1
      {
            primaryKey int NOT NULL, PRIMARY KEY(primaryKey) 
      }
      CREATE TABLE Tabla2{
            FORGEIN KEY(primary key) REFERENCES Tabla1(primary key)      
      }

De esta manera se establecen las relaciones entre tablas.

***

## CHECK.
Es definida en una o varias columnas,para limitar el rango del valor insertado.Se da cuando se hace un **INSERT** **verificando** que el valor ingresado cumpla con la condición establecida y el tipo de variable al que se aplica esta restriccion debe ser numerico.

      CREATE TABLE Tabla1{
            num int CHECK ( num>0)
      }

***

## DEFAULT.
Esta restriccion establece un valor **predeterminado** en caso de que no se llene una columna.

      CREATE TABLE Tabla1
      {
            nombreColumna tipoDeValor NOT NULL DEFAULT valorPredeterminado; 
      }

***

# Ejemplo de SQL.
Como ejemplo vamos a implementar en lenguaje de SQL el ejemplo de la pizzeria expuesto en la introducción.

![pizzaGit](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/PizzaGit.png)

      CREATE TABLE Pizzeria
      {
            Nit int,
            Encargado text,
            Ubicacion text NOT NULL,
            metodoDeContacto numeric,
            PRIMARY KEY(Nit),
      }

      CREATE TABLE Pizza
      {
            Estilo text UNIQUE,
            Tamanio text NOT NULL,
            Precio salary CHECK(salary>0)

      }

      CREATE TABLE Orden
      {
            direccionDestino text NOT NULL,
            costo money CHECK(costo>0),
            contenido text,
            //Esta linea permite que el campo tenga la fecha aun si el campo no es llenado.
            fechaOrden DATE NOT NULL DEFAULT GETDATE()
            
      }
      //Ya que definimos la estructura basica, podemos proceder a hacer los inserts

      INSERT INTO Pizzeria (Nit,Encargado,Ubicacion,metodoDeContacto,NumeroOrden) VALUES (A123,"telefono","jairo","Agua     
      Blanca");

      INSERT INTO Pizza (Estilo,tamanio,precio) VALUES ("Hawaiana","familiar",10000);
      INSERT INTO Pizza (Estilo,tamanio,precio) VALUES ("Peperoni","Mediana",7000);
      INSERT INTO Pizza (Estilo,tamanio,precio) VALUES ("jamon","Sencilla",5000);

      INSERT INTO Orden (direccionDestino,contenido,fechaOrden,costo) VALUES ("Av siempre viva","pizza 
      hawaiana",10/05/2020,10000);
      INSERT INTO Orden (direccionDestino,contenido,fechaOrden,costo) VALUES ("villacolombia","pizza 
      peperoni",11/05/2020,7000);

De esta manera se verian  las tablas.

![tablaPizzaGit](https://github.com/DEGED/Modelado-de-sistemas/blob/master/images/tablasPizzeriaGit.png)









      
