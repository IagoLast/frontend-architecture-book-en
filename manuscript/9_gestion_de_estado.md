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

En los ejemplos anteriores hemos visto un ejemplo de aplicación con estado. Sin embargo ese estado no se persiste al recargar la página o cambiar de rutas.
Como se ha visto....

> TODO: Escribir seccion

- Navagador
  - Explícito: URL
  - Implícito: (cookies + sessionstorage)
- Hooks o Contexto
- Variables

## Donde guardar cada cosa

- El estado debe vivir lo más cerca posible de donde se use.
- Si dos componentes comparten el estado se flota al padre.
- Prop drilling no es un problema, simplemente hace explícita la dependencia entre el estado y la URL.
- Hay excepciones en las que es interesante crear una variable global (context).
  - Sesión: Es una turra añadir un header de autenticación a cada petición.
  - Datos de usuario como idioma (i18n)

### Flotando el estado

### ¿Qué es una sesión?

Una sesión en el contexto de la informática es un período de tiempo en el que un usuario interactúa con un sistema o aplicación, estableciendo una conexión con el mismo y realizando diversas acciones. Durante una sesión, se establecen parámetros y variables de estado que se utilizan para rastrear la actividad del usuario y mantener la sesión activa y segura. Una sesión puede finalizar cuando el usuario cierra la conexión con el sistema, cuando hay una desconexión involuntaria o cuando el sistema establece un tiempo de expiración para mantener la seguridad de la sesión.

La implementación de las sesiones en la informática varía dependiendo del sistema o aplicación en cuestión, pero generalmente involucra la utilización de identificadores únicos de sesión, también conocidos como tokens de sesión. Estos tokens se generan al inicio de la sesión y se envían al usuario, quien los almacena en su navegador o aplicación cliente. A medida que el usuario interactúa con el sistema o aplicación, el token se utiliza para identificar y mantener la sesión activa, lo que permite al usuario continuar su actividad sin tener que iniciar sesión de nuevo en cada nueva acción. Las sesiones también pueden incluir características de seguridad, como el establecimiento de contraseñas temporales o la autenticación de dos factores, para garantizar que la sesión sea segura y evitar accesos no autorizados.

### El estado es el enemigo

Some text here

### La URL como fuente de la verdad

Some text here
