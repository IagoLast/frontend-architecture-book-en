# Gestión de Estado

La gestión del estado es uno de los desafíos más significativos a los que se enfrentan los desarrolladores frontend. La falta de directrices claras en este aspecto pueden hacer que un proyecto fracase y generar frustración y desmotivación entre quienes trabajan en él, ya que cada tarea pequeña puede convertirse en un problema de gran magnitud.

Entre las consecuencias más habituales de una mala gestión del estado se incluyen una experiencia de usuario deficiente, problemas para mantener el código y un rendimiento deficiente de la aplicación.

En este capítulo, vamos a comenzar analizando el concepto de estado desde una perspectiva teórica para, posteriormente, aplicarlo en la práctica. Examinaremos los distintos lugares donde podemos representar el estado en una aplicación web y exploraremos cómo comunicar los cambios en el estado a los diversos componentes de la interfaz de usuario.

## ¿Qué es el Estado?

En el contexto de una aplicación web, el estado puede definirse como *los valores de un conjunto de variables en un instante determinado.* Estos valores representan la situación exacta en la que se encuentra una aplicación en un momento específico.

Desde un punto de vista puramente teórico podríamos considerar que todas estas variables no son más que valores binarios almacenados en computadoras y dado que estos valores binarios son difíciles de interpretar y generar por las personas, surgen las llamadas *interfaces humano-máquina* para facilitar esta interacción.

Por ejemplo, el dinero en una cuenta bancaria sería una variable válida dentro del estado de una aplicación bancaria. Es probable que el valor del saldo de un cliente termine almacenado en formato binario en la base de datos del banco. Cuando una persona desea conocer su saldo, no accede directamente a ese valor; en su lugar, puede hacerlo a través de diversas interfaces. Puede llamar por teléfono al banco, utilizar un asistente de voz conectado a su cuenta, solicitar que le envíen un fax o consultar el saldo en la página web del banco. En todos estos casos, estas interfaces cumplen una función similar: transformar ese valor binario que representa el saldo en información interpretable por el usuario.

Podemos en base a todo lo anterior decir que una de las funciones del frontend es actuar como intermediario y traductor. El frontend desempeña la función mágica de transformar un conjunto de valores de variables `v_{1}, v_{2}...v_{n}`$ o estado, `S`$ en una web con la que el usuario puede interactuar de manera sencilla `UI`$

```$
f(S) = UI
```

```$
f(v_{1},v_{2}...v_{n}) = UI
```

O expresado en lenguaje formal:

> El frontend tiene una función `f`$ que toma como argumento un estado `S`$ , compuesto por un conjunto de valores `v_{1},v_{2}...v_{n}`$ y devuelve una interfaz `UI`$ con la que el usuario puede interactuar.

Un siguiente paso en esta reflexión es preguntarse: ¿Qué son y de dónde vienen los valores de esas variables? ¿Cómo se generan? ¿Cómo se modifican? ¿Cómo se almacenan y cómo se recuperan?

Poniendo un ejemplo concreto, en una aplicación bancaria, el saldo disponible será un número que se obtiene asíncronamente desde el backend. El idioma del navegador será otro valor que se inyecta automáticamente. La posición del ratón, el elemento con el foco, si un menú es visible o está oculto, la URL en la que se encuentra el usuario... Todos estos valores forman parte del estado de la aplicación y todos ellos pueden cambiar en cualquier momento, provocando que la interfaz de usuario se actualice.

Una de las tareas de la arquitectura del software es entender cómo representar correctamente el estado de una aplicación y cómo guardarlo de forma que el software resultante sea sencillo de mantener.

## Tipos de variables de estado

En el apartado anterior hemos definido el estado de una aplicación como el conjunto de valores de un conjunto de variables en un instante determinado. Ahora vamos a profundizar en este concepto y vamos a clasificar las variables de estado en dos grandes grupos: valores estáticos y valores dinámicos.

Los valores estáticos se llaman así porque no cambian durante la ejecución del programa y es necesario publicar una nueva versión del software para modificarlos. Por otra parte, los valores dinámicos son aquellos que cambian durante la ejecución del programa y que pueden ser modificados por el usuario o por el propio programa en cualquier momento.

### Valores estáticos

En primer lugar, tenemos los valores estáticos o valores *"hard-coded"*. Estos valores no son variables en el sentido tradicional de la palabra, ya que no cambian durante la ejecución del programa. No obstante han de ser tenidos en cuenta como parte del estado según la definición anterior. Dentro de los valores *"hard-coded"* o estáticos, distinguimos a su vez dos categorías: Las **constantes de dominio** y **el código**.

```ts
const BASE_URL = process.env.BASE_URL || "https://api.example.com";

const MAXIMUM_ITEMS_PER_PAGE: number = 20;


function hello1(name: string): string {
  return `<h1>Hola ${name}!<h1>`;
}

function hello2(name: string): string {
  return `<h1>Bienvenido, ${name}!<h1>`;
}
```

#### Constantes de Dominio

Las constantes de dominio son un tipo de variables que mantienen valores constantes durante la ejecución del programa y solo pueden ser modificadas por el programador.

Un ejemplo podría ser la URL de una API REST o el número máximo de elementos que se desean solicitar en las peticiones. Estas variables forman parte del estado `S`$ porque cambios en sus valores pueden acabar produciendo una interfaz de usuario `UI`$ diferente. Por ejemplo, si la `BASE_URL` apunta al servidor de desarrollo, la aplicación, como es de esperar, mostrará datos totalmente diferentes a los que mostraría si la `BASE_URL` apunta al servidor de producción.


#### Código fuente

Aunque pueda resultar contraintuitivo, el propio código de una aplicación puede ser visto como una *variable* más dentro del estado `S`$ dado que cambios en esta variable producirán cambios en la interfaz de usuario. Supongamos un ejemplo, tenemos un programa cuya única funcionalidad es saludar al usuario. Para ello se escribe un componente `Hello` que recibe un nombre y devuelve un saludo:

```ts
function hello1(name: string): string {
  return `<h1>Hola ${name}!<h1>`;
}

function hello2(name: string): string {
  return `<h1>Bienvenido, ${name}!<h1>`;
}
```

Como podemos ver en ambos componentes el saludo es diferente. En el primer caso se utiliza la palabra "Hola" y en el segundo caso se utiliza la palabra "Bienvenido". Si el programador desea cambiar el saludo, tendrá que modificar el código fuente de la aplicación.

### Valores Dinámicos

Además de los valores estáticos o *hard-coded*, identificamos las variables dinámicas, cuyo valor se conoce exclusivamente en tiempo de ejecución y no depende directamente del programador. Dentro de este grupo podemos distinguir: Variables de sistema, variables de servidor y variables de usuario.

#### Variables de sistema

Incluyen todas aquellos *valores que dependen del sistema en el que se ejecute el programa*. Por ejemplo el idioma, la fecha y hora, la versión del navegador y del sistema operativo, o el tamaño de pantalla. Dentro de este grupo incluimos tambien a todas aquellas variables presentes en el navegador como `cookies` o `localStorage`

#### Variables de servidor

Se refiere a todos los valores que se almacenan en servidores externos y se transfieren dinámicamente al cliente utilizando tecnologías como apis REST, GraphQL, RPC, WebSockets o Server-Sent Events.

#### Variables de usuario

Son los valores que el usuario introduce en la aplicación, como texto en formularios, opciones de selección, interacciones con elementos de la interfaz de usuario o incluso la posición del puntero del ratón.

## ¿Por qué analizar el estado?

LLegados a este punto es probable que el lector se este preguntando a donde nos lleva este apartado tan teórico.

Como se ha mencionado, la tarea del frontend es transformar un estado en una interfaz de usuario `UI`$ . Por lo tanto, verificar el comportamiento de un frontend es tan "simple" como comprobar que, dado un estado `S`$ formado por un conjunto de variables `{v1,v2,v3...vn}`$ el resultado `UI`$ es el esperado.

```$
frontend(app, estado) = UI
```

La tarea del programador es modificar una pequeña parte de este estado para que el resultado final sea el esperado. Si lo pensamos, cada programa, cada estado dinámico y cada interfaz gráfica pueden representarse, y de hecho se representan como números enteros. Todos ellos estarán almacenados en la memoria del ordenador en algún momento, y por lo tanto, todos ellos pueden representarse con un conjunto arbitrario de unos y ceros, y por lo tanto, con un número.

Sabiendo esto, podríamos decir que una de las tareas del programador es encontrar el valor de `app`$ que dado cualquier conjunto de valores concreto `S`$ genere la interfaz de usuario `UI`$ adecuada:

```$
f(app, S) = UI
```

Para demostrar que el software es correcto y que funciona perfectamente en todos los casos podríamos aplicar la fuerza bruta y comprobar que para cada posible estado S, la interfaz obtenida es la esperada. El problema es que el número de valores posibles de S es infinito por lo que tenemos que aplicar toda nuestra inteligencia para tomar atajos y reducirlo. Es aquí donde entran en juego las principales ideas de este texto: Una de las funciones principales de la arquitectura de software es facilitar a los programadores la tarea de encontrar el subconjunto de valores relevantes del estado que afectan a la UI y comprobar que para todos los casos el programase comporta de la forma esperada.

