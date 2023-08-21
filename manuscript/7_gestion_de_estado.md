# Gestión de Estado

La gestión del estado es uno de los desafíos más significativos a los que se enfrentan los desarrolladores frontend. La falta de directrices claras en este aspecto puede llevar a un proyecto al fracaso y generar frustración y desmotivación entre quienes trabajan en él, ya que cada tarea pequeña puede convertirse en un problema de gran magnitud.

Entre las consecuencias más habituales de una mala gestión del estado se incluyen una experiencia de usuario deficiente, problemas para mantener el código y un rendimiento deficiente de la aplicación.

En este capítulo, vamos a comenzar analizando el concepto de estado desde una perspectiva teórica para, posteriormente, aplicarlo en la práctica. Examinaremos los distintos lugares donde podemos representar el estado en una aplicación web y exploraremos cómo comunicar los cambios en el estado a los diversos componentes de la interfaz de usuario.

## ¿Qué es el Estado?

En el contexto de una aplicación web, el estado puede definirse como _los valores de un conjunto de variables en un instante determinado_. Estos valores representan la situación exacta en la que se encuentra una aplicación en un momento específico.

En última instancia, podríamos considerar que todas estas variables no son más que valores binarios almacenados en computadoras. Dado que estos valores binarios son difíciles de interpretar y generar por las personas, surgen las llamadas _interfaces humano-máquina_ para facilitar esta interacción.

Por ejemplo, el dinero en nuestra cuenta bancaria es el valor concreto de una variable almacenada en formato binario en el sistema del banco. Cuando una persona desea conocer su saldo, puede hacerlo a través de diversas interfaces. Puede llamar por teléfono al banco, utilizar un asistente de voz conectado a su cuenta, solicitar que le envíen un fax o consultar el saldo en la página web del banco. En todos estos casos, las interfaces cumplen una función similar: transformar ese valor binario que representa el saldo en información interpretable por el usuario.

Podemos entonces concluir que una de las funciones del frontend es actuar como intermediario y traductor. El frontend desempeña la función mágica de transformar un conjunto de valores de variables $v_{1}, v_{2}...v_{n}$ o estado, $S$ en una interfaz web con la que el usuario puede interactuar de manera sencilla $UI$

$$
f(S) = UI
f(v_{1},v_{2}...v_{n}) = UI
$$

O expresado en lenguaje formal:

> El frontend tiene una función $$f$$ que toma como argumento un estado $$S$$, compuesto por un conjunto de valores $$v_{1},v_{2}...v_{n}$$ y devuelve una interfaz $$UI$$ con la que el usuario puede interactuar.

Un siguiente paso en esta reflexión es preguntarse ¿Qué son y de dónde vienen los valores de esas valores? ¿Cómo se generan? ¿Cómo se modifican? ¿Cómo se almacenan y cómo se recuperan?

En su conjunto, estos valores estarán almacenados en variables. Las variables son uno de los primeros conceptos que se abordan en cualquier curso de programación. Las variables no son mas que nombres que damos a los datos y que podemos clasificar de diferentes formas. En nuestro caso vamos a clasificarlas según su origen en valores estáticos o hard-coded y valores dinámicos.

### Valores "hard-coded"

En primer lugar, tenemos los valores "hard-coded". Estos valores no son variables en el sentido tradicional de la palabra, ya que no cambian durante la ejecución del programa. No obstante han de ser tenidos en cuenta como parte del estado según la definición anterior. Dentro de los valores "hard-coded" o estáticos, distinguimos a su vez dos categorías: Las `constantes de dominio` y el propio código.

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

#### Constantes de Dominio

Las constantes de dominio son un tipo de variables que mantienen valores constantes durante la ejecución del programa y solo pueden ser modificadas por el programador.

Un ejemplo podría ser la URL de una API REST o el número máximo de elementos que deseamos solicitar en las peticiones. Estas variables forman parte del estado _S_ porque cambios en sus valores podrán acabar produciendo una interfaz de usuario (_UI_) diferente.

