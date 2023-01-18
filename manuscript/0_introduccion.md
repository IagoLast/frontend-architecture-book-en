# Introducción

Hay una ley no escrita que dice que todo libro de programación que hable sobre arquitectura debe dar su propia definición de arquitectura. Como no quiero ser una excepción mi definición será etimológica.

La palabra arquitectura proviene de añadir el sufijo _-ura_ que indica «una actividad» a la palabra griega _ἀρχιτέκτων_ compuesta a su vez por dos partes: _ἀρχι_ «quien guía», «quien manda» y _τέκτων_ «quien construye» o en este caso «quien programa».

Por ello, me gusta definir la arquitectura de _software_ de la siguiente manera:

> _La arquitectura de software es la actividad que se encarga de de guiar la construcción de del software._

Esta definición es intencionadamente ambigua, pero tal y como dice Richard Feynman «los nombres de las cosas no importan demasiado siempre que entendamos sus propiedades y cualidades».

En el caso de la arquitectura de _software_ creo que lo fundamental es que entendamos su utilidad y su sentido. Quizá una mejor introducción para este libro sea «Para qué es necesaria una arquitectura».

## ¿Para qué es necesaria una arquitectura?

En mi opinión la gran ventaja de tener una buena arquitectura se reduce a una cosa: ser más productivos y, por lo tanto, ahorrar nuestro tiempo y el dinero de la empresa.

Un _software_ con una buena arquitectura es más fácil de mantener, el _onboarding_ de nuevos programadores se reduce considerablemente, sus dependencias se actualizan sin demasiados problemas, nuevas funcionalidades y _bugfixes_ pueden ser añadidos en menos tiempo y por lo general escribir test será muchísimo más sencillo.

