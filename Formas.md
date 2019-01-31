# HRect - HEllipse

En processing nos encontramos con estas dos formas de un uso muy comun 

    rect(x,y,size,size); //dibuja un cuadrado
    ellipse(x,y,size,size); //dibuja una elipse

## Sintaxis en HYPE

HYPE por su lado también las tiene, su única diferencia es que funcionan como un **objeto** dentro de la librería. Es decir que tiene que ser **declarada**, **inicializarse** y **llamarse** para que podamos verlas. En ambos casos cada una tiene una palabra en especifico para declararlas.

### HRect

Su declaracion se comienza como la de un objeto, primero con `HRect` (la clase a la que esta sujeta), después el nombre del objeto `nombreDelObjeto`, seguido de `= new` para establecer que es y por ultimo, de nuevo, `HRect()`. Una nota importante es que cuando la forma es declarada, en los paréntesis de `HRect()` puedes establecer el ancho y largo de ella. Sin embargo, también lo puedes hacer cuando estés escribiendo sus propiedades. 

    HRect nombreDelObjeto = new HRect(ancho, largo);

#### Ejemplo

[Ejemplo - Formas 01](https://www.openprocessing.org/sketch/661950)

### HEllipse

Sigue el mismo principio que `HRect`, solo que cambiamos la palabra después de la **H** por `Ellipse`.

    HEllipse nombreDelObjeto = new HEllipse(ancho, largo);

#### Ejemplo

[Ejemplo - Formas 02](https://www.openprocessing.org/sketch/661967)
