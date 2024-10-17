# Patrones

Los patrones de diseño son soluciones a problemas comunes que surgen en el desarrollo de software. Se describen como un conjunto de soluciones a problemas de diseño que se han probado y se sabe que funcionan. Los patrones de diseño se pueden utilizar para mejorar la calidad del software, haciéndolo más fácil de entender, más fácil de mantener y más fácil de escalar. Los patrones de diseño son simplemente un catálogo de soluciones probadas a problemas comunes. No son una solución mágica que se pueda aplicar a cualquier problema y pretenden:

- Ofrecer a los programadores herramientas con las que enfrentarse a problemas conocidos.
- Evitar que los programadores tengan que reinventar la rueda cada vez que se enfrentan a un problema ya resuelto.
- Establecer un lenguaje común entre los programadores para que puedan comunicarse de forma más eficiente.
- Estandarizar en la medida de lo posible el diseño de software.
- Facilitar el aprendizaje de nuevos programadores.


En 1994 un grupo de 4 autores conocidos en inglés como *gang of four* (GoF) publicaron un libro titulado [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) en el que describían los 23 patrones de diseño originales. Sin embargo, a lo largo del tiempo se han propuesto nuevos patrones en otros libros y contextos, adaptados a necesidades más específicas. Por ejemplo, el patrón *Repository* proviene del libro [Domain-Driven Design](https://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215) de Eric Evans. Estos patrones adicionales enriquecen el repertorio disponible para los desarrolladores y se adaptan a diferentes contextos y dominios del software.

En un principio pensé en dedicar parte de este libro a comentar todos estos patrones, sin embargo, hay tanta información de calidad en internet que no creo que valga la pena repetirlo aquí.

Webs como [refactoring.guru](https://refactoring.guru/design-patterns) o [sourcemaking](https://sourcemaking.com/design_patterns) son una fuente de información gratuita y de calidad sobre diferentes patrones de diseño, por lo que en este texto nos vamos a limitar a algunos patrones que resultan relevantes en el contexto del desarrollo web.

## Patrón Observador

De todos los patrones clásicos mencionados anteriormente, el patrón observador es uno en el que creo que vale la pena detenerse. Por una parte porque hacer que la interfaz de usuario *(UI)* reaccione correctamente a cambios es [uno de los problemas históricos del desarrollo frontend](https://www.builder.io/blog/history-of-reactivity), y por otro porque ilustra perfectamente la aplicacion de los principios de diseño vistos anteriormente.

Para hablar sobre este patrón utilizaremos el típico ejemplo de una lista de tareas. Una aplicación que permite ver y añadir tareas a una lista de tareas.

Simplificando, podemos imaginarnos que tenemos una variable `tasks` que contiene un array de strings que de alguna forma se mostrarán en la interfaz gráfica. Ademas si añadimos un elemento al array, la interfaz gráfica debería actualizarse automáticamente *reaccionando* a estos cambios.

```ts
// DATOS
const tasks = ["comprar leche", "comprar pan", "comprar huevos"];
```

```html
<!-- VISTA -->
<ul>
  <li>comprar leche</li>
  <li>comprar pan</li>
  <li>comprar huevos</li>
</ul>
```

Uno de los retos del frontend es conectar los datos con la interfaz gráfica. ¿Cómo podemos hacer para que la interfaz gráfica se actualice automáticamente cuando los datos cambian? En este caso concreto ¿Cómo podríamos hacer para que la lista de tareas se actualice automáticamente cuando añadimos un elemento al array?

El patrón observador es un patrón de comportamiento que da una solución elegante a este problema. El objetivo fundamental del patrón observador es definir una dependencia entre objetos de forma que cuando un objeto cambie su estado, todos los objetos que dependen de él sean notificados y actualicen su estado automáticamente.

El patrón observador define dos entidades, los `sujetos` y los `observadores`. Los sujetos son los objetos que cambian su estado y los observadores son los objetos que dependen de los sujetos y que deben ser notificados cuando el estado de los sujetos cambia. Esta interacción se conoce en ocasiones como `publicar-suscribir` o pubsub.

Implementar un patrón observador no es una tarea trivial y tenemos que hacernos muchas preguntas antes. Vamos a seguir con el ejemplo anterior sin utilizar ningún tipo de framework. Supongamos el siguiente HTML:

```html
<h1>Todo list</h1>

<ul id="tasks">
  <li>comprar leche</li>
  <li>comprar pan</li>
  <li>comprar huevos</li>
</ul>
```

Una forma primitiva de sincronizar el estado de la lista de tareas (vista) con el array de tareas (vista) sería creando una función `addTask` que cada vez que se ejecuta, añade un elemento al array y vuelve a renderizar la lista de tareas. Por ejemplo:

```ts
const tasks = ["comprar leche", "comprar pan", "comprar huevos"];

/**
 * Add task añade una tarea a la lista y vuelve a renderizar
 * la lista de tareas.
 */
function addTask(name: string) {
  tasks.push(name);
  renderTasks();
}

/**
 * Renderiza la lista de tareas.
 * Por simplicidad esta función 
 * borra la lista  y la vuelve a crear desde cero.
 */
function renderTasks() {
  const ul = document.getElementById("tasks");
  
  ul.innerHTML = "";
  
  tasks.forEach((tarea) => {
    const li = document.createElement("li");
    li.innerText = tarea;
    ul.appendChild(li);
  });
}
```

Sin embargo, esta aproximación tiene varios problemas: si alguien actualiza la lista de tareas directamente en el array, la interfaz gráfica no se actualizará. (la única forma es llamandoa `addTask`) Además, si queremos añadir más funcionalidad, como por ejemplo un contador que muestre el número de tareas, tendremos que modificar la función `addTask` para que actualice el contador.

```html
<h1>Todo list</h1>

<ul id="tasks">
  <li>comprar leche</li>
  <li>comprar pan</li>
  <li>comprar huevos</li>
</ul>
<!-- Añadimos un contador de tareas -->
<p id="counter">Hay 3 tareas</p>
```



Para solucionar el primer problema podríamos encapsular el objeto array de alguna forma que impida que se modifique directamente el array. Por ejemplo podríamos crear una clase `Tasks` que tenga un método `add` que añada una tarea al array y que llame a las funciones `renderTasks` y `renderCounter`. La función `renderCounter` se encarga de actualizar el contador. Simplemente accede a la longitud del array de tareas y lo muestra en el DOM:

```ts
function renderCounter() {
  const counter = document.getElementById("counter");
  counter.innerText = `Hay ${this.tasks.length} tareas`;
}
```

La clase `Tasks` encapsula el array de tareas y expone una función `add` que se encarga de añadir una tarea al array y de llamar a las funciones `renderTasks` y `renderCounter`. También expone una propiedad `length` que devuelve la longitud del array de tareas:

```ts
class Tasks {
  private tasks: string[] = [];

  add(name: string) {
    this.tasks.push(name);
    this.renderTasks();
    this.renderCounter();
  }

  get length() {
    return this.tasks.length;
  }
}
```

El problema ahora es que el método `add` de la clase `tasks` está acoplado a la interfaz gráfica de forma que por cada funcionalidad nueva que queramos añadir a la UI tendríamos que modificar la clase `tasks` para que llame a las nuevas funciones. Esto es una clara violación del principio de Open/Closed visto anteriormente, ya que rara vez podremos podemos añadir nuevas funcionalidades sin modificar el código existente.

En un mundo ideal, queremos que la clase `Tasks` tenga una única responsabilidad: *mantener una lista de tareas actualizada* y queremos que el código esté desacoplado de la interfaz gráfica y de cualquier funcionalidad derivada de cambios en la lista.


El patrón observador nos permite solucionar este problema de forma elegante, desacoplando los sujetos de los observadores y preservando el principio de Open/Closed. Por un lado definiremos una interfaz `IObserver` que define una función `notify` que se llamará cada vez que el sujeto cambie su estado. Por otro lado definiremos una interfaz `ISubject` que define una función `register` que se encarga de añadir un observador a la lista de observadores. De esta forma, cada vez que el sujeto cambie su estado, llamará a la función `notify` de todos los observadores registrados automáticamente.


```ts
interface IObserver {
  notify(tasks: Array<string>): void;
}

interface ISubject {
  register(observer: IObserver): void;
}
```

La clase `Tasks` implementa la interfaz `ISubject`. Esto quiere decir que expondrá una función `register` que se encargará de registrar un observador a una lista de observadores. Cada vez que se añada una tarea utilizando el método se llamará a la función `notify` de todos los observadores registrados. Esto permite desacoplar totalmente a la clase tareas de sus observadores: la clase tareas únicamente sabe que tendrá una lista de "observadores" que tienen un método notify y sabe que debe notificarlos cuando algo pase, pero **no conoce la implementación concreta de estos observadores**. Podríamos tener un observador que renderice la lista de tareas, otro que renderice un contador de tareas o incluso uno que envíe por correo electrónico la lista de tareas. Cualquiera de estos comportamientos es posible sin necesidad de cambiar el código de la clase `Tasks`. Por lo que decimos que está abierto a la extensión, se pueden añadir nuevas funcionalidades, pero cerrado a la modificación, es decir, no es necesario modificar el código existente.

```ts
class Tasks implements ISubject {
  private tasks: string[] = [];
  private observer: IObserver[] = [];

  add(name: string) {
    /**
     * Se añade una tarea a la lista.
     */
    this.tasks.push(name);
    /**
     * Cada vez que se añade una tarea se llama a la función notify de
     * cada observador.
     */
    this.observers.forEach((observer) => {
      observer.notify(this.tasks);
    });
  }
  /**
   * Se expone una funcion register para registrar observadores.
   */
  register(value: IObserver) {
    this.observers.push(value);
  }
}
```

Por otro lado tendremos nuestros observadores, que implementarán los comportamientos concretos que queremos que ocurran cuando se añada una tarea. 

Por ejemplo, podríamos tener una clase `TasksUI` que implementa la interfaz `IObserver`. Esto quiere decir que tendrá una función `notify` que se ejecutará cada vez que un sujeto lo requeira. En este caso, la función `notify` simplemente llamará a la función `render` que se encarga de renderizar la lista de tareas.


```ts
/**
 *
 * Este componente implementa la interfaz Observador. 
 */
class TasksUI implements IObserver {
  /**
   * Cuando se crea una instancia de TasksUI se registra automáticamente
   */
  constructor(private tasks: Tasks) {
    this.tasks.register(this);
  }

  /**
   * Cuando se añade una tarea se llama a esta función
   */
  notify(tasks: Array<string>) {
    this.render(tasks);
  }

  /**
   * Renderiza la lista de tareas.
   */
  render(tasks: Array<string>) {
    const ul = document.getElementById("tasks");
    ul.innerHTML = "";
    tasks.forEach((task) => {
      const li = document.createElement("li");
      li.innerText = task;
      ul.appendChild(li);
    });
  }
}
```

Si ahora queremos añadir un contador, simplemente tenemos que añadir un nuevo observador `CounterUI` que funcione de forma similar:

```ts
class CounterUI implements IObserver {

  constructor(private tasks: Tasks) {
    this.tasks.register(this);
  }

  notify(tasks: Array<string>) {
    this.render(tasks);
  }

  render(tasks: Array<string>) {
    const counter = document.getElementById("counter");
    counter.innerText = `Hay ${tareas.length} tareas`;
  }
}
```

O incluso podríamos tener un observador que envíe un correo electrónico cada vez que se añada una tarea:

```ts
class EmailNotifier implements IObserver {
  constructor(private tasks: Tasks) {
    this.tasks.register(this);
  }

  notify(tareas: Array<string>) {
    this.sendEmail(this.tasks);
  }

  sendEmail(tasks: Array<string>) {
    // ... implementación de envío de email
  }
}
```

La forma de conectarlo todo sería algo así:

```ts
// Creamos una instancia de Tasks para guardar nuestros datos.
const tasks = new Tasks();
/**
 * Creamos una instancia de TasksUI 
 * conectada a la instancia de Tareas
 */
const TasksUI = new TasksUI(tasks);
/**
 * Creamos una instancia de CounterUI 
 * conectada a la instancia de Tareas
 */
const counterUI = new CounterUI(tasks);
/**
 * Creamos una instancia de EmailNotifier 
 * conectada a la instancia de Tareas
 */
const emailNotifier = new EmailNotifier(tasks);
```

De esta forma hemos desacoplado el código de la lista de tareas `Tasks` de los comportamientos concretos que queremos que ocurran cuando se añada una tarea. 


Este código es bastante verboso y repetitivo, y crear observadores y conectarlos a los sujetos es una tarea que se repite constantemente en el desarrollo web. Por este motivo, la mayoría de frameworks modernos de desarrollo web implementan este patrón de forma transparente para el desarrollador. Por ejemplo, React conecta mágicamente los componentes con el estado utilizando el hook `useState`. Esta función nos devuelve un array con dos elementos: el estado y una función que se encarga de actualizar el estado. Cada vez que la función `setTareas` se ejecuta, React notifica a los componentes que dependen del estado y los re-renderiza automáticamente.

```tsx
function TaskListReact() {
  /**
   * El hook useState conecta mágicamente el componente TaskListReact con el
   * estado (tasks) de forma que cada vez que se modifique el estado
   * utilizando la función setTasks, el componente se re-renderiza.
   */
  const [tasks, setTasks] = useState([
    "comprar leche",
    "comprar pan",
    "comprar huevos",
  ]);

  return (
    <div>
      <h1> Todo list </h1>
      <ul>
        {tasks.map((task) => (
          <li key={task}>{task}</li>
        ))}
      </ul>
      <p> Hay {tasks.length} tareas </p>
    </div>
  );
}
```

Otros frameworks como [Vue siguen una aproximación diferente para conseguir la reactividad](https://vuejs.org/guide/extras/reactivity-in-depth.html#how-reactivity-works-in-vue). En el caso concreto de Vue se implementa un [patrón llamado Proxy](https://refactoring.guru/design-patterns/proxy) que se encarga de notificar a los componentes que dependen del estado cuando este cambia.


## MVC & MVVM

Una circustancia que damos por supuesta cuando desarrollamos aplicaciones web es que los datos deben estar desacoplados de la interfaz gráfica. Sin embargo ¿por qué es esto así? ¿Por qué no podemos simplemente escribir código que actualice el DOM directamente y tener datos y vista centralizados en el mismo lugar? Volvamos al ejemplo de la lista de tareas:

```html
<h1>Todo list</h1>
<ul id="tasks">
  <li class="task">comprar leche</li>
  <li class="task">comprar pan</li>
  <li class="task">comprar huevos</li>
</ul>
<p id="counter">Hay 3 tareas</p>
```

En este ejemplo vamos a utilizar únicamente Typescript (sin frameworks) y vamos a almacenar los datos directamente en el DOM en lugar de tener una variable `tasks`. Con estos requisitos, imaginemos la función `addTask` que se encargaría de añadir una tarea al DOM y de actualizar el contador:

```ts
function addTask(task: string) {
  // Obtenemos el elemento ul del DOM
  const ul = document.getElementById("tasks");
  // Creamos un elemento li
  const li = document.createElement("li");
  // Le añadimos el texto de la tarea
  li.innerText = task;
  // Le añadimos la clase tarea al elemento li
  li.classList.add("task");
  // Añadimos el elemento li al elemento ul
  ul.appendChild(li);
  // Obtenemos el elemento contador del DOM
  const counter = document.getElementById("counter");
  // Obtenemos la longitud de la lista de tareas /!\
  const taskLength = ul.children.length;
  // Actualizamos el contador
  counter.innerText = `Hay ${taskLength} tareas`;
}
```

De este código, nos quedaremos con las dos últimas instrucciones: para actualizar el contador, en lugar de obtener el número de tareas de un array de javascript, simplemente contamos el número de elementos `li` que hay dentro del elemento `ul`. Es decir, estamos utilizando el DOM como fuente de datos. Quizá se vea más claro si añadimos un atributo `isCompleted` a cada tarea que indique si la tarea está completada o no. Con la aproximación tradicional donde el objeto tareas está separado de la interfaz gráfica, el array `tasks` podría ser algo así:

```ts
const tasks = [
  { name: "comprar leche", isCompleted: false },
  { name: "comprar pan", isCompleted: false },
  { name: "comprar huevos", isCompleted: true },
];
```

Este objeto es un array de javascript puro, que no sabe nada de la interfaz gráfica. Y por lo tanto nos hace falta una función que se encargue de transformar este objeto en HTML válido:

```ts
// Aqui viven los datos.
const tasks = [];

/**
 * La función add task recibe una tarea y se encarga de añadirla al modelo
 * y de volver a pintar la vista.
 */
function addTask(task: { name: string; isCompleted: boolean }) {
  // Añade una tarea al array de tareas
  tasks.push(task);
  // por simplicidad llamamos a la función render
  render(tasks);
}

/**
 * La función render se encarga de pintar la vista a partir de los datos dados.
 */
function render(tasks: Array<{ name: string; isCompleted: boolean }>) {
  const ul = document.getElementById("tasks");
  ul.innerHTML = "";
  // Por cada tarea del modelo, creamos un elemento li y lo añadimos al DOM
  tasks.forEach((task) => {
    const li = document.createElement("li");
    li.innerText = tarea.name;
    li.classList.add("task");
    if (task.isCompleted) {
      li.classList.add("task--completed");
    }
    ul.appendChild(li);
  });
  // Finalmente actualizamos el contador
  const counter = document.getElementById("counter");
  // La fuente de datos es el modelo
  counter.innerText = `Hay ${tareas.length} tareas`;
}
```

Por ejemplo esta funcion `render` que recibe como parámetro un array de tareas (modelo) y generaría el HTML correspondiente (vista):

```html
<ul id="tasks">
  <li class="task">comprar leche</li>
  <li class="task">comprar pan</li>
  <li class="task task--completed">comprar huevos</li>
</ul>
<p id="counter">Hay 3 tareas</p>
```

Ahora veamos el mismo código pero utilizando el DOM como fuente de datos:

```ts
// No tenemos ningún modelo.

/**
 * La propia función addTask se encarga de añadir directamente la tarea al DOM.
 */
function addTask(task: { name: string; isCompleted: boolean }) {
  const ul = document.getElementById("tasks");
  const li = document.createElement("li");
  li.innerText = task.name;
  li.classList.add("task");
  if (task.isCompleted) {
    li.classList.add("task--completed");
  }
  ul.appendChild(li);
  const counter = document.getElementById("counter");
  counter.innerText = `Hay ${ul.children.length} tareas`;
}
```

Esta aproximación funciona y quizá incluso desde un punto de vista de rendimiento sea la óptima, sin embargo, aunque a priori puede parecer la más sencilla, la experiencia acumulada en la época de [JQuery](https://es.wikipedia.org/wiki/JQuery) parece indicar que mezclar vista y datos a la larga se convierte en un código tremendamente difícil de mantener.

¿Que pasaría si queremos añadir un contador de tareas completadas?

Si tenemos datos y vista separados, simplemente tendríamos que añadir una función que cuente el número de tareas completadas y que actualice el contador:

```ts
function countCompletedTasks(tasks: Array<{ name: string; isCompleted: boolean }>) {
  return tasks.filter((task) => task.isCompleted).length;
}
```

En la versión donde los datos viven en el DOM esta función es más complicada, ya que tiene que acceder a los elementos del DOM y contar el número de elementos que tengan la clase `task--completed`:

```ts
function countCompletedTasks() {
  const ul = document.getElementById("tasks");
  const completedTasks = ul.querySelectorAll(".task--completed");
  return completedTasks.length;
}
```

Aunque en este ejemplo concreto la diferencia parece pequeña, en aplicaciones más complejas, el impacto de no tener una separación clara entre las responsabilidades puede ser enorme. 
Para algo tan simple como contar cuántas tareas se han completado, estamos mezclando el código que se encarga de la presentación (la vista) y los detalles de cómo están estructurados 
los elementos HTML (con sus clases CSS) con la lógica que debería gestionar el estado de la aplicación.

Imagina que necesitas añadir un botón para eliminar una tarea. Tendrías que escribir el código que borra el elemento del DOM, además de actualizar el contador de tareas completadas manualmente. Luego, si decides añadir otro botón que elimina varias tareas a la vez, tendrías que recordar volver a escribir todo el código que actualiza el contador. Cada nueva funcionalidad haría que el código sea más difícil de mantener y razonar, porque todo estaría disperso y no habría un lugar centralizado (una "fuente de verdad") donde puedas ver cómo deberían gestionarse los datos de la aplicación.

Para solucionar estos problemas, la industria del software adoptó el patrón de diseño **MVC** (Modelo-Vista-Controlador), que prácticamente se ha convertido en un estándar en muchas aplicaciones web. MVC divide una aplicación en tres componentes principales:

- **Modelo**: Es responsable de los datos y la lógica de negocio.
- **Vista**: Se encarga de presentar esos datos al usuario.
- **Controlador**: Actúa como intermediario entre la vista y el modelo, procesando las entradas del usuario y actualizando tanto el modelo como la vista.

Esto permite que cada parte tenga una responsabilidad clara. Por ejemplo, si quieres agregar un botón para eliminar una tarea, el controlador es el encargado de recibir el evento de clic, actualizar el modelo (eliminando la tarea) y luego notificar a la vista para que se actualice automáticamente. Así, la lógica de contar las tareas completadas está en el modelo, y no tienes que duplicar el código cada vez que agregas un nuevo botón o funcionalidad.

Un ejemplo concreto de cómo esto resuelve problemas: Si antes tenías que escribir código repetido para actualizar el contador en varios lugares de la aplicación, ahora solo tendrías que actualizar el modelo de tareas en un solo lugar. La vista se ajustaría automáticamente según los cambios en el modelo. Esto hace que el código sea más fácil de mantener, entender y extender.

Frameworks modernos como [Angular](https://docs.angularjs.org/api/ng/directive/ngController#overview), [Vue](https://012.vuejs.org/guide/#Introduction) o React utilizan **variaciones** de MVC como [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel).

La principal diferencia entre **MVC (Model-View-Controller)** y **MVVM (Model-View-ViewModel)** está en cómo se manejan las responsabilidades entre los componentes, especialmente en la relación entre la vista y el modelo.

### **MVC (Model-View-Controller)**

- **Modelo (Model):** Representa los datos y la lógica de negocio. Gestiona el acceso a los datos, las reglas de negocio, y puede emitir eventos cuando cambian los datos.
- **Vista (View):** Es la parte de la aplicación que muestra los datos al usuario. Generalmente es responsable de la interfaz gráfica y está "vinculada" al modelo para mostrar los datos.
- **Controlador (Controller):** Actúa como intermediario entre la vista y el modelo. Responde a las interacciones del usuario, actualiza el modelo, y decide qué parte de la vista mostrar.

**En MVC**, el controlador tiene un papel clave. Maneja las entradas del usuario (como clics o teclados), actualiza el modelo, y luego selecciona la vista correcta que debería actualizarse. Es decir, hay un flujo donde el controlador hace el trabajo de coordinar entre la vista y el modelo.

### **MVVM (Model-View-ViewModel)**

- **Modelo (Model):** Igual que en MVC, representa los datos y la lógica de negocio.
- **Vista (View):** Igual que en MVC, es la interfaz de usuario. Sin embargo, en MVVM, la vista no se comunica directamente con el modelo, sino que interactúa con el ViewModel.
- **ViewModel (VM):** Es un intermediario entre el modelo y la vista. El ViewModel contiene la lógica de presentación (cómo los datos del modelo deben ser transformados o mostrados en la vista). También expone los datos del modelo en un formato adecuado para la vista. En MVVM, la vista está "enlazada" directamente al ViewModel, lo que significa que cuando los datos en el ViewModel cambian, la vista se actualiza automáticamente.

```tsx
function TodoList() {
  const { tasks, handleTaskAddClick } = useTodoList();

  return (
    <div>
      <h1>Todo list</h1>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>{task.name}</li>
        ))}
      </ul>
      <p>Hay {tasks.length} tareas</p>
      <button onClick={handleTaskAddClick}>Añadir tarea</button>
    </div>
  );
}
```

En este ejemplo en React, podemos considerar como VM el hook `useTodoList` y el modelo el hook de estado `useState` que se encargará de exponer los datos del modelo a la vista y de notificar al modelo cuando algún evento ocurra en la vista como consecuecia de la interacción del usuario.

```ts
export function useTodoList() {
  /**
   * En este caso el modelo es simplemente un state de react.
   * Podrían ser datos obtenidos del servidor.
   */
  const [tasks, setTasks] = useState([]);

  /**
   * Podría exponer un handler para añadir tareas.
   */
  function handleTaskAddClick() {
    setTasks([...tasks, {name: 'new task'}]);
  }

  /**
   * El viewModel expone los datos del modelo a la vista
   */
  return {
    tasks,
    handleTaskAddClick,
  };
}
```

El VM también ofrece funciones que se encargan de actualizar el modelo cuando la vista emita eventos como consecuencia de la interacción del usuario. En este caso la función `handleTaskAddClick` se encarga de añadir una tarea al modelo cuando el usuario añada una tarea. *(Nota: en el ejemplo se omite toda esta parte por simpliciadad)*

## Patrón repositorio

El [Patrón Repositorio](https://martinfowler.com/eaaCatalog/repository.html) es un patrón de diseño estructural utilizado en la programación para abstraer **la lógica que maneja el acceso a los datos del resto de la aplicación**. En el contexto de la arquitectura frontend, este patrón es una pequeña capa que actúa como un intermediario entre la lógica de la aplicación y la comunicación con el servidor.

### Objetivos Principales:

1. **Abstracción de la Fuente de Datos**: Encapsula la lógica de acceso a los datos, separándola de la lógica de negocio de la aplicación frontend.
2. **Desacoplamiento**: Reduce la dependencia directa del frontend sobre la fuente de datos específica (como APIs de servidor), facilitando la mantenibilidad y escalabilidad.
3. **Consistencia**: Provee un mecanismo centralizado para manejar operaciones de datos, asegurando una forma consistente de acceso y manipulación de los mismos.

En última instancia el patrón repositorio se reduce a exponer una serie de funciones para realizar operaciones sobre los datos. Por lo general estas funciones estarán agrupadas en un archivo con el nombre del recurso `<nombre-del-recurso>.repository.ts` dentro de una carpeta `repositories`.

Imaginemos que tenemos una aplicación en Typescript para gestionar una lista de tareas en el servidor. Nuestro objeto de dominio en la aplicación es la tarea `ITodo` que tendrá los siguientes campos:

```ts
interface ITodo {
  id: string;
  title: string;
  description: string;
  completedAt: Date;
}
```

Nuestro repositorio será un archivo typescript `todo.repository.ts` con una serie de funciones que permiten realizar operaciones con los todos, por ejemplo:

```ts
// todo.repository.ts

interface IListArgs {
  from?: Date;
  completedTo?: Date;
}

export function list(args: IListArgs): Promise<Array<ITodo>> {
  // Implementación concreta
}

export function markAsCompleted(id: string): Promise<void> {
  // Implementación concreta
}

export function create(args: ITodo): Promise<ITodo> {
  // ...
}

export default { list, markAsCompleted, create }
```

En el ejemplo vemos dos operaciones: `list` que permite obtener una lista de tareas dado un criterio de búsqueda y `markAsCompleted` que permite marcar una tarea como completada dado su `id`.

De esta forma, la comunicación con el servior estará abstraida en nuestra aplicación y esta únicamente tiene que conocer la interfaz del repositorio formada por los nombres, argumentos y valores de retorno de los métodos. Pero no tiene que conocer los detalles de implementación del servidor que podría ser una API REST, GraphQL o cambiar los nombres de los campos.

Por lo general es buena idea tener un [default export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export) que agrupe todas las funciones en un único namespace. Esto es bueno por dos razones: legibilidad y *testabilidad*.

En cuanto a legibilidad, me resulta más sencillo esto: 


```ts
import todoRepository from '@/repositories/todo.repository.ts';
import userRepository from '@/repositories/user.repository.ts';

const todos = await todoRepository.list();
const users = await userRepository.list();
```

Que esto:

```ts
import { listTodos } from '@/repositories/todo.repository.ts';
// El nombre de la funcion no indica claramente el recurso.
import { list } from '@/repositories/user.repository.ts';

const todos = await listTodos();
const users = await list(); 
```

Además, es mucho mas sencillo [añadir test dobles en el namespace por defecto](https://vitest.dev/api/vi.html#vi-spyon) que en [funciones exportadas de forma independiente](https://vitest.dev/api/vi.html#vi-mock).

```ts
import todoRepository from '@/repositories/todo.repository.ts';

/**
 * En un entorno de pruebas podemos hacer que el repositorio
 * devuelva datos controlados de forma sencilla.
 */
spyOn(todoRepository, 'list').mockResolveValue([]);
```

```ts
.mock('@/repositories/todo.repository.ts', async (importOriginal) => {
  const mod = await importOriginal<typeof import('@/repositories/todo.repository.ts')>()
  return {
    ...mod,
    // replace some exports
    list: vi.fn().mockResolveValue([]);
  }
})
```


## Patrón singleton

El Patrón Singleton es un concepto fundamental en el mundo del desarrollo de software, especialmente extendido en la programación orientada a objetos. Su idea central es bastante sencilla: asegurar que una clase tenga solo una única instancia y proporcionar un punto de acceso global a esa instancia. En esencia, es como tener un recurso exclusivo que todos en una aplicación pueden compartir, pero que no se duplica ni se crea nuevamente.

¿Por qué es importante esto? Imagina que estás construyendo un sistema complejo, como un sitio web grande o una aplicación. En este sistema, hay ciertos componentes, como una configuración global, una conexión a una base de datos o un manejador de logs, que realmente solo necesitas crear una vez. Tener múltiples instancias de estos componentes podría ser innecesario. Aquí es donde el Singleton se vuelve valioso: garantiza que solo exista una instancia de un componente, accesible desde cualquier parte de la aplicación.

El Singleton logra esto controlando el proceso de creación de objetos. En lugar de permitir que el código cliente genere nuevas instancias cada vez que lo necesita, el Singleton restringe la creación de objetos a una sola ocasión. Esto se realiza típicamente mediante una función especial dentro de la clase que devuelve la instancia única. Si la instancia no existe, la función la crea; si ya existe, simplemente la devuelve. De esta manera, independientemente de cuántas veces se solicite el recurso, siempre se recibe la misma instancia.

Aunque el Patrón Singleton tiene sus raíces en los lenguajes orientados a objetos, como Java o C++, su aplicación en TypeScript, un lenguaje más moderno y adaptado a los paradigmas de la programación web, presenta una simplicidad notable. TypeScript, siendo un superconjunto de JavaScript, ofrece un enfoque diferente y más flexible para implementar patrones de diseño, incluyendo el Singleton.

En los lenguajes orientados a objetos tradicionales, implementar el Patrón Singleton implica crear una clase con un constructor privado y un método estático que maneja la creación y el acceso a la única instancia de la clase. Este enfoque garantiza que no se puedan crear múltiples instancias, manteniendo el control centralizado sobre el acceso a la instancia única.

Sin embargo, en TypeScript, el concepto de Singleton se simplifica debido a cómo el lenguaje maneja los módulos. Cada archivo en TypeScript es tratado como un módulo y se evalúa una sola vez, lo que significa que cualquier variable o instancia exportada desde un módulo es, por defecto, una instancia única. Esta característica del sistema de módulos de TypeScript reduce la necesidad de la estructura de clase tradicional para implementar un Singleton.

Un ejemplo típico donde tener una instancia única es una buena idea es en el cliente de una API. En muchas aplicaciones frontend es común hacer llamadas al servidor reutilizando una serie de cabeceras autenticación, content type:

```ts
function listTodos(token: string) {
  fetch('https://example.com/api/todos', {
    method: 'GET', 
    headers: {
        'Content-Type': 'application/json', 
        'Authorization': `Bearer ${token}`,
        'Other-Header': 'header-value'
    }
  })
  .then(response => response.json()) 
  .then(data => {
      console.log(data); 
  })
  .catch(error => {
      console.error('Error:', error);
  });
}

function getTodo(id: string, token: string) {
  fetch(`https://example.com/api/todos/${id}`, {
    method: 'GET', 
    headers: {
        'Content-Type': 'application/json', 
        'Authorization': `Bearer ${token}`,
        'Other-Header': 'header-value'
    }
  })
  .then(response => response.json()) 
  .then(data => {
      console.log(data); 
  })
  .catch(error => {
      console.error('Error:', error);
  });
}
```

En lugar de en cada petición tener que añadir todas las cabeceras (y en especial la de autenticación), parece una buena idea tener un objeto `client` donde de alguna forma guardemos todos estos datos para no tener que reescribirlos de cada vez:

```ts
const state = {
  token: ''
}

export const client = function(url, options) {
  return fetch(url, {
    ...options,
    headers: {
        'Content-Type': 'application/json', 
        'Authorization': `Bearer ${state.token}`,
        'Other-Header': 'header-value'
        ...options.headers,
    }
  })
  .then(response => response.json()) 
}

export function initClient(token: string) {
  state.token = token;
}
```

De esta forma en nuestra aplicación simplemente tendremos que importar el cliente, inicializarlo con los datos necesarios:

```ts
initClient('dummy_token');
```
y a continuación utilizarlo:

```ts
import { client } from '@/api-client';

function listTodos() {
  client('https://example.com/api/todos', { method: 'GET'})
  .then(data => {
      console.log(data); 
  })
  .catch(error => {
      console.error('Error:', error);
  });
}

function getTodo(id: string) {
  client(`https://example.com/api/todos/${id}`, { method: 'GET'})
  .then(data => {
      console.log(data); 
  })
  .catch(error => {
      console.error('Error:', error);
  });
}
```

De esta forma client abstrae a todos los repositorios de la lógica relacionada con los headers o la autenticación. De hecho, si el token caduca, simplemente tenemos que manejar su renovación en un único lugar y al tratarse de una única instancia, todos los repositorios estarán actualizados.

## Patrón CQRS

**CQRS** (Command Query Responsibility Segregation) es un patrón que propone separar los modelos que gestionan las operaciones de lectura y escritura en una aplicación. Este concepto, introducido por Greg Young y popularizado por autores como [Martin Fowler](https://martinfowler.com/bliki/CQRS.html), sugiere que es más eficiente usar un modelo diferente para actualizar información (comandos) que para leerla (consultas).
Aunque esto puede añadir complejidad, en ciertos casos esta separación puede simplificar el desarrollo y mejorar la escalabilidad.

En lugar de tratar las operaciones de lectura y escritura como si fueran lo mismo, **CQRS propone crear dos modelos separados**:

- **El modelo de comandos**, que se encarga de manejar las operaciones de actualización o mutaciones.
- **El modelo de consultas**, que se utiliza para recuperar los datos y mostrarlos en la interfaz.

### CQRS en el Contexto de React con Tanstack Query

Una librería llamada [Tanstack Query](https://tanstack.com/query/latest) ha cogido mucha popularidad recientemente y tiene una similitud importante con el patrón CQRS.

Tanstack query propone dos tipos de operaciones:

- **Queries**: Se utilizan para obtener y mostrar datos. Estos son read-only y se pueden configurar para ser reactivos, es decir, que la vista se actualice automáticamente cuando los datos cambien.
- **Mutations**: Se utilizan para realizar cambios en los datos. A través de `useMutation`, puedes definir funciones específicas para actualizar, crear o eliminar información, manteniendo la lógica de mutación claramente separada de la lógica de consulta.

Al implementar CQRS con Tanstack Query, estás aprovechando un modelo en el que las operaciones de lectura y escritura están claramente segregadas, lo que sigue el patrón CQRS.

### Ejemplo: Aplicación de Tareas con CQRS usando Tanstack Query

Imaginemos una aplicación de tareas en la que los usuarios pueden marcar tareas como completadas o eliminarlas. Aquí es donde Tanstack Query brilla al permitirnos manejar estas responsabilidades de manera separada:

**Consultas (Queries):**
  
Usamos `useQuery` para obtener todas las tareas y mostrarlas en la interfaz:
   
```jsx
const { data: tasks } = useQuery({ queryKey: 'tasks', queryFn: fetchTasks });


return tasks.map(task => (
  <div key={task.id}>
    <span>{task.title}</span>
    <button onClick={() => completeTask(task.id)}>Complete</button>
  </div>
));
```

**Comandos (Mutations):**
   
Cuando el usuario marca una tarea como completada, utilizamos `useMutation` para realizar la mutación correspondiente:

```jsx
const mutation = useMutation(completeTask, {
  onSuccess: () => {
    queryClient.invalidateQueries({
    queryKey: ['tasks']
  }); // Refresca la lista de tareas.
  }
});

const completeTask = (taskId) => {
  mutation.mutate(taskId);
};
```

En este caso, el **comando** es la mutación que se encarga de actualizar el estado de la tarea (completada o eliminada), y la **consulta** se encarga de mostrar las tareas actualizadas en la interfaz, desacoplando ambas operaciones de manera clara.
Además, como veremos en capitulos posteriores, Tanstack Query bien utilizado tiene una serie de ventajas significativas a tener en cuenta al diseñar una app.


## Conclusiónes

En este capítulo hemos visto una definición de "patrón de diseño" y hemos enlazado a varias webs que explican los patrones clásicos. 
Aunque podría ser interesante hablar de más patrones en este texto, nos hemos limitado a estudiar los patrones que mas relevancia tienen en el contexto del frontend: 
El patrón observador, MVC y su variación MVVM, el patron repositorio, el patron singleton y el patron CQRS.

En capítulos posteriores dedicaremos algo de tiempo a explicar como utilizar estos patrones de forma efectiva en una aplicación web moderna. 

Por último invito al lector a [profundizar en los patrones de diseño](https://www.oreilly.com/library/view/head-first-design/9781492077992/) pero advirtiendo que cuando tienes un martillo nuevo todos los problemas parecen clavos. 
Los patrones de diseño son una herramienta más y **deben intentar utilizarse únicamente cuando sea necesario y no por el simple hecho de utilizarlos.**
