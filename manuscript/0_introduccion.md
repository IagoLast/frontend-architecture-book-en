# Introducción

Existe una ley no escrita que establece que todo libro de programación que hable de arquitectura debe ofrecer su propia definición de dicho concepto. Como no quiero ser una excepción, mi definición será etimológica.

La palabra "arquitectura" proviene de añadir el sufijo "-ura", que indica "una actividad", a la palabra griega "ἀρχιτέκτων" compuesta a su vez por dos partes: "ἀρχι" ("quien guía", "quien manda") y "τέκτων" ("quien construye" o, en este caso, "quien programa").

Por ello, me gustaría proponer la siguiente definición de arquitectura de software:

> _"La arquitectura de software es la actividad que se encarga de guiar la construcción del software."_

Esta definición es intencionadamente ambigua, pero tal y como dice Richard Feynman: _"Los nombres de las cosas no importan demasiado siempre que entendamos sus propiedades y cualidades"_. En el caso de la arquitectura de software, creo que lo fundamental es que entendamos su utilidad y su propósito en lugar de pelearnos por encontrar una definición perfecta. Quizá una mejor introducción para este libro sea: *"¿Para qué es necesaria una arquitectura?".*

## ¿Para qué es necesaria una arquitectura?

En mi opinión, **la gran ventaja de tener una buena arquitectura se reduce a** una cosa: **ser más productivos** y, por lo tanto, ahorrar nuestro tiempo y el dinero de la empresa. Un software con una buena arquitectura es más fácil de mantener; el proceso de incorporación de nuevos programadores se reduce considerablemente; las dependencias se actualizan sin demasiados problemas; las nuevas funcionalidades y correcciones de errores pueden añadirse en menos tiempo; y, en general, escribir tests será mucho más sencillo.

