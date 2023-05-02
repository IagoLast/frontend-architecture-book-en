# Gestión de estado

La gestión del estado es uno de los problemas más grandes a los que se enfrentan los frontenders. No tener unas directrices claras al respecto puede llevar un proyecto al fracaso y hacer que las personas que trabajan en él se sientan frustradas y desmotivadas porque cada pequeña tarea se convierte en un problema gigante.

En este apartado veremos TODO

## Qué es el estado?`

¿Qué es el estado?

En el contexto de una aplicación web el estado se puede definir como _los valores de un conjunto de variables en un instante determinado_. Estos valores representan la situación exacta en el que se encuentra una aplicación en un momento concreto.

En última instancia podríamos considerar que todas estas variables no son más que valores binarios almacenados en computadoras. Como estos valores son difíciles de interpretar y de generar por las personas se hacen necesaras las llamadas _interfaces humano-máquina_ para facilitar esta interacción.

Por ejemplo, el dinero en nuestra cuenta bancaria será el valor concreto de una variable. Cuando una persona quiere conocer su saldo puede hacerlo por medio de diferentes interfaces. Podría llamar por teléfono al banco, podría tener un asistente de voz conectado a su cuenta, podría pedir que le enviasen un fax o podría verlo en la web del banco. En todos estos casos las interfaces tienen una función parecida, transformar ese valor binario que representa el saldo en una información que pueda ser interpretada por el usuario.

Por todo esto podemos concluir que una de las funciones del frontend es hacer de intermiediario y de traductor. El frontend es esa magia encargada de transformar un conjunto de valores de variables (estado, _S_) en una web con la que el usuario puede interactuar de forma sencilla _(UI)_.

$$
f(S) = UI
f(v_{1},v_{2}...v_{n}) = UI
$$

O expresado en lenguaje formal:

> El frontend es una función $$f$$ que toma como argumento un estado $$S$$, compuesto por un conjunto de variables $$v_{1},v_{2}...v_{n}$$ y devuelve una interfaz $$UI$$ con la que el usuario puede interactuar.

Un siguiente paso en esta reflexión es preguntarse ¿Qué son y de dónde vienen los valores de esas variables? ¿Cómo se generan? ¿Cómo se modifican? ¿Cómo se almacenan? ¿Cómo se recuperan?

Las variables son uno de los primeros conceptos que se abordan en cualquier curso de programación. Las variables no son mas que nombres que damos a los datos y que podemos clasificar de diferentes formas. En nuestro caso vamos a clasificarlas según su origen.

### Valores "hard-coded"

En primer lugar, tenemos los valores "hard-coded". Estos valores no son variables en el sentido tradicional de la palabra, ya que no cambian durante la ejecución del programa, pero sí los vemos desde el punto de vista del estado, a partir del cual una aplicación generará una interfaz gráfica. Dentro de los valores hard coded distinguimos las llamadas `contantes de dominio` y el propio código.

```tsx
const BASE_URL = process.env.BASE_URL || "https://api.example.com";

const MAXIMUM_ITEMS_PER_PAGE: number = 20;

const Hello1 = ({ name }: { name: string }) => (
  <div>Hola {name}!</div>
);

const Hello2 = ({ name }: { name: string }) => (
  <div>Bienvenido, {name}!</div>
);
```

#### Constantes de dominio

Las constantes de dominio son un tipo de variables que tienen valores constantes durante la ejecución del programa y que sólo pueden ser modificados por el programador.

Un ejemplo sería la URL de una API REST, o el máximo número de elementos que queremos solicitar en las peticiones. Cambios en los valores de estas variables dará como resultado una interfaz de usuario _UI_ diferente.

#### Código fuente

El propio código de una aplicación es una variable importante a tener en cuenta dentro de este estado y es además la variable que se modifica para corregir errores.

```tsx
const Hello1 = ({ name }: { name: string }) => (
  <div>Hola {name}!</div>
);

const Hello2 = ({ name }: { name: string }) => (
  <div>Bienvenido, {name}!</div>
);
```

En este ejemplo vemos dos componentes escritos en `tsx` cuyo comportamiento es similar.

--> La idea a comunicar es que el propio código que escribe el programador altera el resultado final (UI).

### Valores dinámicos

Al margen de los valores estáticos o `hard coded`, distinguimos las variables dinámicas, cuyo valor se conoce exclusivamente en tiempo de ejecución y no depende directamente del programador. Dentro de este grupo podemos distinguir:

#### Variables de sistema

Incluyen todas aquellos valores que dependen del sistema en el que se ejecute el programa. Por ejemplo el idioma del sistema, la fecha y hora, la versión del navegador y del sistema operativo, o el tamaño de pantalla. Dentro de este grupo incluimos a todas aquellas variables presentes en el navegador como `cookies` o `localStorage`

#### Variables de servidor

Se refiere a todas las variables que generalmente se almacenan en una base de datos y se transfieren dinámicamente al cliente utilizando tecnologías como REST, GraphQL, RPC, WebSockets o Server-Sent Events.

#### Variables de usuario

Son los valores que el usuario introduce en la aplicación, como texto en formularios, opciones de selección, interacciones con elementos de la interfaz de usuario, entre otros.

### Por qué analizar el estado ?

LLegados a este punto es probable que el lector se este preguntando a donde nos lleva este ejercicio tan teórico.

