# Tipos de arquitecturas frontend

## Introducción

Para comprender correctamente las implicaciones y los motivos detrás de las decisiones tomadas en una arquitectura, es importante tener un conocimiento previo de las diferentes aproximaciones al desarrollo web que han existido a lo largo de los años.

La web está en constante evolución y, aunque sus orígenes se remontan a antes de los primeros navegadores, HTML, HTTP y CSS fueron creados en la década de los 90. Desde entonces, han surgido diferentes enfoques en el desarrollo web, cada uno con sus propias ventajas y desventajas. En este capítulo, exploraremos las distintas aproximaciones al desarrollo web a lo largo de los años y las implicaciones que tienen en el desarrollo frontend. Pondremos el foco en cómo se gestionan aspectos como:

- El enrutado y la navegación.
- La persistencia de datos, en especial las solicitudes de datos y las subidas de información.
- La autenticación.
- La vista.

En sus inicios, las aplicaciones web consistían en una serie de documentos HTML estáticos a los que se podía acceder mediante enlaces. Estas aplicaciones se conocen como MPA (Multi Page Application). Las MPA tienen la ventaja de ser muy sencillas de desarrollar y presentaban una carga inicial muy rápida. Sin embargo, la única forma de interacción era recargar la página por completo. Esto resultaba ineficiente en situaciones donde solo deseábamos actualizar una parte específica del DOM, como al ver diferentes fotos de un producto en una tienda en línea.

Para abordar esta limitación y dotar de interactividad a las MPA se empezaron a añadir fragmentos de javascript mejorando la experiencia (PEMPA).

Con el tiempo, el código javascript fue creciendo y se empezó a utilizar para gestionar todos los aspectos de la aplicación, incluido el enrutado. En este punto, las aplicaciones web se conocen como SPA, siglas en inglés de Single Page Application o "aplicaciones de una sola página". Estas aplicaciones tienen un único archivo HTML desde el cual se carga una gran cantidad de javascript que, una vez cargado, se encarga de gestionar todos los aspectos de la aplicación, incluyendo el enrutado, la persistencia de datos y la vista.

Aunque inicialmente esto parecía una idea prometedora, el tiempo necesario para descargar, procesar y ejecutar toda esa cantidad de javascript resulta bastante elevado, lo que ralentiza el inicio de la aplicación y da lugar a una experiencia de usuario deficiente en la primera renderización.

Esto es un problema grave para webs donde el tiempo de carga inicial es crítico (periódicos, tiendas...etc). Por lo que se comenzaron a utilizar técnicas de pre-renderización, donde la aplicación se renderiza primero en el servidor y se envía el HTML resultante al cliente. De esta forma, el usuario puede ver la aplicación de manera instantánea mientras se descarga y ejecuta el resto del javascript.

Por último, mencionaremos las nuevas aproximaciones propuestas por Vercel y Next.js, basadas en SSC (Server-Side Components).

## MPA

MPA es la abreviatura de **M**ulti**P**age **A**pplication. Se trata de una aplicación web que se compone de varias páginas, cada una de ellas con su propio HTML, CSS y JavaScript.

En esta arquitectura, cada vez que el usuario hace una petición al servidor, este responde con una página HTML completa, la cual incluye todos los recursos necesarios para que la página se muestre correctamente. Imaginemos una aplicación de lista de tareas (TODO LIST). Esta aplicación consta de las siguientes páginas:

- Una página de inicio de sesión, donde el usuario puede acceder. `login.html`
- Una página para visualizar todas sus tareas. `list-taks.html`
- Una página para ver una tarea en concreto y realizar modificaciones o eliminarla. `view-task.html`
- Una página para crear una nueva tarea. `create-task.html`

Con el enfoque de MPA, cada una de estas páginas tendrá un archivo asociado en el backend con el código necesario para que cada página se muestre correctamente. Es importante destacar que este archivo puede ser estático o dinámico. Por ejemplo, el arhivo `login.html` podría ser un archivo estático que nunca cambia y se almacena en el servidor tal cual:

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