Uno de los mejores ejemplos que ayuda a visualizar la importancia de la arquitectura y de tener un código bien organizado está extraído de [un post de Pusher](https://pusher.com/tutorials/clean-architecture-introduction/). En este post se presenta la siguiente imagen junto al texto:

> *"En la imagen de abajo, si quieres reemplazar las tijeras por un cuchillo, ¿qué tienes que hacer? Tienes que desatar los hilos que van al bolígrafo, al tintero, a la cinta y al compás. Luego, tienes que volver a atar esos artículos a un cuchillo. Tal vez eso funcione para el cuchillo, pero ¿qué pasa si el bolígrafo y la cinta dicen: 'Espera, necesitábamos tijeras'? Así que ahora el bolígrafo y la cinta no funcionan y hay que cambiarlos, lo que a su vez afecta a los objetos atados a ellos. Es un desastre..."*

![Metáfora de una mala arquitectura](resources/img/1/0.png)

Y lo compara con esta otra imagen, que simboliza una arquitectura «limpia»:

> *"Ahora, ¿cómo reemplazamos las tijeras? Solo tenemos que sacar el hilo de las tijeras de debajo de los _post-it_ y añadir un nuevo hilo que se ata a un cuchillo. Mucho más fácil. A las notas _post-it_ no les importa porque la cuerda ni siquiera estaba atada."

![Metáfora de una buena arquitectura](resources/img/1/1.png)

### Dependencias

A través de esta sencilla metáfora, podemos hacernos una idea intuitiva del concepto de **dependencia**, el cual mencionaremos en múltiples ocasiones a lo largo de este texto. Por el momento, basta con decir que existe una dependencia entre una pieza de software "A" y una pieza "B" cuando la pieza "A" necesita conocer de alguna forma a la pieza "B" para realizar su función. En nuestra metáfora, las dependencias son esos pequeños hilos que conectan cada uno de los objetos de oficina. De la misma forma que para cambiar las tijeras de la imagen necesitaríamos desatar nudos en el bolígrafo y la grapadora, si quisiéramos realizar cambios en una pieza "B" de un software, es posible que tengamos que "desatar nudos" en las piezas que dependan de ella.

### Abstracciones, detalles e interfaces

Podemos decir que **una buena arquitectura busca reducir al mínimo la carga cognitiva que soportan los desarrolladores.** Para lograr este objetivo, **las arquitecturas, entre otras cosas, organizan las dependencias mediante la generación de interfaces y abstracciones que ocultan los detalles de implementación.**

Pero, ¿qué es una interfaz? ¿Qué son los detalles de implementación? ¿Qué es una abstracción? ¿Cómo se relacionan estos conceptos con la arquitectura de software?

Vamos intentar ilustrar estos conceptos con unos ejemplos que espero que todo el mundo entienda.

En primer lugar, el ejemplo de los grifos en nuestras casas, donde podemos aplicar el concepto de dependencia y la idea de interfaces simplificadas en la arquitectura de software. En nuestras viviendas, la mayoría de las personas desconoce por completo el complejo funcionamiento del ciclo del agua. Lo que conocemos y utilizamos de manera intuitiva son las simples interfaces de los grifos: al girar el grifo rojo obtenemos agua caliente, y al girar el grifo azul obtenemos agua fría.

Esta interfaz oculta los llamados **detalles de implementación** y nos brinda una experiencia de uso intuitiva y sin complicaciones. No necesitamos saber cómo funciona el sistema de calentamiento del agua, cómo se distribuye a través de las tuberías ni qué procesos están involucrados. Simplemente interactuamos con la interfaz que se nos presenta, girando el grifo correspondiente según nuestras necesidades.

Otro ejemplo se puede observar en el contexto de los automóviles. Como conductores, no necesitamos conocer los detalles de implementación del motor, como la cilindrada, la presión de los neumáticos o la aleación utilizada para el alternador. Simplemente interactuamos con la interfaz formada por tres pedales y un volante para acelerar, frenar y controlar la dirección del vehículo.

Sin embargo, un mecánico que se encarga del mantenimiento y reparación de los automóviles necesita tener conocimientos diferentes sobre las características técnicas del motor, los sistemas de suspensión o los frenos, entre otros aspectos. Decimos que el mecánico se encuentra en otro "nivel de abstracción". En estre otro nivel de abstracción tendrá también sus propias interfaces. Por ejemplo, si el mecánico se encuentra que la bombilla está fundida puede pedir una pieza de repuesto y cambiarla simplemente conociendo su numero de serie y modelo pero sin necesidad de conocer los detalles de implementación de la bombilla como el proceso exacto de fabricación del vidrio o el tipo de gas que contiene. A su vez estos detalles de implementación si son conocidos por un ingeniero especializado en la fabricación de faros de automóviles que necesita tener un conocimiento detallado sobre las propiedades de los materiales, la óptica y los requisitos reglamentarios de iluminación...

Vemos en todos estos ejemplos tres conceptos bien diferenciados: abstracciones, detalles e interfaces, que definimos a continuación:

- **Abstracción** (del latín _abstrahere_, 'alejar, sustraer, separar') es una operación mental destinada a aislar conceptualmente una propiedad o función concreta de un objeto, y pensar en qué consiste, ignorando otras propiedades del objeto en cuestión.
- **Detalle** es una parte, hecho o circunstancia que contribuye a formar o completar una cosa, pero no es indispensable en ella.
- **Interfaz** es la conexión funcional entre dos sistemas, programas, dispositivos o componentes de cualquier tipo, que proporciona una comunicación de distintos niveles de abstracción, permitiendo el intercambio de información.

Por lo general, cualquier conductor sabe que al girar el volante en el sentido de las agujas del reloj el coche girará a la derecha, y al presionar el pedal central el coche frenará. Para el nivel de abstracción "conductor", el volante y los pedales son una interfaz que expone el coche para poder conducirlo. Mientras que el modelo exacto de motor o el tamaño de las ruedas son detalles de implementación, ya que no es necesario conocer qué modelo de motor tiene un coche para conducirlo.

¿Qué pasaría si la industria automovilística hubiera decidido exponer interfaces erróneas? ¿Qué pasaría si para conducir un coche tuviéramos que conocer exactamente todos los detalles de implementación? En primer lugar, tendríamos que estudiar durante meses todos los detalles de cada uno de los modelos de coches existentes, y además, todo ese tiempo invertido no serviría de nada si cambiáramos de modelo de coche.

Ahora volvamos al *software*.

Como programadores, estaremos saltando continuamente entre diferentes niveles de abstracción. No es lo mismo la interfaz gráfica que la capa que envía datos al servidor. Cuando hacemos un `console.log()`, estamos dando un salto de fe. Las funciones en sí mismas son una abstracción de la cual simplemente tenemos que conocer su interfaz (nombre y parámetros) para realizar una tarea. El cómo se realiza esa tarea es un detalle de implementación.

Por eso, uno de los objetivos de una buena arquitectura es organizar y definir correctamente las interfaces y los detalles que existirán en cada nivel de abstracción para gestionar las dependencias. Volviendo a nuestro ejemplo, ahora que conocemos la diferencia entre detalle e interfaz, podemos matizar y decir que **la dependencia entre dos piezas de _software_ solo depende de la interfaz que la piezas exponen y el resto se considerarán detalles de implementación.**

Si logramos que la interfaz de una pieza se mantenga estable, actuará como una barrera que evita que los cambios se propaguen por el código cada vez que modifiquemos la implementación. Pongamos un ejemplo sencillo: Si consideramos una función que recibe un array de strings y devuelve el mismo array pero con todos los elementos en mayúsculas, podemos observar la distinción entre interfaz y implementación.

La interfaz de esta función se define por su nombre y sus parámetros: por ejemplo, podríamos llamarla `convertirAMayusculas(array)`. La interfaz establece qué se espera que haga la función, en este caso, convertir los elementos del array a mayúsculas y qué parámetros necesita para hacerlo, en este caso, un array de strings.

La implementación, por otro lado, se refiere a cómo se logra el resultado deseado. Hay diferentes enfoques posibles para implementar esta función. Algunas opciones incluyen el uso de `map`:

```js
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

## Otros aspectos de una buena arquitectura

La tarea de un arquitecto, según Robert C. Martin, es minimizar la cantidad de recursos (humanos) necesarios para mantener un sistema de _software_. Por lo general, la parte que consume más recursos es la organización de las dependencias, y será a la que dediquemos más tiempo en este texto. Sin embargo, existen muchos otros aspectos de una buena arquitectura que sería conveniente mencionar.

### Desarrollo.

Aunque sea una afirmación bastante genérica, intentaremos ilustrarla con algunos ejemplos. Una buena arquitectura prescribe una serie de herramientas y prácticas que ayudan a los desarrolladores a ser más productivos.

Cómo de difícil es arrancar el proyecto después de clonar el repositorio? ¿Cuánto tiempo se tarda en instalar las dependencias? ¿Cuánto tiempo tarda un desarrollador en poder "montar" el proyecto? Conectarse a una base de datos de pruebas, tener usuarios de prueba, etc. ¿Cuánto tiempo se tarda en ejecutar las pruebas? ¿Existe un estándar de código? ¿Tenemos herramientas que permitan el autoformateo? ¿Tenemos pruebas que nos ayuden a encontrar errores? ¿Tenemos una política de nombrado de ramas? ¿Tenemos un flujo de trabajo con GIT? ¿Están actualizadas las dependencias?

Todos estos aspectos deben ser considerados por el equipo y deben optimizarse para colaborar con una buena arquitectura del proyecto.

### Despliegue

Relacionado con lo anterior, una buena arquitectura se encarga de que el despliegue de un proyecto sea sencillo. He visto proyectos en los que hacer un despliegue a producción es tan sencillo como mezclar un commit en la rama principal, y proyectos donde una persona tiene que ejecutar scripts manualmente durante horas conectado a un servidor por SSH rezando por no equivocarse en ningún paso.

### Operación

Una buena arquitectura facilita la operación de un sistema. ¿Cuánto tiempo se tarda en encontrar un error? ¿Sabemos cuanta memoria se consume? ¿Cuantos clientes estan teniendo fallos? ¿Cuánto tiempo se tarda en corregirlo? ¿Cuánto tiempo se tarda en hacer un rollback? ¿Tenemos observabilidad de lo que está pasando? ¿Tenemos métricas de usuarios?

### Mantenimiento

Por lo general, mantener un sistema es siempre la parte más costosa. Una buena arquitectura debe mitigar el costo de mantenimiento de un sistema.

### Mantener opciones abiertas

Por último, una buena arquitectura mantiene todas las posibles opciones abiertas tanto tiempo como sea posible. Algunas decisiones, por ejemplo, el framework que se va a utilizar, son difíciles de cambiar una vez que se han tomado (migrar un proyecto de React a Vue); sin embargo, una buena arquitectura puede facilitar el cambio de ciertas decisiones en el futuro.

Por ejemplo, un sistema de analíticas (podríamos usar Google Analytics o Heap.io) puede abstraerse dentro de una interfaz `analytics` que nos permita cambiar de proveedor (implementación concreta) en el futuro sin mayor dificultad.

## Resumen

En este primer capítulo hemos visto una definición de _arquitectura de software_ y hemos reflexionado sobre los aspectos fundamentales de una buena arquitectura. En general, podemos decir que una arquitectura ayuda a reducir el esfuerzo cognitivo que soportan los programadores al trabajar en un proyecto, y su característica fundamental es la organización de las dependencias. Las arquitecturas organizan las dependencias de un proyecto definiendo interfaces que permiten abstraer detalles de implementación.

También hemos visto otros aspectos importantes de una buena arquitectura, como la facilidad de desarrollo, despliegue, operación y mantenimiento de un sistema de software, así como la capacidad de mantener todas las opciones abiertas tanto tiempo como sea posible.
