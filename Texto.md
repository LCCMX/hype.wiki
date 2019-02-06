# HText

Para agregar texto utilizando HYPE, primero es necesario declarar que fonts se van a utilizar. Esto se hace al principio de tu código. Se inicia con "PFont" y por ultimo "font"; 

    PFont font;

Después dentro de `setup()` inicializaras tu font y la ligaras con el nombre de la font. Si no tienes una idea clara, puedes ir a `>Tools>Create Font` y encontraras varias fonts que puedes utilizar. Ya que tienes el nombre de la font, se escribe `font`, seguido de `=`, `createFont();`, dentro del paréntesis tienes que escribir el _nombre_ de la font y el _tamaño_ de la letra.

    font = createFont("Arial", 10);

Por ultimo, hacemos uso de `HText`. Aquí vamos a inicializar, dar un nombre de objeto, asignarle el texto que queremos que se muestre, el tamaño de la fuente y a que fuente estará ligada.

    HText a1 = new HText("Texto a introducir", tamañodelaletra, font);

También puedes darles características especificas, como que la fuente sea de color blanca o donde quieres que se localice. 

    ...
    a1.fill(#FFFFFF).loc(width/2,height/2);
    ...

### Ejemplo 

[Ejemplo - Básico 10](https://www.openprocessing.org/sketch/662821)