Sin embargo la lista de tareas `list-tasks.html` sería un archivo que se genera dinámicamente en el servidor cada vez que un usuario hace una petición. El servidor utilizará algún dato como por ejemplo las cookies, para identificar al usuario y generar el HTML correspondiente por ejemplo, Alice recibirá esta lista de tareas:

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

### Características

#### Enrutado y navegación

Aunque es interesante conocer todo lo anterior, desde el punto de vista del cliente, no nos importa cómo se genera este HTML ni si es estático o dinámico. En última instancia cuando el usuario escribe una url en la barra de navegación, `www.ejemplo-todo-list.com`, el navegador hace una petición "GET" al servidor en esa url

```
GET www.ejemplo-todo-list.com
```

El servidor devuelve una respuesta `200 OK` con un contenido HTML `content-type: text/html` que el navegador interpreta y muestra al usuario.

Este proceso es exáctamente el mismo para la navegación entre páginas. Si esta página contiene enlaces y un usuario hace click en uno de ellos el navegador vuelve a hacer una petición "GET" al servidor en la url del enlace y se repite el proceso cargando la nueva página de forma íntegra.

Vemos por tanto que en las MPA la navegación y el enrutado son muy sencillos porque el navegador está diseñado para ello y no requieren de ningún tipo de configuración adicional por parte del programador.

#### Persistencia de datos

Con las MPAs, es el servidor quien se encarga de persistir y almacenar los datos dejando al cliente únicamente la responsabilidad de mostrarlos.

Para poder distinguir quién es el usuario que está haciendo la petición y devolver los datos adecuados el cliente debe añadir a las peticiones un identificador único y secreto. Si el usuario está logueado y quiere ver su lista de tareas, cuando el navegador hace una petición a `www.ejemplo-todo-list.com/tasks` añadirá un token, por ejemplo una cookie, que el servidor podrá utilizar para identificar al usuario y generar un HTML con la lista de tareas de ese usuario.

Esta lista, son datos habitualmente estarán almacenados en una base de datos a la que el servidor tiene acceso. El servidor, al recibir la petición, identifica al usuario, se conecta a la base de datos, hace una consulta y transforma los datos en HTML válido para devolverlos al navegador.

##### Formularios

Cuando la persistencia se realiza en el sentido opuesto y el usuario en lugar de solicitar datos al servidor, quiere enviar información al servidor, el proceso se realiza utilizando el método "POST" de HTTP y un formulario:

```html
<form action="www.ejemplo-todo-list.com/tasks" method="POST">
  <input type="text" name="title" />
  <input type="text" name="description" />
  <input type="submit" value="Crear tarea" />
</form>
```

Aunque hoy en día poca gente lo recuerda, el comportamiento por defecto de un formulario (form), es precisamente ese. Cuando un usuario rellena los datos y hace click en el botón de enviar, el navegador automáticamente hace una petición "POST" al servidor en la url indicada en el atributo `action` del formulario. añadiendo los campos a petición como parámetros de la url, por ejemplo: `POST www.ejemplo-todo-list.com/tasks?title=Mi%20tarea&description=Descripción%20de%20la%20tarea`

En este caso, el servidor recibe la petición, procesa los datos del formulario, los almacena en la base de datos y redirige al usuario a la página de la lista de tareas utilizando el código de respuesta HTTP correspondiente.

El servidor puede aceptar la solicitud y responder redirigiendo al usuario a la página de la lista de tareas utilizando el código de respuesta HTTP correspondiente. O puede redirigit a una página de error si los datos no son válidos.

Si bien es cierto que esta aproximación es relativamente sencilla para el programador tiene algunas limitaciones claras, como por ejemplo que es necesario recargar la página por completo para realizar cualquier acción como por ejemplo dar feedback al usuario de que la contraseña es incorrecta.

#### Autenticación

