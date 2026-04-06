# Types of Frontend Architectures

## Introduction

To properly understand the implications and reasons behind the decisions made in an architecture, it's important to have prior knowledge of the different approaches to web development that have existed over the years.

The web is constantly evolving and, although its origins go back to before the first browsers, HTML, HTTP, and CSS were created in the 1990s. Since then, different approaches to web development have emerged, each with its own advantages and disadvantages. In this chapter, we will explore the different approaches to web development over the years and the implications they have for frontend development, focusing on how aspects such as routing and navigation, data persistence, especially data requests and information uploads, authentication, and view are managed.

In its early days, web applications consisted of a series of static HTML documents (they don't change over time) referenced by a *Uniform Resource Locator* (URL). These applications are known as MPA (Multi Page Application). MPAs have the advantage of being very simple to develop and presented a very fast initial load. However, the only form of interaction was to reload the entire page. This was inefficient in situations where we only wanted to update a specific part of the [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model), such as navigating between different photos of a product in an online store.

To address this limitation and provide interactivity to MPAs, JavaScript fragments began to be added that improved the user experience, adding animations and allowing manipulation of DOM fragments without the need to reload the entire page.

Over time, JavaScript code grew and began to be used to manage more and more aspects of the application. At this point, web applications are known as SPAs, acronym for Single Page Application. These applications have a single HTML file from which a large amount of JavaScript is loaded that, once loaded, is responsible for managing all aspects of the application, including routing, data persistence, and view. Although initially this seemed like a promising idea, the time needed to download, process, and execute all that JavaScript is quite high, which slows down the application startup and results in a poor user experience on first render.

This was a serious problem for websites where initial load time is critical, so pre-rendering techniques began to be used, where the application is first rendered on the server and the resulting HTML is sent to the client (Server-side rendering or SSR). This way, the user can see the application instantly while the rest of the JavaScript is downloaded and executed.

At the time of writing these lines, there's a lot of discussion about the new approaches proposed by Vercel and Next.js, based on [SSC (Server-Side Components)](https://nextjs.org/docs/app/building-your-application/rendering/server-components) about which I don't yet have a strong opinion.

## MPA

MPA is the abbreviation for **M**ulti **P**age **A**pplication. It's a web application that consists of several web pages, each with its own HTML, CSS, and JavaScript. In this architecture, every time the user makes a request to the server, it responds with a complete HTML page, which includes all the necessary resources for the page to display correctly.

As an example, let's imagine a task list application. This application consists of the following pages:

- A login page, where the user can access: `login.html`
- A page to view all their tasks: `list-tasks.html`
- A page to view a specific task and make modifications or delete it: `view-task.html`
- A page to create a new task: `create-task.html`

With the MPA approach, each of these pages will have an associated file in the backend with the necessary code for it to display correctly. It's important to note that this file can be static or dynamic. For example, the `login.html` file could be a static file that never changes and is stored on the server as is:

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

However, the task list `list-tasks.html` would be a file that is dynamically generated on the server every time a user makes a request. The server will use some data, such as cookies, to identify the user and generate the corresponding HTML. Given two different users, Alice and Bob, Alice will receive this task list:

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
      <li>Go shopping</li>
      <li>Go to the gym</li>
      <li>Go to the hairdresser</li>
    </ul>
  </body>
</html>
```

And Bob will receive a different one:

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
      <li>Go to the library</li>
    </ul>
  </body>
</html>
```

### Characteristics of MPAs

#### Routing and navigation

Although it's interesting to know all of the above, from the client's point of view, we don't care how this HTML is generated, or whether it's static or dynamic. Ultimately, when the user types a URL in the navigation bar, `www.example-todo-list.com`, the browser will make a "GET" request to the server at that URL

```
GET www.example-todo-list.com
```

If everything goes well, the server will return a `200 OK` response with HTML content `content-type: text/html` that the browser interprets and renders.

This process is exactly the same for navigation between pages. In MPAs, navigation is performed through links. A link is simply an HTML element with an `a` tag and an `href` attribute that indicates the URL to navigate to. When the user clicks on a link, the browser makes a "GET" request to the server with the link's URL and repeats the process, loading the new page completely.

We can therefore see that in MPAs, navigation and routing are very simple, because the browser is designed for this and they don't require any additional configuration by the programmer.

#### Data persistence

With MPAs, it's the server that's responsible for persisting and storing data, leaving the client only responsible for displaying it.

To be able to distinguish who the user making the request is and return the appropriate data, the client must add a unique and secret identifier to requests. If the user is authenticated and wants to see their task list, when the browser makes a request to `www.example-todo-list.com/tasks` it will add a *token*, for example a cookie, that the server can use to identify the user and generate HTML with that user's task list.

The task list consists of data that will usually be stored in a database that the server has access to. The server, upon receiving the request, identifies the user, connects to the database, makes a query, and transforms the data into valid HTML to return to the browser.

We can therefore see that in MPAs, the client's responsibility is to *maintain a user session*, that is, to preserve some form that allows identifying the user and sending it in each request.

##### Forms

When instead of requesting data from the server, the user wants to send information to the server, we can use HTML forms. For example, if the user wants to create a new task, we could use the HTTP "POST" method and a form like the following:

```html
<form action="www.example-todo-list.com/tasks" method="POST">
  <input type="text" name="title" />
  <input type="text" name="description" />
  <input type="submit" value="Create task" />
</form>
```

Remember that the default behavior of a `form` is to make an HTTP request to the URL indicated in the form's `action` attribute. In this case, the browser would make a "POST" request to `www.example-todo-list.com/tasks` with the form data as URL parameters.

Therefore, when a user fills in the data and clicks the submit button, the browser automatically makes a `POST` request to the server at the URL indicated in the form's `action` attribute, adding the fields to the request as URL parameters, for example:

```
POST

www.example.com/tasks?title=My%20task&description=Task%20description
```

In this case, the server receives the request, processes the form data, stores it in the database, and redirects the user to the updated task list page, using the appropriate HTTP response code. The server can accept the request and respond by redirecting the user to the task list page, using [the corresponding HTTP response code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303). It can also redirect the user to an error page if the data is not valid.

Although this approach is relatively simple, the programmer faces some clear limitations. Again, the fact that the only way to give feedback to the user is to redirect to another page limits interaction to reloading the entire page to perform actions like giving the user information about an incorrect password.

#### Authentication

As we have seen, all communication between client and server is done through isolated HTTP requests.

How do we carry out user authentication in an MPA? That is, how can we ensure that the server returns to `Alice` only Alice's tasks, and to `Bob` Bob's tasks, without allowing them to see other users' tasks?

The usual solution consists of adding a unique text to each request, which allows identifying the user. This identifier is known as a *token*, and it's the browser's responsibility to store it securely and attach it to each request that requires authentication.

A primitive approach to the *token* could be that in each request, the browser attaches the username and password, so that the server can easily check if this data is correct to return the corresponding information.

```
GET /task-list?user=alice&password=1234
```

The problem with this solution is that if someone intercepts the request, they could view the username and password, which would allow them to access the user's account. To address this problem, instead of attaching the password to each request, temporary passwords are used.

These passwords are small text fragments that are stored in the user's browser, traditionally in cookies and recently in [sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage), and are sent automatically with each request to the server. Unlike passwords, these fragments expire after a short time, so that if someone were to steal them, they couldn't use them indefinitely.

```
GET /task-list
Cookie: some-random-secret-text
```

Cookies are generated on the server every time the user logs in, that is, when they make a POST request to `/login` with a valid email and password.

Once the user has logged in, the server generates a token and stores it in the database. Additionally, the server sends a cookie to the browser containing this token. Then, every time the user makes a request to the server, it verifies that the token present in the cookie matches the one stored in the database.

#### View

In an MPA, it's the server that's responsible for generating the HTML necessary for the web application to function correctly. So from the client's point of view, the view is simply the HTML it receives from the server. For each URL, the server will send different HTML, and the frontend's task is reduced to rendering it.

### Conclusion

MPAs represent the most basic form of web applications. These are based on the client-server model, in which the client requests data from the server and the server is responsible for generating the necessary HTML so that the client can visualize it. Since the browser is designed to support this model natively, the use of JavaScript is barely necessary.

Despite this, MPAs present certain limitations that can negatively affect the user experience. For example, functionalities as simple as showing a popup with an error message in case of an incorrect password or displaying a "loading" message while data is obtained from the server are not possible with this approach.

## AJAX

To solve the problems and limitations of MPAs, small JavaScript fragments began to be used that gave interactivity to web applications. These fragments modified the DOM when the user performed certain actions, without the need to reload the entire page. For example, in a task list application, we could use JavaScript to provide interactivity to two buttons: one to "Show all tasks" and another to "Show only pending tasks".

Let's imagine that the application's HTML code is as follows:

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
    <button id="show-all">Show all tasks</button>
    <button id="show-pending">
      Show only pending tasks
    </button>
    <ul id="tasks">
      <li class="Task Task--completed">Go shopping</li>
      <li class="Task Task--completed">Go to the gym</li>
      <li class="Task">Go to the hairdresser</li>
    </ul>
  </body>
</html>
```

We could use the following JavaScript code to show or hide completed tasks:

```js
// We get the DOM elements
const showAllButton = document.getElementById("show-all");
const showPendingButton = document.getElementById("show-pending");
const tasksList = document.getElementById("tasks");

showAllButton.addEventListener("click", () => {
  // We get all list elements
  const tasks = tasksList.querySelectorAll("li");
  // We show them all
  tasks.forEach((task) => (task.style.display = "block"));
});

showPendingButton.addEventListener("click", () => {
  // We get all list elements
  const tasks = tasksList.querySelectorAll("li");
  // We show the task if it's not completed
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

When the user enters the application's URL in the browser, it makes a GET request to the URL `/` and receives the page's HTML. Then, the browser interprets the HTML and shows the page to the user.

As part of this HTML, the small JavaScript fragment that's responsible for adding interactivity to the page is included. It's important to remember that this JavaScript fragment must be downloaded, processed, and executed before the user can interact with the page. Therefore, the size of this fragment will directly affect the page's loading time.

Once the browser has interpreted the HTML and executed the JavaScript code, the user can interact with the page. By clicking on the "Show only pending tasks" button, the browser executes the corresponding JavaScript code and modifies the DOM to hide the already completed tasks. It's crucial to understand that, in this example, although the DOM is adjusted to hide or show elements, they are not removed from the database nor are requests made to the server. It's a purely visual modification, whose objective is to improve the user experience.

These adaptations proved to be beneficial and gradually became popular to the point where developers began to use JavaScript for almost everything, including navigation and routing, moving away from the model followed by MPAs. If we were already using JavaScript to modify small parts of the DOM, why not use it to alter more extensive sections of the page, thus simulating navigation? This way, common elements like the header or sidebar menu of a website could be reused on all pages. Thus, we would only have to change the main content of the page using JavaScript, and make a request to the server to obtain an HTML fragment that would be inserted into the DOM in the corresponding place.

Suppose the website's code follows the following structure:

```html
<html>
  <body>
    <header></header>
    <nav></nav>
    <main></main>
  </body>
</html>
```

We could have JavaScript code like the following to modify only the `main` element of the page and for example, show a login page:

```ts
const main = document.querySelector("main");

/**
 * This function simulates navigation to the login page.
 *
 */
function simulateNavigationToLogin() {
  fetch("/login-fragment.html")
    .then((response) => response.text())
    .then((html) => (main.innerHTML = html));
}
```

This code makes a request to the server to obtain the HTML fragment corresponding to the login page and inserts it into the DOM within the `main` element. This way, we can "navigate" to the login page without having to reload the entire page, since the header and sidebar menu remain intact and only the main content changes. This methodology is known as "AJAX" from the English acronym "Asynchronous JavaScript and XML".

AJAX consists of a series of techniques that allow making HTTP requests from the browser in order to load HTML fragments. This makes it possible to replace parts of the page content without having to reload it entirely. In the mentioned example, we observe how the `simulateNavigationToLogin` function makes a request to the server to obtain the HTML fragment pertinent to the login page and subsequently inserts it into the DOM within the `main` element.

Now, let's imagine our todo-list implemented through AJAX. So that to move between the task list and the task detail view it's not necessary to reload the page.

Assuming an authenticated user, the browser will request the initial page with the task list and the server will respond as usual. However, the difference is that a script with code will be included so that, every time the user clicks on a task:

- The application will be marked as "loading".
- A request will be sent to the server to obtain the details of the selected task.
- Once the server responds, if the request is successful, the `main` content will be replaced by the HTML response provided by the server. In this case, an HTML fragment with the details of the selected task.

Again, this solution presents significant advantages: it avoids reloading the reusable parts of the application (like the header and menu, among others) and provides immediate feedback to the user during application loading. However, challenges also arise, some of these are:

- Native browser functionalities, like the "back" button, are lost.
- The ability to recover the application state from a specific URL is eliminated. The "reload" button doesn't work correctly either.
- [Security problems related to AJAX and CORS](https://stackoverflow.com/questions/21854516/understanding-ajax-cors-and-security-considerations) arise.

Despite the challenges, AJAX dominated web development until the emergence and popularization of mobile phones and their applications. Simplifying, it can be said that, with AJAX, the client requests XML fragments (mainly HTML) from the server to complete or update DOM elements. However, entering the 2010s, that same server had to begin providing support for both iOS and Android applications. These applications use different systems to render the view, which poses a new scenario where sending HTML fragments is no longer viable. Hence the question arises: *How to adapt the server so that it can be efficiently reused in different applications?*

The solution was similar to the one proposed by the MVC pattern seen earlier. Instead of sending HTML fragments, the server is limited to exposing an API where only data is served in a format like JSON, delegating all visualization tasks to the clients. Suddenly, we went from a model where the client requested a page from the server for each URL, to a model where we only have one page that loads a large amount of JavaScript and subsequently this is responsible for requesting data from the server and representing it visually. Thus began the era of (**Single** **P**age **A**pplications).

## SPA

Single page applications are web applications that run on a single HTML document and that, through the use of JavaScript, are responsible for managing all aspects of the application, including routing, data persistence, and view.

Unlike MPAs, or AJAX applications, SPAs run associated with a single HTML page. This document contains all the code necessary for the application to function correctly, including JavaScript code, view, and styles. Therefore, when the user accesses the application, the browser has to download, process, and execute all the JavaScript code before the application can function correctly.

SPAs received an important boost with the appearance of AngularJS. For the first time, frontend developers had at their disposal a tool that precisely prescribes how to develop a SPA from start to finish. AngularJS provides answers to how to request data from the server, how to associate pages with URL fragments, and how to separate the data model from the view in an elegant way.

### AngularJS

#### Routing and navigation

It's important to remember that one of the fundamental problems of AJAX applications was the inability to properly coordinate the URL and the application state, which resulted in basic functions like the browser's "back" or "reload" buttons being rendered useless.

In the era of AngularJS (and other similar frameworks), a peculiarity of browsers was leveraged to achieve functional navigation: [URL fragments](https://en.wikipedia.org/wiki/URI_fragment)

URIs are composed of different parts, including the protocol, domain, path, and fragment.

```md
https://www.example.com/index.html#example-1
```

- **Protocol:** https
- **Domain:** www.example.com
- **Path:** /index.html
- **Fragment:** example-1

Officially, the fragment of a URI is a set of characters that *identifies a secondary resource of a primary resource*, the fragment is preceded by the hash symbol (#) and, in theory, should be the last element of the URI.

For example, in the URI `https://www.example.com/index.html#example-1`, `example-1` represents a secondary resource called "example 1" within the primary resource "index.html". Thanks to fragments, applications of that era could have a fully functional routing system, where the primary resource was always the index.html page and the secondary resource was each of the *"virtual pages"* of the application.

The routes had this form:

```md
todolist.com/#/
todolist.com/#/create
todolist.com/#/details/:id
```

The framework was responsible for overwriting the default behavior of links and forms to completely control navigation. This overwriting was relatively simple, and the framework's router "simply" had to take into account the URL fragment to load the corresponding page.

#### Data Model

AngularJS also consolidated an MVVM architecture for the frontend, where all data resided in "models", was represented in the view, and there was an intermediate layer that communicated them.

Among other things, this distinction allowed establishing the concept of [services](https://docs.angularjs.org/guide/services), which are small fragments of functionality whose responsibility lies in manipulating models (domain objects).

An attentive observer will have noticed that all these concepts are reinterpretations of the clean architectures mentioned previously in this text. This observation is essential, as it confirms that, despite technological progress and seemingly innovative new approaches, these fundamental concepts about architecture remain present in all of them in some way. For this reason, I considered it necessary for this book to have a solid theoretical foundation, which would allow deepening concepts that could be valuable even when React or Vue become memories of a bygone era.

One of these premises that remains constant, regardless of the chosen framework, is the segregation between the data model and the view. Let's see this with an example: The following HTML shows a list with 2 pending tasks and one completed task:

```html
<ul>
  <li class="todo-item">
    <input type="checkbox" checked="checked" />
    <span>Buy bread</span>
  </li>
  <li class="todo-item">
    <input type="checkbox" />
    <span>Buy milk</span>
  </li>
  <li class="todo-item">
    <input type="checkbox" />
    <span>Buy eggs</span>
  </li>
</ul>
```

Let's suppose the function to add a task is the following:

```ts
function addTodo(id: number, title: string, completed: boolean) {
  // First we create an LI element
  const todoItem = document.createElement("li");
  // We add the corresponding class
  todoItem.classList.add("todo-item");
  // We generate the content
  todoItem.innerHTML = `
    <input type="checkbox" ${todo.completed ? "checked" : ""} />
    <span>${todo.title}</span>
  `;
  // And we add it to the DOM
  document.querySelector("ul").appendChild(todoItem);
}
```

In these code fragments, the model and view are mixed together. This has a series of implications. For example, if we want to change the style and show a `table` instead of an unordered list `<ul>`, we would have to change all the code, including the logic for adding a new task.

Now let's see what would happen if we separate the data model from the view. The data model would be nothing more than an array of tasks:

```ts
const todos = [
  { id: 1, title: "Buy bread", completed: true },
  { id: 2, title: "Buy milk", completed: false },
  { id: 3, title: "Buy eggs", completed: false },
];
```

The function to add a task focuses exclusively on the data, and not on the view, so it would look like this:

```ts
function addTodo(id: number, title: string, completed: boolean) {
  todos.push({ id, title, completed });
}
```

What about the view? Well, thanks to applying a clean architecture, the model doesn't know anything about the view, so knowing the model we can create as many views as we want or make changes to it without having to touch the model.

For example, given an array of tasks, generate a table with the TODOs:

```ts
function renderTodosAsTable(todos: Todo[]) {
  const table = document.createElement("table");
  table.innerHTML = `
    <thead>
      <tr>
        <th>Id</th>
        <th>Title</th>
        <th>Completed</th>
      </tr>
    </thead>
    <tbody>
      ${todos
        .map(
          (todo) => `
        <tr>
          <td>${todo.id}</td>
          <td>${todo.title}</td>
          <td>${todo.completed ? "Yes" : "No"}</td>
        </tr>
      `
        )
        .join("")}
    </tbody>
  `;
  document.body.appendChild(table);
}
```

Or generate an unordered list:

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

This process, of given a model generate a view, is known as "rendering" and is one of the main responsibilities of modern frontend frameworks.

Although this approach has many advantages from the developer's point of view, it also presents some clear drawbacks, mainly related to performance.

When does the model change? How is the view updated? How are changes in the model detected? What part of the view should be updated?

Fortunately, it's an implementation detail of the framework, where I understand that almost all will implement variants on the observer or proxy patterns seen earlier.

#### Components and reactivity

This separation between view and data, combined with the approach that AngularJS advocated, popularized the use of so-called "components". AngularJS allowed creating custom HTML elements that received data as attributes and rendered the corresponding view.

In AngularJS we could create a <todo-list/> component as follows:

```html
<!-- todo-list.html -->
<ul ng-controller="TodoListController">
  <li ng-repeat="task in tasks">
    <input
      type="checkbox"
      ng-model="task.completed"
      ng-click="completeTask(task)"
    />
    <span ng-class="{completed: task.completed}"
      >{{task.name}}</span
    >
  </li>
</ul>
```

With its corresponding controller:

```ts
// todo-list.controller.ts
app.controller("TodoListController", function ($scope) {
  $scope.tasks = [
    { name: "Buy milk", completed: false },
    { name: "Walk the dog", completed: true },
  ];

  $scope.addTask = function () {
    $scope.tasks.push({
      name: $scope.newTask,
      completed: false,
    });
    $scope.newTask = "";
  };

  $scope.completeTask = function (task) {
    task.completed = !task.completed;
  };
});
```

Going into detail in AngularJS, the $scope acts as an abstraction layer between the view and the controller. When a controller is created in AngularJS, a new $scope object is automatically created that is associated with that controller. This $scope object acts as a data model for the view, that is, it's where the data that will be displayed in the view is stored.

For the view to know that it has to re-render, AngularJS uses [a process called "digest cycle"](https://docs.angularjs.org/guide/scope#scope-life-cycle). The digest cycle is a loop that runs continuously in the background to detect changes in the $scope and update the view accordingly. Every time a change occurs in the $scope (for example, when the user clicks a button), AngularJS executes a digest cycle to verify if there are additional changes in the $scope that should be reflected in the view.

During the digest cycle, AngularJS compares the current values of the $scope with the previous values and determines if changes have occurred. If any change is detected, AngularJS automatically updates the view to reflect the new data. This way, AngularJS keeps the view and model synchronized at all times.

The key here is that this entire process is transparent to the developer. The developer simply has to define the data model and its functioning, and how the view should be displayed given some data. This "reactivity" is one of the fundamental ideas of modern frontend frameworks, obviously including React.

In its simplest variant, components don't have any type of internal state and their view depends exclusively on the data they receive as attributes. For example, a `<hello-world>` component that receives a name as an attribute would look like this:

```html
<!-- hello-world.html -->
<h1>Hello {{name}}</h1>
```

The controller gets the name from the attributes and exposes it in the $scope so the view can use it.

```ts
// hello-world.controller.ts
app.controller("HelloWorldController", function ($scope, $attrs) {
  $scope.name = $attrs.name;
});
```

#### Data persistence

Once we have a data model, a view, and an automatic connection between both, we have left to solve the problem of data persistence. How can we retrieve and save the data that users generate?

As we have said, traditionally this data will be stored in a database and to access that database an API exposed on a server will be used.

AngularJS also prescribed a solution to this problem. AngularJS allowed generating services that [encapsulated the API access logic](https://docs.angularjs.org/api/ng/service/$http) and that could be injected into controllers so they could access data transparently.

For example, we could have a `todo-service` that was responsible for managing tasks and that exposed CRUD (create, read, update, delete) operations so controllers could use them.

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

These ideas evolved into the current repository pattern that we'll see in later chapters.

#### Conclusion

AngularJS laid the foundations for web development with SPAs and defined architectures and patterns that remain current today.

However, AngularJS had quite serious performance problems, which combined with the appearance of new frameworks, gradually made AngularJS lose popularity in favor of alternatives like React.

### React

React was born as "a component library" intended for user interface development. Its main objective is to simplify the creation of complex user interfaces through the composition of reusable components.

However, an important problem arises: **React is not a framework**. Unlike Vue or Angular, it doesn't define how to handle routing, how to manage persistence, or, of course, how to structure the application code.

This situation has generated some chaos. In the most recent version of React's documentation, [using some framework is expressly recommended](https://react.dev/learn/start-a-new-react-project#production-grade-react-frameworks). Although these frameworks are more prescriptive about how to structure code, their documentation is still quite flexible on fundamental software architecture topics. And it's precisely at this point where this text seeks to shed some light.

## HSPA / PESPA

One of the main challenges presented by Single Page Applications (SPA) lies in the necessary steps before the initial rendering process can be performed:

- Download the SPA's JavaScript.
- Interpret this JavaScript.
- Download the required resources, such as the task list (TODOS).
- Finally, perform the view rendering.

This problem has gotten worse over time, because as developers add more and more lines of code to their applications, the size of JavaScript files increases, which translates to greater download and processing time.

In response to this problem, a series of techniques known as "hydration" have been developed. Hydration consists of pre-rendering the application on the server and then sending the resulting HTML to the client. This way, the client doesn't need to wait for the JavaScript to download and execute to visualize the application, but can do so immediately.

With a server-hydrated SPA (HSPA), the client receives initial HTML that contains the result of rendering the application on the server so that the user can visualize it immediately while the JavaScript downloads and executes in the background. Once the SPA has loaded, it connects with the initial HTML and continues with the application execution normally as if it were a SPA.

Although this solution seems simple, it presents some quite important drawbacks. To begin with, as a team we go from having a purely frontend application, to having a hybrid application where part of the logic resides on the server. Needing a server means, on one hand, adapting the application code itself so it can run on the server and, on the other hand, having to maintain a server in production.

Maintaining a server in production is not a simple task and it's precisely for this reason that frameworks like [Remix](https://remix.run/) or [Next](https://nextjs.org/) have gained popularity, since the companies that promote them offer relatively simple hosting solutions that already include the server.

Personally, I'm a bit reluctant to this type of solution. On one hand, because I think as developers we have to be cautious with the [vendor lock-in](https://en.wikipedia.org/wiki/Vendor_lock-in) that using a third-party hosting solution entails. And on the other hand, because many times the complexity that these solutions add doesn't compensate for the advantages they offer.

Server-hydrated SPAs (HSPA) require a server to function, which implies that the development team must have backend knowledge to make the application capable of running on the server in a Node.js environment. Additionally, the team must be able to maintain a server in production with all the implications this entails.

Since it cannot be considered frontend programming and only provides an advantage in applications where initial load time is a critical requirement, we will not delve into this type of architecture.