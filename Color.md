## Default

Cuando quieres utilizar colores en processing puedes establecer primero el modelo de color que quieres utilizar como rgb `ColorMode(RGB,255,255,255);` o hsb `ColorMode(HSB,360,100,100);` y despues establecerlos en codigo hexadecimal o numeros.

    fill(#000000); // Utilizando codigo hexdecimal para el color y el resultado negro
    fill(255,255,255); // Usando el modelo RGB y el color resultado blanco (#FFFFFF)
    fill(360,100,100); // Usando el modelo HSB y el color resultado rojo (#ff0000)

En HYPE a diferencia hay instancias por default. Esto quiere decir que ya hay palabras establecidas para algunos colores. Si queremos utilizar blanco se tiene que escribir `H.WHITE`, si quieres utilizar verde `H.GREEN`. Siempre y cuando estén dentro de el modelo primario de colores RGB o HSB.

    H.RED, //Rojo
    H.GREEN, //Verde
    H.BLUE, //Azul
    H.CYAN, //Cyan
    H.YELLOW, //Amarillo
    H.MAGENTA //Magenta

Puedes declararlos directamente en `fill()` o `stroke()`, pero también puedes ponerlos dentro de un arreglo.

    fill(H.RED);

### Ejemplo 
[ Ejemplo - Basico 11](https://www.openprocessing.org/sketch/665761)

## Color Pool

Otra de las ventajas de HYPE es `Color Pool`, este funciona como un arreglo donde guardas colores y cuando quieres colorear una forma, solo tienes que hacer una llamada de funcion para acceder a ellos. Para utilizarlo primero se tiene que declarar como un objeto, se escribe primero `HColorPool` que es nuestra clase y el objeto `nombredelobjeto`.

    HColorPool colors;

Dentro de `setup()` inicializamos el objeto y le damos los colores que va a guardar dentro de la clase para después acceder a ellos. Los colores pueden ser escritos en valor hexadecimal, RGB o HSB, para los modelos solo hay que especificarlos.

    colors = new HColorPool(#000000,#FFFFFF);

Por ultimo en la caracteristica de `fill()` o `stroke()` vamos a utilizar la llamada de un método sujeto al objeto. Este es el ejemplo: `nombredelobjeto.getColor()`. Con esto accedemos a `HColorPool` y obtenemos un color que esta guardado ahí.

    .fill(colors.getColor());

### Ejemplo

[Ejemplo - Basico 12](https://www.openprocessing.org/sketch/665766)

## Pixel Colorist

Otras de las opciones de colores que HYPE nos trae esta relacionada con imágenes. Al declarar la imagen, podemos establecer que queremos hacer con ella. Si queremos solo el color de sus pixeles, sus contornos o utilizar un `random()` para que coloree al azar pero solo con los colores que existen en la imagen. 

Para utilizar esta herramienta primero tenemos que hacer una declaracion objeto, `HPixelColorist nombreDelObjeto;` al principio del código.

    HPixelColorist colors;

Dentro de `setup()` inicializaremos el objeto y enlazaremos la imagen para que sea utilizada por la clase `HPixelColorist`. 

    colors = new HPixelColorist("nombredelaimagen.jpg");

Si queremos, después de el paréntesis podemos establecer que solo utilicemos el relleno`.fillOnly()` o el contorno `.strokeOnly()`.

    colors = new HPixelColorist("nombredelaimagen.jpg").fillOnly(); //Solo utilizar para rellenar
    colors = new HPixelColorist("nombredelaimagen.jpg").strokeOnly(); //Solo utilizar para los contornos

Al final de haber declarado la forma que se va utilizar y sus caracteristicas, agregamos esta linea de codigo `colors.applyColor(nombredelobjetodelaforma);`

    HRect d = new HRect();
      d
      .noStroke()
      .size(int(random(5,10)) )
      .rotate(int(random(360)))
      .loc(int(random(width)),int(random(height)))
      .anchorAt(H.CENTER)
      ;
     colors.applyColor(d); // Aplicar los colores de la imagen a esta forma

### Ejemplo

[Ejemplo - Basico 13](https://github.com/LCCMX/hype/tree/master/HYPE/Basico/Basico13)
