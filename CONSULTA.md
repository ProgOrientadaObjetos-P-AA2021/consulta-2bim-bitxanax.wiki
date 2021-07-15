# Interfaces en Java
Un interfaz es una lista de acciones que puede llevar a cabo un determinado objeto. A diferencia de una Clase,una interfaz especifica qué se debe hacer, pero no cómo hacerlo. 

![](https://lh3.googleusercontent.com/W849VXHkNiaso88U5Z3RJCFhEB1ZKwpxjVhpfYcWdD3YIVLgQsDJVFwnz9tu9pQlPH6rvHn8V8cASptLC6mXo26gUFPPav2lw1HX_jXA8xH9M6nkDgjNoNyTtwmRQCQ9bNbJ1KphKTIO7SMIgZKWbhnNWTgazKTie0hFGgb3BnxtpQqKyEVrLv5Ho3ucQyj-OkFWBVZ_3-dGRwcKid0LDwtNKOXHJWvn34qECFd4-0sOOTTkDQ4V3DwYwlIvEH8i1g0KoddH8ugqQbDjKc9Z0boPrsL5KI1Uo1Db5gyA2xmTb6gjxmLWwH96WcdSrEhXq925P9ow3N6rBvHW2u9Nn_7FaxT7LgrLQSNKInR1Ov-BogCAdJaDDm-7ci5RKTODyFN8Ikyw_By30sBAihD8aAqEriS1FzJfY4ObmNRRVqESrTfehRpec19Rmn6qydC_CsUcf6Hao9Sh5lYPSzns4OTatmov6XZWSXNLe2c4ZDDKlHoBcaxv3iZfdNx6txr9MaSyLVY0235i6OswtE36pBwNhACmv4SBN4ST4WtKMsFnsus7gLeeftkxScmkRn9u988JNJGgAVjQQw9_JXss1tk48SVkwP5hP6K0GnQ4V5uvZ8fRrAp9=w286-h196-no)

## ¿Cómo se usan las interfaces?
* Debemos crear una clase que implementa la interfaz. Luego, implementarla cada uno de los métodos de la interfaz.
* Podemos definir métodos que usen como parámetro objetos que implementen la interfaz. Basta unar el nombre de la inteerfaz como el tipo del parámetro.
* Luego, las instancias de una clase que implemente la Interfaz, pueden tomar el lugar del argumento donde se espere alguine que implemente la interfaz.

## Diferencias y semejanzas entre Clase e Interfaz
> Una Interface tiene en común con una clase lo siguiente:
* Puede contener métodos.
* Se escribe en un archivo con extensión .java que debe llamarse exactamente igual que la interface.
* Al compilar el programa, el byte-code de la Interface se guarda en un archivo .class
> Pero una inteface se diferencia de una clase en lo siguiente:
* No se pueden instanciar. No podemos crear objetos a partir de una Interface.
* No contiene constructores.
* Si contiene atributos todos deben ser public static final
* Una interface puede heredar de varias interfaces. Con las interfaces se permite la herencia múltiple.

## Declaración de una interfaz
La declaración de una interfaz es similar a una clase, aunque emplea la palabra reservada interface en lugar de class y no incluye ni la declaración de variables de instancia ni la implementación del cuerpo de los métodos (sólo las cabeceras).
```Java
public interface Interfaz {
    // Escribimos los métodos que deseemos sean implementados
    // Como podemos notar, los métodos no tienen cuerpo.
    void sumar(int num);
    void restar(int num);
}
```
## Implementación de una interfaz
Para declarar una clase que implemente una interfaz es necesario utilizar la palabra reservada implements en la cabecera de declaración de la clase. 
Las cabeceras de los métodos (identificador y número y tipo de parámetros) deben aparecer en la clase tal y como aparecen en la interfaz implementada.

```Java
public class Clase implements Interfaz {
    private int valor;
     
    public void sumar(int num){
      this.valor += num;
    }

    public void restar(int num){
      this.valor -= num;
    } 
}
```
## Herencia entre Interfaces
![](https://2.bp.blogspot.com/-j2Q0ar7MrFo/WOKGLF6mN_I/AAAAAAAAAh8/8s0T-gQFW_EJTHm4w0pIXx6XeZOgGuuSQCLcB/s1600/Herencia_Interface_Java.jpg)

## ¿Cuándo usar Interface y Abstract Class?
* Use una clase abstracta cuando se necesita definir una plantilla para un grupo de subclases
* Use una interfaz cuando se debe definir un rol para otras clases, independientemente del árbol de herencia de estas clases

# Interface Segregation
El principio de segregación de la interfaz o Interfaz Segregation establece que los clientes de un programa dado solo deberían conocer de este aquellos métodos que realmente usan, y no aquellos que no necesitan usar. Es el cuarto de los principios SOLID de la programación orientada a objetos.
## Características principales
* Este principio básicamente dice que los objetos no deberían verse forzados a depender de interfaces que no utilizan.
* Divide las interfaces que son muy grandes en otras más pequeñas y adaptadas al cliente, ya que las interfaces pesadas no escalan bien.
* Un interface lo marca el cliente que lo consume, por lo tanto no debe tener métodos que no va a utilizar.
## El problema
La problemática surge cuando las interfaces intentan definir más cosas de las debidas, lo que se denominan fat interfaces.
Probablemente ocurrirá que las clases hijas acabarán por no usar muchos de esos métodos, y habrá que darles una implementación.
Si lanzamos una excepción, es más que probable que el módulo que define esa interfaz use el método en algún momento, y esto hará fallar nuestro programa.
El resto de implementaciones “por defecto” que podamos dar, pueden generar efectos secundarios que no esperemos, y a los que sólo podemos responder conociendo el código fuente del módulo en cuestión, cosa que no nos interesa.

## ¿Cómo saber que estamos violando este principio?
Si al implementar una interfaz notamos que uno o varios de los métodos no tienen sentido y te hace falta dejarlos vacíos o lanzar excepciones, es muy probable que estés violando este principio.
Si la interfaz forma parte de nuestro código, debería ser dividida en varias interfaces que definan comportamientos más específicos. Debemos tener en cuenta que no pasa nada porque una clase ahora necesite implementar varias interfaces. El punto importante es que use todos los métodos definidos por esas interfaces.

## Ejemplo
Imagina que hay una tienda de CDs de música, y que tiene modelados sus productos de esta manera:ç`` ```Java
public interface Product {
    String name;
    int stock;
    int numberOfDisks;
    Date releaseDate;
    // Métodos a implementar ...
}

class CD implements Product {
    ...
}
```

El producto tiene una serie de propiedades y métodos que la clase CD sobrescribirá de algún modo.
Pero ahora la tienda ha decidido ampliar mercado, y empezar a vender DVDs también.
El problema es que para los DVDs la tienda necesita almacenar también la clasificación por edades, porque tiene que asegurarse de que no vende películas no adecuadas según la edad del cliente.
Lo más directo sería simplemente añadir la nueva propiedad a la interfaz:

```Java
public interface Product {
    ...
    int recommendedAge;
    ...

}
```
¿Qué ocurre ahora con los CDs? Que se ven obligados a implementar recommendedAge, pero no van a saber qué hacer con ello, así que lanzarán una excepción.
Además, se forma una dependencia muy fea, en la que cada vez que añadimos algo a Product, nos vemos obligados a modificar CD con cosas que no necesita.
La alternativa es segregar las interfaces, y que cada clase utilice las que necesite. Tendríamos por tanto una interfaz nueva:
``` Java
public interface AgeAware {
    int recommendedAge;
}
```
Ahora, si queremos crear otro producto, el cual no necesite tener una "edad recomendada" para ser consumido, no habría problema alguno, ya que cada clase podría implementar la interfaz que necesita.
Por ejemplo:
``` Java
class CD implements Product, AgeAware {
    ...
}

class DVD implements Product{
    ...
}
```

Como podemos observar, ahora cada producto implementa una cantidad de interfaces diferente, ya que depende de las necesidades que requieran cumplir.

## Conclusión
El principio de segregación de interfaces nos ayuda a no obligar a ninguna clase a implementar métodos que no utiliza. Esto nos evitará problemas que nos pueden llevar a errores inesperados y a dependencias no deseadas. Además nos ayuda a reutilizar código de forma más inteligente.