Como hemos visto, toda la comunicación entre el cliente y el servidor se realiza mediante peticiones HTTP aisladas.

¿Cómo realizamos la autenticación de usuarios en una MPA? Es decir, ¿cómo podemos hacer para que el servidor le devuelva a `Alice` las tareas de `Alice` y a `Bob` las tareas de `Bob`, y que a su vez no puedan ver las tareas de otros usuarios?

La solución habitual consiste en añadir en cada petición un texto único que permita identificar al usuario. Este identificador se conoce como _token_ y es responsabilidad del navegador almacenarlo de forma segura y adjuntarlo en cada petición que requiera autenticación.

Una forma de _token_ primitivo podría ser que en cada petición el navegador adjuntara el nombre del usuario y su contraseña, de forma que el servidor pueda comprobar de manera sencilla si estos datos son correctos para devolver la información correspondiente.

```
GET /task-list?user=alice&password=1234
```

El problema de esta solución es que si alguien intercepta la petición, podrá ver el nombre de usuario y la contraseña del usuario, y por tanto, acceder a la cuenta del usuario.

Para mitigar este problema, en lugar de adjuntar la contraseña en cada petición, se adjuntan unas "contraseñas temporales" tradicionalmente en forma de _"cookies"_.

Las cookies no son más que pequeños fragmentos de texto que se almacenan en el navegador del usuario y que se envían automáticamente en cada petición al servidor en una cabecera HTTP llamada "Cookie". A diferencia de las contraseñas, las cookies tienen una caducidad relativamente corta, de forma que si alguien las roba, no podrá utilizarlas indefinidamente.

```
GET /task-list
Cookie: some-random-secret-text
```

Las cookies se generan en el servidor cada vez que el usuario se loguea, es decir, cada vez que hace una petición POST a `/login` con un correo electrónico y una contraseña válidos.

Cuando el usuario inicia sesión, el servidor genera un token y lo almacena en la base de datos. El servidor también envía una cookie al navegador con el token, y cada vez que el usuario realiza una petición al servidor, este comprueba que el token de la cookie es el mismo que el que tiene almacenado en la base de datos.

#### Vista

En una MPA, es el servidor quien se encarga de generar los HTML necesarios para que la aplicación web funcione correctamente.

### Conclusión

Las MPA son la forma más básica de aplicaciones web. Se basan en el modelo cliente-servidor, donde el cliente solicita datos al servidor y el servidor se encarga de generar el HTML necesario para que el cliente pueda visualizarlos. Apenas requieren javascript dado que el navegador está diseñado para soportar este modelo de forma nativa.

Sin embargo las MPA tienen una serie de limitaciones que pueden hacer que la experiencia de usuario no sea la mejor. Por ejemplo, funcionalidades tan sencillas como mostrar un popup con un mensaje de error si la contraseña es incorrecta o mostrar un mensaje de "cargando" mientras se obtienen los datos del servidor, no son posibles.

## PEMPA

Para solucionar este problema los problemas y las limitaciones de las MPAs, se empezaron a usar pequeños fragmentos de JavaScript. Estos fragmentos permitían añadir interactividad a las páginas web, modificando el DOM cuando el usuario realiza ciertas acciones sin necesidad de recargar la página íntegramente.

Por ejemplo, en la aplicación de TODO list, podríamos utilizar javascript para dotar de interactividad a dos botones uno para "Mostrar todas las tareas" y otro para "Mostrar solo las tareas pendientes".

```html
<!-- 
  Archivo: index.html
  Muestra la lista de tareas del usuario
-->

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
  <script>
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
  </script>
</html>
```

En este caso cuando el usuario introduce la url de la aplicación en el navegador, el navegador hace una petición GET a la url `/` y recibe el HTML de la página. El navegador interpreta el HTML y muestra la página al usuario.

