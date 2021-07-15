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