Veámoslo con un ejemplo sencillo: Imaginemos que tenemos que escribir un programa que muestre por pantalla un encabezado `h1` con el texto `"SEGURO"` si el navegador usa HTTPS y `"INSEGURO"` en cualquier otro caso.

Cómo podemos ver, en la propia definición del problema ya tenemos una pista de que variables de estado son relevantes para este programa. En este caso, la única variable de estado que afecta al resultado es el protocolo de la url del navegador.

```ts
function App1() {
  const protocol = window.location.protocol;

  if (protocol === "https") {
    return <h1>SEGURO</h1>;
  }

  return <h1>INSEGURO</h1>;
}
```

¿Influye la zona horaria en este programa? ¿Influye el lenguaje? ¿El tamaño de pantalla? Todo esto son variables que el programa contiene en su estado en el momento de su ejecución. Sin embargo, a poco que razonemos concluiremos que podemos ignorarlas y que no es necesario comprobar que el programa funciona de forma correcta con todas las infinitas combinaciones de valores que pueden tener.

Podemos abstraernos de ellas y asumir que la única variable que nos importa en este programa es `la url del navegador`.

Siguiendo este razonamiento podríamos preguntarnos. ¿Qué posibles valores puede tener una url? ¿Cómo se va a comportar el programa en cada uno de esos casos? ¿Tiene sentido que probemos todas las infinitas urls que se pueden construir o es suficiente con que probemos dos casos representativos?

En este caso nos basta probar únicamente dos casos: Una URL cuyo protocolo es `https` y otra cuyo protocolo es `http`. Si el programa funciona correctamente en estos dos casos, es razonable asumir que funciona correctamente en todos los casos.


| Variables de estado relevantes | UI esperada |
| ------------------------------ | ----------- |
| https://www.example.com        | SEGURO      |
| http://www.example.com         | INSEGURO    |


Siendo formales diremos que estamos eligiendo un elemento representativo de cada [clase de equivalencia](https://es.wikipedia.org/wiki/Clase_de_equivalencia) y comprobando que el programa se comporta de la forma esperada en cada caso.

Podríamos realizar más pruebas modificando todas las variables de estado que se nos ocurran. Podríamos cambiar el idioma, usar diferentes navegadores, cambiar el tamaño de pantalla o incluso probar diferentes URLs pero como desde el punto de vista de la funcionalidad pertenecen a la misma clase de equivalencia, no aportarían nada nuevo.

Decimos por tanto que **una de las tareas fundamentales de la arquitectura de software es hacer explícito que variables de estado afectan a un determinado comportamiento**.

El programador debe poder abstraerse de cuantas más variables mejor para poder razonar sobre cada funcionalidad de forma aislada. Ese es uno de los motivos fundamentales detrás de todos los principios y patrones estudiados en diseño de software. A nadie le gusta tener muchas cosas en la cabeza y cuanto más reduzcamos el *esfuerzo cognitivo* necesario para entender un programa, más fácil será mantenerlo.

Cuando hablamos de abstracción o encapsulación hablamos de reducir el número de variables que tenemos que tener en cuenta a la hora de realizar una tarea, cuando hablamos de cohesión hablamos de "poner encima de la mesa" todas esas variables y cuando hablamos de acoplamiento hablamos de la necesidad de conocer variables de otras partes de la aplicación cuando realizamos una tarea.

Imaginemos una app que decide si conceder o no un crédito a un cliente. Esta app tiene 3 variables binarias: Estado civil (soltero o casado), Ingresos estables (si o no) y Edad (mayor o menor de 30 años). El crédito se concede si es mayor de 30 años o tiene ingresos estables.

Si repesentamos todas las combinaciones posibles de estas variables en una tabla de verdad podemos ver las relaciones entre las variables y el resultado:


| Casado | >30 | Ingresos Estables | Conceder Crédito |
| ------ | --- | ----------------- | ---------------- |
| 0      | 0   | 0                 | 0                |
| 0      | 0   | 1                 | 1                |
| 0      | 1   | 0                 | 1                |
| 0      | 1   | 1                 | 1                |
| 1      | 0   | 0                 | 0                |
| 1      | 0   | 1                 | 1                |
| 1      | 1   | 0                 | 1                |
| 1      | 1   | 1                 | 1                |


En este ejemplo vemos perfectamente como la variable "Casado" no influye en el resultado y podemos abstraernos de ella. Podemos decir que la variable "Casado" es una variable de estado irrelevante para este programa y poner el foco en las otras dos variables.


### Conclusión

Podríamos definir el estado de una aplicación web como la información que se mantiene y actualiza durante la interacción del usuario con la aplicación. Esto abarca datos como la configuración de la aplicación, las preferencias del usuario, el progreso de una tarea o los resultados de una búsqueda. En definitiva, *el estado representa el conjunto de variables y datos que determinan cómo la aplicación se comporta y se muestra al usuario en un momento dado.*

La URL en la que nos encontramos forma parte del estado, el texto introducido en un campo es parte del estado, el idioma y el propio usuario que está navegando también son parte del estado. Podemos afirmar de nuevo, que una de las misiónes del frontend es transformar ese estado en HTML y CSS para representar la aplicación de manera que el usuario pueda interactuar con ella de manera intuitiva y agradable. Volviendo a la teoría, podemos imaginar toda nuestra aplicación como una función que recibe el estado y devuelve la interfaz de usuario (UI) que se mostrará en la pantalla.

```$
f(S) = UI
```

Pero... si le damos una vuelta ¿No es exactamente esto [lo que hace React](https://react.dev/reference/react-dom/client/createRoot#createroot)? Recordemos que las aplicaciones escritas en frameworks como React tienen una forma parecida a esta:

```ts
// Importamos la función createRoot de react
import { createRoot } from "react-dom/client";
// Importamos nuestro componente principal "App"
import App from "./App";
// Obtenemos el nodo del DOM donde queremos renderizar nuestra aplicación
const domNode = document.getElementById("root");
// Creamos un "root" en el que renderizar nuestra aplicación
const root = createRoot(domNode);
// Renderizamos nuestra aplicación en el root
root.render(<App />);
```

Donde `App` no es más que es una función que dado un estado devuelve una UI.

```ts
function App() {
  const [state, setState] = useState({});
  const context = useContext();
  const params = useParams();

  return <UI {...} />;
}
```

En problema es que el estado de esta aplicación no es explícito y razonar sobre el comportamiento de la app ante todas las combinaciones posibles del estado es un problema totalmente inabarcable si no disponemos de la ayuda de una buena arquitectura.

En React (o Vue o Angular), el estado está repartido en diferentes lugares. En parámentros, en la URL, en hooks, en variables globales, en providers, en elementos del DOM, en el código fuente, en peticiones al servidor... Ordenar y clasificar todas estas variables de estado es una tarea compleja y es precisamente una de las tareas fundamentales de la arquitectura de software.

## Ejemplos de Gestión de Estado

Ahora que hemos definido el concepto de estado y hemos explorado su relación con el frontend, vamos a observar algunos ejemplos básicos de gestión de estado en aplicaciones web.

### Ejemplo 0: Variables de solo lectura

Además de clasificar las variables de estado en estáticas y dinámicas, es una buena idea considerar si se trata de variables de *"solo lectura"* o si se trata de variables de *lectura y escritura*.

En el caso de las variables de solo lectura, no necesitamos notificar al framework de que se ha producido un cambio en su valor. Sin embargo, en el caso de las variables de lectura y escritura, sí necesitamos informar al framework de que se ha producido un cambio en su valor para que pueda volver a renderizar los componentes afectados.

Vamos a imaginar una aplicación tan simple que su único objetivo es mostrar al usuario la hora en la que la propia aplicación se ha renderizado.

{pagebreak}

En React tendríamos algo cómo esto:

```ts
// Creamos una función App que representa nuestra aplicación
export default function App() {
  /**
   * El estado de nuestra aplicación está formado por:
   * La fecha y el idioma (locale) del navegador
   */
  const date = new Date();
  const locale = navigator.language;
  /**
   * La lógica de negocio de nuestra aplicación consiste en formatear
   * la fecha en el idioma del navegador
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

Podemos ver que el estado de esta aplicación está formado por dos variables dinámicas de sistema, `date` y `locale`. Podría ser tentador de almacenar estas variables en un estado de React usando la función `useState`, sin embargo estas variables son de sólo lectura y por tanto no necesitaremos notificar al framework de que se han producido cambios en su valor, por lo que para almacenarlas es suficiente con utilizar dos constantes.

### Ejemplo 1: Variables de lectura y escritura

Ahora vamos a modificar la aplicación añadiendo un formulario que permita al usuario elegir el idioma en el que se muestra la fecha. Por defecto se utilizará el idioma del navegador pero el usuario podrá cambiarlo y la aplicación debe reaccionar (volver a renderizarse) cuando estos cambios se produzcan.

Este ejemplo nos permitirá estudiar varios temas: En primer lugar podemos ver cómo funciona la reactividad en React, y como las llamadas a `setState` provocan que el framework vuelva a renderizar los componentes afectados. También veremos la diferencia entre componentes controlados y no controlados.

Nota: Las llamadas a `useState` son equivalentes a [crear un objeto reactivo en Vue](https://vuejs.org/api/reactivity-core.html#reactive)

```ts
// React
const [state, setState] = useState({
  date: new Date(),
  locale: navigator.language,
});

// Vue
const state = reactive({
  date: new Date(),
  locale: navigator.language,
});
```

En Vue la vista se actualiza automáticamente cuando el estado cambia. En React, en cambio, es necesario llamar a la función `setState` para que el framework vuelva a renderizar los componentes afectados:

```ts
// React
setState({
  ...state,
  locale: "es-ES",
})

// Vue
state.locale = "es-ES"
```

Por simplicidad utilizaremos React en los controladores de los ejemplos, pero desde un punto de vista de arquitectura ambos frameworks son equivalentes.




```ts

// app.controller.ts
import { useState } from "react";

export function useAppController() {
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

  return {
    state,
    formatter,
    handleSubmit,
  }
}
```
Cuando el usuario envía el formulario. Esto activa la función `handleSubmit`, que a su vez llama a `setState` con un nuevo valor para la variable `locale`. No obstante, en este ejemplo, algo muy interesante está ocurriendo. El valor del input con el id `locale` **no se está guardando en el estado**. En cambio, el valor de este input se está guardando implícitamente en el DOM.

A pesar de no tener el valor asociado a ningún estado, todavía podemos acceder a él cuando el usuario envía el formulario mediante `e.target.elements.locale.value`. Sin embargo, no tenemos una variable de estado que esté sincronizada con su valor, como sucede en el caso de la fecha. Esto es lo que comúnmente se conoce como ["componentes no controlados"](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components).

Aunque no existe una definición formal, podemos decir que **los componentes controlados son aquellos cuyo estado está representado mediante atributos o propiedades, mientras que los componentes no controlados mantienen un estado interno que no es visible desde fuera** y, por lo tanto, no se puede modificar.

En nuestro ejemplo, el input para seleccionar un idioma es un componente no controlado, ya que su valor no se almacena en el estado de React, sino que se guarda en el DOM y solo se recupera cuando el usuario envía el formulario.

Mientras que la vista quedaría de la siguiente forma:

```ts
export function AppView() {
  /**
   * Obtenemos del controlador 
   * el estado y los event-handlers
   */
  const { state, formatter, handleSubmit } = useAppController();

  /**
   * Renderizamos la vista
   */
  return (
    <div>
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
    </div>
  );
}
```

Más de uno sentirá la tentación de convertir el input en un componente controlado y guardar su valor en el estado de la aplicación en la variable `locale`. Sin embargo, en este caso, esto no es una buena idea, ya que al guardar el locale en el estado, daríamos lugar a que la aplicación intente re-renderizarse cada vez que el usuario escriba un carácter en el input.

Ya de por sí, esto podría provocar problemas de rendimiento, pero un problema mucho más grave es que, por ejemplo, si el usuario escribe `ger`, la aplicación intentará formatear la fecha en el locale `g` y luego en el locale `ge`, los cuales no son locales válidos y provocarán un error.

```ts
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
    /*
     * Al actualizar el estado la aplicación se vuelve a renderizar.
     * Si el locale no es válido. dará un error.
     */
    setState({ ...state, locale });
  }

  return (
    <div>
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
    </div>
  );
}
```

Para arreglar esto podríamos modificar el estado añadiendo dos variables: Una para representar el contenido del input y otra para representar el locale que se está mostrando.

```ts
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
    /*
     * Al actualizar el estado la aplicación se vuelve a renderizar.
     * Si el locale no es válido. dará un error.
     */
    setState({ ...state, input });
  }

  function handleSubmit(e: React.FormEvent) {
    // Evitamos que la página se recargue
    e.preventDefault();
    // Actualizamos el locale con el nuevo valor del input
    setState({ ...state, locale: state.input });
  }

  return (
    <div>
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
    </div>
  );
}
```

En esta versión el `input` es un componente controlado y el `locale` únicamente se actualiza cuando el usuario envía el formulario.

### Ejemplo 2: Flotando el estado

Ahora vamos a intentar dividir el código en varios *componentes*. Un componente padre `App` y dos componentes hijos llamados `Sidebar` y `MainContent` respectivamente.

![Ejemplo 2](resources/img/7_gestion_de_estado/example_2_app.png)

Empecemos por `MainContent`: El objetivo de este componente será que dado un locale, formatee la fecha actual en el locale indicado.

```$
f(locale) = UI_{fechaLocal}
```

```ts
/**
 * El componente recibirá un locale
 */
