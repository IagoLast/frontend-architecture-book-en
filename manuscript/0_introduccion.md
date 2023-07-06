# Introducción

Existe una ley no escrita que establece que todo libro de programación que aborde la arquitectura debe ofrecer su propia definición de dicho concepto. Como no quiero ser una excepción, mi definición será etimológica.

La palabra "arquitectura" proviene de añadir el sufijo "-ura", que indica "una actividad", a la palabra griega "ἀρχιτέκτων" compuesta a su vez por dos partes: "ἀρχι" ("quien guía", "quien manda") y "τέκτων" ("quien construye" o, en este caso, "quien programa").

Por ello, me gusta definir la arquitectura de software de la siguiente manera:

> "La arquitectura de software es la actividad que se encarga de guiar la construcción del software."

Esta definición es intencionadamente ambigua, pero tal y como dice Richard Feynman: "Los nombres de las cosas no importan demasiado siempre que entendamos sus propiedades y cualidades".

En el caso de la arquitectura de software, creo que lo fundamental es que entendamos su utilidad y su sentido. Quizá una mejor introducción para este libro sea: "¿Para qué es necesaria una arquitectura?".

## ¿Para qué es necesaria una arquitectura?

En mi opinión, la gran ventaja de tener una buena arquitectura se reduce a una cosa: ser más productivos y, por lo tanto, ahorrar nuestro tiempo y el dinero de la empresa.

Un software con una buena arquitectura es más fácil de mantener; el proceso de incorporación de nuevos programadores se reduce considerablemente; las dependencias se actualizan sin demasiados problemas; las nuevas funcionalidades y correcciones de errores pueden añadirse en menos tiempo; y, en general, escribir tests será mucho más sencillo.

