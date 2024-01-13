# Patrones

Los patrones de diseño son soluciones a problemas comunes que surgen en el desarrollo de software. Se describen como un conjunto de soluciones a problemas de diseño que se han probado y se sabe que funcionan. Los patrones de diseño se pueden utilizar para mejorar la calidad del software, haciéndolo más fácil de entender, más fácil de mantener y más fácil de escalar. Los patrones de diseño son simplemente un catálogo de soluciones probadas a problemas comunes. No son una solución mágica que se pueda aplicar a cualquier problema y pretenden:

- Ofrecer a los programadores herramientas con las que enfrentarse a problemas conocidos.
- Evitar que los programadores tengan que reinventar la rueda cada vez que se enfrentan a un problema ya resuelto.
- Establecer un lenguaje común entre los programadores para que puedan comunicarse de forma más eficiente.
- Estandarizar en la medida de lo posible el diseño de software.
- Facilitar el aprendizaje de nuevos programadores.


En 1994 un grupo de 4 autores conocidos en inglés como *gang of four* (GoF) publicaron un libro titulado [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) en el que describían los 23 patrones de diseño originales. En un principio pense en dedicar parte de este libro a comentar todos estos patrones, sin embargo hay tanta información de calidad en internet que no creo que valga la pena repetirlo aqui.