#### Código fuente

Aunque pueda resultar contraintuitivo, el propio código de una aplicación es una variable importante a tener en cuenta dentro del estado S y es además la variable que se modifica con más frecuencia para para corregir errores.

Supongamos un ejemplo, tenemos un programa cuya única funcionalidad es saludar al usuario. Para ello se escribe un componente Hello que recibe un nombre y devuelve un saludo:

```tsx
const Hello1 = ({ name }: { name: string }) => (
  <div>Hola {name}!</div>
);

const Hello2 = ({ name }: { name: string }) => (
  <div>Bienvenido, {name}!</div>
);
```

Como podemos ver en ambos componentes el saludo es diferente. En el primer caso se utiliza la palabra "Hola" y en el segundo caso se utiliza la palabra "Bienvenido". Si el programador desea cambiar el saludo, tendrá que modificar el código fuente de la aplicación.

Vemos por tanto que de forma implícita, el código fuente es una variable que forma parte del estado S de la aplicación y que cambios en el mismo pueden provocar cambios en la interfaz de usuario.

### Valores Dinámicos

Además de los valores estáticos o `hard-coded`, identificamos las variables dinámicas, cuyo valor se conoce exclusivamente en tiempo de ejecución y no depende directamente del programador. Dentro de este grupo, podemos distinguir:

#### Variables de sistema

Incluyen todas aquellos valores que dependen del sistema en el que se ejecute el programa. Por ejemplo el idioma, la fecha y hora, la versión del navegador y del sistema operativo, o el tamaño de pantalla. Dentro de este grupo incluimos tambien a todas aquellas variables presentes en el navegador como `cookies` o `localStorage`

#### Variables de servidor

Se refiere a todos los valores que generalmente se almacenan en una base de datos y se transfieren dinámicamente al cliente utilizando tecnologías como apis REST, GraphQL, RPC, WebSockets o Server-Sent Events.

#### Variables de usuario

Son los valores que el usuario introduce en la aplicación, como texto en formularios, opciones de selección, interacciones con elementos de la interfaz de usuario o incluso la posición del puntero del ratón.

### ¿ Por qué analizar el estado ?

LLegados a este punto es probable que el lector se este preguntando a donde nos lleva este ejercicio tan teórico.

Como se ha mencionado, la tarea del frontend es transformar un estado en una interfaz de usuario _(UI)_. Por lo tanto, verificar el comportamiento de un frontend es tan "simple" como comprobar que, dado un estado _S_ formado por un conjunto de variables _{v1,v2,v3...vn}_ el resultado _(UI)_ es el esperado.

```md
frontend(app, estado) = interfaz
```

La tarea del programador es modificar una pequeña parte de este estado para que el resultado final sea el esperado. Si lo pensamos, cada programa, cada estado dinámico y cada interfaz gráfica pueden representarse como números enteros. Todos ellos estarán almacenados en la memoria del ordenador en algún momento, y por lo tanto, todos ellos pueden representarse con un conjunto arbitrario de unos y ceros, y por lo tanto, con un número.

Sabiendo esto, podríamos decir que una de las tareas del programador es encontrar la función App que dado cualquier conjunto de valores concreto $S$ genere la interfaz de usuario $UI$ adecuada:

```
App(S) = UI
```

Para demostrar que el software es correcto y que funciona perfectamente en todos los casos podríamos aplicar la fuerza bruta y comprobar que para cada posible estado S, la interfaz obtenida es la esperada. El problema es que el número de valores posibles de S es infinito por lo que tenemos que aplicar toda nuestra inteligencia para tomar atajos y reducirlo. Es aquí donde entran en juego las principales ideas de este texto.

Tenemos que encontrar el subconjunto de valores relevantes del estado que afectan a la UI y comprobar que para todos los casos el programase comporta de la forma esperada.

Veámoslo con un ejemplo sencillo: Imaginemos que tenemos que escribir un programa que muestre por pantalla un encabezado `h1` con el texto "SEGURO" si el navegador usa HTTPS y "INSEGURO" en cualquier otro caso.

