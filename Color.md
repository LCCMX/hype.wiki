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