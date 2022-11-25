# Estado del arte

A lo largo de la historia de la informática se han propuesto inumerables principios y patrones para ayudarnos a ordenar las dependencias y en definitiva mejorar la arquitectura de un sistema. Por diferentes motivos la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al backend, sin embargo muchos de esos conceptos pueden ser considerados "universales" y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del frontend.

Uno de los libros sin duda más influyentes ha sido [Clean Architecture de Robert C. Martin](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164), donde se describen entre otras muchas cosas los siempre presentes principios SOLID. Sobre estos principios se han planteado nuevas aproximaciones como las [arquitecturas hexagonales](<https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)>), sobre las que recomiendo leer el artículo del Javier Vélez titulado [Ni nueva arquitectura ni Hexagonal](https://javiervelezreyes.com/ni-nueva-ni-arquitectura-ni-hexagonal/) en el que a grandes rasgos defiende que las arquitecturas hexagonales no son más que una forma de aplicar los principios de arquitecturas limpias propuestos por Robert C Martin en su libro.

En este capítulo vamos a intentar encontrar y estudiar estos conceptos "universales" que ya han demostrado su utilidad en el mundo del backend e intentar adaptarlos al mundo del frontend.

## Arquitecturas limpias

### Inversión de dependencias

- Explicar concepto
- ¿Tiene sentido aplicar inversión de dependencias en Typescript ?
  - Plantear alternativas. _¿Envolver objetos?_.

### La regla de la dependencia

El conpceto fundamental en torno al que gira una arquitectura limpia es la regla de la dependendica. Explicar.

### Entidades

- Explicar concepto de entidad.
- Explicar cómo se traduce en el mundo del frontend.
- Explicar que con Typescript se puede hacer con tipos.
- Debate sobre modelos anémicos.
  - https://blog.inf.ed.ac.uk/sapm/2014/02/04/the-anaemic-domain-model-is-no-anti-pattern-its-a-solid-design/
  - https://franiglesias.github.io/anemic-objects/

### Casos de uso

- Explicar concepto de entidad.
- Explicar cómo se traduce en el mundo del frontend.
- Explicar que con Typescript se puede hacer con tipos.
- ¿Logica en el frontend? ¿Qué es un caso de uso en el frontend?
  - Ejemplo: Renderizar mapas
  - Ejemplo: Lógica de presentación
  - Ejemplo: Validación de formularios
- El reto de conectar casos de uso a la vista.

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

En el ejemplo de arriba vemos un caso exagerado pero tristemente frecuente de código que claramente no pertenece a la función rompiendo totalmente la coherencia de la misma. Si queremos cambiar la fecha con la que se envía el mensaje de caducidad de las tarjetas tendríamos que modificar la función `createUser`. O cuando alguien trabaje en la función checkCards tendrá que tener en cuenta (carga cognitiva) que puede romper la creación de usuarios sin querer.

#### Open Closed

#### LSP

#### ISP

#### DIP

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