Cómo podemos ver, en la propia definición del problema ya tenemos una pista de que variables de estado son relevantes para este programa. En este caso, la única variable de estado que afecta al resultado es el protocolo de la url del navegador.

```tsx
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

En este caso nos basta probar únicamente dos casos: Una url cuyo protocolo es `https` y otra cuyo protocolo es `http`. Si el programa funciona correctamente en estos dos casos, podemos asumir que funciona correctamente en todos los casos.

```md
v1 (url) | UI
https://www.google.com | <h1>SEGURO</h1>
http://www.google.com | <h1>INSEGUROv</h1>
```

Siendo formales, para demostrar que el sistema funciona, es suficiente con elegir un elemento representativo de cada [clase de equivalencia](https://es.wikipedia.org/wiki/Clase_de_equivalencia) y comprobar que el programa se comporta de la forma esperada.

Podríamos realizar más pruebas modificando todas las variables de estado que se nos ocurran. Podríamos cambiar el idioma, usar diferentes navegadores, cambiar el tamaño de pantalla o incluso probar diferentes URLs pero como desde el punto de vista de la funcionalidad pertenecen a la misma clase de equivalencia, no aportarían nada nuevo.

Decimos por tanto que **una de las tareas fundamentales de la arquitectura de software es hacer explícito que variables de estado afectan a un determinado comportamiento**.

El programador debe poder abstraerse de cuantas más variables mejor para poder razonar sobre cada funcionalidad de forma aislada. Ese es uno de los motivos fundamentales detrás de todos los principios y patrones estudiados en diseño de software.

Cuando hablamos de abstracción o encapsulación hablamos de reducir el número de variables que tenemos que tener en cuenta a la hora de realizar una tarea, cuando hablamos de cohesión hablamos de "poner encima de la mesa" todas esas variables y cuando hablamos de acoplamiento hablamos de la necesidad de conocer variables de otras partes de la aplicación.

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

### Entonces, ¿Qué es el Estado de una Aplicación?

Podríamos definir el estado de una aplicación web como la información que se mantiene y actualiza durante la interacción del usuario con la aplicación. Esto abarca datos como la configuración de la aplicación, las preferencias del usuario, el progreso de una tarea o los resultados de una búsqueda. En definitiva, _el estado representa el conjunto de variables y datos que determinan cómo la aplicación se comporta y se muestra al usuario en un momento dado._

La URL en la que nos encontramos forma parte del estado, el texto introducido en un campo es parte del estado, el idioma y el propio usuario que está navegando también son parte del estado. En resumen, todo lo que se muestra en la pantalla forma parte del estado.

Podemos afirmar, por tanto, que una de las misiónes del frontend es transformar ese estado en HTML y CSS para representar la aplicación de manera que el usuario pueda interactuar con ella de manera intuitiva y agradable.

Aunque podemos realizar un ejercicio teórico y representar la aplicación como una función que recibe el estado y devuelve la interfaz de usuario (UI) que se muestra en la pantalla.

```md
f(S) = UI
```

Si le damos una vuelta nos damos cuenta de que esto es en cierta forma [lo que hace React](https://react.dev/reference/react-dom/client/createRoot#createroot), es precisamente transformar un estado en una UI. Recordemos que en última instancia las aplicaciones escritas con React una forma parecida a esta:

```ts
// index.tsx
import { createRoot } from "react-dom/client";
import App from "./App";