interface IProps {
  locale: string;
}

/**
 * El formateador se puede convertir en una función pura
 * definida fuera del componente.
 */
function formatDate(locale: string, date: Date) {
  return new Intl.DateTimeFormat(locale, {
    weekday: "long",
    month: "long",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  }).format(date);
}

/**
 * MainContent simplemente formateará la fecha en el locale indicado
 */
export default function MainContent(props: IProps) {
  const [date] = useState(new Date());

  return (
    <main>
      <pre>
        <time dateTime={date.toISOString()}>
          {formatDate(props.locale, date)}
        </time>
      </pre>
    </main>
  );
}
```

Este componente tiene un estado interno que no es visible desde fuera y que no se puede modificar. El estado de este componente está formado por una variable `date` que representa la fecha actual.

**¿Por qué no guardar la fecha en una constante?**

```ts
const date = new Date();
```

La respuesta a esta pregunta es que si guardamos la fecha en una constante, esta se reasignará cada vez que se renderice el componente. Por lo tanto, cada vez que el usuario cambie el locale, el componente se volverá a renderizar y la fecha se actualizará. En cambio, si guardamos la fecha utilizando `useState` la fecha se incializará únicamente la primera vez que se renderice el componente y no se volverá a actualizar. Además recibe un parámetro `locale` que representa el idioma en el que se desea mostrar la fecha.

Por otra parte tenemos el componente `Aside`. Cuyá función será la recibir el input del usuario y emitir un evento cuando este elija un locale válido. Este `Aside` puede ser visto desde fuera como un componente no controlado. Una caja negra que emitirá un evento cada vez que el usuario cambie el valor del locale.

```ts
/**
 * El componente recibirá un callback que se ejecutará
 * cada vez que el usuario cambie el locale
 */
interface ISidebarProps {
  onLocaleChange: (locale: string) => void;
}

function Sidebar(props: ISidebarProps) {
  /**
   * El componente tendrá un estado interno
   * en el que guardará el valor del input
   */
  const [state, setState] = useState({
    input: "",
  });

  /**
   * Como el input es un componente controlado es
   * necesario sincronizar su valor con el del estado.
   */
  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const input = e.target.value;
    setState({ ...state, input });
  }

  /**
   * Cada vez que el usuario envíe el formulario
   * se emitiá un evento con el valor del input
   */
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

```ts
export default function App() {
  const [state, setState] = useState({
    locale: navigator.language,
  });

  function handleLocaleChange(locale: string) {
    setState({ ...state, locale });
  }

  return (
    <div className="App">
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent locale={state.locale} />
    </div>
  );
}
```

Vamos a analizar algunos aspectos de la aplicación en este punto. En primer lugar podemos ver que razonar y entender los componentes de forma independiente es trivial. Todos exponen una interfaz clara hacia el *exterior* indicando que parámetros esperan recibir:

- `MainContent` recibe un locale y se encarga de formatear la fecha en ese locale.
- `SideBar` recibe un callback que se ejecutará cada vez que el usuario cambie el locale.
- `App` actua como "orquestador" y su responsabilidad es manejar los eventos que emite el sidebar enviando las propiedades adecuadas a los hijos correspondientes.

¿Por qué tiene el componente `App` un estado donde se almacenan el locale? Debido a las normas básicas de gestión de estado. Podría ser tentador intentar conectar directamente el `Sidebar` con el `MainContent` y que el `Sidebar` actualice el `locale` del `MainContent` cada vez que el usuario cambie el valor del input. Pero la experiencia ha demostrado que conectar componentes hermanos es una muy mala idea.

En su lugar, la norma básica de gestión de estado dice que **el estado debe estar lo más bajo posible en el árbol de nodos**. Es decir, el estado debe estar lo más cerca posible de los componentes que lo utilizan. Y en caso de que varios componentes necesiten el mismo estado, este debe moverse a su primer ancestro común.

![Ejemplo 2](resources/img/7_gestion_de_estado/gestion_estado_2.png)


En nuestro caso, el `Sidebar` necesita un estado para almacenar el valor del input y el `MainContent` necesita un estado para almacenar el locale. Sin embargo como queremos que el `locale` cambie en función de lo que el usuario escriba, necesitamos que ambos componentes compartan el mismo estado por lo debemos de mover el `locale` a su primer ancestro común, que en este caso es el componente `App`.

De esta forma conseguimos abstraer los componentes entre sí (bajo acoplamiento) evitando que tengan que conocer sus detalles de implementación y se limiten a interactuar con una interfaz formada por los atributos/propiedades de cada uno de ellos. De hecho, el lector observador se habrá percatado de que no es necesario que `Sidebar` tenga un estado y que es suficiente con que ejecute el callback que se le inyecta como propiedad con el valor del input introducido por el usuario cada vez que el formulario se *envía*.

Podríamos refactorizar este componente de la siguiente forma:

```ts
function Sidebar(props: ISidebarProps) {
  /**
   * Cada vez que se envíe el formulario
   * ejecutamos el callback con el valor del input.
   * 
   * No es necesario guardar este valor en ninguna variable.
   * El valor del input se recupera directamente del DOM.
   */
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

Mágicamente hemos conseguido uno de los objetivos de la arquitectura: Desacoplar cada una de las piezas que forman nuestro software para que únicamente conozcan sus interfaces e ignoren los detalles de implementación. En el caso de `Sidebar` su interfaz es algo asi como *"tú pasame una función y la voy a ejecutar cada vez que el usuario cambie el locale, del resto me encargo yo"* Cómo desarrollador lo único que tienes que saber es que existe un componente `<Sidebar />` que recibe una propiedad `onLocaleChange` que contiene una función que se va a ejecutar con el `locale` nuevo cada vez que el usuario cambie el valor del input.

En el caso de `MainContent` la interfaz dice algo así como: *"Tu pasame un locale y yo te lo renderizo"* Lo realmente importante es que mientras mantengamos estas intefaces estables, podremos realizar cambios en las diferentes piezas sin miedo a romper nada y sin necesidad de los temidos "cambios en cascada" por el cual para realizar un pequeño cambio en un componente tenemos que hacer cambios que se propagan inesperadamente por toda nuestra aplicación.

### Ejemplo 3: Añadiendo persistencia en el navegador (localstorage)

Ahora pasemos a otro de esos temas que históricamente han planteado desafíos para los desarrolladores frontend: la gestión de la persistencia.

La persistencia, como su nombre indica, implica otorgar a una aplicación la capacidad de ser persistente, es decir, guardar y recuperar un estado previo. Como veremos a continuación, hay muchas formas de lograr esta funcionalidad, y cada una de ellas tiene sus ventajas e inconvenientes.

Una de las soluciones más sencillas es la API de [LocalStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). Esta API nos permite guardar datos en el navegador de manera persistente. En otras palabras, si guardamos un dato en LocalStorage y cerramos el navegador, al volver a abrirlo, el dato seguirá estando disponible.

En nuestro caso, puede ser útil para guardar el locale que el usuario ha seleccionado, de modo que la próxima vez que abra la aplicación no tenga que volver a seleccionarlo. Veamos cómo quedaría el código:

```ts
export default function App() {
  /**
   * Tenemos una variable state donde
   * guardamos el estado de la aplicación.
   */
  const [state, setState] = useState({
    /**
     * El valor inicial de state.locale se obtiene de localstorage
     * o se establece a "en-US" si no existe.
     */
    locale: localStorage.getItem("locale") || "en-US",
  });

  /**
   * Esta función se ejecuta cada vez que el locale cambia.
   */
  function handleLocaleChange(locale: string) {
    // Guardamos el valor en el navegador cada vez que se cambia
    localStorage.setItem("locale", locale);
    setState({ ...state, locale });
  }

  return (
    <>
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent locale={state.locale} />
    </>
  );
}
```

Lo único que tenemos que tener en cuenta es que aunque el origen de los datos es localstorage, seguimos necesitando utilizar `useState`. 

Esto es porque aunque el valor de `locale` se obtiene de localstorage, el estado de React no se actualiza automáticamente cuando el valor de `locale` cambia en localstorage y por tanto no se va a volver a renderizar el componente. Si queremos mantener la reactividad, tendremos que sicronizar manualmente el localstorage con un estado de React (`useState`), de forma que cada vez que se modifica el localstorage, se modifica también el estado de React forzando a que se vuelva a renderizar el componente.

En el fragmento de código siguiente cada vez que hacemos un `localStorage.setItem('locale', x)` React no es consciente de que el valor del locale ha cambiado y no re-rendizara el componente. Esta es precisamente la función principal de `useState`, dar al programador un getter y un setter reactivos asociados al componente donde se declaran de forma que cada vez que se modifica el valor de una variable de estado, React vuelve a renderizar el componente:

```ts
export default function App() {
  const locale = localStorage.getItem("locale") || "en-US";

  /**
   * Cuando el usuario cambia el locale la aplicación
   * no reacciona porque React no es consciente de que
   * el valor de locale en localStorage ha cambiado.
   */
  function handleLocaleChange(locale: string) {
    localStorage.setItem("locale", locale);
  }

  return (
    <>
      <Sidebar onLocaleChange={handleLocaleChange} />
      <MainContent locale={locale} />
    </>
  );
}
```

### Ejemplo 4: Persistiendo el estado en la URL.

En el ejemplo anterior, el estado de la aplicación se guarda en el navegador utilizando la API de LocalStorage. Sin embargo, como veremos a continuación, este método tiene algunas características que, según el caso, pueden resultar ventajas o inconvenientes. Veamos un ejemplo donde usar LocalStorage es limitante: Imaginemos que queremos modificar la aplicación anterior para que los usuarios puedan compartir el enlace a la aplicación con un estado determinado. Es decir, que yo pueda compartir un enlace a mi aplicación mostrando el texto `martes, 2 de mayo, 9:35:08`.

En este momento, si copio la URL y otra persona la abre, verá un texto completamente diferente según la hora en que lo abra y el idioma predeterminado de su navegador. Aunque este ejemplo puede parecer absurdo, pensemos en una aplicación como Google Maps, donde la capacidad de compartir enlaces representando un estado concreto de la aplicación como unas coordenadas o una ubicación específica es una característica fundamental. ¿Cómo podemos lograr esto?


Una opción es modificar la aplicación para guardar y recuperar la `fecha` y el `locale` desde la URL. Para ello podemos crear un `servicio` que exporte una una función con estos comportamientos. En primer lugar para obtener la fecha de la URL:

```ts
/**
 * Obtiene el valor de la fecha de la URL.
 * Si el valor no existe lo crea y lo persiste en la URL.
 */
