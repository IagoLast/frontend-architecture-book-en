# Principios

**SOLID** es un acrónimo ideado por Robert C. Martin que representa cinco ideas básicas que, según su autor, deberían seguirse en programación orientada a objetos para obtener un código más mantenible.

El problema de estos principios es que son bastante ambiguos y mucha gente, en un esfuerzo inexplicable por aplicarlos en todos los ámbitos, acaba llegando a soluciones todavía peores. Esta situación ha llevado a algunos a escribir [libros completos](https://solid-is-not-solid.com/) muy críticos con estos principios.

Con todo, creo que vale la pena repasar estos principios poniendo el foco en las ideas subyacentes y centrándonos en entender el problema que se intenta solucionar. También quiero recordar al lector/a que, irónicamente, en la programación casi nada es binario, y que dentro de cada posible decisión hay muchas gamas de grises, por lo que ninguno de estos principios debe verse como una verdad absoluta, sino como unas guías que en muchos casos es buena idea seguir.

## _Single responsibility_

Este principio es de los más conocidos y a la vez de los menos comprendidos. La mayoría de la gente, e incluso la Wikipedia, enumeran este principio como:

> _Un módulo debería hacer una sola cosa_.

Sin embargo, la definición que nos da Robert C. Martin en su libro es:

> _Un módulo debería ser responsabilidad de un único actor_.

Viendo esta definición, parece que el problema de este principio es que es bastante genérico y puede dar lugar a diferentes de interpretaciones. Empecemos por hacernos algunas preguntas.

### ¿Qué es un módulo?

En el contexto de la programación informática, un módulo es un pedazo de código que realiza una función específica o conjunto de funciones. Esto podría ser un programa independiente, una biblioteca de funciones o un paquete que contiene una colección de módulos relacionados.

Cuando aplicamos esta definición al mundo del _frontend_ podemos decir que un módulo es una función, una clase o simplemente un archivo.

### ¿Qué es una responsabilidad?

Una responsabilidad, también según el propio Robert, puede definirse como _un motivo para cambiar_. Los motivos más habituales para cambiar _software_ es arreglar errores, añadir nuevas funcionalidades o mejorar su calidad.

### ¿Qué es un actor?

Esta es de las preguntas más complejas. Existe un consenso acerca de que un actor puede definirse como `un agente del cambio`. El _product manager_ puede ser un actor, el desarrollador encargado de esa parte del _software_ es un actor, etc.

Lo importante aquí es entender que existen diferentes niveles de abstracción que afectarán a diferentes actores. Al _product manager_ no le importan los detalles de implementación y se centrará en el comportamiento del _software_ mientras que los programadores conocerán los nombres de las funciones y cómo interactúan entre ellas.

## Coherencia y cohesión

El código puede estar no-cohesionado, es decir, un mismo concepto puede estar repartido en distintos lugares o puede ser incoherente, es decir, conceptos que no tienen nada que ver están mezclados en un mismo módulo.

Mi consejo es centrarse en luchar contra lo segundo en lugar de hacer una sola cosa infinitamente. Por lo general, antes de aplicar SPR conviene preguntarse si un módulo tiene conceptos mezclados en lugar de preguntarse si un módulo hace una sola cosa o si es responsabilidad de un único actor.

### Conclusión

El esfuerzo mental necesario para programar es elevado, cuantas más cosas tenga que tener un programador en la cabeza más probable es que cometa un error. Esto es algo de lo que una de las primeras personas en llamarse programadoras, [Edsger Dijkstra](https://es.wikipedia.org/wiki/Edsger_Dijkstra), cayó en la cuenta en la segunda mitad del siglo XX. Edsger defendía un enfoque modular del _software_ creando pequeñas unidades que se puedan verificar y comprender de forma independiente.

Esto es lo que buscamos con el SRP, reducir la carga cognitiva del desarrollador limitando los conceptos que tenga que tener en la cabeza en un determinado momento. En realidad esto es en lo que se basa la inteligencia humana y es la forma de funcionar de nuestro cerebro, crear abstracciones que nos permitan enfocar nuestro esfuerzo mental en un aspecto concreto de la tarea realizada.

Desde mi punto de vista el principio de responsabilidad única simplemente es un recordatorio de que no se deben mezclar conceptos no relacionados.

Imaginemos el siguiente fragmento de código ¿Cumple SRP?

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  sendNotificationToTheUser(user);
}
```

Muchos argumentarán que sí y otros discutirán que enviar SMS debería implementarse de forma separada. Los más puristas (entre los que me incluyo) harán este _refactor_:

```ts
function createUserAndNotify(data: IUserData) {
  const user = _createUser(data);
  sendNotificationToTheUser(user);
}

function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);
}
```

Otros incluso crearían un sistema orientado a _plugins_ donde puedes inyectarle dinámicamente un comportamiento a la función createUser.

```ts
function createUserAndNotify(data: IUserData) {
  return _createUser(data, sendNotificationToTheUser);
}