A continuación cuando el usuario hace click en el botón "Mostrar solo las tareas pendientes", el navegador ejecuta el código JavaScript correspondiente y modifica el DOM de la página para ocultar las tareas completadas. Es importante destacar que en este ejemplo, aunque se modifica el dom para ocultar o mostrar elementos, en ningún caso se eliminan estos elementos de la base de datos. Es simplemente una modificación visual.

Este tipo de modificaciones demostraron su utilidad y poco a poco se "pusieron de moda" dado que suponian una mejora sustancial de la UX.

Si ya estabamos usando javascript para alterar pequeños trozos del DOM. ¿Por qué no utilizarlo para cambiar grandes trozos de la página simulando una navegación? De esa forma elementos comunes como el header o el menu lateral de una página web podrían ser reutilizados en todas las páginas y solo tendríamos que cambiar el contenido principal (`main`) de la página utilizando javascript y haciendo una petición de un fragmento de HTML al servidor.

```html
<html>
  <body>
    <header></header>
    <nav></nav>
    <main></main>
  </body>
</html>
```

Podríamos tener un código javascript como el siguiente para modificar el máin de la página:

```js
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

Aparece entonces una tecnología que se conoce como “AJAX” por las siglas en inglés de JavaScript asíncrono y XML.

Ajax consiste en una serie de técnicas que permiten realizar peticiones HTTP desde el navegador de para cargar fragmentos de HTML y reemplazar partes del contenido de la página sin necesidad de recargarla por completo. En el ejemplo anterior, vemos como la función `simularNavegacionAlLogin` hace una petición al servidor para obtener el fragmento de HTML correspondiente a la página de login y lo inserta en el DOM en el elemento `main`.

Imaginemos de nuevo nuestra todo-list implementada mediante Ajax. Suponiendo un usuario autenticado, el navegador pedirá la página inicial con la lista de tareas y el servidor responderá cómo hasta ahora. La diferencia es que incluirá un script con código para que cada vez que el usuario haga click en una tarea:

- Se marca la app colmo “cargando”
- Se lanza una petición al servidor para obtener los detalles de la tarea
- Cuando el servidor conteste, si la petición es exitosa se reemplazará el contenido del main por la respuesta HTML del servidor.

Esta solución tiene la ventaja de que no es necesario volver a cargar las partes reutilizables de la aplicación (header, menu...etc) y de que ofrece un feedback inmediato al usuario cuando la aplicación está cargando. Sin embargo tiene algunos problemas: Se pierden todas las funcionalidades nativas del navegador, como el botón de “atras”, se pierde la capacidad de recuperar el estado de la aplicación dada una URL y aparecen algunos [problemas de seguridad](https://stackoverflow.com/questions/21854516/understanding-ajax-cors-and-security-considerations).

Con todo, Ajax fue la forma hegemónica de desarrollo web hasta el auge de los teléfonos y las aplicaciones móviles. Simplificándo, podemos decir que con Ajax, el cliente le pide al servidor fragmentos de xml (HTML) con los que ir rellenando elementos del DOM. El problema es que en la década de 2010 este mismo servidor ahora tiene que dar soporte a una aplicación iOS y otra aplicación Android por lo que enviar fragmentos de HTML no es una opción. ¿Cómo podemos hacer que el servidor se pueda reutilizar de forma sencilla para las diferentes aplicaciones?

La solución fue que el servidor se limitase a exponer una API donde se sirven exclusivamente los datos en un formato como `JSON` delegando todas las tareas de visualización en los clientes. De pronto, pasamos de un modelo donde el cliente pide al servidor una página por cada URL, a un modelo donde solamente tenemos una página, que carga un montón de JavaScript y que dependiendo de las interacciones de los usuarios pedirá más datos al servidor para poder pintarlos. Habían nacido las SPAs

## SPA

Esta es también la época dorada de Angular.js Por primera vez los frontenders tienen a su disposición una herramienta que prescribe de forma precisa cómo desarrollar una SPA de principio a fin. Angular da respuesta a cómo solicitar datos al servidor, a cómo asociar páginas a fragmentos de urls, y a cómo separar el modelo de datos de la vista de una forma más que elegante.

### Angular.JS

#### Enrutado y navegación

Recordemos que uno de los problema fundamental de las aplicaciones AJAX era la imposibilidad de coordinar correctamente la URL y el estado de la aplicación, haciendo que funcionalidades tan básicas como el botón de “atras” del navegador quedasen inutilizadas.

Angular (y otros sistemas) de la época se aprovechan de una peculiaridad de los navegadores para conseguir una navegación utilizable.

Las urls se componen de varias partes, el protocolo, el dominio, el path y el “search”.

El search es un fragmento de una url que va precedido del una almohadilla ( # )

Todas las urls de las aplicaciones escritas en angular tenían esta forma:

```

