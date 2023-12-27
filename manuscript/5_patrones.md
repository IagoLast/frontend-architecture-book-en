# Patrones

Los patrones de diseño son soluciones a problemas comunes que surgen en el desarrollo de software. Se describen como un conjunto de soluciones a problemas de diseño que se han probado y se sabe que funcionan. Los patrones de diseño se pueden utilizar para mejorar la calidad del software, haciéndolo más fácil de entender, más fácil de mantener y más fácil de escalar.

Los patrones de diseño son simplemente un catálogo de soluciones probadas a problemas comunes. No son una solución mágica que se pueda aplicar a cualquier problema y pretenden:

- Ofrecer a los programadores herramientas con las que enfrentarse a problemas conocidos.
- Evitar que los programadores tengan que reinventar la rueda cada vez que se enfrentan a un problema ya resuelto.
- Establecer un lenguaje común entre los programadores para que puedan comunicarse de forma más eficiente.
- Estandarizar en la medida de lo posible el diseño de software.
- Facilitar el aprendizaje de nuevos programadores.


## Patrones clásicos

En 1994 un grupo de 4 autores conocidos en inglés como *gang of four* (GoF) publicaron un libro titulado [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) en el que describían los 23 patrones de diseño originales. En un principio pense en dedicar parte de este libro a comentar todos estos patrones, sin embargo hay tanta información de calidad en internet que no creo que valga la pena repetirlo aqui.

