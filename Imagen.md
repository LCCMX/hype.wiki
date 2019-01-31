# HImage

La forma de acceso a una imagen en HYPE es muy simple. Regresamos a la misma idea de declarar un objeto, en esta situacion sera `HImage`, seguido del nombre del objeto `nombreDelObjeto`, `= new` y por ultimo `HImage("nombredelarchivo.jpg");`. 

    HImage nombreDelObjeto = new HImage("nombredelarchivo.jpg");

Processing en su forma de funcionar, acepta al menos 5 tipos de formato de imagen:

* .jpg
* .png
* .gif
* .tiff
* .bmp

Por lo que es siempre necesario tener en cuenta cual es el formato, si no es así, processing te manda un error donde no se encuentra el archivo especificado dentro de `HImage("nombredelArchivo.jpg")`.

De misma manera, también se les puede asignar características especificas a las imágenes. Solo tienes que hacer algo parecido como con las formas.

    HImage img1 = new HImage("nombreDelArchivo.jpg");
      img1
         .size(100,100) //Tamaño de la imagen en ancho y largo
         .rotation(6) //Rotación de la imagen
         .alpha(200) //Valor de opacidad en la imagen
         .loc(width/2,height/2) //Ubicación de la imagen en coordenadas "x" y "y"
     ;

### Nota importante

Cuando escribes el enlace de la imagen dentro de `HImage("nombredelaimagen.jpg");`, hay que recordar su ubicación dentro de la estructura de carpetas de tu código. Processing al guardar el código genera una estructura como esta

    >Imagenes
      >>Images.pde
      >>HYPE.pde

Con una imagen

    >Imagenes
      >>Images.pde
      >>HYPE.pde
      >>imagen.jpg

Si es que llegas a agregar una imagen, es preferible que dentro de esta estructura asignes una carpeta para ella.

    >Imagenes
      >>Imagenes.pde
      >>HYPE.pde
      >Data
       >>imagen.jpg

Así tienes mas orden y evitas problemas de funcionamiento en tu código. 

## Ejemplo

[Ejemplo - Imagen 01](https://github.com/LCCMX/hype/tree/master/HYPE/Basicos/Graficos/Imagen_01)

# Tint

HYPE te permite colorear las imágenes. Asignarles valores rgb y dejar que uno de ellos predomine mas que los otros o  darle opacidad o valores alpha a la imagen. Para esto, después de declarar la imagen y darle sus propiedades, en la parte de abajo antes de llegar a `H.drawStage()`. Agregaras en una linea `elnombredelobjeto`, un punto `.` y cualquiera de estas dos palabras `fill()` o `tint()`. 

    img1.tint();
    img2.fill();

Dentro de los paréntesis puedes escribir 

* color en codigo hexadecimal
* valores rgb
* color y valor alpha
* rgba

## Ejemplo

[Ejemplo - Tinte 01](https://github.com/LCCMX/hype/tree/master/HYPE/Basicos/Graficos/Tinte_01)
