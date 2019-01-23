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

[Ejemplo - Basico 01v2](https://github.com/LCCMX/hype/tree/master/HYPE/Basicos/Basico_1v2)