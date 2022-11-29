# Estado del arte

A lo largo de la historia de la informática se han propuesto inumerables principios y patrones para ayudarnos a ordenar las dependencias y en definitiva mejorar la arquitectura de un sistema. Por diferentes motivos la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al backend, sin embargo muchos de esos conceptos pueden ser considerados "universales" y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del frontend.

Uno de los libros sin duda más influyentes ha sido [Clean Architecture de Robert C. Martin](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164), donde se describen entre otras muchas cosas los siempre presentes principios SOLID. Sobre estos principios se han planteado nuevas aproximaciones como las [arquitecturas hexagonales](<https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)>), sobre las que recomiendo leer el artículo del Javier Vélez titulado [Ni nueva arquitectura ni Hexagonal](https://javiervelezreyes.com/ni-nueva-ni-arquitectura-ni-hexagonal/) en el que a grandes rasgos defiende que las arquitecturas hexagonales no son más que una forma de aplicar los principios de arquitecturas limpias propuestos por Robert C Martin en su libro.

En este capítulo vamos a intentar encontrar y estudiar estos conceptos "universales" que ya han demostrado su utilidad en el mundo del backend e intentar adaptarlos al mundo del frontend.

## Arquitecturas limpias

"Arquitectura limpia" es el término utilizado para describir una forma de estructurar el software descrita en su libro homónimo. Este tipo de arquitecturas han sentado las bases para otras muchas pero sus principios básicos se conservan en todas ellas.

A mi entender, la idea fundamental detrás de las arquitecturas limpias consiste en separar claramente "el código nuestras aplicaciones que da dinero" (_lógica de negocio_) de el código necesario para que las aplicaciones funcionen.

Veámoslo con un ejemplo: _"Un banco concediendo una hipoteca"_

Los bancos ofrecían préstamos a un determinado tipo de interes durante un númeo de años y obtenían un beneficio de esto.

Dentro del argot bancario, se definen una serie de entidades cómo, _Préstamo_, `_Tipo de interés_ o _Cliente_ que todo banquero conoce y maneja a diario.

A partir de estas entidades los banqueros aplicarán diferentes reglas que darán sentido a su negocio y les permitirán ganar dinero. Este conjuto de reglas es lo que se conoce como **lógica de negocio**

Obsérvese que las hipotecas y los bancos existían mucho antes de que existiese el primer ordenador. Todo lo anteriormente mencionado pude existir sin la necesidad de que existan ordenadores. Es perféctamente posible anotar los datos de un cliente en un folio, calcular con papel y bolígrafo las condiciones de su hipoteca y firmarla.

Decimos por tanto, que el medio por el cual se recolectan los datos del cliente, el medio para calcular las condiciones de la hipoteca y cómo se firma son **detalles** que lógica de negocio no necesita conocer. La lógica de negocio se limita a establecer reglas que podrán ser implementadas de diferentes formas.

_"Se notificará mensualmente al cliente de la cuota mensual aplicada."_

¿Cómo se notifica? ¿Se envía un correo físico? ¿Un SMS? ¿Estará disponible en la web? ¿Se le llamará por teléfono? ¿O lo haremos mediante un asistente de voz?

### La regla de la dependencia

Como acabamos de ver el concepto fundamental de las arquitecturas limpias es que la dependencia fluye desde fuera hacia dentro. Las entidades no saben nada de las reglas de negocio y las reglas de negocio no saben nada de los detalles de implementación. Bajo este enfoque, la base de datos es un detalle, interfaz de usuario es un detalle y las comunicaciones con otros sistemas son detalles.

### Entidades

Siguiendo con el ejemplo de los préstamos ¿Cómo modelamos las entidades en el mundo del frontend?

Las entidades son el núcleo de nuestra arquitectura. Son los cimientos sobre los que se construirá el resto de la aplicación y todo el código dependerá de ellas de una forma u otra.

Idealmente la única dependencia que tendrán las entidades es el lenguaje de programación que elijamos.

Personalmente, recomiendo modelar las entidades utilizando tipos e interfaces de Typescript.

```ts
// IMortage.d.ts

export interface IMortage {
  interest: number;
  amount: number;
  years: number;
}
```

Hay gente que recomienda utilizar clases, sin embargo como se verá a lo largo de este texto, soy partidario de seguir un estilo de programación bastante influenciado por la programación funcional y por lo tanto prefiero utilizar [POJOS](https://es.wikipedia.org/wiki/Plain_Old_Java_Object) fuertemente tipados en su lugar.

### Casos de uso

Los casos de uso contienen toda la lógica y reglas que podemos aplicar a nuestras endidades para que _el negocio funcione_. También se conocen como lógica de negocio.

Los casos de uso sólamente deben conocer a las entidades y nunca, bajo ningún concepto deben conocer detalles como el framework, la interfaz de usuario o el origen de los datos.

Personalmente me gusta agrupar funciones puras en archivos cohesionados a los que llamo `servicios`, por ejemplo un `mortage.service.ts`

```ts
import IMortage from "types/IMortage";

export function computeTotal(mortage: IMortage): number {
  return mortage.amount * mortage.interest * mortage.years;
}

// ... Otras funciones relacionadas

export default { computeTotal };
```

La ventaja que tiene esta aproximación es que al tratarse de funciones puras la lógica de negocio es múy fácil de probar.

#### ¿Hay lógica de negocio en el frontend?

Aunque por lo general el grueso de la lógica de negocio debería vivir en el backend (por seguridad, coherencia entre los diferentes clientes...etc) la respuesta es clara: El frontend tiene lógica de negocio.

Validar un formulario antes de enviarlo puede considerarse lógica de negocio, pintar correctamente un mapa en el cliente utilizando WebGL es lógica de negocio (¡y bastante compleja!) ocultar o mostrar elementos en la UI es lógica de negocio y deshabilitar un botón mientras se ejecuta una petición es lógica de negocio.

Uno de los retos a los que nos enfrentamos los desarrolladores frontend es a no acoplar nuestra vista a la lógica de negocio. Por suerte existen múltiples patrones y técnicas que desde hace años ofrecen soluciones a este problema.

### Detalles

Una vez tenemos modelado el concepto _Hipoteca_ y tenemos un servicio que nos permite calcular el dinero total una vez pagados los intereses ¿Cómo queremos mostrar esto al usuario?

La maravilla de las arquitecturas limpias es que llegados a este punto tenemos todas las opciones disponibles. El código que hemos escrito hasta ahora podría utilizarse en un servidor de node y ofrecer una API Rest para calcular hipotecas, podríamos implementarla en un asistente de voz y pedirle a Alexa que calcule costes de hipotecas o incluso podríamos utilizarla dentro de nuestra aplicación web hecha en React.

```tsx
import IMortage from "types/IMortage";
import mortageService from "services/mortage.service";

function MortageComponent(props: IMortage) {
  return (
    <section>
      <h2>Calculador de hipoteca </h2>
      <span>Cantidad prestada: {props.amount}</span>
      <span>Tipo de interes: {props.interest}</span>
      <span>Años de duración: {props.years}</span>
      <span>Total: {mortageService.computeTotal(props.amount)}</span>
    </section>
  );
}
```

### Principios SOLID

**SOLID** es un acrónimo ideado por Robert C Martin que representa cinco ideas básicas de que, según su autor, deberían seguirse en programación orientada a objetos para obtener un código más mantenible.

El problema de estos principios es que son bastante ambiguos y mucha gente, en un esfuerzo inexplicable por aplicarlos por todas partes acaba llegando a soluciones todavía peores.

Esta situación ha llevado a algunos a escribir [libros completos](https://solid-is-not-solid.com/) muy críticos con estos principios.

Con todo, creo que vale la pena repasar estos principios poniendo el foco en las ideas subyacentes y centrándonos en entender el problema que se intenta solucionar. También quiero recordar al lector/a que, irónicamente, en la programación casi nada es binario, y que dentro de cada posible decisión hay muchas gamas de grises por lo que ninguno de estos principios debe verse como una verdad absoluta, si no como unas guías que en muchos casos es buena idea seguir.

#### Single responsibility

Este principio es de los más conocidos y a la vez el de los menos comprendidos. La mayoría de la gente, e incluso la Wikipedia enumeran este principio como:

> _"Un módulo debería hacer una sola cosa"_

Sin embargo, la definición que nos da Robert C Martin en su libro es:

> _"Un módulo debería ser responsabilidad de un único actor"_

Viendo esta definición, parece que que el problema de este principio es que es bastante genérico y puede dar lugar a diferentes de interpretaciones. Empecemos por hacernos algunas preguntas.

##### ¿Qué es un módulo?

En el contexto de SRP (Single Responsability Principle) aplicado al frontend un módulo es una función, una clase, o simplemente un archivo (.js | .ts).

##### ¿Qué es una responsabilidad?

Una responsabilidad, también según el propio Robert, puede definirse como _un motivo para cambiar_. Los motivos más habituales para cambiar software es arreglar errores, añadir nuevas funcionalidades o mejorar su calidad.

##### ¿Qué es un actor?

Esta es de las preguntas más complejas. Existe un consenso acerca de que un actor puede definirse como `un agente del cambio`. El product manager puede ser un actor, el desarrollador encargado de esa parte del software es un actor...etc

Lo importante aquí es entender que existen diferentes niveles de abstracción que afectarán a diferentes actores. Al product manager no le importan los detalles de implementación y se centrará en el comportamiento del software mientras que los programadores conocerán los nombres de las funciones y cómo interactuan entre ellas.

#### Coherencia y Cohesión:

El código puede estar no-cohesionado, es decir, un mismo concepto puede estar repartido en distintos lugares o puede ser incoherente, es decir conceptos que no tienen nada que ver están mezclados en un mismo módulo.

Mi consejo es centrarse en luchar contra lo segundo en lugar de hacer una sola cosa infinitamente. Por lo general, antes de aplica SPR conviente preguntarse si un módulo tiene conceptos mezclados en lugar de preguntarse si un módulo hace una sola cosa, o si es resonsabilidad de un único actor.

##### Conclusión

El esfuerzo mental necesario para programar es elevado, cuantas más cosas tenga que tener un programador en la cabeza más probable es que cometa un error. Esto es algo de lo que una de las primeras personas en llamarse programadoras, [Edsger Dijkstra](https://es.wikipedia.org/wiki/Edsger_Dijkstra), calló en la cuenta en la segunda mitad del siglo XX. Edsger defendía un enfoque modular del software creando pequeñas unidades que se puedan verificar y comprender de forma independiente.

Esto es lo que buscamos con el SRP, reducir la carga cognitiva del desarrollador limitando los conceptos que tenga que tener en la cabeza en un determinado momento. En realidad esto es en lo que se basa la inteligencia humana y es la forma de funcionar de nuestro cerebro, crear abstracciones que nos permitan enfocar nuestro esfuerzo mental en un aspecto concreto de la tarea realizada.

Desde mi punto de vista el principio de responsabilidad única simplemente es un recordatorio de que no se deben mezclar conceptos no relacionados.

Imaginemos el siguiente fragmento de código: ¿Cúmple SRP?

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  sendNotificationToTheUser(user);
}
```

Muchos argumentarán que si y otros discutiran que enviar SMS debería implementarse de forma separada. Los más puristas (entre los que me incluyo) harán este refactor:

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

Otros incluso crearían un sistema orientado a plugins donde puedes inyectarle dinámicamente un comportamiento a la función createUser.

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

Cómo conclusión decir que en mi opinión el SRP no trata tanto de abstraer pequeñas piezas hasta el infinito, si no de eliminar aquellas que rompen la cohesión:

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

En el ejemplo de arriba vemos un caso exagerado pero tristemente frecuente de código que claramente no pertenece a la función rompiendo totalmente su cohesión. Si queremos cambiar la fecha con la que se envía el mensaje de caducidad de las tarjetas tendríamos que modificar la función `createUser`. O cuando alguien trabaje en la función checkCards tendrá que tener en cuenta (carga cognitiva) que puede romper la creación de usuarios sin querer.

#### Open Closed

Para sorpresa de muchos, este principio no ha sido enunciado por Robert C Martin, lo enunció beltran mayers y lo hizo de la siguiente forma:

> _"SOFTWARE ENTITIES (CLASSES, MODULES, FUNCTIONS, ETC.) SHOULD BE OPEN FOR EXTENSION, BUT CLOSED FOR MODIFICATION.
> "_

- Mencionar el contexto en el que fue escrito. API management, las librerías se distribuían en CD.

Cuando un cambio, en teoría pequeño, acaba resultando en una cascada de cambios en diferentes módulos decimos que el programa tiene una mala arquitectura. El OCP intenta evitar estas _cascadas de cambios_ fomentando el diseño de módulos que sean **fáciles de extender sin necesidad de ser modificados** de forma que cuando aparecen nuevos requisitos simplemente hay que añadir nuevo código y nunca modificar el existente.

**Ejemplo: Sistema de plugins CARTO**

==TODO: Pedir permiso a CARTO para este fragmento==

- Cuando trabajé en CARTO forme parte del equipo encargado de Reveal, una plataforma que generaba informes geoespaciales sobre lugares físicos.
- Esta plataforma generaba informes donde se podían estudiar diferentes caracteristicas de estas lugares y de la zona donde estaban ubicadas. Datos demográficos, puntos de interés, área accesible andando, tráfico peatonal.
- Cuando diseñamos el sistema lo hicimos aplicando una arquitectura limpia. Por un lado teniamos las entidades (Lugar) y un servicio que dada una entidad generaba el informe. Este informe no era la web final. Era un objeto intermedio "report" que contenía los datos de forma independiente a la representación.
- Estos datos se enviaban a un web-reporter que generaba la web a partir del informe.
- Al poco tiempo un cliente nos pidió generar los informes en .pdf y nuestro sistema estaba diseñado con el OCP en mente, de forma que sin necesidad de modificar el código existente, pudimos añadir un nuevo "pdf-reporter" sin esfuerzo.

- Obsérvese que en este ejemplo se ha aplicado:
  - SRP: para separar las responsabilidades de cada módulo.
  - OCP:
  - ISP:

**Ejemplo: Sistema de plugins webpack/babel/postCSS**

##### Conclusión

- No volverse locos aplicando este principio.
- Lo que se busca es evitar cascadas de cambios.
- Hay que intentar anticiparse al cambio.

#### LSP

En 1994 [Barbara Liskov](https://es.wikipedia.org/wiki/Barbara_Liskov) y [Jeannette Wing](https://es.wikipedia.org/wiki/Jeannette_Wing) publicaron un paper titulado [A behavioral notion of subtyping](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf) en el que redefinen la noción de subtipo haciendo incapié en las relaciones semánticas que deben de tener los tipos y los supertipos. Haciendo sobre-simplificación (probablemente incorrecta), podríamos decir que hasta este trabajo las definiciones de tipo y subtipo tenían una visión exclusivamente formal utilizando herramientas [la varianza y la contravarianza](<https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)>). Sin embargo Liskov y Wing se proponen ir más alla y dar una definición foral de la relación entre tipo y supertipo desde un punto de vista semántico y conductual.

![Primera página del paper de Liskov y Wing](resources/img/3/LSP.png)

Veámoslo con unos ejemplos:

**Pilas y Colas**

Imaginemos que nos hemos vuelto locos y decidimos utilizar clases en Typescript. Imaginemos también que por algun motivo el arquitecto decide crear una interfaz llamada `DataStructure<T>`, que define dos métodos `get` y `put`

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

Podemos ver que estrictamente hablando estas clases son invariantes. Podemos usar una cola y una pila indistintamente y el compilador no va a protestar. Sin embargo **su coportamiento es diferente** y es esto a lo que hacen referencia Wing y Liskov en su artículo. No solo basta con que "compile", ya que el sistema de tipos no es suficiente para capturar todos los errores posibles de un sistema si no que hay que razonar sobre el comportamiento de los subtipos para preservar el comportamiento correcto.

Robert C Martin leyó este artículo y decidió que era buena idea incluirlo como uno de sus principios SO**L**ID ya que el apellido de la autora le encajaba perfectamente a su acrónimo.

La reflexión que hace Robert es que la definición de subtipos de Liskov y Wing debería aplicarse a cualquier interfaz: _"Cualquier implementación de un interfaz debería preservar el comportamiento"_. Además extiende este concepto no sólo a funciones si no a interfaces de cualquier nivel, como por ejemplo una API REST.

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

Esta clase tiene métodos para establecer su anchura (width) y su altura (height) y un getter para obtener el área. Esta clase puede utilizarse en algún fragmento de nuestro código así:

```ts
const figura = new Rectangle();

figura.width = 2;
figura.height = 3;

figura.area; // 6
```

Ahora imaginemos que queremos crear una clase cuadrado, esta clase extiende de rectángulo y sobreescribe los setters obligando a que altura y anchura tengan el mismo tamaño.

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

###### Conclusión

El LSP nos dice simplemente que a la hora de implementar una interfaz tenemos que asegurarnos de que cualquier implementación de esta interfaz es totalmente intercambiable. Esto implica que los detalles de implementación no van a exponerse nunca "hacia arriba".

Esto es aplicable a cualquier nivel en el software. Desde una función, por ejemplo, `Array.sort()` es una interfaz que implementa un algoritmo de ordenación, sin embargo como programadores no sabemos el detalle de implementación, podría ser quicksort o mergesort. O a nivel de sistema, `Notifier.sendSMS(message)` podría estar montando utilizando Twillio o podría ser una implementación propia.

#### ISP

El principio se segregación de interfaces (ISP) es quizá uno de los más sencillos de entender. En esencia, nos dice que por lo general es mala idea depender de cosas que no vamos a necesitar y que por lo tanto es buena idea dividir los conceptos con los que trabajamos tratando de maximizar la cohesión y minimizar el acoplamiento.

De nuevo este principio se puede aplicar a cualquier nivel, desde funciones hasta la arquitectura del sistema completo.

===TODO===

Ejemplo, mostrar tambien diagrama en el que procesar pago conozca demasiadas cosas.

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

#### DIP

El principio de inversión de dependencias es desde mi punto de vista el más importante de todos, este principio dice:

> _"Un sistema es más flexible si depende de abstracciones en lugar de depender de detalles"_

En lenguajes tipados estáticamente como Java o Kotlin, esto se traduce a que los imports deberían hacer referencia a interfaces o clases abstractas.

Sin embargo en el mundo del Javascript / Typescript es más difícil de implementar este principio y donde diremos que sólo deberíamos depender de "abstracciones estables".

Por ejemplo, imaginemos que nuestro product manager quiere enviar analíticas a Google Analytics cada vez que un usuario haga click en un botón.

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

#### Conclusión sobre los principios SOLID

===TODO===

Todo gira en torno a lo mismo: Definir interfaces claras que nos permitan trabajar a diferentes niveles de abstracción. Evitar que las dependencias se propaguen en exceso permitiendo a los programadores razonar sobre pequeños problemas de forma asilada. Evitar añadir carga cognitiva con detalles y razonar sobre abstracciones (interfaces) siempre que sea posible.

### Principios aplicados a componentes

En el libro de clean architecture se habla de principios de componentes y menciona acoplamiento y cohesión.

#### Cohesion

#### Acoplamiento

## Patrones

### MVC

Some text here

### MVVM

Some text here

### MVVC

Some text here

### Patron observador

Some text here

## Paradigmas de programación

Typescript y javascript se pueden beneficiar de todas las aproximaciones. ¿Podemos elegir lo mejor de cada parte?

### Funcional

### Orientado a objetos

### Programación imperativa

## Arquitectura Hexagonal & ports and adapters

Revisar con Codely