function _createUser(data: IUserData, cb: (data: IUserData) => void) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);
  cb(user);
}
```

Lo cierto es que todas las soluciones serán igual de válidas **dependiendo del contexto**. Esa es la belleza de la informática, como no hay verdades absolutas nuestro trabajo consiste en pensar los pros y los contras de cada decisión que tomemos y rezar por estar tomando el camino correcto.

Como conclusión podría decir que el SRP no trata tanto de abstraer pequeñas piezas hasta el infinito, sino de eliminar aquellas que rompen la cohesión:

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  // Aprovechamos para limpiar tarjetas
  cardsDatabase.checkCards({
    // Mensaje que se enviará a los usuarios
    mesage: "Su tarjeta está a punto de expirar",
    // Tarjetas que expiran dentro de 6 meses
    date: "PT6M",
  });

  sendNotificationToTheUser(user);
}
```

En el ejemplo de arriba vemos un caso exagerado, pero tristemente frecuente de código que no pertenece a la función rompiendo totalmente su cohesión. Si queremos cambiar la fecha con la que se envía el mensaje de caducidad de las tarjetas tendríamos que modificar la función `createUser`. Cuando alguien trabaje en la función `checkCards` tendrá que tener en cuenta (carga cognitiva) que puede romper la creación de usuarios sin querer.

## _Open Closed_

Para sorpresa de muchos, este principio no ha sido enunciado por Robert C. Martin, lo enunció Beltran Mayers y lo hizo de la siguiente forma:

> _SOFTWARE ENTITIES (CLASSES, MODULES, FUNCTIONS, ETC.) SHOULD BE OPEN FOR EXTENSION, BUT CLOSED FOR MODIFICATION_.

Por dar un poco de contexto, esta frase fue escrita en los años 80, cuando para actualizar la última versión de una librería tenías que conseguirla físicamente e introducir _breaking changes_ era un problema incluso más grande que ahora.

La idea detrás de este principio es evitar que un cambio, en teoría pequeño, resulte en una cascada de cambios en diferentes módulos.

El OCP intenta abogar por un diseño de módulos que sean **fáciles de extender sin necesidad de ser modificados**, de forma que cuando aparecen nuevos requisitos simplemente hay que añadir nuevo código en lugar de modificar el existente evitando estos cambios en cascada. Veámoslo con un ejemplo.

**Ejemplo: Sistema de _plugins_ CARTO**

==TODO: Pedir permiso a CARTO para este fragmento==

Cuando trabajé en CARTO formé parte del equipo encargado de Reveal, una plataforma que generaba informes geoespaciales sobre lugares físicos. Esta plataforma permitía estudiar diferentes características de estos lugares y de la zona en la que estaban ubicados, como datos demográficos, puntos de interés, área accesible a pie, tráfico peatonal, entre otros.

Diseñamos el sistema siguiendo una arquitectura limpia, donde teníamos las entidades (lugar) y un servicio que, dada una entidad, generaba un informe. Este informe no era la página web final; era un objeto intermedio llamado «report» que contenía los datos de forma independiente a su representación visual. Los datos del informe se enviaban a un «web-reporter» que generaba la página a partir del informe.

![Esquema de Reveal](resources/img/3/carto_reveal_scheme_0.png)