Existen webs como [refactoring.guru](https://refactoring.guru/design-patterns) o [sourcemaking](https://sourcemaking.com/design_patterns) son una fuente de información gratuita y de calidad sobre diferentes patrones de diseño. En este texto nos vamos a limitar a mencionar sin entrar en detalle algunos patrones que resultan relevantes en el contexto del desarrollo web.

### Patrón Observador

De todos los patrones clásicos mencionados anteriormente, el patrón observador es uno en el que creo que vale la pena detenerse. Digo esto porque casi todos los frameworks de desarrollo web modernos utilizan este patrón de una forma u otra.

Desde la [aparición de los primeros frameworks de frontend como Backbone.js](https://www.builder.io/blog/history-of-reactivity) casi todos los frameworks han seguido una aproximación similar: Separar los datos de la interfaz gráfica y hacer que de alguna forma la UI se actualice automáticamente cuando los datos cambian.

El típico ejemplo es una lista de tareas. Tenemos una variable `tareas` en javascript que contiene un array de strings que de alguna forma se muestran en la interfaz gráfica. Si añadimos un elemento al array, la interfaz gráfica se actualiza automáticamente.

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

Uno de los retos del frontend es conectar los datos con la interfaz gráfica. ¿Cómo podemos hacer para que la interfaz gráfica se actualice automáticamente cuando los datos cambian? En este caso ¿Cómo podríamos hacer para que la lista de tareas se actualice automáticamente cuando añadimos un elemento al array?

El patrón observador es un patrón de comportamiento que da una solución elegante a este problema. El objetivo fundamental del patrón observador es defnir una dependencia entre objetos de forma que cuando un objeto cambie su estado, todos los objetos que dependen de él sean notificados y actualicen su estado automáticamente.

El patrón observador define dos entidades, los `sujetos` y los `observadores`. Los sujetos son los objetos que cambian su estado y los observadores son los objetos que dependen de los sujetos y que deben ser notificados cuando el estado de los sujetos cambia. Esta interacción se conoce en ocasiones como `publicar-suscribir` o pubsub.

Implementar un patrón observador no es una tarea trivial y tenemos que hacernos muchas preguntas antes. Vamos a seguir con el ejemplo anterior sin utilizar ningún tipo de framework. Supongamos el siguiente HTML:

```html
<h1>Todo list</h1>

<ul id="tareas">
  <li>comprar leche</li>
  <li>comprar pan</li>
  <li>comprar huevos</li>
</ul>

<p id="contador">Hay 3 tareas</p>
```

Una forma primitiva de sincronizar el estado de la lista de tareas (vista) con el array de tareas (vista) sería crear una función `addTask` que cada vez que se añada un elemento en el array llame explícitamente a una función `renderizarTareas` y a una función `renderizarContador` que actualice la interfaz gráfica.

```ts
const tareas = ["comprar leche", "comprar pan", "comprar huevos"];

function addTask(name: string) {
  tareas.push(name);
  renderizarTareas();
  renderizarContador();
}

function renderizarTareas() {
  const ul = document.getElementById("tareas");
  ul.innerHTML = "";
  tareas.forEach((tarea) => {
    const li = document.createElement("li");
    li.innerText = tarea;
    ul.appendChild(li);
  });
}

function renderizarContador() {
  const contador = document.getElementById("contador");
  contador.innerText = `Hay ${tareas.length} tareas`;
}
```

Sin embargo esta aproximación tiene varios problemas. Si alguien actualiza la lista de tareas directamente en el array, la interfaz gráfica no se actualizará. Además, si queremos añadir más funcionalidad como por ejemplo un botón para borrar una tarea, tendremos que añadir más código que actualice la interfaz gráfica.

Para solucionar el primer problema podríamos encapsular el objeto array de alguna forma que impida que se modifique directamente el array. Por ejemplo podríamos crear una clase `Tareas` que tenga un método `add` que añada una tarea al array y que llame a las funciones `renderizarTareas` y `renderizarContador`:

```ts
class Tareas {
  // Tareas es privado y solo se puede acceder a él a través de la función add
  private tareas: string[] = [];

  add(name: string) {
    this.tareas.push(name);
    renderizarTareas();
    renderizarContador();
  }
}
```

El problema ahora es que el sujeto (la clase `Tareas`) está acoplado a los observadores (las funciones `renderizarTareas` y `renderizarContador`). Si en la interfaz gráfica queremos añadir nuevos componentes de UI que dependan de la lista de tareas, tendremos que modificar la clase `Tareas` para que llame a las nuevas funciones y esto es una mala idea.

Una posible solución es que la lista de tareas tenga una lista de "observadores" que expongan una función `notify` que se llame cada vez que se añada una tarea. De esta forma la clase `Tareas` no tiene que saber nada de los observadores, se genera una abstracción a traves de una interfaz que únicamente expone la función `notify`.

De esta forma lo único que tienen que hacer los observadores es implementar la función `notify` registrarse en la lista de observadores de la lista de tareas.

```ts
interface Observador {
  notify(tareas: Array<string>): void;
}

interface Sujeto {
  register(observador: Observador): void;
}

class Tareas implements Sujeto {
  private tareas: string[] = [];
  private observadores: Observador[] = [];

  add(name: string) {
    this.tareas.push(name);
    this.observadores.forEach((observador) => {
      observador.notify(tareas);
    });
  }

  register(observador: Observador) {
    this.observadores.push(observador);
  }
}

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

Como podemos ver, el patrón observador es una forma elegante de conectar los datos con la interfaz gráfica sin embargo la cantidad de código que hay que escribir para conseguir un comportamiento relativamente sencillo es bastante grande. Esto contrasta con la forma en la que funcionan los frameworks modernos. Por ejemplo React y sus hooks permiten hacer lo mismo con menos código:

```tsx
function ListaDeTareas() {
  /**
   * El hook useState conecta el componente ListaDeTareas con el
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

### Patrón Proxy

Siguiendo con el ejemplo anterior, podría ser útil modificar el objeto array de tareas para que automáticamente notificase a los "obsevadores" cada vez que se llame a la función `push` del propio array.

Esta es [la aproximación que siguen otros frameworks como Vue](https://vuejs.org/guide/extras/reactivity-in-depth.html#how-reactivity-works-in-vue) que formalmente puede definirse como patrón Proxy. El patrón proxy es un patrón de diseño estructural que permite crear un objeto que actúa como sustituto de otro objeto. El objetivo del patrón proxy es controlar el acceso al objeto original, permitiendo realizar operaciones adicionales cuando se accede al objeto original por ejemplo modificar el DOM.

### Conclusión

Lo importante de este apartado es entender que uno de los valores que nos aportan los frameworks es la facilidad para actualizar la vista automáicamente cuando los datos cambian y que para conseguir esto los frameworks seguramente utilizarán variaciones sobre patrones que tienen más de 20 años de antiguedad.

## MVC

Otra circustancia que damos por supuesta cuando desarrollamos aplicaciones web es que los datos deben estar desacoplados de la interfaz gráfica. sin embargo ¿Por qué es esto así? ¿Por qué no podemos simplemente escribir código que actualice el DOM directamente y tener datos y vista centralizados en el mismo lugar?

Volvamos al ejemplo de la lista de tareas.

```html
<h1>Todo list</h1>
<ul id="tareas">
  <li class="tarea">comprar leche</li>
  <li class="tarea">comprar pan</li>
  <li class="tarea">comprar huevos</li>
</ul>
<p id="contador">Hay 3 tareas</p>
```

Esta vez vamos a utilizar únicamente typescript (sin frameworks) y vamos a almacenar los datos directamente en el DOM.

```ts
function addTask(task: string) {
  const ul = document.getElementById("tareas");
  const li = document.createElement("li");
  li.innerText = task;
  li.classList.add("tarea");
  ul.appendChild(li);
  const contador = document.getElementById("contador");
  contador.innerText = `Hay ${ul.children.length} tareas`;
}
```

La diferencia fundamental entre esta función `addTask` y las vistas anteriormente es que en esta ocasión no tenemos ningún objeto javascript que contenga la lista de tareas (modelo) si no que los datos están directamente en el DOM.

Quizá se vea más claro si añadimos un atributo `isCompleted` a cada tarea que indique si la tarea está completada o no.

Con la aproximación tradicional donde el objeto tareas está separado de la interfaz gráfica, el objeto tareas podría ser algo así:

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
  // Notifica a los observadores que se ha añadido una tarea
  // En este caso llamamos directamente a la función render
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
  tareas.forEach((tarea) => {
    const li = document.createElement("li");
    li.innerText = tarea.name;
    li.classList.add("tarea");
    if (tarea.isCompleted) {
      li.classList.add("tarea--completada");
    }
    ul.appendChild(li);
  });
  const contador = document.getElementById("contador");
  contador.innerText = `Hay ${ul.children.length} tareas`;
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

Por otro lado, la aproximación donde los datos están directamente en el DOM sería algo así:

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

Por ejemplo, si queremos añadir un botón para borrar una tarea, tendremos que añadir un event listener al botón que borre la tarea del DOM y que actualice el contador. Si luego queremos añadir un botón para eliminar tareas, tendríamos que acordarnos de volver a escribir el código que se encarga de actualizar el contador y así con cada nueva funcionalidad.

Llegados a un punto, se vuelve tremendamente complicado razonar sobre el código porque no existe una "fuente de la verdad" a donde podamos acudir para saber como se debería comportar la aplicación.

Como solución a estos problemas, la industria del software ha adoptado y prácticamente ha estandarizado que las aplicaciones web sigan el patrón MVC o alguna de sus variaciones.

MVC es un patrón de diseño de software que separa la interfaz de usuario (UI) de la lógica de negocios definiendo tres componentes principales:

- **Modelo**: representa los datos de la aplicación.
- **Vista:** muestra los datos al usuario.
- **Controlador:** maneja las entradas del usuario y actualiza el modelo y la vista.

El modelo suele ser una variable en memoria que representa los datos de la aplicación. Los datos del modelo pueden ser de cualquier tipo y podemos hacer uso del poder de Typescript para definir tipos complejos.

La vista es la parte de la aplicación que muestra los datos al usuario. En el contexto de las apliaciones web la vista es el código HTML que se muestra en el navegador web del usuario.

El controlador es el pegamento que conecta el modelo con la vista. El controlador es el encargado de actualizar el modelo cuando el usuario interactúa con la vista y de actualizar la vista cuando el modelo cambia.

Siendo formales, frameworks como Angular.js Vue o React utilizan [una variación del MVC conocida como MVVM (Model-View-ViewModel)](https://www.guru99.com/mvc-vs-mvvm.html) que se adapta mejor a las aplicaciones web.

A diferencia del MVC, en el MVVM el modelo no sabe nada de la vista consiguiendo un esquema parecido al definido por las arquiecturas limpias.

En el caso concrto de react podemos ver la vista como un componente puro

```tsx
function TodoList() {
  const { tasks } = useTodoList();
  return;
  <div>
    <h1>Todo list</h1>
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>{task.name}</li>
      ))}
    </ul>
    <p>Hay {tasks.length} tareas</p>
  </div>;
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

El VM también ofrece funciones que se encargan de actualizar el modelo cuando la vista emita eventos como consecuencia de la interacción del usuario. En este caso la función `handleTaskAdd` se encarga de añadir una tarea al modelo cuando el usuario añada una tarea. _(Nota: en el ejemplo se omite toda esta parte por simpliciadad)_

## Conclusiónes

En este capítulo hemos visto una definición de "patrón de diseño" y hemos enlazado a varias webs que explican los patrones clásicos. De todos los patrones clásicos nos hemos interesado en dos en concreto: el patrón observador y el patrón proxy.

Estos patrones son interesantes porque son la base de los frameworks modernos de desarrollo web para conectar modelo (datos) con vista (interfaz gráfica).

También hemos visto el patrón MVC y su variación MVVM, utilizados en todas las apliaciones web modernas para desacoplar la vista de los datos. En capítulos posteriores dedicaremos tiempo a profundizar en cómo se debe gestionar el estado de una aplicación web moderna.
