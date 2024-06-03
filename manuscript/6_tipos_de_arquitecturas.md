# Tipos de arquitecturas frontend

## Introducción

Para comprender correctamente las implicaciones y los motivos detrás de las decisiones tomadas en una arquitectura, es importante tener un conocimiento previo de las diferentes aproximaciones al desarrollo web que han existido a lo largo de los años.

La web está en constante evolución y, aunque sus orígenes se remontan a antes de los primeros navegadores, HTML, HTTP y CSS fueron creados en la década de los 90. Desde entonces, han surgido diferentes enfoques en el desarrollo web, cada uno con sus propias ventajas y desventajas. En este capítulo, exploraremos las distintas aproximaciones al desarrollo web a lo largo de los años y las implicaciones que tienen en el desarrollo frontend, poniendo el foco en cómo se gestionan aspectos como el enrutado y la navegación, la persistencia de datos, en especial las solicitudes de datos y las subidas de información, la autenticación y la vista.

En sus inicios, las aplicaciones web consistían en una serie de documentos HTML estáticos (no cambian con el tiempo) referenciados por un *Unifom Resource Locator* (URL). Estas aplicaciones se conocen como MPA (Multi Page Application). Las MPA tienen la ventaja de ser muy sencillas de desarrollar y presentaban una carga inicial muy rápida. Sin embargo, la única forma de interacción era recargar la página por completo. Esto resultaba ineficiente en situaciones donde solo deseábamos actualizar una parte específica del [DOM](https://developer.mozilla.org/es/docs/Web/API/Document_Object_Model), como por ejemplo navegar entre las diferentes fotos de un producto en una tienda en línea.

Para abordar esta limitación y dotar de interactividad a las MPA, se empezaron a añadir fragmentos de javascript que mejoraban la experiencia de usuario, añadiendo animaciones y permitiendo manipular fragmentos del DOM sin necesidad de recargar la página por completo.

Con el tiempo, el código javascript fue creciendo y se empezó a utilizar para gestionar más y más aspectos de la aplicación. En este punto, las aplicaciones web se conocen como SPA, siglas en inglés de Single Page Application o "aplicaciones de una sola página". Estas aplicaciones tienen un único archivo HTML desde el cual se carga una gran cantidad de javascript que, una vez cargado, se encarga de gestionar todos los aspectos de la aplicación, incluyendo el enrutado, la persistencia de datos y la vista. Aunque inicialmente esto parecía una idea prometedora, el tiempo necesario para descargar, procesar y ejecutar toda esa cantidad de javascript resulta bastante elevado, lo que ralentiza el inicio de la aplicación y da lugar a una experiencia de usuario deficiente en la primera renderización.

Esto era un problema grave para webs donde el tiempo de carga inicial es crítico, así que se comenzaron a utilizar técnicas de pre-renderización, donde la aplicación se renderiza primero en el servidor y se envía el HTML resultante al cliente (Server side rendering o SSR). De esta forma, el usuario puede ver la aplicación de manera instantánea mientras se descarga y ejecuta el resto del javascript.

En el momento de escribir estas lineas se está hablando bastante de las nuevas aproximaciones propuestas por Vercel y Next.js, basadas en [SSC (Server-Side Components)](https://nextjs.org/docs/app/building-your-application/rendering/server-components) sobre las que todavía no tengo una opinión fuerte.

## MPA

MPA es la abreviatura de **M**ulti **P**age **A**pplication. Se trata de una aplicación web que se compone de varias páginas web, cada una de ellas con su propio HTML, CSS y JavaScript. En esta arquitectura, cada vez que el usuario hace una petición al servidor, este responde con una página HTML completa, la cual incluye todos los recursos necesarios para que la página se muestre correctamente. 

Como ejemplo imaginemos una aplicación de lista de tareas. Esta aplicación consta de las siguientes páginas:

- Una página de inicio de sesión, donde el usuario puede acceder: `login.html`
- Una página para visualizar todas sus tareas: `list-taks.html`
- Una página para ver una tarea en concreto y realizar modificaciones o eliminarla: `view-task.html`
- Una página para crear una nueva tarea: `create-task.html`

Con el enfoque de MPA, cada una de estas páginas tendrá un archivo asociado en el backend con el código necesario para que se muestre correctamente. Es importante destacar que este archivo puede ser estático o dinámico. Por ejemplo, el arhivo `login.html` podría ser un archivo estático que nunca cambia y se almacena en el servidor tal cual:

```html
<!-- login.html -->
<html>
  <head>
    <title>TODO List</title>
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <h1>TODO List</h1>
    <form action="/login" method="POST">
      <input type="email" name="email" />
      <input type="password" name="password" />
      <input type="submit" value="Login" />
    </form>
  </body>
</html>
```

Sin embargo la lista de tareas `list-tasks.html` sería un archivo que se genera dinámicamente en el servidor cada vez que un usuario hace una petición. El servidor utilizará algún dato, como por ejemplo las cookies, para identificar al usuario y generar el HTML correspondiente. Dados dos usuarios distintos, Alice y Bob, Alice recibirá esta lista de tareas:

```html
<!-- list-tasks.html -->
<html>
  <head>
    <title>TODO List</title>
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <h1>TODO List</h1>
    <ul>
      <li>Ir a la compra</li>
      <li>Ir al gimnasio</li>
      <li>Ir a la peluquería</li>
    </ul>
  </body>
</html>
```

Y Bob recibirá otra diferente:

```html
<!-- list-tasks.html -->
<html>
  <head>
    <title>TODO List</title>
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <h1>TODO List</h1>
    <ul>
      <li>Ir a la biblioteca</li>
    </ul>
  </body>
</html>
```

### Características de las MPA

#### Enrutado y navegación

Aunque es interesante conocer todo lo anterior, desde el punto de vista del cliente, no nos importa cómo se genera este HTML, ni si es estático o dinámico. En última instancia cuando el usuario escribe una URL en la barra de navegación, `www.ejemplo-todo-list.com`, el navegador hará una petición "GET" al servidor en esa URL

```
GET www.ejemplo-todo-list.com
```

Si todo va bien, el servidor devolverá una respuesta `200 OK` con un contenido HTML `content-type: text/html` que el navegador interpreta y renderiza.

Este proceso es exáctamente el mismo para la navegación entre páginas. En las MPA, la navegación se realiza mediante enlaces. Un enlace no es más que un elemento HTML con una etiqueta `a` y un atributo `href` que indica la URL a la que se quiere navegar. Cuando el usuario hace click en un enlace, el navegador vuelve a hacer una petición "GET" al servidor con la URL del enlace y se repite el proceso, cargando la nueva página de forma íntegra.

Vemos por tanto que en las MPA, la navegación y el enrutado son muy sencillos, porque el navegador está diseñado para ello y no requieren de ningún tipo de configuración adicional por parte del programador.

#### Persistencia de datos

Con las MPAs, es el servidor quien se encarga de persistir y almacenar los datos, dejando al cliente únicamente la responsabilidad de mostrarlos.

Para poder distinguir quién es el usuario que está haciendo la petición y devolver los datos adecuados, el cliente debe añadir a las peticiones un identificador único y secreto. Si el usuario está autenticado y quiere ver su lista de tareas, cuando el navegador hace una petición a `www.ejemplo-todo-list.com/tasks` añadirá un *token*, por ejemplo una cookie, que el servidor podrá utilizar para identificar al usuario y generar un HTML con la lista de tareas de ese usuario.

La lista de tareas, son datos que habitualmente estarán almacenados en una base de datos a la que el servidor tiene acceso. El servidor, al recibir la petición, identifica al usuario, se conecta a la base de datos, hace una consulta y transforma los datos en HTML válido para devolverlos al navegador.

Vemos, por tanto, que en las MPA la responsabilidad del cliente es *mantener una sesión de usuario*, es decir, conservar alguna forma que permita identificar al usuario y enviarla en cada petición.

##### Formularios

Cuando en lugar de solicitar datos al servidor, el usuario quiere enviar información al servidor, podemos utilizar formularios HTML. Por ejemplo, si el usuario quiere crear una nueva tarea, se podría usar el método "POST" de HTTP y un formulario como en siguiente:

```html
<form action="www.ejemplo-todo-list.com/tasks" method="POST">
  <input type="text" name="title" />
  <input type="text" name="description" />
  <input type="submit" value="Crear tarea" />
</form>
```

Recordemos que el comportamiento por defecto de un `form` es hacer una petición HTTP a la url indicada en el atributo `action` del formulario. En este caso, el navegador haría una petición "POST" a `www.ejemplo-todo-list.com/tasks` con los datos del formulario como parámetros de la url.

Por lo tanto, cuando un usuario rellena los datos y hace click en el botón de enviar, el navegador automáticamente hace una petición `POST` al servidor en la URL indicada en el atributo `action` del formulario, añadiendo los campos a petición como parámetros de la url, por ejemplo: `POST www.ejemplo-todo-list.com/tasks?title=Mi%20tarea&description=Descripción%20de%20la%20tarea`

En este caso, el servidor recibe la petición, procesa los datos del formulario, los almacena en la base de datos y redirige al usuario a la página de la lista de tareas actualizada, utilizando el código de respuesta HTTP apropiado. El servidor puede aceptar la solicitud y responder redirigiendo al usuario a la página de la lista de tareas, utilizando [el código de respuesta HTTP correspondiente](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303). También puede redirigir al usuario a una página de error si los datos no son válidos.

Aunque esta aproximación es relativamente sencilla, el programador se enfrenta a algunas limitaciones claras. De nuevo, el hecho de que la única forma de dar feedback al usuario sea redirigir a otra página, limita la interacción a recargar la página por completo para realizar acciones como dar información al usuario sobre una contraseña incorrecta.

#### Autenticación

Como hemos visto, toda la comunicación entre el cliente y el servidor se realiza mediante peticiones HTTP aisladas.

¿Cómo llevamos a cabo la autenticación de usuarios en una MPA? Es decir, ¿cómo podemos asegurarnos de que el servidor le devuelva a `Alice` únicamente las tareas de `Alice`, y a `Bob` las tareas de `Bob`, sin permitirles ver las tareas de otros usuarios?

La solución habitual consiste en agregar un texto único a cada petición, el cual permita identificar al usuario. Este identificador se conoce como *token*, y es responsabilidad del navegador almacenarlo de manera segura y adjuntarlo en cada petición que requiera autenticación.

Un enfoque primitivo para el *token* podría ser que en cada petición, el navegador adjunte el nombre de usuario y su contraseña, de manera que el servidor pueda comprobar de manera sencilla si estos datos son correctos para devolver la información correspondiente.

```
GET /task-list?user=alice&password=1234
```

El problema de esta solución radica en que si alguien intercepta la petición, podría visualizar el nombre de usuario y la contraseña, lo que le permitiría acceder a la cuenta del usuario. Para abordar este problema, en lugar de adjuntar la contraseña en cada petición, se utilizan contraseñas temporales.

Estas contraseñas son pequeños fragmentos de texto que se almacenan en el navegador del usuario, tradicionalmente en cookies y recientemente en el [sessionStorage](https://developer.mozilla.org/es/docs/Web/API/Window/sessionStorage) y se envían automáticamente en cada solicitud al servidor. A diferencia de las contraseñas, estos fragmentos caducan al poco tiempo, de forma que si alguien llegara a robarlas, no podría utilizarlas indefinidamente.

```
GET /task-list
Cookie: some-random-secret-text
```

Las cookies se generan en el servidor cada vez que el usuario inicia sesión, es decir, cuando realiza una petición POST a `/login` con un correo electrónico y una contraseña válidos.

Una vez que el usuario ha iniciado sesión, el servidor genera un token y lo almacena en la base de datos. Además, el servidor envía una cookie al navegador que contiene este token. Luego, cada vez que el usuario efectúa una petición al servidor, este verifica que el token presente en la cookie coincide con el almacenado en la base de datos.

#### Vista

En una MPA, es el servidor quien se encarga de generar los HTML necesarios para que la aplicación web funcione correctamente. Por lo que desde el punto de vista del cliente, la vista es simplemente el HTML que recibe del servidor. Por cada URL, el servidor enviará un HTML diferente y la tarea del frontend se reduce a renderizarlo.


### Conclusión

Las MPAs representan la forma más básica de las aplicaciones web. Estas se fundamentan en el modelo cliente-servidor, en el que el cliente solicita datos al servidor y este se encarga de generar el HTML necesario para que el cliente los pueda visualizar. Dado que el navegador está diseñado para soportar este modelo de manera nativa, el uso de JavaScript es apenas necesario.

A pesar de esto, las MPA presentan ciertas limitaciones que pueden afectar negativamente la experiencia del usuario. Por ejemplo, funcionalidades tan simples como mostrar un cuadro emergente con un mensaje de error en caso de contraseña incorrecta o desplegar un mensaje de "cargando" mientras se obtienen los datos del servidor no resultan posibles en este enfoque.

## AJAX

Para solucionar los problemas y limitaciones de las MPAs, se comenzaron a usar pequeños fragmentos de JavaScript que daban interactividad a las aplicaciones web. Estos fragmentos modificaban el DOM cuando el usuario realiza ciertas acciones, sin necesidad de recargar la página íntegramente. Por ejemplo, en una aplicación de lista de tareas, podríamos utilizar JavaScript para dotar de interactividad a dos botones: uno para "Mostrar todas las tareas" y otro para "Mostrar solo las tareas pendientes".

Imaginemos que el código HTML de la aplicación es el siguiente:

```html
<html>
  <head>
    <title>TODO List</title>
  </head>
  <style>
    .Task--completed {
      text-decoration: line-through;
    }
  </style>
  <body>
    <h1>TODO List</h1>
    <button id="show-all">Mostrar todas las tareas</button>
    <button id="show-pending">
      Mostrar solo las tareas pendientes
    </button>
    <ul id="tasks">
      <li class="Task Task--completed">Ir a la compra</li>
      <li class="Task Task--completed">Ir al gimnasio</li>
      <li class="Task">Ir a la peluquería</li>
    </ul>
  </body>
</html>
```

Podríamos utilizar el siguiente código JavaScript para mostrar u ocultar las tareas completadas:

```js
// Obtenemos los elementos del DOM
const showAllButton = document.getElementById("show-all");
const showPendingButton = document.getElementById("show-pending");
const tasksList = document.getElementById("tasks");

showAllButton.addEventListener("click", () => {
  // Obtenemos todos los elementos de la lista
  const tasks = tasksList.querySelectorAll("li");
  // Los mostramos todos
  tasks.forEach((task) => (task.style.display = "block"));
});

showPendingButton.addEventListener("click", () => {
  // Obtenemos todos los elementos de la lista
  const tasks = tasksList.querySelectorAll("li");
  // Mostramos la tarea si no está completada
  tasks.forEach(
    (task) =>
      (task.style.display = task.classList.contains(
        "Task--completed"
      )
        ? "none"
        : "block")
  );
});
```

Cuando el usuario introduce la URL de la aplicación en el navegador, este realiza una petición GET a la URL `/` y recibe el HTML de la página. Luego, el navegador interpreta el HTML y muestra la página al usuario.

Como parte de este HTML se incluye el pequeño fragmento de JavaScript que se encarga de añadir interactividad a la página. Es importante recordar que este fragmento de javascript debe descargarse, procesarse y ejecutarse antes de que el usuario pueda interactuar con la página. Por lo tanto, el tamaño de este fragmento afectará directamente al tiempo de carga de la página.

Una vez el navegador ha interpretado el HTML y ejecutado el código JavaScript, el usuario puede interactuar con la página. Al hacer clic en el botón "Mostrar solo las tareas pendientes", el navegador ejecuta el código JavaScript correspondiente y modifica el DOM para ocultar las tareas ya completadas. Es crucial entender que, en este ejemplo, aunque se ajusta el DOM para ocultar o mostrar elementos, estos no se eliminan de la base de datos ni se realizan peticiones al servidor. Se trata de una modificación puramente visual, cuyo objetivo es mejorar la experiencia del usuario.

Estas adaptaciones demostraron ser beneficiosas y, gradualmente, se popularizaron hasta el punto de que los desarrolladores comenzaron a utilizar javascript para casi todo, incluyendo la navegación y el enrutado alejandose del modelo seguido por las MPAs. Si ya estábamos usando JavaScript para modificar pequeñas partes del DOM, ¿por qué no emplearlo para alterar secciones más extensas de la página, simulando así una navegación? De este modo, elementos comunes como el encabezado (`header`) o el menú lateral de un sitio web podrían reutilizarse en todas las páginas. Así, solo tendríamos que cambiar el contenido principal (`main`) de la página usando JavaScript, y hacer una petición al servidor para obtener un fragmento de HTML que se insertaría en el DOM en el lugar correspondiente.

Supongamos que el código de la web sigue la siguiente estructura:

```html
<html>
  <body>
    <header></header>
    <nav></nav>
    <main></main>
  </body>
</html>
```

Podríamos tener un código javascript como el siguiente para modificar únicamente el elemento `máin` de la página y por ejemplo, mostrar una página de login:

```ts
const main = document.querySelector("main");

/**
 * Esta función simula una navegación a la página de login.
 *
 */
function simularNavegacionAlLogin() {
  fetch("/login-fragment.html")
    .then((response) => response.text())
    .then((html) => (main.innerHTML = html));
}
```

Este código hace una petición al servidor para obtener el fragmento de HTML correspondiente a la página de login y lo inserta en el DOM dentro del elemento `main`. De esta forma, podemos "navegar" a la página de login sin tener que recargar la página por completo, dado que el encabezado y el menú lateral se mantienen intactos y solo cambia el contenido principal. Esta metodología se conoce como “AJAX” por las siglas en inglés de "JavaScript asíncrono y XML".

AJAX consiste en una serie de técnicas que permiten realizar peticiones HTTP desde el navegador con el fin de cargar fragmentos de HTML. Esto posibilita reemplazar partes del contenido de la página sin tener que recargarla íntegramente. En el ejemplo mencionado, observamos cómo la función `simularNavegacionAlLogin` realiza una petición al servidor para obtener el fragmento de HTML pertinente a la página de inicio de sesión (login) y, posteriormente, lo inserta en el DOM dentro del elemento `main`.

Ahora, imaginemos nuestra todo-list implementada a través de AJAX. De forma que para pasar entre la lista de tareas y la vista de detalles de una tarea no es necesario recargar la página.

Suponiendo un usuario autenticado, el navegador solicitará la página inicial con la lista de tareas y el servidor responderá de manera usual. Sin embargo, la diferencia radica en que se incluirá un script con código para que, cada vez que el usuario haga clic en una tarea:

- La aplicación se marcará como "cargando".
- Se enviará una petición al servidor para obtener los detalles de la tarea seleccionada.
- Una vez que el servidor responda, si la petición es exitosa, el contenido del `main` será sustituido por la respuesta HTML proporcionada por el servidor. En este caso un fragmento de HTML con los detalles de la tarea seleccionada.

Nuevamente, esta solución presenta ventajas significativas: evita la recarga de las partes reutilizables de la aplicación (como el encabezado y menú, entre otros) y proporciona feedback inmediato al usuario durante la carga de la aplicación. No obstante, también surgen desafíos, algunos de estos son:

- Se pierden funcionalidades nativas del navegador, como el botón de "atrás".
- Se elimina la capacidad de recuperar el estado de la aplicación a partir de una URL específica. El botón de "recargar" tampoco funciona correctamente.
- Surgen [problemas de seguridad relacionados con AJAX y CORS](https://stackoverflow.com/questions/21854516/understanding-ajax-cors-and-security-considerations).

A pesar de los desafíos, AJAX dominó el desarrollo web hasta el surgimiento y la popularización de los teléfonos móviles y sus aplicaciones. Simplificando, se puede decir que, con AJAX, el cliente solicita al servidor fragmentos de XML (principalmente HTML) para completar o actualizar elementos del DOM. Sin embargo, al entrar en la década de 2010, ese mismo servidor tuvo que comenzar a brindar soporte tanto para aplicaciones iOS como para Android. Estas aplicaciones utilizan diferentes sistemas para renderizar la vista, lo que plantea un nuevo escenario en el que enviar fragmentos de HTML ya no es viable. De aquí surge la pregunta: *¿Cómo adaptar el servidor para que sea reutilizable de manera eficiente en distintas aplicaciones?*

La solución fue similar a la propuesta por el patrón MVC visto anteriormente. En lugar de enviar fragmentos de HTML, el servidor se limita a exponer una API donde se sirven exclusivamente los datos en un formato como JSON, delegando todas las tareas de visualización en los clientes. De repente, pasamos de un modelo en el que el cliente solicitaba al servidor una página por cada URL, a un modelo en el que solo tenemos una página que carga una gran cantidad de JavaScript y posteriormente este se encarga de solicitar los datos al servidor y representarlos visualmente. Así empezaba la era de las (**Single** **P**age **A**pplications).

## SPA

Las single page applications son aplicaciones web que se ejecutan en un único documento HTML y que, mediante el uso de JavaScript, se encargan de gestionar todos los aspectos de la aplicación, incluyendo el enrutado, la persistencia de datos y la vista.

A diferencia de las MPA, o las aplicaciones AJAX, las SPAs se ejecutan asociadas a un única página HTML. Este documento contiene todo el código necesario para que la aplicación funcione correctamente, incluyendo el código JavaScript, la vista y los estilos. Por lo tanto, cuando el usuario accede a la aplicación, el navegador tiene que descargar, procesar y ejecutar todo el código JavaScript antes de que la aplicación pueda funcionar correctamente.

Las SPAs recibieron un impulso importante con la aparición de AngularJS. Por primera vez los frontenders tenían a su disposición una herramienta que prescribe de forma precisa cómo desarrollar una SPA de principio a fin. AngularJS da respuesta a cómo solicitar datos al servidor, a cómo asociar páginas a fragmentos de urls, y a cómo separar el modelo de datos de la vista de una forma más que elegante.

### AngularJS

#### Enrutado y navegación

Es importante recordar que uno de los problemas fundamentales de las aplicaciones AJAX era la incapacidad para coordinar adecuadamente la URL y el estado de la aplicación, lo que resultaba en que funciones básicas como el botón de "atrás" o "recargar" del navegador quedaran inutilizadas.

En la época de AngularJS (y otros frameworks similares), se aprovechó una peculiaridad de los navegadores para lograr una navegación funcional: Los [fragmentos de las URLs](https://en.wikipedia.org/wiki/URI_fragment)

Las URIs se componen de diferentes partes, entre ellas el protocolo, el dominio, la ruta (path) y el fragmento.

```md
https://www.ejemplo.com/index.html#ejemplo-1
```

- **Protocolo:** https
- **Dominio:** www.ejemplo.com
- **Ruta:** /index.html
- **Fragmento:** ejemplo-1

Oficialmente, el fragmento de una URI es un conjunto de caracteres que *identifica un recurso secundario de un recurso primario*, el fragmento va precedido del símbolo de almohadilla (#) y, en teoría, debería ser el último elemento de la URI.

Por ejemplo, en la URI `https://www.ejemplo.com/index.html#ejemplo-1`, `ejemplo-1` representa un recurso secundario llamado "ejemplo 1" dentro del recurso primario "index.html". Gracias a los fragmentos, las aplicaciones de la época podían disponer de un sistema de enrutado totalmente funcional, en el que el recurso primaro siempre era la página index.html y el recurso secundario era cada una de las *"páginas virtuales"* de la aplicación.

Las rutas tenian esta forma:

```md
todolist.com/#/
todolist.com/#/create
todolist.com/#/details/:id
```

El framework se encargaba de sobreescribir el comportamiento por defecto de los enlaces y los formularios para controlar totalmente la navegación. Esta sobreescritura era relativamente sencilla, y el router del framework "simplemente" tenía que tener en cuenta el fragmento de la url para cargar la página correspondiente.

#### Modelo de Datos

AngularJS también consolidó una arquitectura MVVC para el frontend, en la que todos los datos residían en "modelos", se representaban en la vista y existía una capa intermedia que los comunicaba.

Entre otras cosas, esta distinción permitió establecer el concepto de [servicios](https://docs.angularjs.org/guide/services), que son pequeños fragmentos de funcionalidad cuya responsabilidad radica en manipular modelos (objetos de dominio).


Un observador atento habrá notado que todos estos conceptos son reinterpretaciones de las arquitecturas limpias mencionadas previamente en este texto. Esta observación resulta esencial, ya que confirma que, a pesar del progreso tecnológico y de las nuevas aproximaciones aparentemente innovadoras, estos conceptos fundamentales sobre arquitectura siguen presentes en todas ellas de alguna manera. Por este motivo, consideraba necesario que este libro tuviese una base teórica sólida, que permitiese profundizar en conceptos que pudiesen resultar valiosos incluso cuando React o Vue queden como recuerdos de una época pasada.

Una de estas premisas que se mantiene constante, independientemente del framework elegido, es la segregación entre el modelo de datos y la vista. Veamos esto con un ejemplo: El siguiente HTML muestra una lista con 2 tareas pendientes y una tarea completada:

```html
<ul>
  <li class="todo-item">
    <input type="checkbox" checked="checked" />
    <span>Comprar pan</span>
  </li>
  <li class="todo-item">
    <input type="checkbox" />
    <span>Comprar leche</span>
  </li>
  <li class="todo-item">
    <input type="checkbox" />
    <span>Comprar huevos</span>
  </li>
</ul>
```

Supongamos que la función para añadir una tarea es la siguiente:

```ts
function addTodo(id: number, title: string, completed: boolean) {
  // En primer lugar crearmos un elemento LI
  const todoItem = document.createElement("li");
  // Le añadimos la clase correspondiente
  todoItem.classList.add("todo-item");
  // Generamos el contenido
  todoItem.innerHTML = `
    <input type="checkbox" ${todo.completed ? "checked" : ""} />
    <span>${todo.title}</span>
  `;
  // Y lo añadimos al DOM
  document.querySelector("ul").appendChild(todoItem);
}
```

En estos fragmentos de código, el modelo y la vista están mezclados entre sí. Esto tiene una serie de implicaciones. Por ejemplo, si queremos cambiar el estilo y mostrar una tabla `table` en lugar de una lista desordenada `<ul>` tendriamos que cambiar todo el código, incluyendo la lógica para añadir una nueva tarea.

Ahora veamos que pasaría si separamos el modelo de datos de la vista. El modelo de datos no sería más que un array de tareas:

```ts
const todos = [
  { id: 1, title: "Comprar pan", completed: true },
  { id: 2, title: "Comprar leche", completed: false },
  { id: 3, title: "Comprar huevos", completed: false },
];
```

La función de añadir una tarea se centra exclusivamente en los datos, y no en la vista, por lo que quedará asi:

```ts
function addTodo(id: number, title: string, completed: boolean) {
  todos.push({ id, title, completed });
}
```

¿Y la vista? Pues gracias a aplicar una arquitectura limpia, el modelo no conoce nada de la vista, por lo que conociendo el modelo podemos crear tantas vistas como queramos o realizar cambios en ella sin tener que tocar el modelo.

Por ejemplo, dado un array de tareas generar una tabla con los TODOs

```ts
function renderTodosAsTable(todos: Todo[]) {
  const table = document.createElement("table");
  table.innerHTML = `
    <thead>
      <tr>
        <th>Id</th>
        <th>Titulo</th>
        <th>Completado</th>
      </tr>
    </thead>
    <tbody>
      ${todos
        .map(
          (todo) => `
        <tr>
          <td>${todo.id}</td>
          <td>${todo.title}</td>
          <td>${todo.completed ? "Si" : "No"}</td>
        </tr>
      `
        )
        .join("")}
    </tbody>
  `;
  document.body.appendChild(table);
}
```

O generar una lista desordenada

```ts
function renderTodosAsList(todos: Todo[]) {
  const list = document.createElement("ul");
  list.innerHTML = todos
    .map(
      (todo) => `
    <li class="todo-item">
      <input type="checkbox" ${todo.completed ? "checked" : ""} />
      <span>${todo.title}</span>
    </li>
  `
    )
    .join("");
  document.body.appendChild(list);
}
```

Este proceso, de dado un modelo generar una vista, se conoce como “renderizado” y es una de las principales responsabilidades de los frameworks de frontend modernos.

Aunque esta aproximación tiene muchas ventajas desde el punto de vista del desarrollador, también presenta algunos inconvenientes claros, principalmente relacionados con el rendimiento.

¿Cuándo se cambia el modelo? ¿Cómo se actualiza la vista? ¿Cómo se detectan los cambios en el modelo? ¿Qué parte de la vista se debería actualizar?

Por suerte, es un detalle de implementación del framework, donde entiendo que casi todos implementarán variantes sobre los patrones observador o proxy vistos anteriormente.

#### Componentes y reactividad

Esta separación entre vista y datos, unida al enfoque por el que AngularJS apostaba, popularizó el uso de los llamados "componentes". AngularJS permitia crear elementos HTML personalizados que recibian datos como atributos y renderizaban la vista correspondiente.

En AngularJS podríamos crear un componente <todo-list/> de la siguiente forma:

```html
<!-- todo-list.html -->
<ul ng-controller="TodoListController">
  <li ng-repeat="tarea in tareas">
    <input
      type="checkbox"
      ng-model="tarea.completada"
      ng-click="completarTarea(tarea)"
    />
    <span ng-class="{completada: tarea.completada}"
      >{{tarea.nombre}}</span
    >
  </li>
</ul>
```

Con su controlador correspondiente

```ts
// todo-list.controller.ts
app.controller("TodoListController", function ($scope) {
  $scope.tareas = [
    { nombre: "Comprar leche", completada: false },
    { nombre: "Pasear al perro", completada: true },
  ];

  $scope.agregarTarea = function () {
    $scope.tareas.push({
      nombre: $scope.nuevaTarea,
      completada: false,
    });
    $scope.nuevaTarea = "";
  };

  $scope.completarTarea = function (tarea) {
    tarea.completada = !tarea.completada;
  };
});
```

Entrando en detalle en AngularJS, el $scope actúa como una capa de abstracción entre la vista y el controlador. Cuando se crea un controlador en AngularJS, se crea automáticamente un nuevo objeto $scope que está asociado con ese controlador. Este objeto $scope actúa como un modelo de datos para la vista, es decir, es donde se almacenan los datos que se van a mostrar en la vista.

Para que la vista sepa que tiene que re-renderizarse, AngularJS utiliza [un proceso llamado "digest cycle"](https://docs.angularjs.org/guide/scope#scope-life-cycle). El digest cycle es un bucle que se ejecuta continuamente en segundo plano para detectar cambios en el $scope y actualizar la vista en consecuencia. Cada vez que se produce un cambio en el $scope (por ejemplo, cuando el usuario hace clic en un botón), AngularJS ejecuta un ciclo de digestión para verificar si hay cambios adicionales en el $scope que deben reflejarse en la vista.

Durante el ciclo de digestión, AngularJS compara los valores actuales del $scope con los valores anteriores y determina si se han producido cambios. Si se detecta algún cambio, AngularJS actualiza automáticamente la vista para reflejar los nuevos datos. De esta manera, AngularJS mantiene la vista y el modelo sincronizados en todo momento.

La clave aquí es que todo este proceso es transparente para el desarrollador. El desarrollador simplemente tiene que definir el modelo de datos y su funcionamiento, y cómo se debe mostrar la vista dados unos datos. Esta "reactividad" es una de las ideas fundamentales de los frameworks de frontend modernos, incluyendo, obviamente, React.

En su variante más sencilla, los componentes no tienen ningún tipo de estado interno y su vista depende exclusivamente de los datos que reciben como atributos. Por ejemplo, un componente `<hello-world>` que recibe como atributo un nombre quedaría de la siguiente forma:

```html
<!-- hello-world.html -->
<h1>Hello {{name}}</h1>
```

El controlador obtiene el nombre de los atributos y lo expone en el $scope para que la vista lo pueda utilizar.

```ts
// hello-world.controller.ts
app.controller("HelloWorldController", function ($scope, $attrs) {
  $scope.name = $attrs.name;
});
```

#### Persistencia de datos

Una vez tenemos un modelo de datos, una vista y una conexión automática entre ambos, nos queda por resolver el problema de la persistencia de datos. ¿Cómo podemos recuperar y guardar los datos que generan los usuarios?

Como hemos dicho, tradicionalmente estos datos estarán almacenados en una base de datos y para acceder a esa base de datos se utilizará una API expuesta en un servidor.

AngularJS también preescribia una solución a este problema. AngularJS permitia generar servicios que [encapsulaban la lógica de acceso a la API](https://docs.angularjs.org/api/ng/service/$http) y que podían ser inyectados en los controladores para que estos pudiesen acceder a los datos de forma transparente.

Por ejemplo, podríamos tener un `todo-service` que se encargase de gestionar las tareas y que expusiese operaciones CRUD (create, read, update, delete) para que los controladores pudiesen utilizarlas.

```ts
// todo-service.ts
app.service("todoService", function ($http) {
  this.getTodos = function () {
    return $http.get("/api/todos");
  };

  this.createTodo = function (todo) {
    return $http.post("/api/todos", todo);
  };

  this.updateTodo = function (todo) {
    return $http.put("/api/todos/" + todo.id, todo);
  };

  this.deleteTodo = function (todo) {
    return $http.delete("/api/todos/" + todo.id);
  };
});
```

Estas ideas evolucionaron hasta el actual patrón repositorio que veremos en capítulos posteriores.

#### Conclusión

AngularJS sentó las bases del desarrollo web con SPAs y definió arquitecturas y patrones que se mantienen vigentes en la actualidad.

Con todo, AngularJS tenía problemas de rendimiento bastante serios, que unido a la aparición de nuevos frameworks, hicieron que poco a poco AngularJS perdiese popularidad en favor de alternativas como React.

### React

React nació como "una librería de componentes" destinada al desarrollo de interfaces de usuario. Su objetivo principal es simplificar la creación de interfaces de usuario complejas mediante la composición de componentes reutilizables.

Sin embargo, surge un problema importante: **React no es un framework**. A diferencia de Vue o Angular, no define cómo manejar el enrutado, cómo gestionar la persistencia ni, por supuesto, cómo estructurar el código de la aplicación.

Esta situación ha generado cierto caos. En la versión más reciente de la documentación de React, [se recomienda expresamente utilizar algún framework](https://react.dev/learn/start-a-new-react-project#production-grade-react-frameworks). Aunque estos frameworks son más prescriptivos en cuanto a cómo estructurar el código, su documentación sigue siendo bastante flexible en temas fundamentales de la arquitectura de software. Y es precisamente en este punto donde este texto busca arrojar un poco de luz.

## HSPA / PESPA

Uno de los desafíos principales que presentan las Single Page Applications (SPA) radica en los pasos necesarios antes de que se pueda realizar el proceso de renderización inicial:

- Descargar el JavaScript de la SPA.
- Interpretar este JavaScript.
- Descargar los recursos requeridos, como por ejemplo, la lista de tareas (TODOS).
- Finalmente, Realizar el renderizado de la vista.

Este problema ha ido empeorando con el tiempo, porque a medida que los desarrolladores añaden cada vez más líneas de código a sus aplicaciones, el tamaño de los archivos JavaScript aumenta, lo que se traduce en un mayor tiempo de descarga y procesamiento.

En respuesta a esta problemática, se han desarrollado una serie de técnicas conocidas como "hidratación". La hidratación consiste en pre-renderizar la aplicación en el servidor y luego enviar el HTML resultante al cliente. De esta manera, el cliente no necesita esperar a que el JavaScript se descargue y ejecute para visualizar la aplicación, sino que puede hacerlo de manera inmediata.

Con una SPA hidratada en el servidor (HSPA), el cliente recibe un HTML inicial que contiene el resultado del renderizado de la aplicación en el servidor de forma que el usuario puede visualizarlo de manera inmediata mientras el JavaScript se descarga y se ejecuta en segundo plano. Una vez la SPA se ha cargado se conecta con el HTML inicial y continúa con la ejecución de la aplicación de manera normal como si se tratase de una SPA.

Aunque esta solución parece sencilla, presenta algunos inconvenientes bastante importantes. Para empezar, como equipo pasamos de tener una aplicación puramente frontend, a tener una aplicación híbrida en la que parte de la lógica reside en el servidor. Necesitar un servidor significa, por un lado adaptar el propio código de la aplicación para que pueda ejecutarse en el servidor y, por otro, tener que mantener un servidor en producción.

Mantener un servidor en producción no es una tarea sencilla y es precisamente por esto por lo que frameworks como [Remix](https://remix.run/) o [Next](https://nextjs.org/) han ganado popularidad, dado que las empresas que los promueven ofrecen soluciones de hosting relativamente sencillas de utilizar que ya incluyen el servidor.

Personalmente soy un poco reticente a este tipo de soluciones. Por un lado porque creo que como desarrolladores tenemos que ser cautelosos con el [vendor lock-in](https://es.wikipedia.org/wiki/Dependencia_del_proveedor) que supone utilizar una solución de hosting de un tercero. Y por otro, porque muchas veces la complejidad que añaden estas soluciones no compensa las ventajas que ofrecen. 

Las SPA hidratadas en el servidor (HSPA) requieren de un servidor para funcionar, lo que implica que el equipo de desarrollo debe tener conocimientos de backend para hacer que la aplicación debe ser capaz de ejecutarse en el servidor en un entorno Node.js. Además, el equipo debe ser capaz de mantener un servidor en producción con todas las implicaciones que esto conlleva.

Dado que no se puede considerar programación frontend y únicamente supone una ventaja en las aplicaciones donde el tiempo de carga inicial es un requisito crítico, no vamos a profundizar en este tipo de arquitecturas.

## SCA

Durante los años 2022 y 2023, la comunidad del desarrollo frontend ha experimentado el último gran cambio de paradigma con la llegada de los llamados [server side components](https://vercel.com/blog/understanding-react-server-components) (componentes del lado del servidor).

Los server side components (SSC) están siendo impulsados por Vercel, la empresa detrás de Next.js, y son objeto de controversia debido a que requieren de una infraestructura específica para operar y se corre el riesgo de sufrir un [vendor lock-in](https://es.wikipedia.org/wiki/Dependencia_del_proveedor).

No estoy seguro de si los SSC representan el futuro o si finalmente prevalecerán en la industria, ya que no soy un experto en el tema y no me considero capacitado para tratarlos con profundidad. Quizás en una próxima edición de este texto, deba modificar el contenido para centrarme exclusivamente en los SSC o tal vez pasen a la historia como una tecnología más que no llegó a consolidarse.

## Conclusión

A lo largo de la historia de la web han existido diferentes paradigmas de desarrollo. En su origen las webs eran documentos estáticos que se servían desde un servidor y el cliente únicamente se encargaba de mostrarlos. Con el tiempo, los desarrolladores comenzaron a utilizar JavaScript para añadir interactividad a las páginas web lo que acabó desembocando en lo que ahora se conoce como AJAX. Este javascript asumió cada vez más resonsabilidades hasta que el modelo se invirtió por completo y el servidor pasó a ser un mero proveedor de datos en las llamadas Single Page Applications (SPA).

Las SPAs tienen ciertos problemas de rendimiento que se han intentado solucionar con diferentes técnicas de hidratación y más recientemente con los Server Side Components (SSC) que representan el último cambio de paradigma en el desarrollo frontend.
