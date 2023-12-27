# Principios

**SOLID** es un acrónimo ideado por [Robert C. Martin](https://es.wikipedia.org/wiki/Robert_C._Martin) que representa cinco ideas básicas que, según su autor, deberían seguirse en programación orientada a objetos para obtener un código más mantenible.

El problema de estos principios es que son bastante ambiguos y mucha gente, en un esfuerzo inexplicable por aplicarlos en todos los ámbitos, acaba llegando a soluciones todavía peores. Esta situación ha llevado a algunos a escribir [libros completos](https://solid-is-not-solid.com/) criticando los principios SOLID.

Con todo, creo que vale la pena repasar estos principios poniendo el foco en las ideas subyacentes y centrándonos en entender el problema que se intenta solucionar. También quiero recordar al lector/a que, irónicamente, en la programación casi nada es binario, y que dentro de cada posible decisión hay muchas gamas de grises, por lo que ninguno de estos principios debe verse como una verdad absoluta, sino como unas guías que en muchos casos es buena idea seguir.

## Coherencia y cohesión

En primer lugar vamos a hablar de la diferencia entre coherencia y cohesión. 

**La cohesión se refiere al grado en que los componentes dentro de un módulo o clase se relacionan y trabajan juntos para cumplir con una única responsabilidad o tarea específica.** Un código altamente cohesionado tiene métodos y funciones que están estrechamente relacionados con la funcionalidad del módulo o clase en el que se encuentran, sin abarcar responsabilidades adicionales que no correspondan a su contexto. Cuanta mayor sea la cohesión, más claro y entendible será el propósito y la funcionalidad de ese módulo o clase.

**La coherencia por su parte se refiere al grado en el que múltiples conceptos diferentes pertenecen al mismo bloque de código.** Un código incoherente incluye múltiples conceptos entremezclados.


El código puede estar no-cohesionado, es decir, un mismo concepto puede estar repartido en distintos lugares o puede ser incoherente, es decir, conceptos que no tienen nada que ver están mezclados en un mismo módulo. Esta confusión, explicada en el libro [SOLID IS NOT SOLID](https://solid-is-not-solid.com/), lleva a muchos programadores a luchar contra la falta de cohesión en lugar de luchar contra la falta de coherencia. Por lo general, antes de aplicar el principio de Responsabilidad Única (SPR) conviene preguntarse si un módulo tiene conceptos mezclados en lugar de preguntarse si un módulo hace una sola cosa o si es responsabilidad de un único actor.


## Single responsibility

Este principio es uno de los más conocidos pero también de los menos comprendidos. La mayoría de las personas, e incluso Wikipedia, lo enumeran como:

> *"Un módulo debería hacer una sola cosa"*.

Sin embargo, la definición que nos brinda Robert C. Martin en su libro es:

> *"Un módulo debería ser responsabilidad de un único actor"*.

Al observar esta definición, parece que el problema de este principio es que es bastante genérico y puede dar lugar a diferentes interpretaciones. Vamos a plantearnos algunas preguntas para aclarar su aplicación.


### ¿Qué es un módulo?

En el contexto de la programación informática, un módulo es un fragmento de código que desempeña una función específica o un conjunto de funciones. Esto puede ser un programa independiente, una biblioteca de funciones o un paquete que contiene una colección de módulos relacionados.

Cuando aplicamos esta definición al mundo del *frontend*, podemos decir que un módulo puede ser una función, una clase o simplemente un archivo.

### ¿Qué es una responsabilidad?

Robert C. Martin define una responsabilidad como *un motivo para cambiar*. Los motivos más habituales para cambiar el software son arreglar errores, añadir nuevas funcionalidades o mejorar su calidad.



### ¿Qué es un actor?

Esta pregunta es bastante compleja. Existe un consenso acerca de que un actor puede definirse como *"un agente del cambio"*. Por ejemplo, el *product manager* puede ser un actor, al igual que el desarrollador encargado de esa parte del software u otros involucrados.

Es importante comprender que existen diferentes niveles de abstracción que afectarán a distintos actores. Al *product manager*, por ejemplo, no le importarán los detalles de implementación, sino que se centrará en el comportamiento general del software. En cambio, los programadores conocerán los nombres de las funciones y cómo interactúan entre ellas.


### Conclusión

El esfuerzo mental necesario para programar es elevado; cuantas más cosas tenga que tener un programador en la cabeza, más probable es que cometa un error. Esta es una idea que Edsger Dijkstra, una de las primeras personas en llamarse programadoras, comprendió en la segunda mitad del siglo XX. Dijkstra defendía un enfoque modular del software, creando pequeñas unidades que se puedan verificar y comprender de forma independiente.

El SRP busca reducir la carga cognitiva del desarrollador limitando los conceptos que deba mantener en la cabeza en un determinado momento. 

De hecho, este enfoque se basa en la inteligencia humana y es la forma en que funciona nuestro cerebro: creando abstracciones que nos permitan enfocar nuestro esfuerzo mental en un aspecto concreto de la tarea realizada.

Desde mi punto de vista, el principio de responsabilidad única simplemente es un recordatorio de que no se deben mezclar conceptos no relacionados.

Imaginemos el siguiente fragmento de código. ¿Cumple con el SRP?

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  sendNotificationToTheUser(user);
}
```

Muchos argumentarán que sí, mientras que otros discutirán que enviar SMS debería implementarse de forma separada. Los más puristas, entre los que me incluyo, realizarán este *refactor*:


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

Otros incluso crearían un sistema orientado a *plugins* donde puedes inyectarle dinámicamente un comportamiento a la función `createUser`.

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

En realidad, todas las soluciones serán igual de válidas *dependiendo del contexto*. Esta es la belleza de la informática, ya que no existen verdades absolutas. Nuestro trabajo consiste en considerar los pros y los contras de cada decisión que tomemos y esperar estar siguiendo el camino correcto.

En el caso concreto de SRP podríamos decir **que no se trata tanto de abstraer pequeñas piezas hasta el infinito, sino de eliminar aquellas que rompen la coherencia**.


En el ejemplo siguiente podemos ver un caso en el que el un fragmento de código rompe la coherencia de la función:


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

Por algún motivo, el desarrollador ha decidido que la función `createUser` también debe encargarse de limpiar las tarjetas de crédito de los usuarios. Esto rompe la coherencia de la función, ya que ahora no solo crea usuarios, sino que también limpia tarjetas. 

Si necesitamos cambiar el campo fecha para enviar el mensaje de caducidad de las tarjetas, nos veremos potencialmente obligados a modificar la función `createUser`. 

Esto significa que cuando alguien trabaje en la función `checkCards`, deberá tener en cuenta (carga cognitiva) que cualquier modificación puede afectar involuntariamente la creación de usuarios.

## Open Closed

Para sorpresa de muchos, este principio no fue enunciado por Robert C. Martin, sino por Bertrand Meyer, quien lo expresó de la siguiente manera:

> *SOFTWARE ENTITIES (CLASSES, MODULES, FUNCTIONS, ETC.) SHOULD BE OPEN FOR EXTENSION, BUT CLOSED FOR MODIFICATION.*

Este enunciado se remonta a los años 80, cuando para actualizar la última versión de una librería, debías obtenerla físicamente, y los *"breaking changes"* eran un problema aún más significativo que en la actualidad.

El propósito de este principio es evitar que un cambio aparentemente pequeño resulte en una cascada de modificaciones en diferentes módulos. El OCP busca promover el diseño de módulos que sean **fáciles de extender sin necesidad de ser modificados**. Cuando surgen nuevos requisitos, simplemente se añade nuevo código en lugar de modificar el código existente, evitando así estos cambios en cascada.

**Ejemplo: Sistema de _plugins_ CARTO**

Durante mi etapa en CARTO, formé parte del equipo encargado de desarrollar Reveal, una plataforma dedicada a generar informes geoespaciales sobre lugares físicos. Esta herramienta nos permitía estudiar diversas características tanto de los lugares en sí como de las zonas en las que se encontraban. Entre los datos analizados se incluían aspectos demográficos, puntos de interés, áreas accesibles a pie, tráfico peatonal, entre otros.

El diseño del sistema se basó en una arquitectura limpia. Tuvimos un conjunto de entidades (lugares) y un servicio que, al recibir una entidad, generaba un informe. Este informe no era la página web final; se trataba de un objeto intermedio denominado «report», que contenía los datos de forma independiente de su representación visual. Posteriormente, los datos del informe eran enviados a un componente llamado «web-renderer, el cual se encargaba de generar la página final a partir del informe.

![Esquema de Reveal](resources/img/3/carto_reveal_scheme_0.png)

Poco después, un cliente nos solicitó que generáramos los informes en formato .pdf. Afortunadamente, dado que habíamos diseñado el sistema siguiendo el principio de Open/Closed (OCP), pudimos añadir un nuevo componente llamado «pdf-renderer sin necesidad de modificar el código existente simplemente añadiendo un nuevo renderer para generar los informes en formato .pdf.


### Conclusión

Al aplicar el principio de Open/Closed (OCP) en el desarrollo de software, es importante evitar extremos y no volverse locos intentando aplicarlo a cada detalle. En lugar de eso, el enfoque adecuado consiste en diseñar módulos y componentes que en general sean abiertos a la extensión pero cerrados a la modificación. Esto permitirá evitar las costosas cascadas de cambios que surgen al realizar modificaciones en el código existente. Además, es crucial intentar anticiparse al cambio y prever posibles futuras funcionalidades, de manera que el sistema esté preparado para incorporarlas sin afectar su estabilidad ni requerir una reescritura significativa. Así, con un enfoque equilibrado y una arquitectura limpia, se puede lograr una mayor flexibilidad y eficiencia en el desarrollo de software.

## LSP

En 1994, [Barbara Liskov](https://es.wikipedia.org/wiki/Barbara_Liskov) y [Jeannette Wing](https://es.wikipedia.org/wiki/Jeannette_Wing) publicaron un *paper* titulado [*A Behavioral Notion of Subtyping*](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf), en el cual redefinieron la noción de subtipo, haciendo hincapié en las relaciones semánticas que deben existir entre los tipos y los supertipos. Antes de este trabajo, las definiciones de tipo y subtipo tenían una visión basada únicamente herramientas como [la varianza y la contravarianza](<https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)>). Sin embargo, Liskov y Wing se propusieron ir más allá y ofrecer una definición formal de la relación entre tipo y supertipo desde un punto de vista semántico y conductual.


![Primera página del paper de Liskov y Wing](resources/img/3/LSP.png)

Podemos entender el principio de sustitución de Liskov con un ejemplo:

**Ejemplo: Pilas y Colas**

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

Podemos ver que estrictamente hablando estas clases son _[invariantes](https://en.wikipedia.org/wiki/Class_invariant)_. Podemos usar una cola y una pila indistintamente y el compilador no va a protestar. Sin embargo, **su coportamiento es diferente** y es esto a lo que hacen referencia Wing y Liskov en su artículo. No solo basta con que «compile», ya que en ocasiones el sistema de tipos no es suficiente para capturar todos los errores posibles de un sistema, sino que hay que razonar sobre el comportamiento de los subtipos para preservar el comportamiento correcto. Robert C. Martin leyó este artículo y decidió que era buena idea incluirlo como uno de sus principios SO**L**ID ya que el apellido de la autora le encajaba perfectamente a su acrónimo.

La reflexión que hace Robert es que la definición de subtipos de Liskov y Wing debería aplicarse a cualquier interfaz: *Cualquier implementación de un interfaz debería preservar el comportamiento*. Además, extiende este concepto no solo a funciones, sino a interfaces de cualquier nivel, como por ejemplo una API REST. Para ilustrar LSP, Robert utiliza lo que llama *"el problema del cuadrado rectángulo"*.


Imaginemos que tenemos una clase rectángulo:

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

Esta clase tiene métodos para establecer su anchura `width` y su altura `height` y un `getter` para obtener el área. Esta clase puede utilizarse en algún fragmento de nuestro código así:

```ts
const figura = new Rectangle();

figura.width = 2;
figura.height = 3;

figura.area; // 6
```

Ahora imaginemos que queremos crear una clase cuadrado, esta clase extiende de rectángulo y sobreescribe los `setters` obligando a que altura y anchura tengan el mismo tamaño.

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

Según Robert esto es una violación flagrante del LSP:

> *"Square is not a proper subtype of Rectangle because the height and width of the Rectangle are independently mutable; in contrast, the height and width of the Square must change together. Since the User believes it is communicating with a Rectangle, it could easily get confused."*


#### Conclusión

El Principio de Sustitución de Liskov (LSP) nos indica que, al implementar una interfaz, debemos garantizar **que cualquier implementación de esta interfaz sea completamente intercambiable**, teniendo en cuenta tanto el sistema de tipos como el comportamiento.

Esto es aplicable a cualquier nivel en el software. Desde una función, por ejemplo, `Array.sort()` es una interfaz que implementa un algoritmo de ordenación. Sin embargo, como programadores, no sabemos el detalle de la implementación; podría ser _quicksort_ o _mergesort_. A nivel de sistema, `Notifier.sendSMS(message)` podría estar montado utilizando Twilio o podría ser una implementación propia.

De nuevo, este principio nos lleva a crear software más sencillo de mantener porque separaremos las interfaces de las implementaciones concretas con la garantía de que podremos utilizar cualquier implementación de la interfaz sin preocuparnos por el detalle de la implementación.


## ISP

El principio de segregación de interfaces (Interface Segregation Principle) establece que las interfaces deben ser lo más pequeñas y específicas posibles, evitando definir métodos que no sean utilizados por todas las clases que la implementan. En otras palabras, este principio señala que es mejor tener varias interfaces pequeñas y específicas que una sola grande y genérica.

El principio de segregación de interfaces (ISP) es quizá uno de los más sencillos de entender. En esencia, nos dice que por lo general es mala idea depender de cosas que no vamos a necesitar y que, por lo tanto, es una buena idea dividir los conceptos con los que trabajamos, tratando de maximizar la cohesión y minimizar el acoplamiento. De nuevo, este principio se puede aplicar a cualquier nivel, desde funciones hasta la arquitectura del sistema completo.

## DIP

El principio de inversión de dependencias es, desde mi punto de vista, el más importante de todos. Este principio dice:

> *_Un sistema es más flexible si depende de abstracciones en lugar de depender de detalles_.*

En lenguajes tipados estáticamente como Java o Kotlin, esto se traduce en que los *imports* deberían hacer referencia a interfaces o clases abstractas.

Sin embargo, en el mundo de Javascript / Typescript, es más difícil implementar este principio, y diremos que solo deberíamos depender de "abstracciones estables".

Por ejemplo, imaginemos que nuestro *product manager* quiere enviar analíticas a Google Analytics cada vez que un usuario haga clic en un botón.


```tsx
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

En este caso estamos acoplando nuestro componente a Google Analytics, lo que significa que si en el futuro queremos cambiar de proveedor, o la librería se actualiza con breaking changes tendremos que modificar el componente y todos los que envien analíticas.

Para evitar esto, podemos crear una interfaz que represente el comportamiento que necesitamos y utilizarla en su lugar.

Esta opción utiliza inyección de dependencias para pasar la implementación de la interfaz a nuestro componente y por tanto invertir la dependencia.

```tsx
interface IAnalytics {
  send: (event: string) => void;
}

function FooComponent({I analytics }: { analytics: IAnalytics }) {
  return (
    <button
      onClick={() => analytics.send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

Otra opción es crear un servicio intermedio que encapsule la lógica de envío de analíticas y que los componentes dependan únicamente de este servicio.

```tsx
// analytics.service.ts

export function send(event: IEvent) {
  // Transformamos el evento a un formato que entienda Google Analytics
  const googleEvent = mapToGoogleEvent(event);
  googleAnalytics.send(event);
}
```

```tsx
// foo.component.tsx
import {send} from '@services/analytics.service';

function FooComponent() {
  return (
    <button
      onClick={() => send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

Vemos que en ambos casos hemos invertido las dependencias. Ahora nuestro componente no depende de Google Analytics, sino de una interfaz o un servicio que encapsula la lógica de envío de analíticas. 


## Conclusión

En este capítulo hemos visto los cinco principios SOLID.

Aunque es cierto que existe un debate sobre la vigencia y utilidad de estos principios, creo que hay una idea fundamental subyacente a todos ellos:

Definir interfaces claras que nos permitan trabajar en diferentes niveles de abstracción de forma que en cada nivel no sea necesario conocer los detalles de implementación de los niveles inferiores.

De esta forma los programadores pueden trabajar y razonar en un determinado nivel de forma aislada razonando sobre abstracciones e interfaces evitando la carga cognitiva extra que supondría conocer todos los detalles de implementación.
