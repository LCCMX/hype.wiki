##  Localización

En HYPE cuando queremos situar una forma u objeto en un punto dentro del sketch, se utiliza la funcion `.loc(x,y)`. Esta funcion es igual que lo que pasa con `rect(x,y,tamaño,tamaño);` u otras formas.

    HRect rect1 = new HRect(100)
       rect1
         .loc(100,100) //Localiza la forma en la coordenada x con valor 100 y la coordenada y con valor 100
         ;
    ...

## AnchorAt

En processing al intentar de definir cual es el punto focal o de referencia en donde va a estar situados los puntos "x" y "y" de una forma, utilizamos `rectMode()` y dentro de el podemos establecer si queremos que sea en el centro de la forma, en la esquina superior o inferior derecha.

    rectMode(CENTER);
    rectMode(TOP);
    rectMode(LEFT);

A diferencia, en HYPE la funcion esta ligada con `anchorAt()`, que significa: "fija el punto focal de la forma en esta esta parte". `anchorAt()` dentro del paracentesis se debe escribir donde sera el nuevo punto, recibe estas posiciones.

    H.TOP
    H.BOTTOM
    H.RIGHT
    H.LEFT
    H.CENTER
    H.CENTER_X
    H.CENTER_Y

![](https://github.com/LCCMX/hype/blob/master/HYPE/ref/pos001.jpg)

#### Ejemplo

[Ejemplo - Localización 01](https://www.openprocessing.org/sketch/662024)