Como se ha mencionado, la tarea del frontend es transformar un estado en una interfaz de usuario _(UI)_. Por lo tanto, verificar el comportamiento de un frontend es tan "simple" como comprobar que, dado un estado _S_ formado por un conjunto de variables _{v1,v2,v3...vn}_ el resultado _(UI)_ es el esperado.

```
frontend(app, estado) = interfaz
```

La tarea del programador es modificar una pequeña parte de este estado, llamado estado estático (código o app), para que el resultado final sea el esperado. Si lo pensamos, cada programa, cada estado dinámico y cada interfaz gráfica pueden representarse como números enteros. Todos ellos estarán almacenados en la memoria del ordenador en algún momento, y por lo tanto, todos ellos pueden representarse con un conjunto arbitrario de unos y ceros, y por lo tanto, con un número.

Sabiendo esto, podríamos decir que una de las tareas del programador es encontrar la función App que dado cualquier estado dinámico {S_d} genere la interfaz de usuario adecuada.

```
App(Sd) = UI
```

Para demostrar que el software es correcto y que funciona perfectamente en todos los casos podríamos aplicar la fuerza bruta y comprobar que para cada posible estado dinámico (Sd), la interfaz obtenida (UI) es la esperada. El problema es que el número de valores posibles de Sd es infinito por lo que tenemos que aplicar toda nuestra inteligencia para tomar atajos y reducirlo. Es aquí donde entran en juego las principales ideas de este texto. Tenemos que encontrar el subconjunto de variables relevantes del estado que afectan a la UI y comprobar que para todos los casos el programase comporta de la forma esperada. Veámoslo con un ejemplo.

Tenemos que escribir un programa que imprima un encabezado con el texto "SEGURO" si el navegador usa HTTPS y "INSEGURO" en cualquier otro caso.

```ts
function App1() {
  const protocol = window.location.protocol;
  if (protocol === "https") {
    return <h1>SEGURO</h1>;
  }
  return <h1>INSEGURO</h1>;
}
```

¿Influye la zona horaria en este programa? ¿Influye el lenguaje? ¿El tamaño de pantalla? Todo esto son variables que el programa contiene en su estado en el momento de su ejecución. Sin embargo, a poco que razonemos concluiremos que podemos ignorarlas sin problema. Podemos abstraernos de ellas y considerar que la única variable que nos importa en este programa es `la url del navegador`.

Siguiendo este razonamiento podríamos preguntarnos. ¿Qué posibles valores puede tener una url? ¿Cómo se va a comportar el programa en cada uno de esos casos? ¿Tiene sentido que probemos todas las infinitas urls que se pueden construir o es suficiente con que probemos dos casos representativos?

En este caso, asumiendo que window.location está siempre definido, nos basta probar dos casos en los que el protocolo es o `https` o `http`.

```
v1 (url) | UI
https://www.google.com | <h1>SEGURO</h1>
http://www.google.com | <h1>INSEGUROv</h1>
```

Podríamos realizar más pruebas modificando todas las variables de estado que se nos ocurran; sin embargo, resulta evidente que esas variables no van a afectar al resultado y que esas pruebas serían una pérdida de tiempo.

**Una de las tareas fundamentales de la arquitectura de software es hacer explícito que variables de estado afectan a un determinado comportamiento**. El programador debe poder abstraerse de cuantas más variables mejor para poder razonar sobre cada funcionalidad de forma aislada. Esta es una de las razones detrás de todos los principios y patrones estudiados en diseño de software.

Cuando hablamos de abstracción o encapsulación hablamos de reducir el número de variables que tenemos en cuenta a la hora de realizar una tarea, cuando hablamos de cohesión hablamos de "poner encima de la mesa" todas esas variables y cuando hablamos de acoplamiento hablamos de la necesidad de conocer variables de otras partes de la aplicación.

Imaginemos una app que depende de 3 variables: a, b y c y que por simplicidad esas 3 variables pueden expresarse en forma binaria.

App(a,b,c) = UI

```
a | b | c | UI

0 | 0 | 0 | 0
0 | 0 | 1 | 1
0 | 1 | 0 | 1
0 | 1 | 1 | 1

1 | 0 | 0 | 0
1 | 0 | 1 | 1
1 | 1 | 0 | 1
1 | 1 | 1 | 1
```

En este ejemplo, la variable "a" no influye en el resultado, por lo que podemos ignorarla (abstraernos de ella) o, lo que es lo mismo, crear una pieza "App(b,c)" que encapsule ese comportamiento.

### Entonces ¿Qué es el estado de una aplicación?

Podríamos definir el estado de una aplicación web como la información que se mantiene y se actualiza durante la interacción del usuario con la aplicación que representa datos como la configuración de la aplicación, las preferencias del usuario, el progreso de una tarea o los resultados de una búsqueda. En definitiva, _el estado representa el conjunto de variables y datos que determinan la forma en que la aplicación se comporta y se muestra al usuario en un momento dado._

La url en la que nos encontramos es parte del estado, el texto introducido en un campo es parte del estado, el idioma o el propio usuario que está navegando son parte del estado. En resumen, todo lo que se muestra en la pantalla es parte del estado.

Podemos por tanto decir que la misión del frontend es transformar ese estado en HTML y CSS para representar la aplicación de forma que el usuario final pueda interactuar con ella de forma intuitiva y agradable. Podemos hacer un ejercicio teórico y representar la aplicación como una función que recibe el estado y devuelve la interfaz de usuario (UI) que se muestra en la pantalla.

```

f(S) = UI

```