Al poco tiempo, un cliente nos solicitó generar los informes en formato .pdf, y gracias a que habíamos diseñado el sistema con el principio de Open/Closed (OCP) en mente, pudimos añadir un nuevo «pdf-reporter» sin tener que modificar el código existente. Esto nos permitió agregar la nueva funcionalidad de forma rápida y sencilla.

### Conclusión

- No volverse locos aplicando este principio.
- Lo que se busca es evitar cascadas de cambios.
- Hay que intentar anticiparse al cambio.

## LSP

En 1994 [Barbara Liskov](https://es.wikipedia.org/wiki/Barbara_Liskov) y [Jeannette Wing](https://es.wikipedia.org/wiki/Jeannette_Wing) publicaron un _paper_ titulado [_A behavioral notion of subtyping_](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf) en el que redefinen la noción de subtipo haciendo hincapié en las relaciones semánticas que deben tener los tipos y los supertipos. Haciendo sobre-simplificación (probablemente incorrecta), podríamos decir que hasta este trabajo las definiciones de tipo y subtipo tenían una visión exclusivamente formal utilizando herramientas [la varianza y la contravarianza](<https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)>). Sin embargo, Liskov y Wing se proponen ir más alla y dar una definición foral de la relación entre tipo y supertipo desde un punto de vista semántico y conductual.

![Primera página del paper de Liskov y Wing](resources/img/3/LSP.png)

Veámoslo con unos ejemplos:

**Pilas y Colas**

Imaginemos que nos hemos vuelto locos y decidimos utilizar clases en Typescript. Imaginemos también que por algún motivo el arquitecto decide crear una interfaz llamada `DataStructure<T>`, que define dos métodos `get` y `put`.

```ts
interface Datastructure<T> {
  get: T;
  set: (item: T) => void;
}
```

Ahora creamos una nueva clase `Pila` que nos sirve para representar [esta estructura de datos](<https://es.wikipedia.org/wiki/Pila_(inform%C3%A1tica)#:~:text=Una%20pila%20(stack%20en%20ingl%C3%A9s,%2C%20primero%20en%20salir%C2%BB).>) y una nueva clase `Cola` para representar [Colas](<https://es.wikipedia.org/wiki/Cola_(inform%C3%A1tica)>).

```ts
class Stack implements Datastructure { ... }
class Queue implements Datastructure { ... }
```

Podemos ver que estrictamente hablando estas clases son invariantes. Podemos usar una cola y una pila indistintamente y el compilador no va a protestar. Sin embargo, **su coportamiento es diferente** y es esto a lo que hacen referencia Wing y Liskov en su artículo. No solo basta con que «compile», ya que el sistema de tipos no es suficiente para capturar todos los errores posibles de un sistema, sino que hay que razonar sobre el comportamiento de los subtipos para preservar el comportamiento correcto.

Robert C. Martin leyó este artículo y decidió que era buena idea incluirlo como uno de sus principios SO**L**ID ya que el apellido de la autora le encajaba perfectamente a su acrónimo.

La reflexión que hace Robert es que la definición de subtipos de Liskov y Wing debería aplicarse a cualquier interfaz: _Cualquier implementación de un interfaz debería preservar el comportamiento_. Además, extiende este concepto no solo a funciones, sino a interfaces de cualquier nivel, como por ejemplo una API REST.

Para ilustrar LSP utiliza lo que llama el problema del cuadrado rectángulo. Imaginemos que tenemos una clase rectángulo:

```ts
class Rectangle {
  set width(value) {
    this.#width = value;
  }
  set height(value) {
    this.#height = value;
  }
  // El área se calcula multuplicando anchura por altura
  get area() {
    return this.#width * this.#height;
  }
}
```

Esta clase tiene métodos para establecer su anchura (_width_) y su altura (_height_) y un _getter_ para obtener el área. Esta clase puede utilizarse en algún fragmento de nuestro código así:

```ts
const figura = new Rectangle();

figura.width = 2;
figura.height = 3;

figura.area; // 6
```

Ahora imaginemos que queremos crear una clase cuadrado, esta clase extiende de rectángulo y sobreescribe los _setters_ obligando a que altura y anchura tengan el mismo tamaño.

```ts
class Square extends Rectangle {
  set width(value) {
    this.#width = value;
    this.#height = value;
  }
  set height(value) {
    this.#width = value;
    this.#height = value;
  }
}
```

¿Preserva esta subclase el comportamiento anterior?

```ts
const figura = new Square();

figura.width = 2;
figura.height = 3;

// Este código cambia al utilizar un cuadado rompiendo el LSP
figura.area; // 9
```

Como podemos ver en el código superior el comportamiento cambia y por tanto decimos que no cumple LSP.

#### Conclusión

El LSP nos dice simplemente que **a la hora de implementar una interfaz tenemos que asegurarnos de que cualquier implementación de esta interfaz es totalmente intercambiable. Esto implica que los detalles de implementación no van a exponerse nunca «hacia arriba»**. 

Esto es aplicable a cualquier nivel en el _software_. Desde una función, por ejemplo, `Array.sort()` es una interfaz que implementa un algoritmo de ordenación. Sin embargo, como programadores no sabemos el detalle de implementación, podría ser _quicksort_ o _mergesort_. A nivel de sistema, `Notifier.sendSMS(message)` podría estar montado utilizando Twillio o podría ser una implementación propia.

## ISP

---

El principio de segregación de interfaces (Interface Segregation Principle) establece que las interfaces deben ser lo más pequeñas y específicas posibles, evitando definir métodos que no sean utilizados por todas las clases que la implementan. En otras palabras, este principio señala que es mejor tener varias interfaces pequeñas y específicas que una sola gran y genérica.

De esta manera, se evita la creación de interfaces muy grandes y poco específicas que obliguen a las clases que las implementen a implementar métodos que no utilizan, lo que genera código innecesario y dificulta la mantenibilidad del sistema. Además, esto permite que las clases puedan implementar solo las interfaces que necesiten, lo que mejora la flexibilidad y la reutilización de código.

---

El principio de segregación de interfaces (ISP) es quizá uno de los más sencillos de entender. En esencia, nos dice que por lo general es mala idea depender de cosas que no vamos a necesitar y que por lo tanto es buena idea dividir los conceptos con los que trabajamos tratando de maximizar la cohesión y minimizar el acoplamiento.

De nuevo este principio se puede aplicar a cualquier nivel, desde funciones hasta la arquitectura del sistema completo.

===TODO===

Por ejemplo, mostrar también diagrama en el que procesar pago conozca demasiadas cosas.

```ts
interface IProps {}

function calcularPrecioTotal(props: IProps) {
  return (
    <article>
      <div> {props.nombre} </div>
      <div>{props.precio * props.impuestos - props.descuento}</div>
    </article>
  );
}
```

## DIP

El principio de inversión de dependencias es desde mi punto de vista el más importante de todos, este principio dice:

> _Un sistema es más flexible si depende de abstracciones en lugar de depender de detalles_.

En lenguajes tipados estáticamente como Java o Kotlin, esto se traduce a que los _imports_ deberían hacer referencia a interfaces o clases abstractas.

Sin embargo, en el mundo del Javascript / Typescript es más difícil de implementar este principio y donde diremos que solo deberíamos depender de «abstracciones estables».

Por ejemplo, imaginemos que nuestro _product manager_ quiere enviar analíticas a Google Analytics cada vez que un usuario haga clic en un botón.

```ts
function FooComponent() {
  return (
    <button
      onClick={() => googleAnalytics.send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

## Conclusión

===TODO===

Todo gira en torno a lo mismo: definir interfaces claras que nos permitan trabajar a diferentes niveles de abstracción. Evitar que las dependencias se propaguen en exceso permitiendo a los programadores razonar sobre pequeños problemas de forma aislada. Evitar añadir carga cognitiva con detalles y razonar sobre abstracciones (interfaces) siempre que sea posible.

## Principios aplicados a componentes

En el libro de _Clean architecture_ se habla de principios de componentes y menciona acoplamiento y cohesión.

### Cohesión

### Acoplamiento