const domNode = document.getElementById("root");
const root = createRoot(domNode);
root.render(<App />);
```

Y esta `App` no es más que es una función que dado un estado devuelve una UI.

```ts
function App() {
  const [state, setState] = useState({});
  const context = useContext();
  const params = useParams();

  return <UI />;
}
```

En problema es que el estado de esta aplicación no es explícito y razonar sobre el comportamiento de la app ante todas las combinaciones posibles del estado es un problema totalmente inabarcable si no disponemos de la ayuda de una buena arquitectura.

## ¿Dónde se almacena el estado de una aplicación?

Ademas de clasificar las variables de estado en estáticas y dinámicas es buena idea considerar si se trata de variables de _“solo lectura”_ o si se trata de variables de de lectura y escritura.

En el caso de las variables de solo lectura, no necesitamos notificar al framework de que se ha producido un cambio en su valor pero en el caso de las variables de lectura y escritura sí que necesitamos notificar al framework de que se ha producido un cambio en su valor para que pueda re-renderizar los componentes afectados.

Sabiendo todo esto, vamos a ver ejemplos de como tratar con el estado en cada uno de los casos.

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

En nuestro ejemplo, el input para seleccionar un idioma es un componente no controlado, porque su valor no se guarda en el estado de react, sino que se guarda en el DOM y sólo se recupera cuando el usuario envía el formulario.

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

Ahora vamos a intentar dividir el código en varios _componentes_. Un componente padre _App_ y dos componentes hijos llamados _Sidebar_ y _MainContent_ respectivamente.

Empecemos por _MainContent_. El objetivo de este componente es, dado un locale y una fecha, pintar la fecha en la que se renderiza de forma correcta.

```md
f(locale, fecha) = UI_fecha_con_locale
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

Otro ejemplo puede ser la aplicación de un banco. Donde cada vez que el usuario abra la aplicación, esta solicitará al servidor del banco la lista actualizada de transacciones del usuario. O una aplicación de previsión meteorológica que solicita al servidor la previsión para la ubicación del usuario.

La comunicación con el servidor es un tema suficientemente interesante como para dedicarle un capítulo entero. Por el momento vamos a limitarnos a estudiar unos aspectos generales.

Vamos a empezar por la relación entre el estado y la comunicación asíncrona utilizando como ejemplo una aplicación de previsión meteorológica.

Por simplicidad vamos a hacer una aplicación que simplemente muestra la previsión diaria para Pontevedra, utilizando la API de open-meteo.

https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true

La aplicación funciona de la siguiente forma:

- El usuario abre la web-app.
- La aplicación solicita al servidor la previsión para Pontevedra.
- El servidor contesta con un JSON con la previsión para Pontevedra.
- La aplicación muestra la previsión para Pontevedra.

El estado de nuestra aplicación es la previsión para Pontevedra en ese momento que se representa mediante un código de dos dígitos cuyo significado viene dado por la WMO https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM. `00` significa "día despejado" y `21` significa "lluvisoso".

Para implementar esta aplicación es suficiente con almacenar el estado en una variable:

```tsx
const [state, setState] = useState("00");
```

Y añadir un efecto que se ejecute al montar el componente y que solicite la previsión al servidor:

```tsx
useEffect(() => {
  fetch(
    "https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true"
  )
    .then((response) => response.json())
    .then((data) => setState(data.current_weather.weathercode));
}, []);
```

Aunque este código está "bien" y funciona, tiene un par de problemas que hacen que la experiencia de usuario no sea buena. Para ver este problema de forma clara vamos a asumir que la API tarda 5 segundos en contestar y repasar el flujo de ejecución:

- El usuario abre la web app.
  - La aplicación realiza la petición al servidor
    - Como el estado por defecto es `00`, el usuario ve "día despejado" en la previsión.
  - 5 segundos mas tarde el servidor contesta con el código `22` que significa "nieve".
  - La aplicación se actualiza para indicar "nieve".

Vemos que durante 5 segundos el usuario ve unos datos erroneos porque la aplicación aún no ha obtenido los datos adecuados. Una posible solución sería
establecer el estado a `undefined` y mostrar un spinner mientras se obtienen los datos.

```tsx
function AppDelTiempo() {
  const [state, setState] = useState(undefined);

  useEffect(() => {
    fetch(
      "https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true"
    )
      .then((response) => response.json())
      .then((data) => setState(data.current_weather.weathercode));
  }, []);

  if (state === undefined) {
    return <Spinner />;
  }

  return <Forecast code={state} />;
}
```

