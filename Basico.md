# HYPE
HYPE es una librería con un propósito muy sencillo, _programar con la menor cantidad de lineas posibles_. Para esto como en tutoriales anteriores es necesario comprender su funcionamiento desde la libreria.

## Como utilizar HYPE
## v1
HYPE tiene dos formas de poder ser utilizada, la primera que es muy parecida como a cuando tienes que utilizar una libreria especifica para video o audio. En este caso, la sintaxis es parecida. Antes de `setup()` en tu sketch, escribiras `import hype.*;`.

    import hype.*;
    
    void setup(){
    //
    //    
    }

### Nota
HYPE como cualquier librería con distintos propósitos, tiende distintas formas de operar y funciones. Es decir que si se declara la librería de HYPE solamente, habrán algunas funciones o palabras reservadas que no podrán ser ejecutadas. Por eso es que al principio de tu código tendrás que declararlas, dependiendo de lo que tengas planeado hacer. 

#### Ejemplo

[Ejemplo - Basico 1](https://github.com/LCCMX/hype/blob/master/HYPE/Basicos/Basico_1/Basico_1.pde)

## v2

La otra forma de utilizar HYPE es adjuntando `HYPE.pde` en la carpeta donde esta el `.pde` de tu codigo. Cuando sea ejecutado tu codigo, aparecera que en la seccion de pestañas tienes HYPE como si fuera una clase.

    >>Basico_1v2
        >Basico_1v2.pde
        >HYPE.pde

Así es como deberia de ser la estructura de tu carpeta.

#### Ejemplo

[Ejemplo - Basico 01v2](https://www.openprocessing.org/sketch/658752)

### HYPE como pde

Aqui esta la libreria [HYPE](https://github.com/LCCMX/hype/tree/master/HYPE_LIBRARY)

## Sintaxis
HYPE tiene formas distintas de ser codificado. 

### Referencia al objeto

Si recuerdas bien como se declara un objeto, se inicializa y después se accede a sus métodos para hacer el enlace con la clase a la que se estaba refiriendo. En HYPE pasa algo parecido, solo cambia su posición dentro el código. 

Dentro de `setup()` se tiene que declarar la inicializacion de HYPE como libreria:`H.init(this).background(#);`, que se traduce en `HYPE.inicia(EnEsteSketch).colorDelFondo();`.

    void setup(){
       size(200,200);
       H.init(this).background(255);
    //
    }

Debajo de `H.init(this)` se declara el objeto o forma que se utilizara, dependiendo de que sea tendrá su palabra reservada especial. En este caso utilizaremos un rectangulo: `HRect`.

    void setup(){
    size(200,200);
    H.init(this).background(255);

    HRect rect1 = new HRect();
    ...

En segunda instancia estableceremos todas las características, coordenadas y colores que queremos que tenga nuestra forma. Primero escribimos `nombreDelObjeto`, seguido de un punto `.` y despues la caracteristica que deseamos `fill(#ffffff)<;`.

    ...
    H.init(this).background(255);

    HRect rect1 = new HRect(); 
      rect1.size(100); //Tamaño del cuadrado
      rect1.fill(#ffffff); //Relleno del cuadrado
      rect1.round(10); //Redondeo de las esquinas del cuadrado
      rect.loc(100,height/2); //Coordenadas del cuadrado en el sketch
    ...

Cuando termines de definir todas las caracteristicas, se le agrega al final de estas lines `H.add(objeto)`

    ...
      rect1.round(10); //Redondeo de las esquinas del cuadrado
      rect.loc(100,height/2); //Coordenadas del cuadrado en el sketch
    H.add(rect1);
    ...

El ultimo paso es que HYPE nos pueda ejecutar todas estas instrucciones dentro del sketch. Esto se logra escribiendo al ultimo del código antes de que terminen los corchetes de `setup()` la siguiente función: `H.drawStage();`. Lo que la función dice es "_ejecuta todo el código que esta utilizando HYPE y muestralo en el sketch_".

    ...
      rect1.round(10); //Redondeo de las esquinas del cuadrado
      rect.loc(100,height/2); //Coordenadas del cuadrado en el sketch
    H.add(rect1);

    H.drawStage();
    }

### Chanining - Encadenado

Esta forma es un poco mas sencilla, solo cambian 2 aspectos. El primero es que después de declarar el objeto, se hace referencia a este en una sola linea `nombreDelObjeto".

    ...
    HRect rect1 = new HRect();
    rect1
    ...

Segundo, se quita el objeto `nombreDelObjeto` antes de el punto `.` y la función o característica `fill()`. Importante, no se utiliza `;` después de cada función, sino al final de la lista de ellas.

    ...
    HRect rect1 = new HRect();
    rect1
      .size(100)
      .fill(#ffffff)
      .loc(100, height/2)
    ;
    ...

El mismo tipo de sintaxis se puede utilizar en "horizontal", es decir que puedes escribir seguido cada característica.

    ...
    HRect rect1 = new HRect();
    rect1.size(100).fill(#ffffff).loc(100,height/2);
    ...

#### Ejemplo

[Ejemplo - Basico 2](https://www.openprocessing.org/sketch/658786)