todolist.com/#/
todolist.com/#/create
todolist.com/#/details/:id

```

Angular simplemente tenia que observar cambios en la url, concretamente en el fragmento search y cargar la página (componente) asociada a ella.

Además tenía que sobre escribir el comportamiento por defecto de los enlaces (.preventDefault) y de los formularios para evitar que la página se recargase innecesariamente.

#### Modelo de datos

Angular también propuso una arquitectura MVC para el frontend, donde todos los datos vivían en “modelos”, de representan en la vista y existe una capa intermedia que los comunica.

Entre otras cosas esta distinción permitió definir el concepto de “servicios”. Pequeños fragmentos de funcionalidad cuya responsabilidad es manipular modelos (objetos de dominio).

El lector observador habrá notado que todos estos conceptos son otro refrito de las arquitecturas limpias mencionadas previamente en este texto.

Esta observación es, en mi opinión fundamental, porque constata que por mucho que avance la tecnología y por muy rompedores y revolucionarias que parezcan las nuevas aproximaciones estos conceptos esenciales sobre arquitectura sms están presentes de una forma u otra en todas ellas. Es por eso que considero que este libro debería tener una fuerte componente teórica. Para ahondar en conceptos que puedan resultar útiles cuando React o Vue sean recuerdos de una época anterior.

De nuevo, uno de los conceptos fundamentales en los que se basan las arquitecturas limpias es el de separar el modelo de datos de la vista. Veamos esto con un ejemplo.

El siguiente HTML muestra una lista con 2 tareas pendientes y una tarea completada:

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

En este fragmento, el modelo y la vista están mezclados entre sí. Esto tiene una serie de implicaciones. Para empezar, si queremos cambiar el estilo y mostrar una tabla en lugar de una lista desordenada `<ul>` tendriamos que cambiar absulotamente todo el código, incluyendo la lógica para añadir una nueva tarea.

Ahora veamos que pasa con el mismo código si separamos el modelo de datos de la vista.

El modelo de datos no es más que un array de tareas:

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

¿Y la vista? Pues gracias a aplicar una arquitectura limpia el modelo no conoce nada de la vista, por lo que conociendo el modelo podemos crear tantas vistas como queramos o realizar cambios en ella sin tener que tocar el modelo.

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

Este proceso, de dado un modelo generar una vista, se conoce como “renderizado” y es una de las principales responsabilidades de los frameworks de frontend. En el caso de Angular, podemos crear pequeñas piezas reutilizables llamadas "Componentes".

#### Componentes y reactividad

Aunque ya existian los componentes de vista, fue en mi opinión Angular quien los popularizó. Angular permitia crear elementos HTML personalizados que recibian datos como attributos (propiedades) y renderizaban la vista correspondiente.

En angular podríamos crear un componente <todo-list/> de la siguiente forma:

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

Para que la vista sepa que tiene que re-renderizarse, AngularJS utiliza un proceso llamado "digest cycle". El digest cycle es un bucle que se ejecuta continuamente en segundo plano para detectar cambios en el $scope y actualizar la vista en consecuencia. Cada vez que se produce un cambio en el $scope (por ejemplo, cuando el usuario hace clic en un botón), AngularJS ejecuta un ciclo de digestión para verificar si hay cambios adicionales en el $scope que deben reflejarse en la vista.

Durante el ciclo de digestión, AngularJS compara los valores actuales del $scope con los valores anteriores y determina si se han producido cambios. Si se detecta algún cambio, AngularJS actualiza automáticamente la vista para reflejar los nuevos datos. De esta manera, AngularJS mantiene la vista y el modelo sincronizados en todo momento.

La clave aquí es que todo este proceso es transparente para el desarrollador. El desarrollador simplemente tiene que definir el modelo de datos y su funcionamiento, y cómo se debe mostrar la vista dados unos datos.

Esta "Reactividad" es una de las ideas fundamentales de los frameworks de frontend modernos, incluyendo, obviamente, React.

#### Persistencia de datos

Una vez tenemos un modelo de datos, una vista y una conexión automática entre ambos, nos queda por resolver el problema de la persistencia de datos. ¿Cómo podemos recuperar y guardar los datos que generan los usuarios?

Como hemos dicho, tradicionalmente estos datos estarán almacenados en una base de datos y para acceder a esa base de datos se utilizará una API expuesta en un servidor.

En el caso de AngularJS, hemos desacoplado el modelo de datos de la vista por lo tanto para acceder al servidor bastaría con [crear un archivo](https://docs.angularjs.org/guide/concepts#service) con una serie de funciones que hagan peticiones HTTP al servidor para manejar los datos.

#### Conclusión

AngularJS sentó las bases del desarrollo web con SPAs y definió una arquitectura y patrones que, en mi opinión siguen vigentes hoy en día.

Con todo, AngularJS tenía problemas de rendimiento bastante serios. Estos problemas unidos a la aparición de nuevos frameworks hicieron que poco a poco AngularJS perdiese popularidad en favor de alternativas como React.

### React

React nace como `una librería de componentes` para el desarrollo de interfaces de usuario. Su objetivo es facilitar la creación de interfaces de usuario complejas y reutilizables.

El problema es que React no es un framework y a diferencia de Vue o Angular, no especifica cómo hacer el enrutado, cómo gestionar la persistencia y por supuesto, no especifica cómo estructurar el código de la aplicación.

Esto ha generado tal Kaos, que en la nueva versión de la documentación de React se recomienda explícitamente utilizar algún framework como Next.js o Gatsby para crear aplicaciones web. Aunque esos frameworks son mas preescriptivos a la hora de estrucutrar el código, su documentación sigue siendo bastante flexible en cuanto a temas fundamentales de arquitectura de software y es precisamente en ese punto donde este texto pretende aportar algo de luz.

## HSPA / PESPA

Uno de los principales problemas que presentan las SPA es que antes de renderizar nada hay que:

- Descargar el javascript de la spa
- Interpretar este javscript
- Descargar los recursos necesarios, por ejemplo la lista de TODOS
- Renderizar la vista

Esto es un problema que se ha ido agravando con el tiempo a medida que los desarrollores añaden cada vez más lineas de código a sus aplicaciones.

Como respuesta a este problema, se han desarrollado una serie de técnicas conocidas como "hidratación inicial" _(HSPA)_.

La hidratación inicial consiste en pre-renderizar la aplicación en el servidor y enviar el HTML resultante al cliente. De esta manera, el cliente no tiene que esperar a que se descargue y ejecute el javascript para ver la aplicación.

Una vez cargado este HTML inicial, el cliente puede descargar el javascript y continuar con la ejecución de la aplicación como si se tratase de una SPA.

Además de todo esto, algunos frameworks proponen hacer con las SPAs lo mismo que se ha hecho con las multi-page-apps y _"mejorarlas de forma progresiva"_ para obtener un mejor rendimiento.

El framework de referencia en esta linea se llama Remix (https://remix.run/).

## SSCA

- Next.js 13

## Fuentes

- https://www.epicweb.dev/the-webs-next-transition
