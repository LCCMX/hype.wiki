##  Localización

En HYPE cuando queremos situar una forma u objeto en un punto dentro del sketch, se utiliza la función `.loc(x,y)`. Esta función es igual que lo que pasa con `rect(x,y,tamaño,tamaño);` u otras formas.

    ...
       rect1
         .loc(100,100) //La coordenada "x" con valor 100 y la coordenada "y" con valor 100
         ;
    ...

## AnchorAt

En processing al intentar de definir cual es el punto focal o de referencia en donde va a estar situados los puntos "x" y "y" de una forma, utilizamos `rectMode()` y dentro de el podemos establecer si queremos que sea en el centro de la forma, en la esquina superior o inferior derecha.

    rectMode(CENTER);
    rectMode(TOP);
    rectMode(LEFT);
    ...

A diferencia, en HYPE la funcion esta ligada con `anchorAt()`, que significa: "fija el punto focal de la forma en esta esta parte". `anchorAt()` dentro del paracentesis se debe escribir donde sera el nuevo punto, recibe estas posiciones.

    H.TOP
    H.BOTTOM
    H.RIGHT
    H.LEFT
    H.CENTER
    H.CENTER_X
    H.CENTER_Y

![](https://github.com/LCCMX/hype/blob/master/HYPE/ref/pos001.jpg)

### Ejemplo

[Ejemplo - Localización 01](https://www.openprocessing.org/sketch/662024)

## Rotación

En processing estábamos acostumbrados a tener que especificar que axis queríamos rotar. Dependiendo de si trabajamos en un plano en 2D o 3D, utilizábamos `rotate();`. Pero en HYPE las cosas son distintas. HYPE tiene una función definida para rotar la forma u objeto que deseamos. Cuando queremos que aparezca una forma como `HRect` o `HEllipse` teníamos que declararla como si fuera un objeto, rotar funciona igual.

Escribimos `HRotate` primero, el nombre del objeto `nombreDelaRotacion`, seguido de `= new` y por ultimo `HRotate();`. 

    HRotate r1 = new HRotate();

En la misma linea vamos a establecer quien sera nuestro **objetivo** (en este caso la forma) y después a que velocidad ira. El ejemplo es el siguiente: `nombreDelaRotacion.target(nombreDelaForma).speed(int);`.

    HRotate r1 = new HRotate(); r1.target(s1).speed(1); 

#### Nota

La rotación se realiza en orientación de _derecha a izquierda_ cuando el valor dentro de `speed()` es positivo. Al contrario si el valor es negativo su orientación cambia de _izquierda a derecha_.

    .speed(1) // derecha a izquierda
    .speed(-1) // izquierda a derecha

### Ejemplo

[Ejemplo - Localización 02](https://www.openprocessing.org/sketch/662606)