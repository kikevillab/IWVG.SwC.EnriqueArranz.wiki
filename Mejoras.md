Bienvenidos a este proyecto, en el cual vamos a trabajar sobre las ramas en git.
Los integrantes de mi equipo son:
 - Dan Huang
 - Francisco Lopez
 - Jorge Higueras

El proyecto consta de 4 clases:
 - Point: se representa un punto con coordenadas en el plano 2D.
 - User: se crea un usuario con su edad nombre y apellido.
 - Fraction: se representa una fraccion y sus posibles métodos.
 - DecimalCollection: es un array de elementos decimales.

Se han realizado los test correspondientes a las anteriores clases y esta conectado con travis para comprobar que en todo momento en la rama develop nos encontramos con una versión estable.

# Mejoras:
## 1 - Distancia entre dos puntos (Cabecera: public double getDistance(Point p))
Dado un punto, calcular la distancia al punto en el que nos encontramos. Para ello deberemos hacer uso del teorema de pitagoras, que al final resulta que la distancia ![](http://www.profesorenlinea.cl/imagengeometria/Distancia_entre_dos_puntos_image001.gif)
Para realizar el calculo, nos apoyaremos en la libreria Math de java que nos proporciona el metodo [sqrt](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#sqrt-double-), con el cual haremos la raiz cuadrada.

## 2 - Obtener tag usuario (Cabecera: public String getTag())
Para obtener el tag de un usuario, realizaremos una ampliación del metodo getInitials(). Actualmente este método devuelve la inicial del atributo "name", para obtener el tag deberemos añadir la inicial del "familyName" y concatenar al final el atributo "number". Se deberá crear un nuevo metodo llamado getTag que haga uso del método getInitials.
Ejemplo: "Enrique Arranz, 23" -> EA23

## 3 - Añadir método slice a DecimalCollection (Cabecera: public void slice(Double i))
Se eliminara el primer elemento i (donde i se considera el elemento recibido como parámetro, no la posición del array), siempre y cuando este contenido en la colección. Para ello haremos uso del método remove, implementado en todas las listas con tipo List.

## 4 - Comparar si dos fracciones son equivalentes (Cabecera: public boolean equals(Fraction f))
Se utilizara el método decimals para comprobar las dos fracciones dadas.

## 5 - Controlar el denominador de una fracción 
Mejorar el construtor de la clase de manera que el denominador no pueda ser 0. Deberá saltar una excepción en tal caso.

## 6 - Devolver una nueva fraccion inversa (Cabecera: public Fraction inverse())
Para devolver la funcion inversa se deberan dar la vuelta a numerador y denominador.