Pensándolo bien, quizá este ejercicio no sea tan teórico, quizá si le damos una vuelta nos damos cuenta de que esto es en cierta forma [lo que hace React](https://react.dev/reference/react-dom/client/createRoot#createroot), transformar un estado implícito o explícito en una UI.

En última instancia las apliacciónes de react tienen un archivo `index` que se encarga de renderizar la aplicación (App) en el DOM.

```ts
// index.tsx
import { createRoot } from "react-dom/client";
import App from "./App";

const domNode = document.getElementById("root");
const root = createRoot(domNode);
root.render(<App />);
```

Y esta `App` es una función que dado un estado devuelve una UI.

```ts
function App() {
  const [state, setState] = useState(...);
  ...
  return < />
}
```

En problema es que el estado de esta aplicación no es explícito y razonar sobre el comportamiento de la app ante todas las combinaciones posibles del estado es un problema totalmente inabarcable si no disponemos de la ayuda de una buena arquitectura.

## _One way data flow_

Nota: Aunque este texto se centra en React. Los mismos principios aplican a los principales frameworks de aplicaciones SPA frontend.

- https://vuejs.org/guide/components/props.html#one-way-data-flow
- https://angular.io/guide/glossary#unidirectional-data-flow

Un concepto que combiene tener claro cuando hablamos de aplicaciones frontend es el llamado _flujo de datos unidireccional_, también conocido como _"One-way data flow"_. Es una técnica comúnmente utilizada en programación reactiva funcional que implica que los datos tienen un solo camino para ser transferidos a otras partes de la aplicación. En esencia, esto significa que los **componentes hijos no pueden actualizar los datos que provienen del componente padre. Los componentes hijos únicamente pueden notificar al componente padre que se ha producido un evento y que el componente padre debe actualizar el estado.**

El flujo de datos unidireccional es un principio fundamental que se encuentra en muchos de los grandes frameworks modernos, como React y Angular2 o VueJS. En React, los datos que provienen de un componente padre se llaman "props".

React por diseño no soporta el enlace de datos bidireccional, es decir, los hijos no pueden actualizar el estado del padre, para asegurar una arquitectura predecible en cuanto al flujo de datos.

En cambio, en React, el flujo de datos se da de la siguiente manera:

- El componente padre mantiene un estado y lo comparte entre sus diferentes hijos. También inyecta a los hijos _"callbacks"_, funciones que los hijos pueden ejecutar cuando ocurren determinados eventos.
- Los componentes hijos pueden ejecutar las funciones que les inyectó el padre.
- Cuando se ejecuta una función, el componente padre actualiza su estado.
- React detecta que el estado ha cambiado y actualiza los componentes hijos con el nuevo estado.
- Los componentes hijos reciben el nuevo estado y se actualizan.

### ¿Por qué es importante el flujo de datos unidireccional?

A grandes rasgos podemos decir que la gran ventaja de este enfoque es su predictibilidad. Dado un fragmento de estado que ha sido modificado es trivial identificar el componente que lo ha modificado y los componentes que se verán afectados por ese cambio.

## Ejemplo: TODO list

Para entender bien estos conceptos vamos a ver el típico ejemplo de una lista de tareas pendientes _(todo list en inglés)_. Este ejemplo contiene los siguientes componentes:

- `App`:
- `Item`: Cada una de las tareas
- `List`: Un componente intermedio cuya función es renderizar la lista de tareas.
- `Form`: Componente que se encarga de recolectar los datos de la nueva tarea escritos por el usuario.

### React

> TODO: Añadir código, explicar ejemplo y enlazar al repositorio

```tsx
function App() {
  const [state, setState] = useState<Array<string>>([]);

  function handleAddItem(item: string) {
    setState([...state, item]);
  }

  return (
    <main>
      <List items={state} onAddItem={handleAddItem} />
    </main>
  );
}
```

```tsx
interface IListProps {
  items: Array<string>;
  onAddItem: (item: string) => void;
}

function List(props: IListProps) {
  return (
    <div>
      {items.map((item) => (
        <Item key={item} item={item} />
      ))}
    </div>
  );
}
```

```tsx
interface IItemProps {
  text: string;
}

function Item(props: IItemProps) {
  return (
    <li>
      <p>{props.text}</p>
    </li>
  );
}
```

### Vue

En el caso de vue tendríamos lo siguiente:

```vue
<!-- App.vue -->
<script setup lang="ts">
import { ref } from "vue";
import TodoList from "./components/TodoList.vue";
import TodoForm from "./components/TodoForm.vue";

const items = ref<Array<String>>([]);

function handleAddTodo(todo: string) {
  items.value.push(todo);
}
</script>

<template>
  <main>
    <h1>Task list</h1>
    <TodoForm @add-todo="handleAddTodo" />
    <TodoList :items="items" />
  </main>
</template>

<style scoped>
main {
  padding: 32px;
  border: 1px solid #ccc;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  max-width: 480px;
  margin: auto;
}
</style>
```

Un componente padre `App.vue` que gestiona el estado (la lista de tareas). La lista de tareas se modela como [una variable reactiva](https://vuejs.org/api/reactivity-core.html#ref) `items`.

De forma similar a React, Vue añade un observador en este tipo de variables "reactivas" de forma que detecta cambios y automáticamete re-renderiza los componentes que depende de su valor.

En el caso de la `App` la lista de tareas `items` se pasa como atributo al componente `TodoList`.

Como Vue también tiene un flujo de datos unidireccional, el único componente que puede mutar el estado es el padre `App`. Por eso al componente <TodoForm> se le inyecta un callback _(una función que se ejecutará cuando algo suceda)_ que será ejecutada cuando el usuario añada una nueva tarea.

Es importante resaltar como Vue obliga a crear estas interfaces entre componentes. La lista de tareas `<TodoList>` se abstrae totalmente de donde provienen los datos y cómo se añaden nuevas tareas. Y a su vez el formulario desconoce que hace la aplicación cuando se añade una nueva tarea y se limita a notificar que se ha añadido una nueva tarea.

```vue
<!-- TodoList.vue -->
<script setup lang="ts">
import { defineProps } from "vue";
import TodoItem from "./TodoItem.vue";

defineProps({
  items: {
    type: Object,
    required: true,
  },
});
</script>

<template>
  <ul>
    <TodoItem v-for="item in $props.items" :item="item" :key="item" />
  </ul>
</template>

<style scoped>
ul {
  list-style: none;
  padding: 0;
}
</style>
```

El componente lista `<TodoList>` recibe la lista de tareas como atributo `items`. Este atributo es de tipo `Array<string>` y es obligatorio.

Personalmente me gusta la forma que tiene Vue de obligar a definir los atributos (propiedades) de un componente. En este caso se define la interfaz del componente con `defineProps` y se le pasa un objeto con los atributos que acepta el componente.

En cuanto a funcionalidad, la responsabilidad de la lista de tareas consiste simplemente en renderizar la lista de tareas y pasar cada tarea a un componente `<TodoItem>`.

```vue
<!-- TodoItem.vue -->
<script setup lang="ts">
defineProps({
  item: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <li>
    <p>{{ $props.item }}</p>
  </li>
</template>
```

Por último tenemos el componente `TodoItem` que recibe una tarea como atributo `item` y la renderiza.

```vue
<!-- TodoForm.vue -->
<script setup lang="ts">
import { ref } from "vue";

defineEmits(["addTodo"]);
const todo = ref("");
</script>

<template>
  <form @submit.prevent="$emit('addTodo', todo)">
    <input placeholder="Write a task" type="text" v-model="todo" />
    <button type="submit">Add</button>
  </form>
</template>

<style scoped>
input {
  font-size: 16px;
  border-radius: 0;
  border: none;
  border-bottom: 1px solid #ccc;
}

button {
  font-size: 16px;
  background: #db2668;
  color: white;
  border: 1px solid #db2668;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
}
</style>
```

En cuanto al formulario vemos que tiene un estado interno `todo` que es una variable reactiva conectada al input de forma que cuando el usuario escribe en el input, el valor de la variable `todo` se actualiza automáticamente.

Sin embargo en lugar de exponer este valor, el formulario emite un evento `addTodo` cuando el usuario pulsa el botón de añadir tarea. El evento `addTodo` se emite con el valor de la variable `todo` como argumento.

Vemos que de esta forma el formulario no tiene que saber nada de la lista de tareas, simplemente notifica que se ha añadido una nueva tarea hacia el exterior.

## ¿Dónde se almacena el estado de una aplicación?

Recordemos, el estado es el conjunto de valores de las diferentes variables que forman parte de nuestra aplicación y una de las funciones del _frontend_ es transformar todas esas variables en un en una interfaz con la que el usuario pueda interactuar.

Podemos clasificar estas variables en variables estáticas, si su valor se conoce en tiempo de compilación, y variables dinámicas, si su valor se conoce en tiempo de ejecución. Y a su vez podemos clasificar estas últimas en variables de sstema, de servidor y de usuario.

Otra consideración que hay que tener presente al analizar las variables que forman el estado es de si se trata de variables de _“solo lectura”_ o si se trata de variables de de lectura y escritura.

Esto es importante porque en el caso de las variables de solo lectura, no necesitamos notificar al framework de que se ha producido un cambio en su valor pero en el caso de las variables de lectura y escritura sí que necesitamos notificar al framework de que se ha producido un cambio en su valor para que pueda re-renderizar los componentes afectados.

Vamos a ilustrar todas estas situaciones mediante una aplicación de ejemplo:

### Ejemplo 0: Variables de solo lectura

Vamos a imaginar una aplicación tan simple que su único objetivo es mostrar al usuario la hora en la que la propia aplicación se ha renderizado.

En React tendríamos algo cómo esto:

```tsx
// Creamos una función App que representa nuestra aplicación
export default function App() {
  /**
   * El estado de nuestra aplicación está formado por la fecha y el idioma (locale) del navegador
   */
  const date = new Date();
  const locale = navigator.language;
  /**
   * La lógica de negocio de nuestra aplicación consiste en formatear la fecha en el idioma del navegador
   */
  const formatter = new Intl.DateTimeFormat(locale, {
    weekday: "long",
    month: "long",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  });

  /**
   * Por último la inferfaz, donde simplemente
   * renderizamos la fecha formateada en un elemento <pre>
   */
  return (
    <main>
      <section>
        <pre>
          <time dateTime={date.toISOString()}>
            {formatter.format(date)}
          </time>
        </pre>
      </section>
    </main>
  );
}
```

Analizando en profundidad esta aplicación podemos ver que el estado está formado por dos variables dinámicas de sistema, `date` y `locale` que son de sólo lectura.

Al ser variables de sólo lectura no necesitamos notificar al framework de que se han producido cambios en su valor, por lo que para almacenarlas es suficiente con utilizar dos constantes.

### Ejemplo 1: Variables de lectura y escritura

Ahora vamos a modificar la aplicación añadiendo un formulario que permita al usuario elegir el idioma en el que se muestra la fecha.
Por defecto se utilizará el idioma del navegador pero el usuario podrá cambiarlo y la aplicación debe reaccionar (re-renderizarse) cuando estos cambios se produzcan.

```tsx
import { useState } from "react";

export default function App() {
  /**
   * Tenemos una variable state donde
   * guardamos el estado de la aplicación.
   */
  const [state, setState] = useState({
    date: new Date(),
    locale: navigator.language,
  });

  /**
   * El formateador no cambia.
   */
  const formatter = new Intl.DateTimeFormat(state.locale, {
    weekday: "long",
    month: "long",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  });

  /**
   * Añadimos un event-handler para cuando el usuario cambia el locale.
   */
  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    // @ts-ignore - TS doesn't know about `elements`
    const locale = e.target.elements.locale.value;
    setState({ ...state, locale });
  }

  return (
    <>
      <aside>
        <form onSubmit={handleSubmit}>
          <label htmlFor="locale">Locale</label>
          <input
            type="text"
            id="locale"
            name="locale"
            defaultValue={state.locale}
          />
          <button type="submit">Update</button>
        </form>
      </aside>

      <main>
        <pre>
          <time dateTime={state.date.toISOString()}>
            {formatter.format(state.date)}
          </time>
        </pre>
      </main>
    </>
  );
}
```

Aunque este cambio parece pequeño, podemos estudiar en profundidad varios temas muy interesantes. En primer lugar podemos ver cómo funciona la reactividad en React, y como las llamadas a `setState` provocan que el framework vuelva a renderizar los componentes afectados.

En este caso se ejecuta la función `setState` cuando el usuario envía el formulario. Lo que dispara la funcion `handleSubmit` que a su vez llama a `setState` con un nuevo valor para la variable `locale`.

Sin embargo en este ejemplo esta sucediendo algo muy interesante. El valor del input `locale` **no se está guardando en el estado**. En cambio el valor del input `locale` se está guardando implicitamente en el DOM.

Podemos recuperarlo cuando el usuario envía el formulario mediante `e.target.elements.locale.value` pero no tenemos una variable de estado que esté sincronizada con su valor, como si sucedería en el caso de la fecha. Esto es lo que comunmente se conoce como ["componentes no controlados"](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components).

Aunque no existe una definición formal, podemos decir que los componentes controlados son aquellos cuyo estado esta representado mediante atributos o propiedades, mientras que los componentes no controlados mantienen un estado interno que no esta visible desde fuera y que por lo tanto no se puede modificar.

En nuestro ejemplo, el input para seleccionar un idioma es un componente no controlado, porque su valor no se guarda en el estado de la aplicación, sino que se guarda en el DOM y sólo se recupera cuando el usuario envía el formulario.

Más de uno sentirá la tentación de convertir el input en un componente controlado y guardar su valor en el estado de la aplicación en la variable `locale`. Sin embargo en este caso esto no es una buena porque al guardar el locale en el estado damos lugar a que la aplicación se intente re-renderizar cada vez que el usuario escribe un caracter en el input.

Ya de por si esto podría provocar problemas de rendimiento pero un problema mucho más grave es que si por ejemplo el usuario escribe `ger` la aplicación intentará formatear la fecha en el locale `g` en el locale `ge` que no son locales válidos y provocarán un error.

```tsx
import { useState } from "react";

export default function App() {
  /**
   * Tenemos una variable state donde
   * guardamos el estado de la aplicación.
   */
  const [state, setState] = useState({
    date: new Date(),
    locale: navigator.language,
  });

  /**
   * Si `state.locale` no es válido dará un error!
   */
  const formatter = new Intl.DateTimeFormat(state.locale, {
    weekday: "long",
    month: "long",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  });

  /**
   * Añadimos un event-handler para cuando el usuario cambia el locale.
   */
  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const locale = e.target.value;
    // Al actualizar el estado la aplicación se vuelve a renderizar y dará un error si el locale no es válido.
    setState({ ...state, locale });
  }

  return (
    <>
      <aside>
        <label htmlFor="locale">Locale</label>
        <input
          type="text"
          id="locale"
          name="locale"
          value={state.locale}
          onChange={handleInputChange}
        />
      </aside>

      <main>
        <pre>
          <time dateTime={state.date.toISOString()}>
            {formatter.format(state.date)}
          </time>
        </pre>
      </main>
    </>
  );
}
```

Para arreglar esto podríamos modificar el estado añadiendo dos variables: Una para representar el contenido del input y otra para representar el locale que se está mostrando.

```tsx
import { useState } from "react";

export default function App() {
  const [state, setState] = useState({
    date: new Date(),
    locale: navigator.language,
    input: "", // Añadimos la variable input
  });

  const formatter = new Intl.DateTimeFormat(state.locale, {
    weekday: "long",
    month: "long",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  });

  /**
   * Añadimos un event-handler para cuando el usuario cambia el locale.
   */
  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const input = e.target.value;
    // Al actualizar el estado la aplicación se vuelve a renderizar y dará un error si el locale no es válido.
    setState({ ...state, input });
  }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault(); // Evitamos que la página se recargue
    // Actualizamos el locale con el nuevo valor del input
    setState({ ...state, locale: state.input });
  }

  return (
    <>
      <aside>
        <form onSubmit={handleSubmit}>
          <label htmlFor="input">Locale</label>
          <input
            type="text"
            id="input"
            name="input"
            value={state.input}
            onChange={handleInputChange}
          />
          <button type="submit">Go</button>
        </form>
      </aside>

      <main>
        <pre>
          <time dateTime={state.date.toISOString()}>
            {formatter.format(state.date)}
          </time>
        </pre>
      </main>
    </>
  );
}
```

### Ejemplo 2: Flotando el estado

Seguimos iterando con nuestro código de ejemplo. En esta ocasión vamos a intentar dividir el código en varios _componentes_.

Un componente App padre y dos componentes hijos llamados _Sidebar_ y _MainContent_ respectivamente.

Empecemos por _MainContent_. El objetivo de este componente es, dado un locale y una fecha, pintar la fecha en la que se renderiza de forma correcta.

```
f(locale, fecha) = fecha_con_locale
```

```tsx
function MainContent(props: IProps) {
  const formatter = new Intl.DateTimeFormat(props.locale, {
    weekday: "long",
    month: "long",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  });

  return (
    <main>
      <pre>
        <time dateTime={props.date.toISOString()}>
          {formatter.format(props.date)}
        </time>
      </pre>
    </main>
  );
}
```

Por otra parte tenemos el componente `Aside`. ¿Cuál es su función? Podríamos decir que la función de este componente es recibir el input del usuario y emitir un evento cuando este elija un locale válido.

Por tanto este asíde desde fuera puede ser visto como un componente no controlado. Cómo una caja negra que nos va a enviar un evento cada vez que el usuario cambie el valor del locale.

```tsx
interface ISidebarProps {
  onLocaleChange: (locale: string) => void;
}

function Sidebar(props: ISidebarProps) {
  const [state, setState] = useState({
    input: "",
  });

  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const input = e.target.value;
    setState({ ...state, input });
  }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    props.onLocaleChange(state.input);
  }
  return (
    <aside>
      <form onSubmit={handleSubmit}>
        <label htmlFor="input">Locale</label>
        <input
          type="text"
          id="input"
          name="input"
          value={state.input}
          onChange={handleInputChange}
        />
        <button type="submit">Go</button>
      </form>
    </aside>
  );
}
```

Finalmente el componente padre `App` queda de la siguiente forma:

```tsx
export default function App() {
  const [state, setState] = useState({
    locale: navigator.language,
    date: new Date(),
  });

  function handleLocaleChange(locale: string) {
    setState({ ...state, locale });
  }

  return (
    <>
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent date={state.date} locale={state.locale} />
    </>
  );
}
```

Antes de continuar vamos a analizar algunos aspectos de la aplicación en este punto.

En primer lugar podemos ver que razonar y entender los componentes de forma independiente es trivial. Todos exponen una interfaz clara hacia el _exterior_ e indican a través de sus propiedades que parámetros esperan recibir.

- MainContent recibe una fecha y un locale.
- SideBar recibe un callback cada vez que el usuario cambie el locale.
- La app actua como "orquestador" y su responsabilidad es manejar los eventos que emite el sidebar enviando las propiedades adecuadas a los hijos correspondientes.

Podríamos eliminar el estado del Sidebar y moverlo a la app o podríamos añadir estado a MainContent para representar la fecha y el locale pero ¿tendría esto sentido?

En mi experiencia lo mejor es que los componentes hoja (componentes sin hijos) sean componentes de vista, sin estado ni hooks de ningún tipo, es decir cuyo contenido dependa exclusivamente de los valores de sus atributos.

En el caso de necesitar estado, por ejemplo en el sidebar para representar el texto contenido en el input, este debe de vivir lo más abajo posible del árbol de nodos. De esta forma conseguimos que el componente una abstracción y evitamos que los demás componentes tengan que conocer los detalles de implementación y se limiten a interactuar con una interfaz formada por los atributos/propiedades de ese componente.

De hecho, el lector observador se habrá percatado de que no es necesario que Sidebar tenga un estdo y que es suficiente con que ejecute el callback que se le inyecta como propiedad con el valor del input introducido por el usuario cada vez que el formulario se _envía_.

Podríamos refactorizar este componente de la siguiente forma:

```tsx
function Sidebar(props: ISidebarProps) {
  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    // @ts-expect-error Elements is not typed
    const value = e.target.elements["input"].value;
    props.onLocaleChange(value);
  }
  return (
    <aside>
      <form onSubmit={handleSubmit}>
        <label htmlFor="input">Locale</label>
        <input type="text" id="input" name="input" />
        <button type="submit">Go</button>
      </form>
    </aside>
  );
}
```

Mágicamente hemos conseguido uno de los objetivos de la arquitectura: Desacoplar cada una de las piezas que forman nuestro software para que únicamente conozcan sus interfaces e ignoren los detalles de implementación.

En el caso de Sidebar su interfaz es algo asi como _"tú pasame una función y la voy a ejecutar cada vez que el usuario cambie el locale, del resto me encargo yo"_

Cómo usuario lo único que tienes que saber es que existe un componente <SideBar /> que recibe una propiedad `onLocaleChange` que contiene una función que se va a ejecutar con el `locale` nuevo.

En el caso de MainContent la interfaz dice:

_"Tu pasame una fecha y un locale y yo te lo renderizo"_

Y en el caso de la _App_ no existe interfaz propiamente dicha. Sería algo asi como _"tu ejecútame y yo funciono_.

Lo realmente importante es que mientras mantengamos estas intefaces estables, podremos realizar cambios en las diferentes piezas sin miedo a romper nada y sin necesidad de los temidos "cambios en cascada" por el cual para realizar un pequeño cambio en un componente tenemos que hacer cambios que se propagan inesperadamente por toda nuestra aplicación.

### Ejemplo 3: Añadiendo persistencia en el navegador (localstorage)

Saltemos ahora a otro de esos temas que de forma histórica han supuesto un reto para los desarrolladores frontend, la gestión de la persistencia.

La persistencia, como su nombre indica, consiste en dotar a una aplicación de la capacidad persistir, es decir, guardar y recuperar un estado previo. Como veremos a continuación hay muchas formas de conseguir esta funcionalidad y cada una de ellas tiene sus ventajas e inconvenientes.

Una de las más sencillas es la api de [localstorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). Esta API nos permite guardar datos en el navegador de forma persistente. Es decir, si guardamos un dato en localstorage y cerramos el navegador, al volver a abrirlo el dato seguirá estando ahí.

En nuestro caso puede ser útil para guardar el locale que el usuario ha seleccionado para que la próxima vez que abra la aplicación no tenga que volver a seleccionarlo. Veamos como quedaría el código:

```tsx
export default function App() {
  const date = new Date();

  const [state, setState] = useState({
    // Obtenemos el valor del navegaor o utilizamos el valor por defecto
    locale: localStorage.getItem("locale") || "en-US",
  });

  function handleLocaleChange(locale: string) {
    // Guardamos el valor en el navegador cada vez que se cambia
    localStorage.setItem("locale", locale);
    setState({ ...state, locale });
  }

  return (
    <>
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent date={date} locale={state.locale} />
    </>
  );
}
```

Es importante destacar que aunque el origen de los datos es localstorage, seguimos utilizando `useState`. Eso es porque de otra forma React sabe que el valor de `locale` ha cambiado en localstorage y por tanto no va a volver a renderizar el componente.

```tsx
export default function App() {
  const date = new Date();
  const locale = localStorage.getItem("locale") || "en-US";

  function handleLocaleChange(locale: string) {
    localStorage.setItem("locale", locale);
  }

  return (
    <>
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent date={date} locale={locale} />
    </>
  );
}
```

En el ejemplo anterior cada vez que hacemos un `localStorage.setItem('locale', x)` React no es consciente de que el valor del locale ha cambiado y no re-rendizara el componente. Esta es precisamente la función principal de `useState`, dar al programador un getter y un setter reactivos asociados al componente donde se declaran.

### Ejemplo: Persistiendo el estado en la URL.

En el ejemplo anterior el estado de la aplicación se guarda en el navegador utilizando la api de localstorage. Sin embargo, como veremos a continuación este método tiene algunas características que, según el caso, pueden resultar ventajas o inconvenientes. Veámos un ejemplo donde usar localstorage es limitante.

Imaginemos que queremos modificar la aplicación anterior de forma que los usuarios puedan compartir el enlace a la aplicación con un estado determinado. Es decir que yo pueda compartir un enlace a mi aplicación mostrando el texto `martes, 2 de mayo, 9:35:08`.

Si ahora mismo copio la url y otra persona la abre verá un texto totalmente diferente, en función de la hora a la que lo abra y el idioma predeterminado de su navegador. Este ejemplo puede parecer absurdo pero pensemos en una aplicación como Google maps, donde la capacidad de compartir unas coordenadas o una ubicación concreta es una característica fundamental. ¿Cómo podemos lograr esto?

Quizá la mejor opción sea modificar la URL de forma que sea posible recosntruir un estado a partir de ella.

```tsx
export default function App() {
  // Creamos un objeto search donde se almacenan los query parameters.
  const search = new URLSearchParams(window.location.search);
  // Obtenemos la fecha de la url
  const date = getDateAndPersistValueInURL();
  // Obtenemos el locale de la url o el valor por defecto.
  const locale = search.get("locale") ?? "en-US";

  function handleLocaleChange(locale: string) {
    // Duplicamos la URL actual
    const newUrl = new URL(window.location.href);
    // Actualizamos el parámetro locale con el nuevo valor
    newUrl.searchParams.set("locale", locale);
    // Navegamos a la nueva url (recargando toda la página)
    window.location.href = newUrl.href;
  }

  return (
    <>
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent date={date} locale={locale} />
    </>
  );
}

/**
 *
 */
function getDateAndPersistValueInURL() {
  // Inicializamos una variable con la fecha actual
  const now = new Date();
  // Creamos un objeto search donde se almacenan los query parameters.
  const search = new URLSearchParams(window.location.search);
  // Obtenemos el query parameter "date"
  const date = search.get("date");
  // Si date no existe
  if (!date) {
    // Creamos una nueva URL a partir de la actual
    const newUrl = new URL(window.location.href);
    // Añadimos un parámetro date a esa URL con el valor de "now"
    newUrl.searchParams.set("date", now.toISOString());
    // Navegamos a esa nueva URL
    window.location.href = newUrl.href;
    return now;
  }
  // Es el date existe simplemente devolvemos su fecha asociada
  return new Date(date);
}
```

En el ejemplo anterior estamos utilizando la url para persistir el idioma y la fecha en los search parameters `locale` y `date` respectívamente. Esta técnica que nos permite reconstruir fácilmente el estado de la aplicación dada una URL concreta se conoce como [deep linking](https://es.wikipedia.org/wiki/Enlace_profundo).

Parece evidente que poder compartir enlaces a secciones concretas de una webapp supone una gran ventaja desde el punto de vista de usabilidad. Lo que no es tan evidente es la ventaja que esta técnica supone desde el punto de vista del desarrollo. El deep linking nos permite reproducir un estado, y por tanto, nos permite depurar aplicaciones de forma relativamente sencilla.

> "El usuario se queja de que la aplicación no le funciona, esta es la URL:
> `http://127.0.0.1:5173/?date=2023-05-02T07%3A55%3A39.927Z&locale=jap`

Simplemente viendo la URL podemos ver que el valor de `locale` es `jap`. Esto no es un valor válido (los únicos valores permitidos para el japones son `jp` y `ja_JP`).

Tradicionalmente en la URL simplemente indicamos la _pagina_ en la que se encuentra el usuario, `dashboard`, `ticket-details`, `confirm-booking` pero rara vez la utilizamos para reflejar si un menú está desplegado, si un modal está abierto o incluso el texto introducido en un campo concreto. Un ejemplo de deep linking donde absolutamente todo se refleja en la URL es google maps.

Google maps almacena muchísima información en la URL, la latitud, la longitud, el zoom,

Por ejemplo si buscamos restaurantes cerca de `pontevedra` la URL cambia a:

`https://www.google.com/maps/search/restaurantes/@42.431465,-8.6459253,17.18z`

Si hago click en uno de ellos, hago click en la primera reseña y expando la primera foto de la misma la url cambia a:

`https://www.google.com/maps/place/La+Plater%C3%ADa/@42.4318586,-8.645273,3a,75y,90t/data=!3m7!1e2!3m5!1sAF1QipPSM9jLzzaGAmCLTxIFvN3DSG0IbcspxNZyWMH3!2e10!6shttps:%2F%2Flh5.googleusercontent.com%2Fp%2FAF1QipPSM9jLzzaGAmCLTxIFvN3DSG0IbcspxNZyWMH3%3Dw150-h150-k-no-p!7i4032!8i3024!4m11!1m2!2m1!1srestaurantes!3m7!1s0xd2f71c5bbde4b8d:0x56e1b950dc181cf6!8m2!3d42.4318586!4d-8.645273!9m1!1b1!16s%2Fg%2F12ll16gwm`

Si alguien abre esa URl verá exáctamente la misma foto de una pizza que yo.

#### Entonces ¿Debemos persistir todo el estado en la URL?

¡Absolutamente no! Como todo en ingeniería, el deep linking es una herramienta que conviene conocer y dominar porque además de ventajas de UI/UX supone una serie de ventajas para el desarrollador a la hora de razonar y depurar las aplicaciones.

Sin embargo hay una serie de problemas y limitaciones que debemos tener en cuenta y es que **los datos de la URL son públicos y quedan almacenados en el historial.**

Imaginemos un formulario de "login" en el que los desarrolladores han decidido persistir absolutamente todo en la URL de forma que a medida que el usuario escriba su usuario y su contraseña esta se persiste en la URL. Puede que en un determinado momento la url tenga esta forma:

`wwww.example.com/login?username=iagolast&password=123456`

Ni que decir tiene que esto supone un riesgo para la seguridad más que evidente y que, para colmo, no supone una ventaja en cuanto a UI/UX.

### Ejemplo 4: Añadiendo persistencia en el servidor (fetch)

Las técncias que hemos visto anteriormente sirven para representar el estado en el cliente. Sin embargo en ciertas aplicaciones es necesario guardar los datos en un servidor central desde donde puedan ser recuperados por el cliente en cualquier momento.

Pensemos de nuevo en google maps, google maps cartografía y almacena datos actualizados de la superficie terrestre en su servidor. Cada vez que un usuario abre la aplicación esta detecta su latitud y su longitud y solicita al servidor el "mapa" actualizado para esta ubicación.

Otro ejemplo puede ser la aplicación de un banco. Donde una vez el usuario esta registrado puede ver su historial de operaciones. Cada vez que el usuario navegue a la sección `/transactions` la aplicación solicitará al servidor del banco la lista actualizada de transacciones que este usuario ha realizado.

### Flotando el estado

### ¿Qué es una sesión?

Una sesión en el contexto de la informática es un período de tiempo en el que un usuario interactúa con un sistema o aplicación, estableciendo una conexión con el mismo y realizando diversas acciones. Durante una sesión, se establecen parámetros y variables de estado que se utilizan para rastrear la actividad del usuario y mantener la sesión activa y segura. Una sesión puede finalizar cuando el usuario cierra la conexión con el sistema, cuando hay una desconexión involuntaria o cuando el sistema establece un tiempo de expiración para mantener la seguridad de la sesión.

La implementación de las sesiones en la informática varía dependiendo del sistema o aplicación en cuestión, pero generalmente involucra la utilización de identificadores únicos de sesión, también conocidos como tokens de sesión. Estos tokens se generan al inicio de la sesión y se envían al usuario, quien los almacena en su navegador o aplicación cliente. A medida que el usuario interactúa con el sistema o aplicación, el token se utiliza para identificar y mantener la sesión activa, lo que permite al usuario continuar su actividad sin tener que iniciar sesión de nuevo en cada nueva acción. Las sesiones también pueden incluir características de seguridad, como el establecimiento de contraseñas temporales o la autenticación de dos factores, para garantizar que la sesión sea segura y evitar accesos no autorizados.

### El estado es el enemigo

Some text here

### La URL como fuente de la verdad

Some text here

```

```

```

```

```

```