function getDateAndPersistValueInURL(): Date {
  // Obtenemos internamente los search parameters
  const search = new URLSearchParams(window.location.search);
  // Inicializamos una variable con la fecha actual
  const now = new Date();
  // Creamos un objeto search donde se almacenan los query parameters. const search = new URLSearchParams(window.location.search);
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

Otra similar para obtener el `locale`:

```ts
/**
 * Obtiene el valor de la fecha de la URL.
 * Si el valor no existe lo crea y lo persiste en la URL.
 */
function getDateAndPersistLocaleInURL(): string {
  // Obtenemos internamente los search parameters
  const search = new URLSearchParams(window.location.search);
  // Obtenemos el query parameter "date"
  const locale = search.get("locale");
  // Si date no existe
  if (!locale) {
    // Creamos una nueva URL a partir de la actual
    const newUrl = new URL(window.location.href);
    // Inicializamos una variable con el locale actual
    const currentLocale = navigator.language ?? "en-US";
    // Añadimos un parámetro date a esa URL con el valor de "now"
    newUrl.searchParams.set("locale", currentLocale);
    // Navegamos a esa nueva URL
    window.location.href = newUrl.href;
    return currentLocale;
  }
  // Es el date existe simplemente devolvemos su fecha asociada
  return locale;
}
```

Por último, el servicio exportará una función para persistir el `locale` en la URL específicamente:

```ts
function persistLocale(locale: string) {
  const search = new URLSearchParams(window.location.search);
  // Creamos una nueva URL a partir de la actual
  const newUrl = new URL(window.location.href);
  // Guardamos el locale
  newUrl.searchParams.set("locale", locale);
  // Navegamos a esta url
  window.location.href = newUrl.href;
}
```

A continuación presentamos los cambios en el resto de la aplicación. A grandes rasgos consisten en utilizar este servicio en los diferentes componentes, empezando por `App`:

```ts
export default function App() {
  const locale = urlService.getDateAndPersistLocaleInURL();

  function handleLocaleChange(locale: string) {
    urlService.persistLocale(locale);
  }

  return (
    <div className="App">
      <Sidebar initialLocale={locale} onLocaleChange={handleLocaleChange} />
      <MainContent locale={locale} />
    </div>
  );
}
```

Este componente utilizará el servicio para obtener el locale y actualizarlo cuando el `Sidebar` llame a `onLocaleChange`.  En el `Sidebar` es necesario añadir una nueva propiedad `initialLocale` a través de la cual se le dará un valor inicial al estado del input:

```ts
interface ISidebarProps {
  initialLocale: string;
  onLocaleChange: (locale: string) => void;
}

export default function Sidebar(props: ISidebarProps) {
  /**
   * El estado interno del componente se inicializa
   * con el valor pasado a través de la propiedad.
   */
  const [state, setState] = useState({
    input: props.initialLocale,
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

Por último el `MainContent` se actualiza para obtener la fecha desde el servicio:

```ts
interface IProps {
  locale: string;
}


export default function MainContent(props: IProps) {
  // Obtenemos la fecha desde el servicio directamente
  const date = urlService.getDateAndPersistValueInURL();

  return (
    <main>
      <pre>
        <time dateTime={date.toISOString()}>
          {dateService.formatDate(props.locale, date)}
        </time>
      </pre>
    </main>
  );
}
```

Gracias a todo esto conseguimos recrear el estado relevante de la aplicación a partir de la URL. Esta técnica se conoce como [deep linking](https://es.wikipedia.org/wiki/Enlace_profundo).

Esta técnica ofrece ventajas claras desde el punto de vista de la usabilidad y, lo que es más interesante desde el punto de vista del desarrollo. A grandes rasgos, el *Deep Linking* nos permite reproducir un estado y, por tanto, nos facilita la depuración de aplicaciones de forma relativamente sencilla.

Si recibiesemos un informe de error del tipo: *El usuario se queja de que la aplicación no le funciona, esta es la URL* y tras investigar un poco, vemos que esta es la URL que da error: [http://127.0.0.1:5173/?date=2023-05-02T07%3A55%3A39.927Z&locale=jap](http://127.0.0.1:5173/?date=2023-05-02T07%3A55%3A39.927Z&locale=jap). Simplemente viendo la URL podemos ver que el valor de `locale` es `jap`. Y investigando un poco veríamos que `jap` no es un valor válido (los únicos valores permitidos para el japones son `jp` y `ja_JP`).

Tradicionalmente en la URL simplemente indicamos la *página* en la que se encuentra el usuario, `/dashboard`, `/ticket-details`, `/confirm-booking` pero rara vez la utilizamos para reflejar si un menú está desplegado, si un modal está abierto o incluso el texto introducido en un campo concreto. Esto hace que los desarrolladores almacenen en el estado muchas más variables de las estrictamente necesarias y que se pierda simplicidad, facilidad de desarrollo y usabilidad.

Un ejemplo de deep linking donde gran parte del estado de la aplicación se refleja en la URL es Google Maps. Google maps almacena muchísima información en la URL, la latitud, la longitud, el zoom, o incluso un identificador de un restaurante concreto.

Por ejemplo si buscamos restaurantes cerca de `pontevedra` la URL cambia a: *https://www.google.com/maps/search/restaurantes/@42.431465,-8.6459253,17.18z*.

Si hago click en uno de ellos, hago click en la primera reseña y expando la primera foto de la misma la url cambia a: *https://www.google.com/maps/place/La+Plater%C3%ADa/@42.4318586,-8.645273,3a,75y,90t/data=!3m7!1e2!3m5!1sAF1QipPSM9jLzzaGAmCLTxIFvN3DSG0IbcspxNZyWMH3!2e10!6shttps:%2F%2Flh5.googleusercontent.com%2Fp%2FAF1QipPSM9jLzzaGAmCLTxIFvN3DSG0IbcspxNZyWMH3%3Dw150-h150-k-no-p!7i4032!8i3024!4m11!1m2!2m1!1srestaurantes!3m7!1s0xd2f71c5bbde4b8d:0x56e1b950dc181cf6!8m2!3d42.4318586!4d-8.645273!9m1!1b1!16s%2Fg%2F12ll16gwm*

Si alguien abre esa URL debería ver exáctamente la misma foto de una pizza que yo estoy viendo.

#### Entonces, ¿debemos persistir todo el estado en la URL?

¡Absolutamente no! El deep linking es una herramienta que conviene conocer y dominar. Además de sus ventajas en la interfaz de usuario y experiencia del usuario, también ofrece beneficios para el desarrollo al facilitar el razonamiento y la depuración de aplicaciones. Sin embargo, hay una serie de problemas y limitaciones que debemos tener en cuenta, especialmente el hecho de que **los datos de la URL son públicos y quedan almacenados en el historial del navegador.**

Imaginemos un formulario de "inicio de sesión" en el que los desarrolladores han decidido persistir absolutamente todo en la URL, de modo que a medida que el usuario escribe su nombre de usuario y contraseña, estos datos se almacenan en la URL. En un momento dado, la URL podría tener esta forma:

*wwww.example.com/login?username=iagolast&password=123456*

Es evidente que esto plantea un riesgo significativo para la seguridad y, además, no aporta ninguna ventaja en términos de interfaz de usuario ni experiencia del usuario.

### Ejemplo 4: Añadiendo persistencia en el servidor (fetch)

Las técnicas que hemos visto anteriormente sirven para representar el estado en el cliente. Sin embargo, en ciertas aplicaciones, es necesario almacenar los datos en un servidor central desde donde puedan ser recuperados por el cliente en cualquier momento.

Pensemos de nuevo en Google Maps. Google Maps no almacena fotos en alta resolución de la tierra en el dispositivo del usuario. En cambio, cartografía y guarda datos actualizados de la superficie terrestre en su servidor. Cada vez que un usuario abre la aplicación, esta detecta su latitud y longitud, y solicita al servidor la porción de "mapa" actualizada para esa ubicación.

Otro ejemplo podría ser la aplicación de un banco, donde cada vez que el usuario abra la aplicación, esta solicite al servidor del banco la lista actualizada de transacciones del usuario. Las transacciones se almacenan en el servidor del banco y la aplicación se las descarga y las muestra cuando el usuario las solicita.

La comunicación con el servidor es un tema lo suficientemente interesante como para dedicarle un capítulo entero. Sin embargo, por ahora, vamos a limitarnos a estudiar algunos aspectos generales. Comencemos explorando la relación entre el estado y la comunicación asíncrona, utilizando como ejemplo una aplicación de pronóstico del tiempo. Para simplificar, crearemos una aplicación que simplemente muestre la previsión diaria para Pontevedra, utilizando la API de Open-Meteo.

Open meteo nos ofrece un endpoint `forecast` que nos devuelve la previsión para una localización concreta. Por ejemplo, la previsión para Pontevedra se puede obtener en la siguiente URL:

https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true

La aplicación funcionará de la siguiente forma:

- El usuario abre la web-app.
- La aplicación solicita al servidor la previsión para Pontevedra.
- El servidor contesta con un JSON con la previsión para Pontevedra.
- La aplicación muestra la previsión obtenida de forma adecuada.

La previsión meteorológica se representa mediante un código de dos dígitos cuyo significado viene dado por la WMO https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM. `00` significa "día despejado" y `21` significa "lluvisoso".

Para implementar esta aplicación es suficiente con almacenar la previsión meteorológica en un estado:

```ts
const [state, setState] = useState("00");
```

Y añadir un efecto que se ejecute al montar el componente y que solicite la previsión al servidor:

> Nota: Es recomendable entender [como funciona useEffect](https://react.dev/reference/react/useEffect) para entender esta sección. También es importante saber [cuando no utilizarlos](https://react.dev/learn/you-might-not-need-an-effect). Personalmente rara vez utilizo efectos y en su lugar utilizo librerías como react-query.

```ts
/**
 * Este efecto se ejecutará cada vez que se monte el componente.
 */
useEffect(() => {
  // Realiza una petición al servidor de previsión meteorológica
  fetch(
    "https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true"
  )
    // Obtiene la respuesta en formato JSON
    .then((response) => response.json())
    // Guarda la predicción en el estado
    .then((data) => setState(data.current_weather.weathercode));
}, []);
```

Este código tiene un par de problemas que hacen que la experiencia de usuario no sea buena. Para ver este problema de forma clara vamos a asumir que la API tarda 5 segundos en contestar y repasar el flujo de ejecución:

- El usuario abre la web app.
  - La aplicación realiza la petición al servidor
    - Como el estado por defecto es `00`, el usuario ve "día despejado" en la previsión.
  - 5 segundos mas tarde el servidor contesta con el código `22` que significa "nieve".
  - La aplicación se actualiza para indicar "nieve".

Vemos que durante 5 segundos el usuario ve unos datos erroneos porque la aplicación aún no ha obtenido los datos adecuados. Una posible solución sería
establecer el estado a `undefined` y mostrar un spinner mientras se obtienen los datos.

```ts
function AppDelTiempo() {
  // El estado inicial es undefined
  const [state, setState] = useState(undefined);

  // Se obtienen los datos al montar el componente
  useEffect(() => {
    fetch(
      "https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true"
    )
      .then((response) => response.json())
      .then((data) => setState(data.current_weather.weathercode));
  }, []);

  // Se muestra un spinner si no hay prediccion
  if (state === undefined) {
    return <Spinner />;
  }

  return <Forecast code={state} />;
}
```

Esta solución es mucho mejor. Sin embargo, ¿qué pasa si la petición al servidor falla? ¿Y si el servidor está caído? ¿O si el usuario no tiene conexión a internet? En todos estos casos, el valor del estado no se actualizará y el usuario verá una pantalla de carga indefinida, creando una situación muy frustrante (que, creo, todos hemos experimentado) en la que no es posible determinar si la aplicación está rota o simplemente está cargando.

Por lo tanto, existen tres posibles situaciones en las que la aplicación puede encontrarse:

- La petición al servidor se está realizando.
- La petición al servidor ha fallado.
- La petición al servidor ha tenido éxito.

Estas tres situaciones deben representarse en el estado de nuestra aplicación para proporcionar una experiencia de usuario adecuada. Veamos el código resultante:

```ts
function AppDelTiempo() {
  /**
   * El estado tiene dos atributos fundamentales:
   * - state: que puede ser "loading", "error" o "success"
   * - data: que contiene los datos de la previsión
   */
  const [state, setState] = useState({
    state: "loading", // El estado inicial es "loading"
    data: undefined,
  });

  useEffect(() => {
    fetch(
      "https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true"
    )
      .then((response) => response.json())
      // Cuando la petición se completa con éxito, actualizamos el estado a "success"
      .then((data) => setState(state: 'success',  data: data.current_weather.weathercode))
      // Cuando la petición falla, actualizamos el estado a "error"
      .catch((err) => setState(state: 'error',  data: undefined));
  }, []);

  // Si el estado es "loading" mostramos un spinner
  if (state.state === 'loading') {
    return <Spinner />;
  }
  // Si el estado es "error" mostramos un mensaje de error genérico
  if (state.state === 'error') {
    return <ErrorMessage />;
  }
  // Si el estado es "success" mostramos la previsión
  return <Forecast code={state} />;
}
```

Una crítica que le podemos hacer a esta aplicación es que el usuario no puede decidir las coordenadas o ciudad de las que quiere obtener la previsión meteorológica. Como hemos visto en este capítulo para añadir esta funcionalidad tendremos que añadir dos nuevas variables `lat` y `lon` a nuestro estado.

Una primera opción es persistir en el estado de la aplicación en el estado de React `useState`:

```ts
import { useEffect, useState } from "react";

interface IState {
  state: "loading" | "success" | "error";
  data: number | undefined;
  lat: string;
  lon: string;
}

export default function AppDelTiempo() {
  /**
   * Es estado se modifica añadiendo latitud y logitud
   */
  const [state, setState] = useState<IState>({
    state: "loading",
    data: undefined,
    lat: "42.4310000",
    lon: "-8.6443500",
  });

  function handleLatChange(e: React.ChangeEvent<HTMLInputElement>) {
    setState({ ...state, lat: e.target.value });
  }

  function handleLonChange(e: React.ChangeEvent<HTMLInputElement>) {
    setState({ ...state, lon: e.target.value });
  }

  useEffect(() => {
    fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${state.lat}&longitude=${state.lon}&current_weather=true`
    )
      .then((response) => response.json())
      .then((data) => {
        setState((s) => ({
          ...s,
          state: "success",
          data: data.current_weather.weathercode,
        }));
      })
      .catch((err) =>
        setState((s) => ({ ...s, state: "error", data: undefined }))
      );
  }, [state.lat, state.lon]);

  if (state.state === "loading") {
    return <div> loading </div>;
  }

  if (state.state === "error") {
    return <div> Error </div>;
  }

  return (
    <>
      <aside>
        <input
          type="text"
          value={state.lat}
          onChange={handleLatChange}
        />
        <input
          type="text"
          value={state.lon}
          onChange={handleLonChange}
        />
      </aside>
      <main>
        <Forecast code={state.data} />
      </main>
    </>
  );
}
```

El problema surge cuando recargamos la página y perdemos los datos de latitud y longitud. Una solución sería guardar los datos persistiéndolos en localstorage o en la URL. Por motivos didácticos, vamos a optar por persistirlos en la URL:

```ts
import { useEffect, useState } from "react";

interface IState {
  state: "loading" | "success" | "error";
  data: number | undefined;
}

export default function AppDelTiempo() {
  /**
   * Latitud y longitud se extraen de la query string de la URL
   */
  const searchParams = new URLSearchParams(window.location.search);
  const lat = searchParams.get("lat") ?? "42.4310000";
  const lon = searchParams.get("lon") ?? "-8.6443500";

  /**
   * El estado refleja la carga de datos
   */
  const [state, setState] = useState<IState>({
    state: "loading",
    data: undefined,
  });

  useEffect(() => {
    fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true`
    )
      .then((response) => response.json())
      .then((data) => {
        setState((s) => ({
          ...s,
          state: "success",
          data: data.current_weather.weathercode,
        }));
      })
      .catch((err) =>
        setState((s) => ({ ...s, state: "error", data: undefined }))
      );
  }, [lat, lon]);

  if (state.state === "loading") {
    return <div> loading </div>;
  }

  if (state.state === "error") {
    return <div> Error </div>;
  }

  return (
    <>
      <aside>
        {/* Podemos basarnos en el comportamiento por defecto del navegador */}
        <form>
          <input name="lat" type="text" defaultValue={lat} />
          <input name="lon" type="text" defaultValue={lon} />
          <button type="submit">Go</button>
        </form>
      </aside>
      <main>
        <Forecast code={state.data} />
      </main>
    </>
  );
}
```

En este ejemplo hemos realizado algunos cambios:

- La información meteorológica se almacena en el servidor y el cliente solo hace peticiones de datos cuando es necesario.
- El estado del cliente consiste en: coordenadas, estado de la petición (que incluye el estado de la red) y datos de la previsión meteorológica.
  - El estado de la petición se gestiona mediante la API `useState` de React. Es un estado local que no se persiste y se pierde al recargar la página.
  - Las coordenadas se extraen de la URL. Esto permite recargar la página sin perder los datos y compartir una predicción de manera sencilla.

Para las coordenadas, hemos utilizado componentes no controlados y un formulario. El formulario aprovecha el comportamiento predeterminado del navegador, de modo que cada vez que se envía, la página se actualiza con las nuevas coordenadas.

### Ejemplo 5: Añadiendo autenticación y autorización

En el ejemplo anterior, hemos explorado de manera superficial cómo funciona una aplicación moderna en la que el servidor almacena y comunica datos, mientras que el cliente los solicita y muestra. También hemos visto diversas formas de persistir el estado en el cliente, todas diseñadas para mejorar la experiencia del usuario al permitir indicar si la aplicación está cargando, compartir la previsión o recargar la página sin perder datos y tener que comenzar de nuevo.

Sin embargo, ¿qué sucedería si tuviéramos una aplicación en la que los datos son privados en lugar de públicos? ¿Cómo podemos asegurar que el servidor solo envíe datos a usuarios autorizados?

Para ilustrar esta situación, consideremos un nuevo ejemplo: una aplicación ficticia que muestra las transacciones bancarias de un usuario.

Imaginemos que el servidor proporciona una API con un punto final `/transactions` que devuelve las transacciones de un usuario específico. La pregunta es: ¿cómo podemos informar al servidor sobre qué usuario se trata? Además, ¿cómo puede el servidor estar seguro de que la solicitud es legítima, es decir, que el usuario que hace la solicitud es realmente el dueño de las transacciones?

Una primera solución a este problema sería agregar dos nuevos parámetros, `username` y `password`, en cada solicitud. Esto permitiría que el servidor identifique a qué usuario nos referimos utilizando el primer parámetro, y utilice el segundo para verificar que tenemos los permisos necesarios y no se filtren las transacciones a usuarios malintencionados:

```
GET /transactions?username=alice&password=1234
```

> Nota: Es importante mencionar que la solución presentada anteriormente es incorrecta y no segura para el manejo de autenticación en aplicaciones web. Almacenar contraseñas en el cliente y enviarlas en cada solicitud es una práctica insegura, ya que expone las contraseñas y facilita su robo por parte de atacantes.

Asumiendo que esta solución es incorrecta pero la estamos utilizando con fines ilustrativos, surge la pregunta de dónde guardar este estado de usuario y contraseña.

Una de las opciones sería guardar el usuario y la contraseña en el estado de React utilizando el hook `useState`. En esta opción, al abrir la aplicación, solicitaríamos al usuario que ingrese sus credenciales a través de un formulario y luego las almacenaríamos en una variable de estado.

Luego, en cada solicitud que se haga al servidor, se adjuntarían los parámetros `username` y `password` para que el servidor pueda verificar la legitimidad de la solicitud. Sin embargo, es fundamental recalcar que almacenar contraseñas de esta manera es peligroso y poco seguro, ya que expone las contraseñas y facilita su robo por parte de posibles atacantes. Esta solución es inadecuada y no se debe utilizar en aplicaciones reales.

```ts
function App() {
  const [state, setState] = useState({
    username: "",
    password: "",
  });

  function handleLogin() { ... }

  if (!state.username || !state.password) {
    return <LoginForm onLogin={handleLogin} />;
  }

  return <TransactionList username={state.username} password={state.password}  />
}