Esta solución es mucho mejor. Sin embargo ¿Qué pasa si el la petición al servidor falla? ¿Qué pasa si el servidor está caido? ¿Qué pasa si el usuario no tiene conexión a internet? En todos estos casos el valor de state no se actualizará y el usuario verá una pantalla de carga de forma indefinida creando una situación muy frustrante (que creo que todos hemos vivido) en la que no es posible adivinar si la aplicación está rota o si realmente está cargando.

Tenemos por tanto 3 posibles situaciones en las que se puede encontrar la aplicación:

- La petición al servidor se está realizando.
- La petición al servidor ha fallado.
- La petición al servidor ha tenido éxito.

Estas 3 situaciones se deben representar en el estado de nuestra aplicación para poder ofrecer una experiencia de usuario adecuada. Veamos el código resultante:

```tsx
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

```tsx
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

El problema es que al recargar la página perdemos los datos de latitud y longitud, de nuevo podríamos guardar los datos persistiéndolos en localstorage o en la URL. Por motivos didáctivos vamos a volver a persistirlos en la URL:

```tsx
import { useEffect, useState } from "react";

interface IState {
  state: "loading" | "success" | "error";
  data: number | undefined;
}

export default function AppDelTiempo() {
  /**
   * Latitud y longitud se extraen de la query string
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

En este ejemplo hemos hecho algunos cambios:

- La información meteorológica se almacena en el servidor y el cliente se limitará a hacer peticiones de datos cuando sea necesario.
- El estado del cliente consiste en: Coordenadas, estado de la petición que incluye el estado de la red y los datos de la previsión meteorológica.
  - El estado de la petición se maneja mediante la API `useState` de React. Es un estado local que no se persiste y se pierde al recargar la página.
  - Las coordenadas se extraen de la URL. Esto permite recargar la página sin perder los datos y compartir una predicción de forma sencilla.

Para las coordenadas utilizamos componentes no controlados y un formulario. El formulario nos permite aprovechar el comportamiento por defecto del navegador y cada vez que se envíe, la página se actualizará con las nuevas coordenadas.

### Ejemplo 5: Añadiendo autenticación y autorización

En el ejemplo anterior hemos visto de forma superficial cómo funciona una aplicación moderna. El servidor almacena datos y el cliente los solicita y los muestra.
También hemos visto diferentes formas de persistir el estado en el cliente, todas ellas orientadas a mejorar la experiencia de usuario, ya que nos permiten indicar si la aplicación está cargando, permiten al usuario compartir la previsión o recargar la página sin perder los datos y tener que volver a empezar.

¿Qué pasaría si en lugar de una aplicación del tiempo donde los datos son públicos, tuviéramos una aplicación donde los datos son privados? ¿Cómo podemos asegurar que el servidor solo devuelve los datos a usuarios autorizados?

Para ilustrar esta situación vamos a utilizar otro ejemplo: Una aplicación ficticia donde se muestran las transacciones bancarias de un usuario.

Imaginemos que el servidor nos expone una API con un endpoint `/transactions` que devuelven las transacciones de un cierto usuario. ¿Cómo sabe el servidor de que usuario se trata? ¿Cómo sabe el servidor que la petición es legítima?

La primera solución que se nos ocurre sería añadir en cada petición dos parámetros nuevos `username` y `password`. El servidor comprobaría que el usuario y la contraseña son correctos y devolvería los datos.

```
GET /transactions?username=alice&password=1234
```

Aunque esta solución es polémica y discutiremos autenticación y autorización en capítulos posteriores, vamos a utilizarla en nuestro ejemplo:

¿Dónde guardamos este estado?

De nuevo: Tenemos las siguientes opciones:

- En el estado de React
- En la URL
- En el navegador

La primera opción sería guardar usuario y contraseña en el usuario de React. Nada más abrir la aplicación solicitamos al usuario que los introduzca y los guardamos en una variable `state`. Después en cada petición que se realice al servidor, se adjuntarán los parámetros username y password para que el servidor pueda comprobar que la petición es legítima.

El problema de esta opción es que el estado de react vive en "memoria", esto quiere decir que en cuanto se recargue la página haremos un "logout" sin querer y el usuario tendrá que volver a introducir sus datos.

Para ello podríamos utilizar la segunda opción y guardar los datos en la URL pero no parece una buena idea que el usuario y la contraseña estén visibles para todo el mundo en la barra del navegador.

Queda claro que la única opción seria para guardar este tipo de datos sensibles es utilizar la persistencia del navegador que nos ofrece dos formas de almacenar este tipo de datos: cookies y storage.

Veamos un ejemplo usando sessionStorage:

```tsx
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