Uno de los mejores ejemplos que ayuda a visualizar la importancia de la arquitectura y de tener un código bien organizado está extraído de [un post de Pusher](https://pusher.com/tutorials/clean-architecture-introduction/).

En este post se presenta la siguiente imagen junto al texto:

> "En la imagen de abajo, si quieres reemplazar las tijeras por un cuchillo, ¿qué tienes que hacer? Tienes que desatar los hilos que van al bolígrafo, al tintero, a la cinta y al compás. Luego, tienes que volver a atar esos artículos a un cuchillo. Tal vez eso funcione para el cuchillo, pero ¿qué pasa si el bolígrafo y la cinta dicen: 'Espera, necesitábamos tijeras'? Así que ahora el bolígrafo y la cinta no funcionan y hay que cambiarlos, lo que a su vez afecta a los objetos atados a ellos. Es un desastre..."

![alt_text](resources/img/1/0.png)

Y lo compara con esta otra imagen, que simboliza una arquitectura «limpia»:

> «Ahora, ¿cómo reemplazamos las tijeras? Solo tenemos que sacar el hilo de las tijeras de debajo de los _post-it_ y añadir un nuevo hilo que se ata a un cuchillo. Mucho más fácil. A las notas _post-it_ no les importa porque la cuerda ni siquiera estaba atada.»

![alt_text](resources/img/1/1.png)

### Dependencias

A través de esta sencilla metáfora, podemos hacernos una idea intuitiva del concepto de **dependencia**, el cual trataremos en detalle en posteriores capítulos. Por el momento, basta con decir que existe una dependencia entre una pieza de software "A" y una pieza "B" cuando la pieza "A" necesita conocer de alguna forma a la pieza "B" para realizar su función.

En nuestra metáfora, las dependencias son esos pequeños hilos que conectan cada uno de los objetos de oficina. De la misma forma que para cambiar las tijeras de la imagen necesitaríamos desatar nudos en el bolígrafo y la grapadora, si quisiéramos realizar cambios en una pieza "B" de un software, es posible que tengamos que "desatar nudos" en las piezas que dependan de ella.

### Abstracciones, detalles e interfaces

Ahora que tenemos una idea intuitiva del concepto de dependencia, podemos afirmar que una arquitectura es necesaria para reducir al mínimo la carga cognitiva que soportan los desarrolladores. Para lograr este objetivo, las arquitecturas, entre otras cosas, organizan las dependencias mediante la generación de interfaces y abstracciones que ocultan los detalles de implementación.

Pero, ¿qué es una interfaz? ¿Qué son los detalles de implementación? ¿Qué es una abstracción? ¿Cómo se relacionan estos conceptos con la arquitectura de software?

Vamos a empezar con un par de ejemplos familiares.

En primer lugar, el ejemplo de los grifos en nuestras casas, donde podemos aplicar el concepto de dependencia y la idea de interfaces simplificadas en la arquitectura de software. En nuestras viviendas, la mayoría de las personas desconoce por completo el complejo funcionamiento del ciclo del agua. Lo que conocemos y utilizamos de manera intuitiva son las simples interfaces de los grifos: al girar el grifo rojo obtenemos agua caliente, y al girar el grifo azul obtenemos agua fría.

Esta interfaz simplificada oculta los llamados **detalles de implementación** y nos brinda una experiencia de uso intuitiva y sin complicaciones. No necesitamos saber cómo funciona el sistema de calentamiento del agua, cómo se distribuye a través de las tuberías ni qué procesos están involucrados. Simplemente interactuamos con la interfaz que se nos presenta, girando el grifo correspondiente según nuestras necesidades.

Otro ejemplo se puede observar en el contexto de los automóviles. Como conductores, no necesitamos conocer los detalles de implementación del motor, como la cilindrada, la presión de los neumáticos o la aleación utilizada para el alternador. Simplemente interactuamos con la interfaz formada por tres pedales y un volante para acelerar, frenar y controlar la dirección del vehículo.

Sin embargo, en otro nivel de abstracción, un mecánico que se encarga del mantenimiento y reparación de los automóviles necesita tener conocimientos más profundos sobre las características técnicas del motor, los sistemas de suspensión, los frenos, entre otros aspectos. Aunque el mecánico se encuentra en un nivel de abstracción más bajo también tiene sus propias interfaces. Si se encuentra que la bombilla está fundida puede pedir una pieza de repuesto y cambiarla simplemente conociendo su numero de serie y sin necesidad de conocer los detalles de implementación de la bombilla.

Estos detalles de implementación si son conocidos por un ingeniero especializado en la fabricación de faros de automóviles que necesita tener un conocimiento detallado sobre las propiedades de los materiales, la óptica y los requisitos reglamentarios de iluminación.

Vemos en todos estos ejemplos tres conceptos bien diferenciados: abstracciones, detalles e interfaces, que definimos formalmente a continuación:

- **Abstracción** (del latín _abstrahere_, 'alejar, sustraer, separar') es una operación mental destinada a aislar conceptualmente una propiedad o función concreta de un objeto, y pensar en qué consiste, ignorando otras propiedades del objeto en cuestión.
- **Detalle** es una parte, hecho o circunstancia que contribuye a formar o completar una cosa, pero no es indispensable en ella.
- **Interfaz** es la conexión funcional entre dos sistemas, programas, dispositivos o componentes de cualquier tipo, que proporciona una comunicación de distintos niveles de abstracción, permitiendo el intercambio de información.

Por lo general, cualquier conductor sabe que al girar el volante en el sentido de las agujas del reloj el coche girará a la derecha, y al presionar el pedal central el coche frenará. Para el nivel de abstracción "conductor", el volante y los pedales son una interfaz que expone el coche para poder conducirlo. Mientras que el modelo exacto de motor o el tamaño de las ruedas son detalles de implementación, ya que no es necesario conocer qué modelo de motor tiene un coche para conducirlo.

¿Qué pasaría si la industria automovilística hubiera decidido exponer interfaces erróneas? ¿Qué pasaría si para conducir un coche tuviéramos que conocer exactamente todos los detalles de implementación?

En primer lugar, tendríamos que estudiar durante meses todos los detalles de cada uno de los modelos de coches existentes, y además, todo ese tiempo invertido no serviría de nada si cambiáramos de modelo de coche.

Ahora volvamos al _software_.

Como programadores, estaremos saltando continuamente entre diferentes niveles de abstracción. No es lo mismo la interfaz gráfica que la capa que envía datos al servidor. Cuando hacemos un `console.log()`, estamos dando un salto de fe. Las funciones en sí mismas son una abstracción de la cual simplemente tenemos que conocer su interfaz (nombre y parámetros) para realizar una tarea. El cómo se realiza esa tarea es un detalle de implementación.

Por eso, uno de los objetivos de una buena arquitectura es organizar y definir correctamente las interfaces y los detalles que existirán en cada nivel de abstracción para gestionar las dependencias.

Volviendo a nuestro ejemplo, ahora que conocemos la diferencia entre detalle e interfaz, podemos matizar y decir que la dependencia entre dos piezas de _software_ solo depende de la interfaz que la pieza expone. El resto se considerará un detalle de implementación.

Si logramos que la interfaz de una pieza se mantenga estable, actuará como una barrera que evita que los cambios se propaguen por el código cada vez que modifiquemos la implementación. Pongamos un ejemplo sencillo:

Si consideramos una función que recibe un array de strings y devuelve el mismo array pero con todos los elementos en mayúsculas, podemos observar la distinción entre interfaz y implementación.

La interfaz de esta función se define por su nombre y sus parámetros: por ejemplo, podríamos llamarla `convertirAMayusculas(array)`. La interfaz establece qué se espera que haga la función, en este caso, convertir los elementos del array a mayúsculas y qué parámetros necesita para hacerlo, en este caso, un array de strings.

La implementación, por otro lado, se refiere a cómo se logra el resultado deseado. Hay diferentes enfoques posibles para implementar esta función. Algunas opciones incluyen el uso de `map`:

```javascript
function convertirAMayusculas(array) {
  return array.map((elemento) => elemento.toUpperCase());
}
```

O podríamos utilizar la funcion `foreach``

```js
function convertirAMayusculas(array) {
  array.forEach((elemento, indice) => {
    array[indice] = elemento.toUpperCase();
  });
  return array;
}
```

En estos casos, la interfaz de la función `convertirAMayusculas` sigue siendo la misma: recibir un array de strings y devolver el mismo array con los elementos en mayúsculas. La diferencia radica en la implementación, es decir, cómo se realiza internamente la transformación de los elementos.

Al mantener la interfaz constante, podemos cambiar la implementación según nuestras necesidades o preferencias, sin afectar el código que utiliza esta función. **Esto demuestra cómo una interfaz estable actúa como una barrera que permite cambios en la implementación sin afectar a otros componentes que dependen de ella.**

## Objetivos de una buena arquitectura

La tarea de un arquitecto, según Robert C. Martin, es minimizar la cantidad de recursos (humanos) necesarios para mantener un sistema de _software_. Por lo general, la parte que consume más recursos es la organización de las dependencias, y será a la que dediquemos más tiempo en este texto. Sin embargo, existen muchos otros aspectos de una buena arquitectura que sería conveniente mencionar.

Cuando empiezas a trabajar en un proyecto con una buena arquitectura, es fácil ponerse al día, entender cómo están organizadas las piezas y cómo se relacionan entre sí. Esta arquitectura también nos facilita centrarnos en una sola pieza, reduciendo el esfuerzo mental necesario y asegurándonos de que los cambios que realicemos no se propagarán por todas partes, produciendo comportamientos inesperados.

Para lograr todo esto, las arquitecturas deben establecer la organización de las dependencias teniendo en cuenta varios aspectos, de los cuales daremos una definición intuitiva.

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

- Generalmente en un click con un botón.
- Poca gente piensa en esto desde el principio.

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

## Resumen

En este capítulo hemos visto una definición arbitraria de arquitectura de _software_ y hemos reflexionado por qué es necesario tener una buena arquitectura. También hemos introducido los conceptos de dependencia, detalle, abstracción e interfaz necesarios en cualquier conversación de arquitectura.

Por último, hemos visto los objetivos fundamentales de una arquitectura, empezando por definir una separación de responsabilidades, minimizando el acoplamiento y maximizando la cohesión con el objetivo de que todo sea lo más aburrido posible reduciendo la carga cognitiva a la que estarán sometidos los desarrolladores.

```

```