interface ITransactionListProps {
  username: string;
  password: string;
}

function TransactionList(props: ITransactionListProps) {
  const [state, setState] = useState({
    transactions: [],
  });

  useEffect(() => {
    fetch(`www.example.com/transactions?username=${props.username}&password=${props.password}`)
    .then(res => res.json())
    .then(transactions => {
      setState({...state, transactions})
    });

  }, [])
}
```

El problema de esta opción es que el estado de React reside en la "memoria". Esto significa que en cuanto se recargue la página, se realizará un "logout" involuntario y el usuario tendrá que volver a introducir sus datos. Para evitar esto, podríamos optar por la segunda alternativa: guardar los datos en la URL. Sin embargo, no parece una buena idea que el nombre de usuario y la contraseña sean visibles para todo el mundo en la barra del navegador.

Queda claro que la única opción segura para almacenar este tipo de datos _sensibles_ es utilizar alguna de las formas de persistencia que nos ofrecen los navegadores: cookies y almacenamiento local (storage).

Veamos un ejemplo utilizando sessionStorage:

```ts
import { useEffect, useState } from "react";

interface IState {
  username: string;
  password: string;
  state: "loading" | "success" | "error";
  data: Array<{ name: string; amount: number }>;
}

export default function AppDelBanco() {
  /**
   * El estado refleja la carga de datos
   */
  const [state, setState] = useState<IState>({
    data: [],
    password: sessionStorage.getItem("password") || "",
    state: "loading",
    username: sessionStorage.getItem("username") || "",
  });

  function fetchData(args: { username: string; password: string }) {
    if (!args.username || !args.password) {
      return setState((s) => ({ ...s, state: "success", data: [] }));
    }
    return fetch(
      `/transactions.json?username=${encodeURIComponent(
        args.username
      )}&password=${encodeURIComponent(args.password)}`
    )
      .then((response) => response.json())
      .then((data) => {
        setState((s) => ({
          ...s,
          state: "success",
          data: data,
        }));
      })
      .catch((err) =>
        setState((s) => ({ ...s, state: "error", data: [] }))
      );
  }

  function handleLoginSubmit(e: React.FormEvent<HTMLFormElement>) {
    // Prevent the browser from reload the page
    e.preventDefault();

    // @ts-expect-error We know that elements has a field called username
    const username = e.target.elements.username.value;
    // @ts-expect-error We know that elements has a field called password
    const password = e.target.elements.password.value;

    sessionStorage.setItem("username", username);
    sessionStorage.setItem("password", password);

    setState((s) => ({ ...s, username, password }));
  }

  function handleLogoutClick() {
    sessionStorage.setItem("username", "");
    sessionStorage.setItem("password", "");

    setState((s) => ({ ...s, username: "", password: "" }));
  }

  useEffect(() => {
    fetchData({ username: state.username, password: state.password });
  }, [state.password, state.username]);

  if (state.state === "loading") {
    return <div> loading </div>;
  }

  if (state.state === "error") {
    return <div> Error </div>;
  }

  return (
    <>
      <aside>
        {state.username ? (
          <div>
            {" "}
            Hello {state.username}
            <button onClick={handleLogoutClick}>Logout</button>
          </div>
        ) : (
          <form onSubmit={handleLoginSubmit}>
            <input
              placeholder="username"
              name="username"
              type="text"
            />
            <input
              placeholder="password"
              name="password"
              type="password"
            />
            <button type="submit">Login</button>
          </form>
        )}
      </aside>
      <main>
        <pre>{JSON.stringify(state.data, null, 2)}</pre>
      </main>
    </>
  );
}
```

Lo primero que debemos entender es que React vuelve a renderizar los componentes cuando se producen cambios el estado de React (definido usando la función `useState`).

Como mencionamos anteriormente, no podemos guardar directamente el nombre de usuario y la contraseña en el estado de React, ya que este no se mantiene persistente. Por lo tanto, la opción es almacenarlos en `sessionStorage` y sincronizarlos con el estado de React.

Para lograr esta sincronización, debemos tener en claro los puntos en los que se modifica la autenticación:

- Valor inicial
- Inicio de sesión (login)
- Cierre de sesión (logout)

El valor inicial se establece en la llamada a `useState` y se puede obtener del `sessionStorage`:

```ts
const [state, setState] = useState<IState>({
  // El valor inicial de data es un array vacío
  data: [],
  // El valor inicial de state es "loading"
  state: "loading",
  // El valor inicial de password se extrae de sessionStorage
  password: sessionStorage.getItem("password") || "",
  // El valor inicial de username se extrae de sessionStorage
  username: sessionStorage.getItem("username") || "",
});
```

El login se produce cuando el usuario envía el formulario de login. Esto ejecuta la función `handleLoginSubmit` que se encarga de guardar los datos en el `sessionStorage` y en el estado de React:

```ts
function handleLoginSubmit(e: React.FormEvent<HTMLFormElement>) {
  // 1. Evitamos que el navegador recargue la página (es el comportamiento por defecto)
  e.preventDefault();

  // 2. Extraemos los datos del formulario utilizando target.elements.
  const username = e.target.elements.username.value;
  const password = e.target.elements.password.value;

  // 3. Persistimos los datos en el sessionStorage
  sessionStorage.setItem("username", username);
  sessionStorage.setItem("password", password);

  // 4. Notificamos a React de que el estado ha cambiado (esto producirá un re-render)
  setState((s) => ({ ...s, username, password }));
}
```

El proceso inverso se produce cuando el usuario hace click en el botón de logout. Esto ejecuta la función `handleLogoutClick` que se encarga de borrar los datos del `sessionStorage` y del estado de React:

```ts
function handleLogoutClick() {
  // 1. Borramos los datos del sessionStorage
  sessionStorage.setItem("username", "");
  sessionStorage.setItem("password", "");
  // 2. Notificamos a React de que el estado ha cambiado (esto producirá un re-render)
  setState((s) => ({ ...s, username: "", password: "" }));
}
```

Por último, debemos mencionar que contamos con un efecto de React que se ejecutará cuando cambien `username` o `password`. Este efecto tiene la responsabilidad de invocar la función `fetchData`, que a su vez se encarga de realizar la llamada a la API y actualizar el estado de React con los datos proporcionados por la API:

```ts
useEffect(() => {
  fetchData({ username: state.username, password: state.password });
}, [state.password, state.username]);
```

## ¿Cómo comunicar el estado entre componentes?

Hasta este punto, hemos explorado diversas formas de persistir el estado:

- Variables locales
- Estado local de React (`useState`)
- La URL
- Almacenamiento en el navegador (cookies, sessionStorage, localStorage, IndexedDB, etc.)

Entre todas estas alternativas, la URL y las variables de navegador actúan como variables globales accesibles para todos los componentes.

Es importante recordar que React no reacciona a cambios en estas variables globales y que solamente el estado local de React (creado mediante `useState`) provocará un nuevo renderizado de los componentes al cambiar. En los ejemplos anteriores, solo hemos utilizado unos pocos componentes, lo que hace que sea relativamente sencillo entender cómo se comunica el estado entre ellos. No obstante, en una aplicación real, habrá numerosos componentes, lo que complicará la gestión y la comunicación del estado, convirtiéndola en una tarea compleja.

A lo largo del tiempo se han propuesto diversas soluciones, siendo Redux la más conocida aunque, en mi opinión, en lugar de simplificar, tiende a complicar las cosas.

En esta sección, exploraremos cómo llevar a cabo una gestión adecuada del estado utilizando únicamente los contextos de React y una técnica conocida como **flotación del estado**.

### One way data flow

Antes de adentrarnos en detalles, es importante comprender un concepto fundamental cuando hablamos de aplicaciones frontend, conocido como el _flujo de datos unidireccional_, también referido como _"One-way data flow"_. Esta técnica, ampliamente utilizada en la programación reactiva funcional, implica que los datos tienen un único camino para ser transferidos a otras partes de la aplicación. En esencia, esto significa que los **componentes hijos no pueden actualizar directamente los datos provenientes de su componente padre. Los componentes hijos solamente tienen la capacidad de notificar al componente padre que ha ocurrido un evento, y es el componente padre quien debe actualizar el estado en respuesta a esta notificación.** Como resultado de esta actualización, se desencadenará un nuevo proceso de renderizado en los componentes hijos, reflejando así el nuevo estado.

El flujo de datos unidireccional es un principio fundamental presente en varios de los principales frameworks modernos, como React, Angular y Vue.js y como programadores debemos tenerlo presente en todo momento.

En React, los datos que fluyen desde un componente padre a sus componentes hijos se denominan "props" (propiedades), y debido a su diseño, React no admite el enlace de datos bidireccional. En otras palabras, los componentes hijos no pueden actualizar directamente el estado de su componente padre. Esta limitación asegura una arquitectura predecible en cuanto al flujo de datos.En React, el flujo de datos se desarrolla de la siguiente manera:

1. El componente padre mantiene un estado y lo comparte entre sus diversos hijos.
2. El componente padre proporciona _"callbacks"_ a los hijos a través de las propiedades.
3. Estos callbacks son funciones que los hijos pueden ejecutar cuando ocurren eventos específicos.
4. Los componentes hijos pueden ejecutar las funciones suministradas por el padre.
5. Al ejecutarse una función, el componente padre actualiza su estado.
6. React detecta los cambios en el estado y actualiza los componentes con el nuevo estado.
7. Los componentes hijos reciben el nuevo estado y se actualizan en consecuencia.

```ts
function Parent() {
  const [state, setState] = useState({
    count: 0,
  });

  /**
   * Callback que se ejecuta cuando el hijo notifica un click
   */
  function handleClick() {
    setState((s) => ({ ...s, count: s.count + 1 }));
  }
  /**
   * El padre (App) inyecta al hijo el valor del contador (count) y el callback (handleClick)
   *
   * Es impotante entender que el hijo no modifica directamente el estado del padre sino que dispara el
   * evento onClick que a su vez ejecuta el callback handleClick que se encarga de actualizar el estado en el padre.
   *
   */
  return <Child onClick={handleClick} count={state.count} />;
}
```

### Flotando el estado

Ahora que comprendemos los tipos de estados disponibles y cómo funciona el flujo de datos unidireccional, podemos establecer una pauta para compartir el estado entre los diversos componentes de una aplicación de gran envergadura.

Como regla general, **debemos ubicar el estado lo más cerca posible del componente que lo utiliza dentro del árbol de componentes**. Esto significa que el estado debe residir tan abajo y cercano al componente que lo requiere como sea posible. Solo en casos donde necesitemos compartir ese estado entre dos o más componentes, debemos "flotar" dicho estado hacia el componente padre de todos ellos.

Vamos a ilustrar esto con un ejemplo: un validador de contraseñas.

```ts
import { useState } from "react";