Lo primero que tenemos que entender es que React re-renderiza componentes cuando se producen cambios en las props o en el estado de React (el que se define usando la función `useState`). Como hemos visto anteriormente no podemos guardar el usuario y la contraseña directamente en un estado de React porque este no se persiste así que la opción es guardarlo en `sessionStorage` y sincronizarlo con el estado de React.

Para conseguir esta sincronización tenemos que tener bien claro los puntos en los que se modifica la autenticación:

- Valor inicial
- Login
- Logout

El valor inicial se define en la llamada a `useState` y se puede obtener del `sessionStorage`:

```tsx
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

```tsx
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

```tsx
function handleLogoutClick() {
  // 1. Borramos los datos del sessionStorage
  sessionStorage.setItem("username", "");
  sessionStorage.setItem("password", "");
  // 2. Notificamos a React de que el estado ha cambiado (esto producirá un re-render)
  setState((s) => ({ ...s, username: "", password: "" }));
}
```

Por último tenemos que mencionar que tenemos un efecto de react, que se ejecutará cuando `username` o `password` cambien. Este efecto se encarga de llamar a la función `fetchData` que se encarga de hacer la llamada a la API y actualizar el estado de React con los datos que devuelve la API:

## ¿Cómo se comunica el estado entre los componentes de una aplicación?

Hasta ahora hemos visto las diferentes formas de persistir el estado.

- Variables locales
- Estado local de React (`useState`)
- La URL
- El navegador (sessionStorage, localStorage, IndexedDB, etc)

De todas estas alternativas, la URL y las variables de navegador son una especie de variables globales accesibles por todos los componentes.

Es importante recordar que React no reacciona a cambios en estas variables globales y que sólamente el estado local de React (creado mediante `useState`) producirá un re-render de los componentes cuando cambie. En los ejemplos anteriores apenas tenemos componentes por lo que es bastante sencillo razonar sobre como se comunica el estado entre ellos. En una aplicación real tendremos muchos más componentes y la gestión y comunicación del estado se vuelve algo muy complejo.

Como consecuencia de esto se han propuesto diferentes soluciones como Redux, que en mi opinión complican más las cosas de lo que las simplifican. En este apartado vamos a ver como podemos realizar una correcta gestión del estado utilizando los contextos de React y una técnica conocida como **flotar el estado**

### One way data flow

Un concepto que combiene tener claro cuando hablamos de aplicaciones frontend es el llamado _flujo de datos unidireccional_, también conocido como _"One-way data flow"_. Es una técnica comúnmente utilizada en programación reactiva funcional que implica que los datos tienen un solo camino para ser transferidos a otras partes de la aplicación. En esencia, esto significa que los **componentes hijos no pueden actualizar los datos que provienen del componente padre. Los componentes hijos únicamente pueden notificar al componente padre que se ha producido un evento y que el componente padre debe actualizar el estado.**. Como consecuencia de esta actualización se producirá un renderizado de los componentes hijos con el nuevo estado.

El flujo de datos unidireccional es un principio fundamental que se encuentra en muchos de los grandes frameworks modernos, como React y Angular o VueJS.

En React, los datos que provienen de un componente padre se llaman "props" y por diseño no soporta el enlace de datos bidireccional, es decir, los hijos no pueden actualizar el estado del padre. Esto asegura una arquitectura predecible en cuanto al flujo de datos.