Uno de los mejores ejemplos que ayudan a visualizar la importancia de la arquitectura y de tener un código bien organizado está sacado de [un post de ](https://pusher.com/tutorials/clean-architecture-introduction/)

En este post presenta la siguiente imagen junto al texto:

> «En la imagen de abajo, si quieres reemplazar las tijeras por un cuchillo, ¿qué tienes que hacer? Tienes que desatar los hilos que van al bolígrafo, al tintero, a la cinta y al compás. Luego, tienes que volver a atar esos artículos a un cuchillo. Tal vez eso funcione para el cuchillo, pero ¿qué pasa si el bolígrafo y la cinta dicen: "Espera, necesitábamos tijeras". Así que ahora el bolígrafo y la cinta no funcionan y hay que cambiarlos, lo que a su vez afecta a los objetos atados a ellos. Es un desastre...»

![alt_text](resources/img/1/0.png)

Y lo compara con esta otra imagen, que simboliza una arquitectura «limpia»:

> «Ahora, ¿cómo reemplazamos las tijeras? Solo tenemos que sacar el hilo de las tijeras de debajo de los _post-it_ y añadir un nuevo hilo que se ata a un cuchillo. Mucho más fácil. A las notas _post-it_ no les importa porque la cuerda ni siquiera estaba atada.»

![alt_text](resources/img/1/1.png)

### Dependencias

A través de esta sencilla metáfora nos podemos hacer una idea intuitiva del concepto de **dependencia** que trataremos en detalle en el siguiente capítulo. Por el momento basta con decir que existe una dependencia entre una pieza de _software_ «A» y una pieza «B» cuando la pieza «A» necesita conocer de alguna forma a la pieza «B» para realizar su función.

En nuestra metáfora las dependencias son esos pequeños hilos que conectan cada una de los objetos de oficina. De la misma forma que para cambiar las tijeras de la imagen necesitaríamos desatar nudos en el bolígrafo y la grapadora, si quisiéramos realizar cambios en una pieza «B» de un _software_ es posible que tengamos que «desatar nudos» en las piezas que dependan de ella.

### Abstracciones detalles e interfaces

Ahora que tenemos una idea intuitiva del concepto de dependencia podemos discutir los objetivos principales de una buena arquitectura.

En mi opinión, podríamos resumir el objetivo principal como «reducir al mínimo la carga cognitiva que soportan los desarrolladores». Para reducir esta carga cognitiva las arquitecturas organizarán las dependencias, estandarizarán procesos y en general reducirán al mínimo las sorpresas y comportamientos inesperados.

Pongamos ejemplos:

- Grifo: agua caliente, agua fría
- Pedales de coche

#### Organizar las dependencias

Organizar las dependencias es, en mi opinión, el objetivo fundamental de las arquitecturas de _software_.

Cuando las dependencias entre piezas de _software_ no están claras cualquier cambio es susceptible de afectar a cualquier dependencia de forma recursiva aumentando considerablemente la carga cognitiva que soporta el desarrollador. Veámoslo con un ejemplo: ¿Cuántas piezas se ven afectadas si cambiamos la pieza «A»?

![alt_text](resources/img/1/dependencias_1.png)

Efectivamente… los cambios se propagan por todas las piezas destacadas.

![alt_text](resources/img/1/dependencias_2.png)

A grandes rasgos, una buena arquitectura debe organizar las dependencias de forma que se simplifiquen.

![alt_text](resources/img/1/transformation.png)

Sin embargo, ¿cómo hacemos esto en código?

#### Interfaces, abstracciones y detalles

Para discutir acerca de cómo se deben organizar las dependencias es importante que entendamos los siguientes conceptos:

- **Abstracción** (del latín _abstrahere_, 'alejar, sustraer, separar') es una operación mental destinada a aislar conceptualmente una propiedad o función concreta de un objeto, y pensar qué es, ignorando otras propiedades del objeto en cuestión.
- **Detalle** es una parte, hecho o circunstancia que contribuye a formar o completar una cosa, pero no es indispensable en ella.
- **Interfaz** es la conexión funcional entre dos sistemas, programas, dispositivos o componentes de cualquier tipo, que proporciona una comunicación de distintos niveles de abstracción, permitiendo el intercambio de información.

Para ilustrar estos términos vamos a poner un pequeño ejemplo aplicándolos en el mundo de la automoción.

Cuando hablamos de coches no es lo mismo hacerlo desde el punto de vista del conductor que desde el punto de vista del mecánico. Para conducir un coche tienes que saber una serie de cosas diferentes a las que tiene que saber el mecánico para realizar reparaciones. A esta «serie de cosas que hay que saber sobre algo» la denominaremos interfaz. Según el punto de vista desde el que se mira lo conocemos como nivel de abstracción y a todas las características irrelevantes del coche, desde un determinado nivel de abstracción, se denominan detalles. Pongamos un ejemplo.

Por lo general, cualquier conductor sabe que al girar el volante en el sentido de las agujas del reloj el coche girará a la derecha y al presionar el pedal central el coche frenará. Para el nivel de abstracción «conductor» el volante y los pedales son una interfaz que expone el coche para poder conducirlo. Mientras que el modelo exacto de motor o el tamaño de las ruedas son detalles de implementación, dado que no es necesario saber qué modelo de motor tiene un coche para conducirlo.

¿Qué pasaría si la industria automovilística hubiese decidido exponer las interfaces erróneas? ¿Qué pasaría si para conducir un coche hubiese que conocer exactamente todos sus detalles de implementación?

Para empezar, tendríamos que estudiar durante meses todos los detalles de cada uno de los modelos de coches existentes y, para colmo, todo ese tiempo invertido no serviría de nada si cambiásemos de modelo de coche.

Ahora volvamos al _software_.

Como programador estaremos saltando continuamente entre diferentes niveles de abstracción. No es lo mismo la interfaz gráfica que la capa que envía datos al servidor. Cuando hacemos un console.log() estamos dando un salto de fé, las funciones en sí mismas son una abstracción de la que simplemente tenemos que conocer su interfaz (nombre y parámetros) para realizar una tarea, el cómo se realiza esa tarea es un detalle de implementación.

Por eso, uno de los objetivos de una buena arquitectura es organizar y definir correctamente las interfaces y los detalles que existirán en cada nivel de abstracción para organizar las dependencias.

Volvamos a nuestro ejemplo. Ahora que conocemos la diferencia entre detalle e interfaz podemos matizar y decir que la dependencia entre dos piezas de _software_ solo depende de la interfaz que la pieza exponga y el resto se considerará un detalle de implementación.

Si conseguimos hacer que la interfaz de una pieza se mantenga estable actuará como una barrera que evita que los cambios se propaguen por el código cada vez que cambiemos la implementación. Pongamos un ejemplo sencillo:


    Función pasar a mayúsculas forEach / Map /

    - La interfaz no cambia, recibe un _array_ de _strings_ y devuelve el _array_ con los elementos pasados a mayúsculas.

Muchos lectores probablemente se hayan dado cuenta de que los conceptos de interfaz y abstracción pueden aplicarse tanto a clases como a funciones o archivos de forma indistinta. En el siguiente capítulo, veremos una metodología formal para medir y clasificar las dependencias.

## Objetivos de una buena arquitectura

La tarea de un arquitecto, según Robert C. Martin, es minimizar la cantidad de recursos (humanos) necesarios para mantener un sistema de _software_. Por lo general, la parte en la que más recursos consume es una organización de las dependencias y será a la que más tiempo dediquemos en este texto. Sin embargo, hay muchos otros aspectos de una buena arquitectura que sería conveniente mencionar.

Cuando empiezas a trabajar en un proyecto con una buena arquitectura es fácil ponerse al día, es fácil entender cómo están organizadas las piezas y es fácil entender cómo se relacionan entre sí. Esta arquitectura también nos facilita trabajar centrándonos en una sola pieza, reduciendo el esfuerzo mental necesario y asegurándonos que los cambios que realicemos no se propagarán por todas partes produciendo comportamientos inesperados.

Para lograr todo esto las arquitecturas deben establecer la organización de las dependencias teniendo en cuenta varios aspectos de los que daremos una definición inutitiva.

### Organizar dependencias

#### Establecer una separación de responsabilidades

En primer lugar, tenemos que hablar de la separación de responsabilidades en _software_. Por suerte es un tema que ya poca gente discute y ha permeado en cualquier desarrollador independientemente de sus años de experiencia.

Como se dice en el texto previo, la arquitectura busca hacer la vida más sencilla a los programadores y una forma de conseguirlo es llamar a las cosas por su nombre y tenerlas ordenadas.

```
- Una buena arquitectura decide cómo estructurar y nombrar los archivos, y, por lo tanto, las carpetas.
- Busca que cualquier persona pueda encontrar la información con facilidad.
- El contenido de un archivo estará relacionado con una función concreta.
```

#### Establecer abstracciones

```
	- Toda la información debe estar correctamente abstraída.
	- Las dependencias deben ser estables.
	- Se debe ocultar la información que no es relevante para el exterior.
```

#### Minimizar el acoplamiento

```
- Una buena arquitectura hace que los componentes no dependan de demasiadas piezas.
- Podremos reemplazarlas de forma sencilla.
```

#### Maximizar la cohesión

```
- Las piezas que dependen entre sí lo hacen por un motivo de peso.
- Volviendo a la automoción el modelo de motor no depende del material del volante.
```

#### Aburrir

```
- Una buena arquitectura es aburrida. No da sorpresas.
- Todo es predecible y estándar.
- ¿Imaginamos un volante invertido?
- Una arquitectura establece librerías y patrones conocidos.
```

![alt_text](resources/img/1/3.png)


#### Ordenar

```
- En consonancia con lo anterior, una arquitectura define dónde se sitúa cada pieza.
- Ayuda a los desarrolladores a encontrarlas.
-
```

### Desarrollo

Una buena arquitectura se encarga de que sea fácil trabajar en el sistema.


### Despliegue

Una buena arquitectura se encarga de que un sistema sea fácil de desplegar.

* Generalmente en un click con un botón.
* Poca gente piensa en esto desde el principio.


### Operación

??? Releer a Robert


### Mantenimiento

Por lo general, mantener un sistema es siempre la parte más costosa.
Una buena arquitectura debe mitigar el coste de mantenimiento de un sistema.

### Mantener abiertas opciones

Una buena arquitectura mantiene todas las posibles opciones abiertas.

Cada decisión que se toma sacrifica otras: ¡Typescript vs. Javascript? ¡React o Vue? 

### Independencia de la plataforma

==Esto aplica?==


## Resumen

En este capítulo hemos visto una definición arbitraria de arquitectura de _software_ y hemos reflexionado por qué es necesario tener una buena arquitectura. También hemos introducido los conceptos de dependencia, detalle, abstracción e interfaz necesarios en cualquier conversación de arquitectura.

Por último, hemos visto los objetivos fundamentales de una arquitectura, empezando por definir una separación de responsabilidades, minimizando el acoplamiento y maximizando la cohesión con el objetivo de que todo sea lo más aburrido posible reduciendo la carga cognitiva a la que estarán sometidos los desarrolladores.