Webs como [refactoring.guru](https://refactoring.guru/design-patterns) o [sourcemaking](https://sourcemaking.com/design_patterns) son una fuente de información gratuita y de calidad sobre diferentes patrones de diseño por lo que en este texto nos vamos a limitar a algunos patrones que resultan relevantes en el contexto del desarrollo web.

## Patrón Observador

De todos los patrones clásicos mencionados anteriormente, el patrón observador es uno en el que creo que vale la pena detenerse. Por una parte porque hacer que la interfaz de usuario *(UI)* reacciones correctamente a cambios es [uno de los problemas históricos del desarrollo frontend](https://www.builder.io/blog/history-of-reactivity), y por otro porque ilustra perfectamente la aplicacion de los principios de diseño vistos anteriormente.

Para hablar sobre este patrón utilizaremos el típico ejemplo es una lista de tareas. Una aplicación que permite ver y añadir tareas a una lista de tareas.

Simplificando, podemos imaginarnos que tenemos una variable `tareas` que contiene un array de strings que de alguna forma se mostrarán en la interfaz gráfica. Ademas si añadimos un elemento al array, la interfaz gráfica debería actualizarse automáticamente *reaccionando* a estos cambios.

```ts
// DATOS
const tareas = ["comprar leche", "comprar pan", "comprar huevos"];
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

<ul id="tareas">
  <li>comprar leche</li>
  <li>comprar pan</li>
  <li>comprar huevos</li>
</ul>
```

Una forma primitiva de sincronizar el estado de la lista de tareas (vista) con el array de tareas (vista) sería creando una función `addTask` que cada vez que se ejecuta, añaade un elemento al array y vuelve a renderizar la lista de tareas. Por ejemplo:

```ts
const tareas = ["comprar leche", "comprar pan", "comprar huevos"];

function addTask(name: string) {
  tareas.push(name);
  renderizarTareas();
}

/**
 * Por simplicidad esta función borra la lista 
 * y la vuelve a crear desde cero añaadiendo todos los elementos.
 */
function renderizarTareas() {
  const ul = document.getElementById("tareas");
  ul.innerHTML = "";
  tareas.forEach((tarea) => {
    const li = document.createElement("li");
    li.innerText = tarea;
    ul.appendChild(li);
  });
}
```

Sin embargo esta aproximación tiene varios problemas. Si alguien actualiza la lista de tareas directamente en el array, la interfaz gráfica no se actualizará. (la única forma es llamandoa `addTask`) Además, si queremos añadir más funcionalidad como por ejemplo un contador que muestre el número de tareas, tendremos que modificar la función `addTask` para que actualice el contador.

```html
<h1>Todo list</h1>

<ul id="tareas">
  <li>comprar leche</li>
  <li>comprar pan</li>
  <li>comprar huevos</li>
</ul>

<p id="contador">Hay 3 tareas</p>
```



Para solucionar el primer problema podríamos encapsular el objeto array de alguna forma que impida que se modifique directamente el array. Por ejemplo podríamos crear una clase `Tareas` que tenga un método `add` que añada una tarea al array y que llame a las funciones `renderizarTareas` y `renderizarContador`. 


La función `renderizarContador` se encarga de actualizar el contador. Simplemente accede a la longitud del array de tareas y lo muestra en el DOM:

```js
function renderizarContador() {
  const contador = document.getElementById("contador");
  contador.innerText = `Hay ${tareas.length} tareas`;
}
```

La clase `Tareas` encapsula el array de tareas y expone una función `add` que se encarga de añadir una tarea al array y de llamar a las funciones `renderizarTareas` y `renderizarContador`. También expone una propiedad `length` que devuelve la longitud del array de tareas:

```ts
class Tareas {
  private tareas: string[] = [];

  add(name: string) {
    this.tareas.push(name);
    renderizarTareas();
    renderizarContador();
  }

  get length() {
    return this.tareas.length;
  }
}
```

El problema ahora es que el método `add` de la clase `Tareas`) está acoplado a las funciones `renderizarTareas` y `renderizarContador`, es más, está acoplado a la interfaz gráfica de forma que por cada funcionalidad nueva que queramos añadir a la UI tendríamos que modificar la clase `Tareas` para que llame a las nuevas funciones. Esto es una clara violación del principio de Open/Closed visto anteriormente ya que el código no puede ser extendido (no podemos añadir nueva funcionalidad) sin modificar el código existente.

En un mundo ideal, queremos que la clase `Tareas` tenga una única responsabilidad: *mantener una lista de tareas actualizada* y queremos que el código esté desacoplado de la interfaz gráfica y de cualquier funcionalidad derivada de cambios en la lista.


El patrón observador nos permite solucionar este problema de forma elegante, desacoplando los sujetos de los observadores y preservando el principio de Open/Closed. Por un lado definiremos una interfaz `Observador` que define una función `notify` que se llamará cada vez que el sujeto cambie su estado. Por otro lado definiremos una interfaz `Sujeto` que define una función `register` que se encarga de añadir un observador a la lista de observadores. De esta forma, cada vez que el sujeto cambie su estado, llamará a la función `notify` de todos los observadores registrados.


```ts
interface Observador {
  notify(tareas: Array<string>): void;
}

interface Sujeto {
  register(observador: Observador): void;
}
```

La clase `Tareas` implementa la interfaz `Sujeto`. Esto quiere decir que expondrá una función `register` que se encargará de registrar un observador a una lista de observadores. Cada vez que se añada una tarea utilizando el método se llamará a la función `notify` de todos los observadores registrados. Esto permite desacoplar totalmente a la clase tareas de sus observadores. La clase tareas únicamente sabe que tendrá una lista de "observadores" que tienen un método notify y sabe que debe notificarlos cuando algo pase, pero no conoce la implementación concreta de estos observadores. Podríamos tener un observador que renderice la lista de tareas, otro que renderice un contador de tareas o incluso uno que envíe por correo electrónico la lista de tareas. Cualquiera de estos comportamientos es posible sin necesidad de cambiar el código. Por lo que decimos que está abierto a la extensión, se pueden añadir nuevas funcionalidades pero cerrado a la modificación, es decir, no es necesario modificar el código existente.

```ts
class Tareas implements Sujeto {
  private tareas: string[] = [];
  private observadores: Observador[] = [];

  add(name: string) {
    this.tareas.push(name);
    /**
     * Cada vez que se añade una tarea se llama a la función notify
     */
    this.observadores.forEach((observador) => {
      observador.notify(tareas);
    });
  }

  register(observador: Observador) {
    this.observadores.push(observador);
  }
}
```

Por otro lado tendremos nuestros observadores, que implementarán los comportamientos concretos que queremos que ocurran cuando se añada una tarea. Por ejemplo, podríamos tener una clase `TareasUI` que implementa la interfaz `Observador`. Esto quiere decir que tendrá una función `notify` que se llamará cada vez que se añada una tarea. En este caso, la función `notify` simplemente llamará a la función `render` que se encarga de renderizar la lista de tareas.


```ts
/**
 * El componente de UI se puede implementar con un objeto (clase)
 *
 * Este componente implementa la interfaz Observador. 
 * `notify` se llamará cada vez que se añada una tarea.
 */
class TareasUI implements Observador {
  /**
   * Cuando se crea una instancia de TareasUI se registra automáticamente
   */
  constructor(private tareas: Tareas) {
    this.tareas.register(this);
  }

  /**
   * Cuando se añade una tarea se llama a esta función
   */
  notify(tareas: Array<string>) {
    this.render(tareas);
  }

  /**
   * Renderiza la lista de tareas.
   * Borra la lista y la vuelve a crear desde cero.
   */
  render(tareas: Array<string>) {
    const ul = document.getElementById("tareas");
    ul.innerHTML = "";
    tareas.forEach((tarea) => {
      const li = document.createElement("li");
      li.innerText = tarea;
      ul.appendChild(li);
    });
  }
}
```

Si ahora queremos añadir un contador, simplemente tenemos que añadir un nuevo observador `CounterUI` que funcione de forma similar:

```ts
class CounterUI implements Observador {
  constructor(private tareas: Tareas) {
    this.tareas.register(this);
  }

  notify(tareas: Array<string>) {
    this.render(tareas);
  }

  render(tareas: Array<string>) {
    const contador = document.getElementById("contador");
    contador.innerText = `Hay ${tareas.length} tareas`;
  }
}
```

O incluso podríamos tener un observador que envíe un correo electrónico cada vez que se añada una tarea:

```ts
class EmailNotifier implements Observador {
  constructor(private tareas: Tareas) {
    this.tareas.register(this);
  }

  notify(tareas: Array<string>) {
    this.sendEmail(tareas);
  }

  sendEmail(tareas: Array<string>) {
    // ... implementación de envío de email
  }
}
```

La forma de conectarlo todo sería algo así:

```ts
// Creamos una instancia de Tareas
const tareas = new Tareas();
/**
 * Creamos una instancia de TareasUI 
 * conectada a la instancia de Tareas
 */
const tareasUI = new TareasUI(tareas);
/**
 * Creamos una instancia de CounterUI 
 * conectada a la instancia de Tareas
 */
const counterUI = new CounterUI(tareas);
/**
 * Creamos una instancia de EmailNotifier 
 * conectada a la instancia de Tareas
 */
const emailNotifier = new EmailNotifier(tareas);
```
De esta forma hemos desacoplado el código de la lista de tareas `Tareas` de los comportamientos concretos que queremos que ocurran cuando se añada una tarea. 


Este código es bastante verboso y repetitivo, y crear observadores y conectarlos a los sujetos es una tarea que se repite constantemente en el desarrollo web. Por este motivo, la mayoría de frameworks modernos de desarrollo web implementan este patrón de forma transparente para el desarrollador. Por ejemplo, React conecta mágicamente los componentes con el estado utilizando el hook `useState`. Esta función nos devuelve un array con dos elementos: el estado y una función que se encarga de actualizar el estado. Cada vez que la función `setTareas` se ejecuta, React notifica a los componentes que dependen del estado y los re-renderiza automáticamente.

```tsx
function ListaDeTareas() {
  /**
   * El hook useState conecta mágicamente el componente ListaDeTareas con el
   * estado (tareas) de forma que cada vez que se modifique el estado
   * utilizando la función setTareas, el componente se re-renderiza.
   */
  const [tareas, setTareas] = useState([
    "comprar leche",
    "comprar pan",
    "comprar huevos",
  ]);

  return (
    <div>
      <h1> Todo list </h1>
      <ul>
        {tareas.map((tarea) => (
          <li key={tarea}>{tarea}</li>
        ))}
      </ul>
      <p> Hay {tareas.length} tareas </p>
    </div>
  );
}
```

Otros frameworks como [Vue siguen una aproximación diferente para conseguir la reactividad](https://vuejs.org/guide/extras/reactivity-in-depth.html#how-reactivity-works-in-vue). En el caso concreto de Vue se implementa un [patrón llamado Proxy](https://refactoring.guru/design-patterns/proxy) que se encarga de notificar a los componentes que dependen del estado cuando este cambia.


## MVC

Una circustancia que damos por supuesta cuando desarrollamos aplicaciones web es que los datos deben estar desacoplados de la interfaz gráfica. sin embargo ¿Por qué es esto así? ¿Por qué no podemos simplemente escribir código que actualice el DOM directamente y tener datos y vista centralizados en el mismo lugar? Volvamos al ejemplo de la lista de tareas:

```html
<h1>Todo list</h1>
<ul id="tareas">
  <li class="tarea">comprar leche</li>
  <li class="tarea">comprar pan</li>
  <li class="tarea">comprar huevos</li>
</ul>
<p id="contador">Hay 3 tareas</p>
```

En este ejemplo vamos a utilizar únicamente Typescript (sin frameworks) y vamos a almacenar los datos directamente en el DOM en lugar de tener una variable `tareas`. Con estos requisitos, imaginemos la función `addTask` que se encargaría de añadir una tarea al DOM y de actualizar el contador:

```ts
function addTask(task: string) {
  // Obtenemos el elemento ul del DOM
  const ul = document.getElementById("tareas");
  // Creamos un elemento li
  const li = document.createElement("li");
  // Le añadimos el texto de la tarea
  li.innerText = task;
  // Le añadimos la clase tarea al elemento li
  li.classList.add("tarea");
  // Añadimos el elemento li al elemento ul
  ul.appendChild(li);
  // Obtenemos el elemento contador del DOM
  const contador = document.getElementById("contador");
  // Obtenemos la longitud de la lista de tareas /!\
  const taskLength = ul.children.length;
  // Actualizamos el contador
  contador.innerText = `Hay ${taskLength} tareas`;
}
```

De este código, nos quedaremos con las dos últimas instrucciones. Para actualizar el contador, en lugar de obtener el número de tareas de un array de javascript, simplemente contamos el número de elementos `li` que hay dentro del elemento `ul`. Es decir, estamos utilizando el DOM como fuente de datos. Quizá se vea más claro si añadimos un atributo `isCompleted` a cada tarea que indique si la tarea está completada o no. Con la aproximación tradicional donde el objeto tareas está separado de la interfaz gráfica, el array `tareas` podría ser algo así:

```ts
const tareas = [
  { name: "comprar leche", isCompleted: false },
  { name: "comprar pan", isCompleted: false },
  { name: "comprar huevos", isCompleted: true },
];
```

Este objeto es un array de javascript puro, que no sabe nada de la interfaz gráfica. Y por lo tanto nos hace falta una función que se encargue de transformar este objeto en HTML válido:

```ts
// Aqui viven los datos.
const tareas = [];

/**
 * La función add task recibe una tarea y se encarga de añadirla al modelo
 * y de volver a pintar la vista.
 */
function addTask(task: { name: string; isCompleted: boolean }) {
  // Añade una tarea al array de tareas
  tareas.push(task);
  // por simplicidad llamamos a la función render
  render(tareas);
}

/**
 * La función render se encarga de pintar la vista a partir de los datos dados.
 */
function render(
  tareasModel: Array<{ name: string; isCompleted: boolean }>
) {
  const ul = document.getElementById("tareas");
  ul.innerHTML = "";
  // Por cada tarea del modelo, creamos un elemento li y lo añadimos al DOM
  tareas.forEach((tarea) => {
    const li = document.createElement("li");
    li.innerText = tarea.name;
    li.classList.add("tarea");
    if (tarea.isCompleted) {
      li.classList.add("tarea--completada");
    }
    ul.appendChild(li);
  });
  // Finalmente actualizamos el contador
  const contador = document.getElementById("contador");
  // La fuente de datos es el modelo
  contador.innerText = `Hay ${tareas.length} tareas`;
}
```

Por ejemplo esta funcion `render` que recibe como parámetro un array de tareas (modelo) y generaría el HTML correspondiente (vista):

```html
<ul id="tareas">
  <li class="tarea">comprar leche</li>
  <li class="tarea">comprar pan</li>
  <li class="tarea tarea--completada">comprar huevos</li>
</ul>
<p id="contador">Hay 3 tareas</p>
```

Ahora veamos el mismo código pero utilizando el DOM como fuente de datos:

```ts
// No tenemos ningún modelo.

/**
 * La propia función addTask se encarga de añadir directamente la tarea al DOM.
 */
function addTask(task: { name: string; isCompleted: boolean }) {
  const ul = document.getElementById("tareas");
  const li = document.createElement("li");
  li.innerText = task.name;
  li.classList.add("tarea");
  if (task.isCompleted) {
    li.classList.add("tarea--completada");
  }
  ul.appendChild(li);
  const contador = document.getElementById("contador");
  contador.innerText = `Hay ${ul.children.length} tareas`;
}
```

Esta aproximación funciona y quiza incluso desde un punto de vista de rendimiento sea la óptima sin embargo aunque a priori puede parecer la más sencilla, la experiencia acumulada en la época de JQuery parece indicar que mezclar vista y datos a la larga se convierte en un código tremendamente difícil de mantener.

¿Que pasaría si queremos añadir un contador de tareas completadas?

Si tenemos datos y vista separados, simplemente tendríamos que añadir una función que cuente el número de tareas completadas y que actualice el contador:

```ts
function countCompletedTasks(tasks: Array<{ name: string; isCompleted: boolean }>) {
  return tasks.filter((task) => task.isCompleted).length;
}
```

En la versión donde los datos viven en el DOM esta función es más complicada, ya que tiene que acceder a los elementos del DOM y contar el número de elementos que tengan la clase `tarea--completada`:

```ts
function countCompletedTasks() {
  const ul = document.getElementById("tareas");
  const completedTasks = ul.querySelectorAll(".tarea--completada");
  return completedTasks.length;
}
```

Aunque en este ejemplo concreto la diferencia no es muy grande, en aplicaciones más complejas, la diferencia es abismal. Para conocer un dato tan sencillo como cuantas tareas se han marcado como completadas estamos acoplando los detalles de implementación de la vista y las clases de CSS con el código que se encarga de contar las tareas completadas.

¿Qué pasaria por ejemplo si queremos añadir un botón para borrar una tarea? Tendremos que añadir un event listener al botón que borre la tarea del DOM y que actualice el contador. Si luego queremos añadir un botón para eliminar tareas, tendríamos que acordarnos de volver a escribir el código que se encarga de actualizar el contador y así con cada nueva funcionalidad. Llegados a un punto, se vuelve tremendamente complicado razonar sobre el código porque no existe una "fuente de la verdad" a donde podamos acudir para saber como se debería comportar la aplicación.

Como solución a estos problemas, la industria del software ha adoptado y prácticamente ha estandarizado que las aplicaciones web sigan el patrón MVC o alguna de sus variaciones. MVC es un patrón de diseño de software que separa la interfaz de usuario (UI) de la lógica de negocio definiendo tres componentes principales:

- **Modelo**: Representa los datos de la aplicación.
- **Vista:** Muestra los datos al usuario.
- **Controlador:** Maneja las entradas del usuario y actualiza el modelo y la vista.

El modelo suele ser una variable en memoria que representa los datos de la aplicación. Los datos del modelo pueden ser de cualquier tipo y podemos hacer uso del poder de Typescript para definir tipos complejos. La vista es la parte de la aplicación que muestra los datos al usuario. En el contexto de las apliaciones web la vista es el código HTML que se muestra en el navegador web del usuario. El controlador es el pegamento que conecta el modelo con la vista. El controlador es el encargado de actualizar el modelo cuando el usuario interactúa con la vista y de actualizar la vista cuando el modelo cambia. Siendo formales, frameworks como Angular.js Vue o React utilizan [una variación del MVC conocida como MVVM (Model-View-ViewModel)](https://www.guru99.com/mvc-vs-mvvm.html) que se adapta mejor a las aplicaciones web porque a diferencia del MVC, en el MVVM el modelo no sabe nada de la vista consiguiendo un esquema parecido al definido por las arquiecturas limpias.

En el caso concrto de React podemos ver la vista como un componente puro:

```tsx
function TodoList() {
  const { tasks } = useTodoList();

  return (
    <div>
      <h1>Todo list</h1>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>{task.name}</li>
        ))}
      </ul>
      <p>Hay {tasks.length} tareas</p>
    </div>
  );
}
```

El VM será el hook `useTodoList` que se encargará de exponer los datos del modelo a la vista y de notificar al modelo cuando algún evento ocurra en la vista como consecuecia de la interacción del usuario.

```ts
export function useTodoList() {
  /**
   * En este caso el modelo es simplemente un state de react.
   * Podrían ser datos obtenidos del servidor.
   */
  const [tasks, setTasks] = useState([]);

  function handleTaskAdd(task: ITask) {
    setTasks([...tasks, task]);
  }

  /**
   * El viewModel expone los datos del modelo a la vista
   */
  return {
    tasks,
    handleTaskAdd,
  };
}
```

El VM también ofrece funciones que se encargan de actualizar el modelo cuando la vista emita eventos como consecuencia de la interacción del usuario. En este caso la función `handleTaskAdd` se encarga de añadir una tarea al modelo cuando el usuario añada una tarea. *(Nota: en el ejemplo se omite toda esta parte por simpliciadad)*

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

Nuestro repositorio será un archivo typescript `todo-repository.ts` con una serie de funciones que permiten realizar operaciones con los todos, por ejemplo:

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

En el ejemplo vemos dos operaciones `list` que permite obtener una lista de tareas dado un criterio de búsqueda y `markAsCompleted` que permite marcar una tarea como completada dado su `id`.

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

El Patrón Singleton es un concepto fundamental en el mundo del desarrollo de software, especialmente valorado en la programación orientada a objetos. Su idea central es bastante sencilla: asegurar que una clase tenga solo una única instancia y proporcionar un punto de acceso global a esa instancia. En esencia, es como tener un recurso exclusivo que todos en una aplicación pueden compartir, pero que no se duplica ni se crea nuevamente.

¿Por qué es importante esto? Imagina que estás construyendo un sistema complejo, como un sitio web grande o una aplicación. En este sistema, hay ciertos componentes, como una configuración global, una conexión a una base de datos o un manejador de logs, que realmente solo necesitas crear una vez. Tener múltiples instancias de estos componentes no solo es innecesario, sino que también puede causar problemas de consistencia y rendimiento. Aquí es donde el Singleton se vuelve valioso: garantiza que solo exista una instancia de un componente, accesible desde cualquier parte de la aplicación.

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

En lugar de en cada petición tener que añadir todas las cabeceras ( y en especial la de autenticación), parece una buena idea tener un objeto `client` donde de alguna forma guardemos todos estos datos para no tener que reescribirlos de cada vez:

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

De esta forma client abstrae al repositorio de todos de toda la lógica relacionada con los headers o la autenticación. De hecho, si el token caduca, simplemente tenemos que manejar su renovación en un único lugar y al tratarse de una única instancia, todos los repositorios estarán actualizados.

## Patrón CQRS

https://martinfowler.com/bliki/CQRS.html

## Conclusiónes

En este capítulo hemos visto una definición de "patrón de diseño" y hemos enlazado a varias webs que explican los patrones clásicos. Aunque podría ser interesante hablar de más patrones en este texto, nos hemos limitado a estudiar el patrón observador, viendo su relevancia en el mundo del frontend y su relación con los principios de diseño SOLID. También hemos visto el patrón MVC y su variación MVVM, utilizados en todas las apliaciones web modernas para desacoplar la vista de los datos. En capítulos posteriores dedicaremos tiempo a profundizar en cómo se debe gestionar el estado de una aplicación web moderna. Por último invito al lector a [profundizar en los patrones de diseño](https://www.oreilly.com/library/view/head-first-design/9781492077992/) pero advirtiendo que cuando tienes un martillo nuevo todos los problemas parecen clavos. Los patrones de diseño son una herramienta más y deben intentar utilizarse cuando sea necesario y no por el simple hecho de utilizarlos. 