En cambio, en React, el flujo de datos se da de la siguiente manera:

- El componente padre mantiene un estado y lo comparte entre sus diferentes hijos.
- El componente padre inyecta a los hijos _"callbacks"_ entre las propiedades.
- Estos callbacks son funciones que los hijos pueden ejecutar cuando ocurren determinados eventos.
- Los componentes hijos pueden ejecutar las funciones que les inyectó el padre.
- Cuando se ejecuta una función, el componente padre actualiza su estado.
- React detecta que el estado ha cambiado y actualiza los componentes hijos con el nuevo estado.
- Los componentes hijos reciben el nuevo estado y se actualizan.

```tsx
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

#### ¿Por qué es importante el flujo de datos unidireccional?

A grandes rasgos podemos decir que la gran ventaja de este enfoque es su predictibilidad. Dado un fragmento de estado que ha sido modificado es trivial identificar el componente que lo ha modificado y los componentes que se verán afectados por ese cambio.

### Flotando el estado

Como norma general **debemos mover el estado lo más abajo del árbol de componentes que podamos**. Esto significa que el estado debe estar tan abajo y cercano al componente que lo utiliza como se pueda. Vamos a verlo con un ejemplo, un validator de contraseñas:

```tsx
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

En este ejemplo tenemos un componente padre `ValidadorDeContraseñas` que contiene un componente hijo `PasswordInput`.

El componente `PasswordInput` es un componente no controlado que tiene su propio estado. Este estado tiene dos propiedades, una para representar la propia contraseña y otra para controlar si esta es visible para el usuario o no.

Cada vez que el usuario modifica la contraseña se ejecuta el callback `onChange` del `input` y se produce un renderizado del componente con la nueva contraseña. De la misma forma, cada vez que el usuario hace click en el botón de mostrar/ocultar contraseña se ejecuta el callback `onClick` del `button` y se produce un renderizado del componente con la contraseña visible/oculta.

Ahora imaginemos que queremos mostrar un mensaje al usuario con los requisitos que debe cumplir la contraseña para ser considerada segura.

Esta funcionalidad se va a implementar en un componente separado llamado `PasswordErrors` que se va a encargar de mostrar los errores que tiene la contraseña. Este componente va a recibir la contraseña como una propiedad y va a devolver un mensaje de error si la contraseña no cumple los requisitos. Por simplicidad el único requisito será que la contraseña tenga al menos 8 caracteres.

```tsx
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

```tsx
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

Vemos que por primera vez tenemos que compartir un fragmento de estado. Tenemos que comunicar la contraseña escrita en PasswordInput al componente passwordErrors para que este pueda mostrar el mensaje de error.

Para hacer esto la técnica más sencilla se conoce como **flotar el estado**. Flotar el estado consiste en mover el fragmento de estado que queremos compartir al primer ancestro común de los componentes que lo necesitan. En este caso el primer ancestro común de `PasswordInput` y `PasswordErrors` es `ValidadorDeContraseñas`.

Por tanto, el estado que queremos compartir es la contraseña. La contraseña se encuentra en el componente `PasswordInput` por lo que debemos mover el estado al componente `ValidadorDeContraseñas`.

```tsx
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

```tsx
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