export default function ValidadorDeContraseñas() {
  const [state, setState] = useState({
    password: "",
  });

  return (
    <main>
      <h1>Validador de contraseñas</h1>
      <div>
        <PasswordInput />
      </div>
    </main>
  );
}

function PasswordInput() {
  const [state, setState] = useState({
    password: "",
    isPasswordVisible: false,
  });

  return (
    <div>
      <label htmlFor="password">Contraseña</label>
      <input
        id="password"
        type={state.isPasswordVisible ? "text" : "password"}
        value={state.password}
        onChange={(e) =>
          setState((s) => ({ ...s, password: e.target.value }))
        }
      />
      <button
        onClick={() =>
          setState((s) => ({
            ...s,
            isPasswordVisible: !s.isPasswordVisible,
          }))
        }
      >
        {state.isPasswordVisible ? "Ocultar" : "Mostrar"}
      </button>
    </div>
  );
}
```

En este ejemplo, tenemos un componente padre llamado `ValidadorDeContraseñas`, que contiene un componente hijo llamado `PasswordInput`.

El componente `PasswordInput` es un componente no controlado que posee su propio estado. Dicho estado incluye dos propiedades: una para representar la contraseña en sí misma y otra para controlar si esta debe ser visible para el usuario o no.

Cada vez que el usuario modifica la contraseña, se activa el callback `onChange` del elemento `input`, lo cual provoca un proceso de renderizado del componente con la nueva contraseña. Del mismo modo, cuando el usuario hace clic en el botón para mostrar/ocultar la contraseña, se ejecuta el callback `onClick` del botón, lo que desencadena otro proceso de renderizado del componente con la contraseña visible u oculta.

Ahora, imaginemos que deseamos presentar un mensaje al usuario que indique los requisitos necesarios para que la contraseña sea considerada segura.

Esta funcionalidad se implementará en un componente independiente llamado `PasswordErrors`, el cual se encargará de mostrar los errores asociados con la contraseña. Dicho componente recibirá la contraseña como una propiedad y proporcionará un mensaje de error si la contraseña no cumple con los requisitos establecidos. Por simplicidad, el único requisito que se considerará es que la contraseña debe contener al menos 8 caracteres.

```ts
interface IPasswordErrorProps {
  password: string;
}

