# Patterns

Design patterns are solutions to common problems that arise in software development. They are described as a set of solutions to design problems that have been tested and are known to work. Design patterns can be used to improve software quality, making it easier to understand, easier to maintain, and easier to scale. Design patterns are simply a catalog of proven solutions to common problems. They are not a magic solution that can be applied to any problem and they aim to:

- Provide programmers with tools to face known problems.
- Prevent programmers from having to reinvent the wheel every time they face a problem that has already been solved.
- Establish a common language among programmers so they can communicate more efficiently.
- Standardize software design as much as possible.
- Facilitate the learning of new programmers.

In 1994, a group of 4 authors known in English as the *gang of four* (GoF) published a book titled [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612) in which they described the original 23 design patterns. However, over time, new patterns have been proposed in other books and contexts, adapted to more specific needs. For example, the *Repository* pattern comes from Eric Evans' book [Domain-Driven Design](https://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215). These additional patterns enrich the repertoire available to developers and adapt to different contexts and software domains.

Initially, I thought about dedicating part of this book to commenting on all these patterns; however, there is so much quality information on the internet that I don't think it's worth repeating it here.

Websites like [refactoring.guru](https://refactoring.guru/design-patterns) or [sourcemaking](https://sourcemaking.com/design_patterns) are a source of free, quality information about different design patterns, so in this text we will limit ourselves to some patterns that are relevant in the context of web development.

## Observer Pattern

Of all the classic patterns mentioned above, the observer pattern is one worth stopping on. On one hand, because making the user interface *(UI)* react correctly to changes is [one of the historical problems of frontend development](https://www.builder.io/blog/history-of-reactivity), and on the other hand, because it perfectly illustrates the application of the design principles seen earlier.

To discuss this pattern, we will use the typical example of a task list. An application that allows you to view and add tasks to a task list.

Simplifying, we can imagine that we have a `tasks` variable that contains an array of strings that will somehow be displayed in the graphical interface. Additionally, if we add an element to the array, the graphical interface should automatically update by *reacting* to these changes.

```ts
// DATA
const tasks = ["buy milk", "buy bread", "buy eggs"];
```

```html
<!-- VIEW -->
<ul>
  <li>buy milk</li>
  <li>buy bread</li>
  <li>buy eggs</li>
</ul>
```

One of the challenges of frontend development is connecting data with the graphical interface. How can we make the graphical interface automatically update when the data changes? In this specific case, how could we make the task list automatically update when we add an element to the array?

The observer pattern is a behavioral pattern that provides an elegant solution to this problem. The fundamental objective of the observer pattern is to define a dependency between objects so that when one object changes its state, all objects that depend on it are notified and update their state automatically.

The observer pattern defines two entities, the `subjects` and the `observers`. Subjects are objects that change their state, and observers are objects that depend on subjects and must be notified when the subjects' state changes. This interaction is sometimes known as `publish-subscribe` or pubsub.

Implementing an observer pattern is not a trivial task and we have to ask ourselves many questions beforehand. Let's continue with the previous example without using any type of framework. Suppose the following HTML:

```html
<h1>Todo list</h1>

<ul id="tasks">
  <li>buy milk</li>
  <li>buy bread</li>
  <li>buy eggs</li>
</ul>
```

A primitive way to synchronize the state of the task list (view) with the task array (data) would be to create an `addTask` function that every time it executes, adds an element to the array and re-renders the task list. For example:

```ts
const tasks = ["buy milk", "buy bread", "buy eggs"];

/**
 * addTask adds a task to the list and re-renders
 * the task list.
 */
function addTask(name: string) {
  tasks.push(name);
  renderTasks();
}

/**
 * Renders the task list.
 * For simplicity, this function 
 * clears the list and recreates it from scratch.
 */
function renderTasks() {
  const ul = document.getElementById("tasks");
  
  ul.innerHTML = "";
  
  tasks.forEach((task) => {
    const li = document.createElement("li");
    li.innerText = task;
    ul.appendChild(li);
  });
}
```

However, this approach has several problems: if someone updates the task list directly in the array, the graphical interface will not be updated. (the only way is by calling `addTask`) Additionally, if we want to add more functionality, such as a counter that shows the number of tasks, we will have to modify the `addTask` function so that it updates the counter.

```html
<h1>Todo list</h1>

<ul id="tasks">
  <li>buy milk</li>
  <li>buy bread</li>
  <li>buy eggs</li>
</ul>
<!-- We add a task counter -->
<p id="counter">There are 3 tasks</p>
```

To solve the first problem, we could encapsulate the array object in some way that prevents the array from being modified directly. For example, we could create a `Tasks` class that has an `add` method that adds a task to the array and calls the `renderTasks` and `renderCounter` functions. The `renderCounter` function is responsible for updating the counter. It simply accesses the length of the task array and displays it in the DOM:

```ts
function renderCounter() {
  const counter = document.getElementById("counter");
  counter.innerText = `There are ${this.tasks.length} tasks`;
}
```

The `Tasks` class encapsulates the task array and exposes an `add` function that is responsible for adding a task to the array and calling the `renderTasks` and `renderCounter` functions. It also exposes a `length` property that returns the length of the task array:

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

The problem now is that the `add` method of the `tasks` class is coupled to the graphical interface so that for each new functionality we want to add to the UI, we would have to modify the `tasks` class to call the new functions. This is a clear violation of the Open/Closed principle seen earlier, since we can rarely add new functionalities without modifying existing code.

In an ideal world, we want the `Tasks` class to have a single responsibility: *maintaining an updated task list* and we want the code to be decoupled from the graphical interface and from any functionality derived from changes in the list.

The observer pattern allows us to solve this problem elegantly, decoupling subjects from observers and preserving the Open/Closed principle. On one hand, we will define an `IObserver` interface that defines a `notify` function that will be called every time the subject changes its state. On the other hand, we will define an `ISubject` interface that defines a `register` function that is responsible for adding an observer to the list of observers. This way, every time the subject changes its state, it will automatically call the `notify` function of all registered observers.

```ts
interface IObserver {
  notify(tasks: Array<string>): void;
}

interface ISubject {
  register(observer: IObserver): void;
}
```

The `Tasks` class implements the `ISubject` interface. This means it will expose a `register` function that will be responsible for registering an observer to a list of observers. Every time a task is added using the method, the `notify` function of all registered observers will be called. This allows us to completely decouple the tasks class from its observers: the tasks class only knows that it will have a list of "observers" that have a notify method and knows that it must notify them when something happens, but **it does not know the concrete implementation of these observers**. We could have an observer that renders the task list, another that renders a task counter, or even one that emails the task list. Any of these behaviors is possible without needing to change the code of the `Tasks` class. Therefore, we say it is open to extension, new functionalities can be added, but closed to modification, that is, it is not necessary to modify existing code.

```ts
class Tasks implements ISubject {
  private tasks: string[] = [];
  private observers: IObserver[] = [];

  add(name: string) {
    /**
     * A task is added to the list.
     */
    this.tasks.push(name);
    /**
     * Every time a task is added, the notify function of
     * each observer is called.
     */
    this.observers.forEach((observer) => {
      observer.notify(this.tasks);
    });
  }
  /**
   * A register function is exposed to register observers.
   */
  register(value: IObserver) {
    this.observers.push(value);
  }
}
```

On the other hand, we will have our observers, which will implement the concrete behaviors we want to occur when a task is added.

For example, we could have a `TasksUI` class that implements the `IObserver` interface. This means it will have a `notify` function that will execute every time a subject requires it. In this case, the `notify` function simply calls the `render` function that is responsible for rendering the task list.

```ts
/**
 *
 * This component implements the Observer interface. 
 */
class TasksUI implements IObserver {
  /**
   * When a TasksUI instance is created, it automatically registers
   */
  constructor(private tasks: Tasks) {
    this.tasks.register(this);
  }

  /**
   * When a task is added, this function is called
   */
  notify(tasks: Array<string>) {
    this.render(tasks);
  }

  /**
   * Renders the task list.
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

If we now want to add a counter, we simply have to add a new `CounterUI` observer that works similarly:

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
    counter.innerText = `There are ${tasks.length} tasks`;
  }
}
```

Or we could even have an observer that sends an email every time a task is added:

```ts
class EmailNotifier implements IObserver {
  constructor(private tasks: Tasks) {
    this.tasks.register(this);
  }

  notify(tasks: Array<string>) {
    this.sendEmail(this.tasks);
  }

  sendEmail(tasks: Array<string>) {
    // ... email sending implementation
  }
}
```

The way to connect everything would be something like this:

```ts
// We create a Tasks instance to store our data.
const tasks = new Tasks();
/**
 * We create a TasksUI instance 
 * connected to the Tasks instance
 */
const tasksUI = new TasksUI(tasks);
/**
 * We create a CounterUI instance 
 * connected to the Tasks instance
 */
const counterUI = new CounterUI(tasks);
/**
 * We create an EmailNotifier instance 
 * connected to the Tasks instance
 */
const emailNotifier = new EmailNotifier(tasks);
```

This way, we have decoupled the task list code `Tasks` from the concrete behaviors we want to occur when a task is added.

This code is quite verbose and repetitive, and creating observers and connecting them to subjects is a task that is constantly repeated in web development. For this reason, most modern web development frameworks implement this pattern transparently for the developer. For example, React magically connects components with state using the `useState` hook. This function returns an array with two elements: the state and a function that handles updating the state. Every time the `setTasks` function is executed, React notifies the components that depend on the state and re-renders them automatically.

```tsx
function TaskListReact() {
  /**
   * The useState hook magically connects the TaskListReact component with the
   * state (tasks) so that every time the state is modified
   * using the setTasks function, the component re-renders.
   */
  const [tasks, setTasks] = useState([
    "buy milk",
    "buy bread",
    "buy eggs",
  ]);

  return (
    <div>
      <h1> Todo list </h1>
      <ul>
        {tasks.map((task) => (
          <li key={task}>{task}</li>
        ))}
      </ul>
      <p> There are {tasks.length} tasks </p>
    </div>
  );
}
```

Other frameworks like [Vue follow a different approach to achieve reactivity](https://vuejs.org/guide/extras/reactivity-in-depth.html#how-reactivity-works-in-vue). In Vue's specific case, a [pattern called Proxy](https://refactoring.guru/design-patterns/proxy) is implemented that is responsible for notifying components that depend on the state when it changes.

## MVC & MVVM

A circumstance we take for granted when developing web applications is that data should be decoupled from the graphical interface. However, why is this so? Why can't we simply write code that updates the DOM directly and have data and view centralized in the same place? Let's return to the task list example:

```html
<h1>Todo list</h1>
<ul id="tasks">
  <li class="task">buy milk</li>
  <li class="task">buy bread</li>
  <li class="task">buy eggs</li>
</ul>
<p id="counter">There are 3 tasks</p>
```

In this example, we will use only TypeScript (without frameworks) and we will store the data directly in the DOM instead of having a `tasks` variable. With these requirements, let's imagine the `addTask` function that would be responsible for adding a task to the DOM and updating the counter:

```ts
function addTask(task: string) {
  // We get the ul element from the DOM
  const ul = document.getElementById("tasks");
  // We create an li element
  const li = document.createElement("li");
  // We add the task text to it
  li.innerText = task;
  // We add the task class to the li element
  li.classList.add("task");
  // We add the li element to the ul element
  ul.appendChild(li);
  // We get the counter element from the DOM
  const counter = document.getElementById("counter");
  // We get the length of the task list /!\
  const taskLength = ul.children.length;
  // We update the counter
  counter.innerText = `There are ${taskLength} tasks`;
}
```

From this code, we will focus on the last two instructions: to update the counter, instead of getting the number of tasks from a JavaScript array, we simply count the number of `li` elements inside the `ul` element. That is, we are using the DOM as a data source. This might be clearer if we add an `isCompleted` attribute to each task indicating whether the task is completed or not. With the traditional approach where the tasks object is separated from the graphical interface, the `tasks` array could be something like this:

```ts
const tasks = [
  { name: "buy milk", isCompleted: false },
  { name: "buy bread", isCompleted: false },
  { name: "buy eggs", isCompleted: true },
];
```

This object is a pure JavaScript array that knows nothing about the graphical interface. Therefore, we need a function that is responsible for transforming this object into valid HTML:

```ts
// This is where the data lives.
const tasks = [];

/**
 * The addTask function receives a task and is responsible for adding it to the model
 * and re-rendering the view.
 */
function addTask(task: { name: string; isCompleted: boolean }) {
  // Add a task to the task array
  tasks.push(task);
  // for simplicity we call the render function
  render(tasks);
}

/**
 * The render function is responsible for rendering the view from the given data.
 */
function render(tasks: Array<{ name: string; isCompleted: boolean }>) {
  const ul = document.getElementById("tasks");
  ul.innerHTML = "";
  // For each task in the model, we create an li element and add it to the DOM
  tasks.forEach((task) => {
    const li = document.createElement("li");
    li.innerText = task.name;
    li.classList.add("task");
    if (task.isCompleted) {
      li.classList.add("task--completed");
    }
    ul.appendChild(li);
  });
  // Finally we update the counter
  const counter = document.getElementById("counter");
  // The data source is the model
  counter.innerText = `There are ${tasks.length} tasks`;
}
```

For example, this `render` function that receives an array of tasks (model) as a parameter would generate the corresponding HTML (view):

```html
<ul id="tasks">
  <li class="task">buy milk</li>
  <li class="task">buy bread</li>
  <li class="task task--completed">buy eggs</li>
</ul>
<p id="counter">There are 3 tasks</p>
```

Now let's see the same code but using the DOM as a data source:

```ts
// We have no model.

/**
 * The addTask function itself is responsible for adding the task directly to the DOM.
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
  counter.innerText = `There are ${ul.children.length} tasks`;
}
```

This approach works and might even be optimal from a performance standpoint; however, although it may initially seem simpler, experience accumulated during the [jQuery](https://en.wikipedia.org/wiki/JQuery) era seems to indicate that mixing view and data in the long run becomes tremendously difficult to maintain code.

What would happen if we wanted to add a counter of completed tasks?

If we have data and view separated, we would simply have to add a function that counts the number of completed tasks and updates the counter:

```ts
function countCompletedTasks(tasks: Array<{ name: string; isCompleted: boolean }>) {
  return tasks.filter((task) => task.isCompleted).length;
}
```

In the version where data lives in the DOM, this function is more complicated, as it has to access DOM elements and count the number of elements that have the `task--completed` class:

```ts
function countCompletedTasks() {
  const ul = document.getElementById("tasks");
  const completedTasks = ul.querySelectorAll(".task--completed");
  return completedTasks.length;
}
```

Although in this specific example the difference seems small, in more complex applications, the impact of not having a clear separation between responsibilities can be enormous. For something as simple as counting how many tasks have been completed, we are mixing the code that handles presentation (the view) and the details of how HTML elements are structured (with their CSS classes) with the logic that should manage the application state.

Imagine you need to add a button to delete a task. You would have to write the code that deletes the element from the DOM, in addition to manually updating the completed tasks counter. Then, if you decide to add another button that deletes several tasks at once, you would have to remember to write all the code that updates the counter again. Each new functionality would make the code harder to maintain and reason about, because everything would be scattered and there would be no centralized place (a "source of truth") where you can see how the application data should be managed.

To solve these problems, the software industry adopted the **MVC** (Model-View-Controller) design pattern, which has practically become a standard in many web applications. MVC divides an application into three main components:

- **Model**: Responsible for data and business logic.
- **View**: Responsible for presenting that data to the user.
- **Controller**: Acts as an intermediary between the view and the model, processing user input and updating both the model and the view.

This allows each part to have a clear responsibility. For example, if you want to add a button to delete a task, the controller is responsible for receiving the click event, updating the model (removing the task), and then notifying the view to update automatically. This way, the logic for counting completed tasks is in the model, and you don't have to duplicate code every time you add a new button or functionality.

A concrete example of how this solves problems: If you previously had to write repetitive code to update the counter in various places in the application, now you would only have to update the task model in one place. The view would automatically adjust according to changes in the model. This makes the code easier to maintain, understand, and extend.

Modern frameworks like [Angular](https://docs.angularjs.org/api/ng/directive/ngController#overview), [Vue](https://012.vuejs.org/guide/#Introduction), or React use **variations** of MVC like [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel).

The main difference between **MVC (Model-View-Controller)** and **MVVM (Model-View-ViewModel)** is in how responsibilities are handled between components, especially in the relationship between the view and the model.

### **MVC (Model-View-Controller)**

- **Model:** Represents data and business logic. It manages data access, business rules, and can emit events when data changes.
- **View:** The part of the application that displays data to the user. It is generally responsible for the graphical interface and is "linked" to the model to display data.
- **Controller:** Acts as an intermediary between the view and the model. It responds to user interactions, updates the model, and decides which part of the view to display.

**In MVC**, the controller has a key role. It handles user input (like clicks or keyboard), updates the model, and then selects the correct view that should be updated. That is, there is a flow where the controller does the work of coordinating between the view and the model.

### **MVVM (Model-View-ViewModel)**

- **Model:** Same as in MVC, represents data and business logic.
- **View:** Same as in MVC, it's the user interface. However, in MVVM, the view doesn't communicate directly with the model, but interacts with the ViewModel.
- **ViewModel (VM):** It's an intermediary between the model and the view. The ViewModel contains presentation logic (how model data should be transformed or displayed in the view). It also exposes model data in a format suitable for the view. In MVVM, the view is "bound" directly to the ViewModel, which means that when data in the ViewModel changes, the view updates automatically.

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
      <p>There are {tasks.length} tasks</p>
      <button onClick={handleTaskAddClick}>Add task</button>
    </div>
  );
}
```

In this React example, we can consider the `useTodoList` hook as the VM and the `useState` hook as the model that will be responsible for exposing model data to the view and notifying the model when some event occurs in the view as a result of user interaction.

```ts
export function useTodoList() {
  /**
   * In this case, the model is simply a React state.
   * It could be data obtained from the server.
   */
  const [tasks, setTasks] = useState([]);

  /**
   * Could expose a handler to add tasks.
   */
  function handleTaskAddClick() {
    setTasks([...tasks, {name: 'new task'}]);
  }

  /**
   * The viewModel exposes model data to the view
   */
  return {
    tasks,
    handleTaskAddClick,
  };
}
```

The VM also offers functions that are responsible for updating the model when the view emits events as a result of user interaction. In this case, the `handleTaskAddClick` function is responsible for adding a task to the model when the user adds a task. *(Note: in the example, all this part is omitted for simplicity)*

## Repository Pattern

The [Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html) is a structural design pattern used in programming to abstract **the logic that handles data access from the rest of the application**. In the context of frontend architecture, this pattern is a small layer that acts as an intermediary between the application logic and communication with the server.

### Main Objectives:

1. **Data Source Abstraction**: Encapsulates data access logic, separating it from the frontend application's business logic.
2. **Decoupling**: Reduces direct dependency of the frontend on the specific data source (like server APIs), facilitating maintainability and scalability.
3. **Consistency**: Provides a centralized mechanism for handling data operations, ensuring a consistent way of accessing and manipulating data.

Ultimately, the repository pattern comes down to exposing a series of functions to perform operations on data. Generally, these functions will be grouped in a file named after the resource `<resource-name>.repository.ts` within a `repositories` folder.

Let's imagine we have a TypeScript application to manage a task list on the server. Our domain object in the application is the `ITodo` task that will have the following fields:

```ts
interface ITodo {
  id: string;
  title: string;
  description: string;
  completedAt: Date;
}
```

Our repository will be a TypeScript file `todo.repository.ts` with a series of functions that allow operations with todos, for example:

```ts
// todo.repository.ts

interface IListArgs {
  from?: Date;
  completedTo?: Date;
}

export function list(args: IListArgs): Promise<Array<ITodo>> {
  // Concrete implementation
}

export function markAsCompleted(id: string): Promise<void> {
  // Concrete implementation
}

export function create(args: ITodo): Promise<ITodo> {
  // ...
}

export default { list, markAsCompleted, create }
```

In the example, we see two operations: `list` that allows obtaining a list of tasks given a search criteria and `markAsCompleted` that allows marking a task as completed given its `id`.

This way, communication with the server will be abstracted in our application and it only has to know the repository interface formed by the names, arguments, and return values of the methods. But it doesn't have to know the server implementation details, which could be a REST API, GraphQL, or change field names.

Generally, it's a good idea to have a [default export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export) that groups all functions in a single namespace. This is good for two reasons: readability and *testability*.

Regarding readability, I find this simpler:

```ts
import todoRepository from '@/repositories/todo.repository.ts';
import userRepository from '@/repositories/user.repository.ts';

const todos = await todoRepository.list();
const users = await userRepository.list();
```

Than this:

```ts
import { listTodos } from '@/repositories/todo.repository.ts';
// The function name doesn't clearly indicate the resource.
import { list } from '@/repositories/user.repository.ts';

const todos = await listTodos();
const users = await list(); 
```

Additionally, it's much easier to [add test doubles in the default namespace](https://vitest.dev/api/vi.html#vi-spyon) than in [independently exported functions](https://vitest.dev/api/vi.html#vi-mock).

```ts
import todoRepository from '@/repositories/todo.repository.ts';

/**
 * In a test environment, we can make the repository
 * return controlled data in a simple way.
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

## Singleton Pattern

The Singleton Pattern is a fundamental concept in the software development world, especially widespread in object-oriented programming. Its central idea is quite simple: ensure that a class has only one unique instance and provide a global access point to that instance. In essence, it's like having an exclusive resource that everyone in an application can share, but that is not duplicated or created again.

Why is this important? Imagine you're building a complex system, like a large website or application. In this system, there are certain components, like a global configuration, a database connection, or a log handler, that you really only need to create once. Having multiple instances of these components could be unnecessary. This is where the Singleton becomes valuable: it guarantees that only one instance of a component exists, accessible from anywhere in the application.

The Singleton achieves this by controlling the object creation process. Instead of allowing client code to generate new instances every time it needs them, the Singleton restricts object creation to a single occasion. This is typically done through a special function within the class that returns the unique instance. If the instance doesn't exist, the function creates it; if it already exists, it simply returns it. This way, regardless of how many times the resource is requested, you always receive the same instance.

Although the Singleton Pattern has its roots in object-oriented languages, like Java or C++, its application in TypeScript, a more modern language adapted to web programming paradigms, presents notable simplicity. TypeScript, being a superset of JavaScript, offers a different and more flexible approach to implementing design patterns, including the Singleton.

In traditional object-oriented languages, implementing the Singleton Pattern involves creating a class with a private constructor and a static method that handles the creation and access to the unique instance of the class. This approach ensures that multiple instances cannot be created, maintaining centralized control over access to the unique instance.

However, in TypeScript, the Singleton concept is simplified due to how the language handles modules. Each file in TypeScript is treated as a module and is evaluated only once, which means that any variable or instance exported from a module is, by default, a unique instance. This characteristic of TypeScript's module system reduces the need for the traditional class structure to implement a Singleton.

A typical example where having a unique instance is a good idea is in an API client. In many frontend applications, it's common to make calls to the server reusing a series of headers for authentication, content type:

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

Instead of having to add all headers in each request (and especially the authentication header), it seems like a good idea to have a `client` object where we somehow store all this data so we don't have to rewrite it every time:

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

This way, in our application we simply have to import the client, initialize it with the necessary data:

```ts
initClient('dummy_token');
```
and then use it:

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

This way, `client` abstracts all repositories from the logic related to headers or authentication. In fact, if the token expires, we simply have to handle its renewal in a single place and since it's a single instance, all repositories will be updated.

## CQRS Pattern

**CQRS** (Command Query Responsibility Segregation) is a pattern that proposes separating models that manage read and write operations in an application. This concept, introduced by Greg Young and popularized by authors like [Martin Fowler](https://martinfowler.com/bliki/CQRS.html), suggests that it's more efficient to use a different model for updating information (commands) than for reading it (queries).
Although this can add complexity, in certain cases this separation can simplify development and improve scalability.

Instead of treating read and write operations as if they were the same, **CQRS proposes creating two separate models**:

- **The command model**, which handles update operations or mutations.
- **The query model**, which is used to retrieve data and display it in the interface.

### CQRS in the Context of React with Tanstack Query

A library called [Tanstack Query](https://tanstack.com/query/latest) has gained a lot of popularity recently and has an important similarity to the CQRS pattern.

Tanstack Query proposes two types of operations:

- **Queries**: Used to obtain and display data. These are read-only and can be configured to be reactive, that is, the view automatically updates when data changes.
- **Mutations**: Used to make changes to data. Through `useMutation`, you can define specific functions to update, create, or delete information, keeping mutation logic clearly separated from query logic.

By implementing CQRS with Tanstack Query, you're leveraging a model in which read and write operations are clearly segregated, which follows the CQRS pattern.

### Example: Task Application with CQRS using Tanstack Query

Let's imagine a task application where users can mark tasks as completed or delete them. This is where Tanstack Query shines by allowing us to handle these responsibilities separately:

**Queries:**
  
We use `useQuery` to get all tasks and display them in the interface:
   
```jsx
const { data: tasks } = useQuery({ queryKey: 'tasks', queryFn: fetchTasks });


return tasks.map(task => (
  <div key={task.id}>
    <span>{task.title}</span>
    <button onClick={() => completeTask(task.id)}>Complete</button>
  </div>
));
```

**Commands (Mutations):**
   
When the user marks a task as completed, we use `useMutation` to perform the corresponding mutation:

```jsx
const mutation = useMutation(completeTask, {
  onSuccess: () => {
    queryClient.invalidateQueries({
    queryKey: ['tasks']
  }); // Refreshes the task list.
  }
});

const completeTask = (taskId) => {
  mutation.mutate(taskId);
};
```

In this case, the **command** is the mutation that handles updating the task state (completed or deleted), and the **query** handles displaying the updated tasks in the interface, clearly decoupling both operations.
Additionally, as we will see in later chapters, Tanstack Query when used well has a series of significant advantages to consider when designing an app.

## Conclusions

In this chapter, we have seen a definition of "design pattern" and have linked to various websites that explain classic patterns. 
Although it could be interesting to talk about more patterns in this text, we have limited ourselves to studying the patterns that are most relevant in the frontend context: 
The observer pattern, MVC and its MVVM variation, the repository pattern, the singleton pattern, and the CQRS pattern.

In later chapters, we will dedicate some time to explaining how to use these patterns effectively in a modern web application.

Finally, I invite the reader to [deepen their understanding of design patterns](https://www.oreilly.com/library/view/head-first-design/9781492077992/) but warn that when you have a new hammer, all problems seem like nails. 
Design patterns are just another tool and **should only be used when necessary and not just for the sake of using them.**