```tsx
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

### Context API

En ocasiones especiales puede ser necesario compartir un estado entre muchos componentes del árbol de componentes. En estos casos flotar el estado puede ser muy engorroso ya que el estado se tiene que pasar por muchas capas del árbol de componentes compartiendo la misma variable entre absolutamente todos ellos.

El ejemplo típico es el tema de la aplicación (dark/light). Imaginemos que la aplicación tiene miles de componentes en el árbol, y cada uno de ellos tiene que conocer si el usuario esta en modo oscuro o en modo claro para poder renderizarse correctamente. ¿Tiene sentido que cada uno de ellos reciba una propiedad llamada `theme` de forma obligatoria?

En principio si, pero esto crea un problema de mantenimiento haciendo que el código se vuelva engorroso y redundante. Por ello React nos ofrece una API especial llamada Context API que nos permite crear un estado global que puede ser consumido por cualquier componente del árbol de componentes. Sin necesidad de pasar el estado por todas las capas del árbol.

Internet está lleno de ejemplos de cómo usar esta API, por lo que no vamos a entrar en detalle. Simplemente vamos a mencionarla y explicar algunos casos donde tiene sentido utilizarla y para qué.

El primer caso donde he visto usar la context API es para evitar el llamado `prop drilling`. El `prop drilling` es el nombre que se le da al proceso de pasar las mismas propiedades a través de los diferentes elementos del árbol de componentes de una aplicación.

Imaginemos la siguiente estructura de componentes

```
App > Sidebar > Menu > Profile > Avatar
```

En este caso, el componente `Avatar` necesita conocer las iniciales nombre del usuario para poder renderizarse correctamente. El componente `App` es el que tiene acceso al nombre del usuario, por lo que el estado se tiene que pasar por todos los componentes del árbol de componentes hasta llegar al componente `Avatar`.

```tsx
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

Puede ser tentador crear un contexto en la App que permita a cualquiera de sus hijos acceder a estas iniciales para evitar el `prop drilling`.

Sin embargo en mi experiencia no pasa nada por pasar las diferentes propiedades a los componentes por el árbol de forma explícita, de hecho, me parece positivo porque permite al programador conocer de forma rápida que propiedades recibe cada componente y de donde vienen.

Entonces ¿Qué movemos a contextos? En el momento de escribir estas lineas colaboro con TimeTime.in y el código de su aplicación (app.timetime.in) tiene los siguientes contextos/providers:

```tsx
root.render(
  <>
    <Sentry.ErrorBoundary showDialog>
      <QueryClientProvider client={queryClient}>
        <FirebaseAuthProvider>
          <AppConfigProvider>
            <HelmetProvider>
              <AuthProvider>
                <ImpersonatedUserProvider>
                  <BrowserRouter>
                    <App />
                  </BrowserRouter>
                </ImpersonatedUserProvider>
              </AuthProvider>
            </HelmetProvider>
          </AppConfigProvider>
        </FirebaseAuthProvider>
      </QueryClientProvider>
    </Sentry.ErrorBoundary>
  </>
);
```

- `Sentry.ErrorBoundary` Permite acceder a Sentry de forma global para manejar errores.
- `QueryClientProvider` Permite acceder a una instancia de `react-query` de forma global.
- `FirebaseAuthProvider` Permite acceder a los datos de autenticacion de firebase.
- `AppConfigProvider` Permite acceder a la configuración de la aplicación de forma global.
- `HelmetProvider` Permite modificar los meta tags de la página de forma global.
- `AuthProvider` Permite acceder a los datos de autenticación de la aplicación de forma global.
- `ImpersonatedUserProvider` Permite conocer el usuario que esta logueado en la aplicación.
- `BrowserRouter` Permite interactuar con la URL de forma reactiva.

## Conclusión

En este capítulo hemos reflexionado acerca del concepto de estado en una aplicación web. Hemos visto cómo se define el estado y hemos visto que el forntend puede ser visto como una función que transforma este estado en una interfaz gráfica de forma determinista.

También hemos visto que el estado tiene diferentes formas de persistirse cada una con sus ventajas e inconvenientes. Además hemos visto que frameworks como React, implementan una especie de "patrón observador" que le permite re-renderizar la vista cuando ciertas variables (de estado) cambian.

Hemos visto que React nos ofrece una API para definir estados locales `useState` y hemos visto las diferentes opciones que tenemos para persistir el estado de nuestra aplicación: Variables locales, estado de react, contexto y variables globales de navegador.

Por último hemos visto como gestionar el estado de React para compartirlo entre componentes de forma efectiva y hemos visto como mediante la context API y flotar el estado podemos crear una aplicación con cientos de componentes con una arquitectura predecible sin necesidad de herramientas como Redux.