function PasswordErrors(props: IPasswordErrorProps) {
  if (props.password.length >= 8) {
    return null;
  }
  return <p>La contraseña debe tener al menos 8 caracteres</p>;
}
```

El componente App nos queda de la siguiente forma:

```ts
export default function ValidadorDeContraseñas() {
  return (
    <main>
      <h1>Validador de contraseñas</h1>
      <PasswordInput />
      <PasswordErrors password="????" />
    </main>
  );
}
```

En esta situación, nos encontramos por primera vez con la necesidad de compartir un fragmento de estado. Debemos comunicar la contraseña ingresada en `PasswordInput` al componente `PasswordErrors`, de modo que este pueda mostrar el mensaje de error correspondiente.

La técnica más sencilla para lograr esto se conoce como **flotar el estado**. Flotar el estado implica trasladar el fragmento de estado que deseamos compartir al ancestro común más cercano de los componentes que lo necesitan. En este caso, el ancestro común más cercano de `PasswordInput` y `PasswordErrors` es `ValidadorDeContraseñas`.

En consecuencia, el estado que deseamos compartir es la contraseña en sí. Dado que la contraseña se encuentra en el componente `PasswordInput`, debemos trasladar este estado al componente `ValidadorDeContraseñas`.

```ts
export default function ValidadorDeContraseñas() {
  /**
   * El estado se flota al componente padre
   */
  const [state, setState] = useState({
    password: "",
  });

  return (
    <main>
      <h1>Validador de contraseñas</h1>
      <PasswordInput
        onChange={(password) => setState((s) => ({ ...s, password }))}
        password={state.password}
      />

      <PasswordErrors password={state.password} />
    </main>
  );
}
```

```ts
interface IPasswordInputProps {
  password: string;
  onChange: (password: string) => void;
}

/**
 * PasswordInput pasa a ser un componente controlado.
 *
 * El valor de la contraseña se pasa por propiedad y recibe un callback
 * para notificar que el usuario ha cambiado el valor del input.
 *
 * El componente mantiene un estado propio para saber si la contraseña es visible o no.
 */
function PasswordInput(props: IPasswordInputProps) {
  const [state, setState] = useState({
    isPasswordVisible: false,
  });

  return (
    <div>
      <label htmlFor="password">Contraseña</label>
      <input
        id="password"
        type={state.isPasswordVisible ? "text" : "password"}
        value={props.password}
        onChange={(e) => props.onChange(e.target.value)}
      />
      <button
        onClick={() =>
          setState((s) => ({
            ...s,
            isPasswordVisible: !s.isPasswordVisible,
          }))
        }
      >
        {state.isPasswordVisible ? "Ocultar" : "Mostrar"}
      </button>
    </div>
  );
}
```

```ts
interface IPasswordErrorProps {
  password: string;
}
/**
 * El componente PasswordErrors recibe la contraseña por propiedad y renderiza los errores.
 */
function PasswordErrors(props: IPasswordErrorProps) {
  if (props.password.length >= 8) {
    return null;
  }
  return <p>La contraseña debe tener al menos 8 caracteres</p>;
}
```

#### Context API

En ocasiones especiales, puede ser necesario compartir un estado entre múltiples componentes dentro del árbol de componentes. En tales casos, la técnica de "flotar el estado" podría volverse tediosa, ya que el estado debería atravesar múltiples capas del árbol de componentes, compartiendo la misma variable entre todos ellos.

Un ejemplo típico es el tema de la aplicación (oscuro/claro). Imaginemos que la aplicación cuenta con miles de componentes en su árbol y cada uno de ellos debe conocer si el usuario está en el modo oscuro o claro para renderizarse correctamente. ¿Tiene sentido que todos ellos reciban obligatoriamente una propiedad llamada `theme`?

En principio, sí, pero esto puede resultar problemático en cuanto a mantenimiento, ya que el código podría volverse redundante y engorroso. Por esta razón, React nos brinda una API especial llamada Context API, que permite la creación de un estado global que puede ser consumido por cualquier componente dentro del árbol, sin necesidad de pasar el estado a través de todas las capas del mismo.

La web está repleta de ejemplos sobre cómo utilizar esta API, por lo que no entraremos en detalles. En lugar de eso, la mencionaremos y explicaremos algunos casos en los que su uso es apropiado y cuál es su propósito.

El primer caso en el que he visto el uso de la Context API es para evitar lo que se conoce como `prop drilling` (el proceso de pasar las mismas propiedades a través de los distintos elementos del árbol de componentes de una aplicación).

Imaginemos la siguiente estructura de componentes

```
App > Sidebar > Menu > Profile > Avatar
```

En este caso, el componente `Avatar` necesita conocer las iniciales nombre del usuario para poder renderizarse correctamente. El componente `App` es el que tiene acceso al nombre del usuario, por lo que el estado se tiene que pasar por todos los componentes del árbol de componentes hasta llegar al componente `Avatar`.

```ts
function App() {
  // La app tiene acceso a las iniciales del nombre del usuario
  const { initials } = useApp();

  return (
    <div>
      <Sidebar initials={initials} />
    </div>
  );
}

function Sidebar(props: { initials: string }) {
  return (
    <div>
      <Menu initials={props.initials} />
    </div>
  );
}

function Menu(props: { initials: string }) {
  return (
    <div>
      <Profile initials={props.initials} />
    </div>
  );
}

function Profile(props: { initials: string }) {
  return (
    <div>
      <Avatar initials={props.initials} />
    </div>
  );
}

function Avatar(props: { initials: string }) {
  return <div>{props.initials}</div>;
}
```

Puede resultar tentador crear un contexto en el componente `App` que permita a cualquiera de sus descendientes acceder a estas propiedades iniciales y, de este modo, evitar el `prop drilling`.

No obstante, en casos en los que necesitemos valores globales que vayan a ser utilizados por numerosos componentes de la aplicación, y que generarían complicaciones si intentáramos pasarlos manualmente a través de propiedades, puede ser una alternativa trasladarlos a contextos.

Sin embargo, en mi experiencia personal, no representa un problema pasar diversas propiedades a los componentes a lo largo del árbol de manera explícita. De hecho, en ocasiones incluso considero esto beneficioso, ya que permite al programador identificar rápidamente qué propiedades recibe cada componente y de dónde provienen.

## Conclusión

En este capítulo, hemos reflexionado acerca del concepto de estado en una aplicación web. Hemos examinado cómo se define el estado y hemos notado que el frontend puede ser considerado como una función que transforma este estado en una interfaz gráfica de forma determinista.

Además, hemos observado que el estado puede ser persistido de diversas formas, cada una con sus propias ventajas e inconvenientes. También hemos notado que frameworks como React implementan algún sistema que les permite volver a renderizar la vista cuando ciertas variables cambian.

Hemos explorado cómo React nos brinda una API para establecer estados locales mediante `useState`, y hemos examinado las distintas opciones disponibles para persistir el estado de nuestra aplicación: variables locales, estado de React, contexto y variables globales del navegador.

Finalmente, hemos aprendido cómo gestionar el estado en React de manera efectiva para compartirlo entre componentes. Hemos visto cómo, a través de la Context API y flotando el estado, es posible crear una aplicación con numerosos componentes y una arquitectura predecible, sin la necesidad de herramientas como Redux.
