# State Management

State management is one of the most significant challenges faced by frontend developers. The lack of clear guidelines in this aspect can cause a project to fail and generate frustration and demotivation among those working on it, as each small task can become a major problem.

Among the most common consequences of poor state management are deficient user experience, problems maintaining code, and poor application performance.

In this chapter, we will begin by analyzing the concept of state from a theoretical perspective and then apply it practically. We will examine the different places where we can represent state in a web application and explore how to communicate state changes to the various user interface components.

## What is State?

In the context of a web application, state can be defined as *the values of a set of variables at a specific instant.* These values represent the exact situation in which an application finds itself at a specific moment.

From a purely theoretical point of view, we could consider that all these variables are nothing more than binary values stored in computers and, since these binary values are difficult to interpret and generate by people, so-called *human-machine interfaces* emerge to facilitate this interaction.

For example, the money in a bank account would be a valid variable within the state of a banking application. It's likely that the value of a customer's balance ends up stored in binary format in the bank's database. When a person wants to know their balance, they don't access that value directly; instead, they can do so through various interfaces. They can call the bank by phone, use a voice assistant connected to their account, request that they send them a fax, or check the balance on the bank's website. In all these cases, these interfaces fulfill a similar function: transforming that binary value that represents the balance into information interpretable by the user.

We can, based on all the above, say that one of the frontend's functions is to act as intermediary and translator. The frontend performs the magical function of transforming a set of variable values `v_{1}, v_{2}...v_{n}` or state, `S` into a web with which the user can interact in a simple way `UI`

```
f(S) = UI
```

```
f(v_{1},v_{2}...v_{n}) = UI
```

Or expressed in formal language:

> The frontend has a function `f` that takes a state `S` as an argument, composed of a set of values `v_{1},v_{2}...v_{n}` and returns an interface `UI` with which the user can interact.

A next step in this reflection is to ask: What are the values of those variables and where do they come from? How are they generated? How are they modified? How are they stored and how are they retrieved?

Putting a concrete example, in a banking application, the available balance will be a number that is obtained asynchronously from the backend. The browser language will be another value that is automatically injected. The mouse position, the element with focus, if a menu is visible or hidden, the URL where the user is located... All these values are part of the application state and all of them can change at any time, causing the user interface to update.

One of the tasks of software architecture is to understand how to correctly represent an application's state and how to save it in a way that the resulting software is simple to maintain.

## Types of State Variables

In the previous section, we have defined an application's state as the set of values of a set of variables at a specific instant. Now we will delve deeper into this concept and classify state variables into two large groups: static values and dynamic values.

Static values are called this because they don't change during program execution and it's necessary to publish a new version of the software to modify them. On the other hand, dynamic values are those that change during program execution and can be modified by the user or by the program itself at any time.

### Static Values

First, we have static values or "hard-coded" values. These values are not variables in the traditional sense of the word, since they don't change during program execution. However, they should be considered as part of the state according to the previous definition. Within the *"hard-coded"* or static values, we distinguish two categories: **Domain constants** and **code**.

```ts
const BASE_URL = process.env.BASE_URL || "https://api.example.com";

const MAXIMUM_ITEMS_PER_PAGE: number = 20;


function hello1(name: string): string {
  return `<h1>Hello ${name}!<h1>`;
}

function hello2(name: string): string {
  return `<h1>Welcome, ${name}!<h1>`;
}
```

#### Domain Constants

Domain constants are a type of variable that maintain constant values during program execution and can only be modified by the programmer.

An example could be the URL of a REST API or the maximum number of elements desired to be requested in requests. These variables are part of the state `S` because changes in their values can end up producing a different user interface `UI`. For example, if the `BASE_URL` points to the development server, the application, as expected, will show completely different data than it would if the `BASE_URL` points to the production server.

#### Source Code

Although it may seem counterintuitive, an application's own code can be seen as another *variable* within the state `S` since changes in this variable will produce changes in the user interface. Suppose an example, we have a program whose only functionality is to greet the user. For this, a `Hello` component is written that receives a name and returns a greeting:

```ts
function hello1(name: string): string {
  return `<h1>Hello ${name}!<h1>`;
}

function hello2(name: string): string {
  return `<h1>Welcome, ${name}!<h1>`;
}
```

As we can see, in both components the greeting is different. In the first case, the word "Hello" is used and in the second case, the word "Welcome" is used. If the programmer wants to change the greeting, they will have to modify the application's source code.

### Dynamic Values

In addition to static or *hard-coded* values, we identify dynamic variables, whose value is known exclusively at runtime and doesn't depend directly on the programmer. Within this group we can distinguish: System variables, server variables, and user variables.

#### System Variables

They include all those *values that depend on the system on which the program is executed*. For example, language, date and time, browser and operating system version, or screen size. Within this group, we also include all those variables present in the browser such as `cookies` or `localStorage`

#### Server Variables

Refers to all values that are stored on external servers and are dynamically transferred to the client using technologies such as REST APIs, GraphQL, RPC, WebSockets, or Server-Sent Events.

#### User Variables

Are the values that the user enters into the application, such as text in forms, selection options, interactions with user interface elements, or even the mouse pointer position.

## Why Analyze State?

At this point, the reader is probably wondering where this very theoretical section is leading us.

As mentioned, the frontend's task is to transform a state into a user interface `UI`. Therefore, verifying a frontend's behavior is as "simple" as checking that, given a state `S` formed by a set of variables `{v1,v2,v3...vn}`, the result `UI` is as expected.

```
frontend(app, state) = UI
```

The programmer's task is to modify a small part of this state so that the final result is as expected. If we think about it, every program, every dynamic state, and every graphical interface can be represented, and in fact are represented as integers. All of them will be stored in the computer's memory at some point, and therefore, all of them can be represented with an arbitrary set of ones and zeros, and therefore, with a number.

Knowing this, we could say that one of the programmer's tasks is to find the value of `app` that given any concrete set of values `S` generates the appropriate user interface `UI`:

```
f(app, S) = UI
```

To demonstrate that the software is correct and works perfectly in all cases, we could apply brute force and check that for each possible state S, the obtained interface is as expected. The problem is that the number of possible values of S is infinite, so we have to apply all our intelligence to take shortcuts and reduce it. This is where the main ideas of this text come into play: One of the main functions of software architecture is to facilitate the task for programmers of finding the relevant subset of state values that affect the UI and checking that for all cases the program behaves as expected.

Let's see it with a simple example: Let's imagine we have to write a program that displays on screen an `h1` header with the text `"SECURE"` if the browser uses HTTPS and `"INSECURE"` in any other case.

As we can see, in the problem definition itself we already have a clue about which state variables are relevant for this program. In this case, the only state variable that affects the result is the browser's URL protocol.

```ts
function App1() {
  const protocol = window.location.protocol;

  if (protocol === "https") {
    return <h1>SECURE</h1>;
  }

  return <h1>INSECURE</h1>;
}
```

Does time zone influence this program? Does language influence it? Screen size? All these are variables that the program contains in its state at the moment of execution. However, with a little reasoning, we will conclude that we can ignore them and that it's not necessary to check that the program works correctly with all the infinite combinations of values they can have.

We can abstract from them and assume that the only variable that matters to us in this program is `the browser's URL`.

Following this reasoning, we could ask ourselves: What possible values can a URL have? How will the program behave in each of those cases? Does it make sense for us to test all the infinite URLs that can be constructed or is it enough to test two representative cases?

In this case, it's enough to test only two cases: A URL whose protocol is `https` and another whose protocol is `http`. If the program works correctly in these two cases, it's reasonable to assume it works correctly in all cases.

| Relevant state variables | Expected UI |
| ------------------------ | ----------- |
| https://www.example.com  | SECURE      |
| http://www.example.com   | INSECURE    |

Being formal, we'll say that we're choosing a representative element from each [equivalence class](https://en.wikipedia.org/wiki/Equivalence_class) and checking that the program behaves as expected in each case.

We could perform more tests by modifying all the state variables we can think of. We could change the language, use different browsers, change screen size, or even test different URLs, but since from a functionality standpoint they belong to the same equivalence class, they wouldn't contribute anything new.

We therefore say that **one of the fundamental tasks of software architecture is to make explicit which state variables affect a certain behavior**.

The programmer should be able to abstract from as many variables as possible in order to reason about each functionality in isolation. This is one of the fundamental reasons behind all the principles and patterns studied in software design. Nobody likes to have many things in their head, and the more we reduce the *cognitive effort* necessary to understand a program, the easier it will be to maintain.

When we talk about abstraction or encapsulation, we talk about reducing the number of variables we have to consider when performing a task; when we talk about cohesion, we talk about "putting on the table" all those variables; and when we talk about coupling, we talk about the need to know variables from other parts of the application when performing a task.

Let's imagine an app that decides whether or not to grant credit to a client. This app has 3 binary variables: Marital status (single or married), Stable income (yes or no), and Age (over or under 30 years). Credit is granted if they are over 30 years old or have stable income.

If we represent all possible combinations of these variables in a truth table, we can see the relationships between the variables and the result:

| Married | >30 | Stable Income | Grant Credit |
| ------- | --- | ------------- | ------------ |
| 0       | 0   | 0             | 0            |
| 0       | 0   | 1             | 1            |
| 0       | 1   | 0             | 1            |
| 0       | 1   | 1             | 1            |
| 1       | 0   | 0             | 0            |
| 1       | 0   | 1             | 1            |
| 1       | 1   | 0             | 1            |
| 1       | 1   | 1             | 1            |

In this example, we can perfectly see how the "Married" variable doesn't influence the result and we can abstract from it. We can say that the "Married" variable is an irrelevant state variable for this program and focus on the other two variables.

### Conclusion

We could define the state of a web application as the information that is maintained and updated during user interaction with the application. This encompasses data such as application configuration, user preferences, task progress, or search results. In short, *state represents the set of variables and data that determine how the application behaves and is displayed to the user at a given moment.*

The URL we're on is part of the state, the text entered in a field is part of the state, the language and the user who is browsing are also part of the state. We can affirm again that one of the frontend's missions is to transform that state into HTML and CSS to represent the application so that the user can interact with it intuitively and pleasantly. Returning to theory, we can imagine our entire application as a function that receives the state and returns the user interface (UI) that will be displayed on the screen.

```
f(S) = UI
```

But... if we think about it, isn't this exactly [what React does](https://react.dev/reference/react-dom/client/createRoot#createroot)? Let's remember that applications written in frameworks like React have a form similar to this:

```ts
// We import the createRoot function from react
import { createRoot } from "react-dom/client";
// We import our main component "App"
import App from "./App";
// We get the DOM node where we want to render our application
const domNode = document.getElementById("root");
// We create a "root" in which to render our application
const root = createRoot(domNode);
// We render our application in the root
root.render(<App />);
```

Where `App` is nothing more than a function that given a state returns a UI.

```ts
function App() {
  const [state, setState] = useState({});
  const context = useContext();
  const params = useParams();

  return <UI {...} />;
}
```

The problem is that this application's state is not explicit and reasoning about the app's behavior in all possible combinations of state is a completely unmanageable problem if we don't have the help of good architecture.

In React (or Vue or Angular), state is distributed in different places. In parameters, in the URL, in hooks, in global variables, in providers, in DOM elements, in source code, in server requests... Ordering and classifying all these state variables is a complex task and is precisely one of the fundamental tasks of software architecture.

## State Management Examples

Now that we have defined the concept of state and explored its relationship with the frontend, let's observe some basic examples of state management in web applications.

### Example 0: Read-only Variables

In addition to classifying state variables as static and dynamic, it's a good idea to consider whether they are *"read-only"* variables or if they are *read and write* variables.

In the case of read-only variables, we don't need to notify the framework that a change has occurred in their value. However, in the case of read and write variables, we do need to inform the framework that a change has occurred in their value so it can re-render the affected components.

Let's imagine an application so simple that its only objective is to show the user the time at which the application itself was rendered.

{pagebreak}

In React, we would have something like this:

```ts
// We create an App function that represents our application
export default function App() {
  /**
   * Our application's state is formed by:
   * The date and language (locale) of the browser
   */
  const date = new Date();
  const locale = navigator.language;
  /**
   * Our application's business logic consists of formatting
   * the date in the browser's language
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
   * Finally the interface, where we simply
   * render the formatted date in a <pre> element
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

We can see that this application's state is formed by two dynamic system variables, `date` and `locale`. It might be tempting to store these variables in reactive state using the `useState` function; however, these variables are read-only and therefore we won't need to notify the framework that changes have occurred in their value, so to store them it's sufficient to use two constants.

### Example 1: Read and Write Variables

Now let's modify the application by adding a form that allows the user to choose the language in which the date is displayed. By default, the browser's language will be used, but the user can change it and the application must react (re-render) when these changes occur.

This example will allow us to study several topics: First, we can see how reactivity works in React, and how calls to `setState` cause the framework to re-render the affected components. We'll also see the difference between controlled and uncontrolled components.

Note: Calls to `useState` are equivalent to [creating a reactive object in Vue](https://vuejs.org/api/reactivity-core.html#reactive)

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

In Vue, the view updates automatically when the state changes. In React, however, it's necessary to call the `setState` function for the framework to re-render the affected components:

```ts
// React
setState({
  ...state,
  locale: "es-ES",
})

// Vue
state.locale = "es-ES"
```

For simplicity, we'll use React in the example controllers, but from an architecture standpoint, both frameworks are equivalent.

```ts

// app.controller.ts
import { useState } from "react";

export function useAppController() {
  /**
   * We have a state variable where
   * we store the application's state.
   */
  const [state, setState] = useState({
    date: new Date(),
    locale: navigator.language,
  });

  /**
   * The formatter doesn't change.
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
   * We add an event-handler for when the user changes the locale.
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

When the user submits the form, this triggers the `handleSubmit` function, which in turn calls `setState` with a new value for the `locale` variable. However, in this example, something very interesting is happening. The value of the input with the id `locale` **is not being stored in the state**. Instead, the value of this input is being stored implicitly in the DOM.

Despite not having the value associated with any state, we can still access it when the user submits the form through `e.target.elements.locale.value`. However, we don't have a state variable that is synchronized with its value, as happens in the case of the date. This is what is commonly known as ["uncontrolled components"](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components).

Although there is no formal definition, we can say that **controlled components are those whose state is represented through attributes or properties, while uncontrolled components maintain an internal state that is not visible from the outside** and therefore cannot be modified.

In our example, the input for selecting a language is an uncontrolled component, since its value is not stored in reactive state, but is saved in the DOM and is only retrieved when the user submits the form.

While the view would look like this:

```ts
export function AppView() {
  /**
   * We get from the controller 
   * the state and event-handlers
   */
  const { state, formatter, handleSubmit } = useAppController();

  /**
   * We render the view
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

More than one will feel tempted to convert the input into a controlled component and save its value in the application state in the `locale` variable. However, in this case, this is not a good idea, since by saving the locale in the state, we would cause the application to try to re-render every time the user types a character in the input.

This alone could cause performance problems, but a much more serious problem is that, for example, if the user types `ger`, the application will try to format the date in the locale `g` and then in the locale `ge`, which are not valid locales and will cause an error.

```ts
import { useState } from "react";

export default function App() {
  /**
   * We have a state variable where
   * we store the application's state.
   */
  const [state, setState] = useState({
    date: new Date(),
    locale: navigator.language,
  });

  /**
   * If `state.locale` is not valid it will give an error!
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
   * We add an event-handler for when the user changes the locale.
   */
  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const locale = e.target.value;
    /*
     * By updating the state the application re-renders.
     * If the locale is not valid, it will give an error.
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

To fix this, we could modify the state by adding two variables: One to represent the input content and another to represent the locale being displayed.

```ts
import { useState } from "react";

export default function App() {
  const [state, setState] = useState({
    date: new Date(),
    locale: navigator.language,
    input: "", // We add the input variable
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
   * We add an event-handler for when the user changes the locale.
   */
  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const input = e.target.value;
    /*
     * By updating the state the application re-renders.
     * If the locale is not valid, it will give an error.
     */
    setState({ ...state, input });
  }

  function handleSubmit(e: React.FormEvent) {
    // We prevent the page from reloading
    e.preventDefault();
    // We update the locale with the new input value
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

In this version, the `input` is a controlled component and the `locale` is only updated when the user submits the form.

### Example 2: Lifting State Up

Now let's try to divide the code into several *components*. A parent component `App` and two child components called `Sidebar` and `MainContent` respectively.

![Example 2](resources/img/7_gestion_de_estado/example_2_app.png)

Let's start with `MainContent`: The objective of this component will be that given a locale, it formats the current date in the indicated locale.

```
f(locale) = UI_{localDate}
```

```ts
/**
 * The component will receive a locale
 */
interface IProps {
  locale: string;
}

/**
 * The formatter can be converted into a pure function
 * defined outside the component.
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
 * MainContent simply formats the date in the indicated locale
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

This component has internal state that is not visible from the outside and cannot be modified. This component's state is formed by a `date` variable that represents the current date.

**Why not save the date in a constant?**

```ts
const date = new Date();
```

The answer to this question is that if we save the date in a constant, it will be reassigned every time the component renders. Therefore, every time the user changes the locale, the component will re-render and the date will update. Instead, if we save the date using `useState`, the date will be initialized only the first time the component renders and will not be updated again. Additionally, it receives a `locale` parameter that represents the language in which the date should be displayed.

On the other hand, we have the `Aside` component. Its function will be to receive user input and emit an event when they choose a valid locale. This `Aside` can be seen from the outside as an uncontrolled component. A black box that will emit an event every time the user changes the locale value.

```ts
/**
 * The component will receive a callback that will be executed
 * every time the user changes the locale
 */
interface ISidebarProps {
  onLocaleChange: (locale: string) => void;
}

function Sidebar(props: ISidebarProps) {
  /**
   * The component will have internal state
   * where it will store the input value
   */
  const [state, setState] = useState({
    input: "",
  });

  /**
   * Since the input is a controlled component it is
   * necessary to synchronize its value with that of the state.
   */
  function handleInputChange(e: React.ChangeEvent<HTMLInputElement>) {
    const input = e.target.value;
    setState({ ...state, input });
  }

  /**
   * Every time the user submits the form
   * an event will be emitted with the input value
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

Finally, the parent component `App` looks like this:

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

Let's analyze some aspects of the application at this point. First, we can see that reasoning about and understanding the components independently is trivial. All expose a clear interface to the *outside* indicating what parameters they expect to receive:

- `MainContent` receives a locale and is responsible for formatting the date in that locale.
- `SideBar` receives a callback that will be executed every time the user changes the locale.
- `App` acts as "orchestrator" and its responsibility is to handle the events emitted by the sidebar by sending the appropriate properties to the corresponding children.

Why does the `App` component have a state where the locale is stored? Due to basic state management rules. It might be tempting to try to directly connect the `Sidebar` with the `MainContent` and have the `Sidebar` update the `MainContent`'s `locale` every time the user changes the input value. But experience has shown that connecting sibling components is a very bad idea.

Instead, the basic state management rule says that **state should be as low as possible in the node tree**. That is, state should be as close as possible to the components that use it. And in case several components need the same state, it should be moved to their nearest common ancestor.

![Example 2](resources/img/7_gestion_de_estado/gestion_estado_2.png)

In our case, the `Sidebar` needs a state to store the input value and the `MainContent` needs a state to store the locale. However, since we want the `locale` to change based on what the user writes, we need both components to share the same state, so we must move the `locale` to their nearest common ancestor, which in this case is the `App` component.

This way we manage to abstract the components from each other (low coupling) avoiding them having to know their implementation details and limiting them to interacting with an interface formed by the attributes/properties of each of them. In fact, the observant reader will have noticed that it's not necessary for `Sidebar` to have a state and that it's sufficient for it to execute the callback that is injected as a property with the input value entered by the user every time the form is *submitted*.

We could refactor this component as follows:

```ts
function Sidebar(props: ISidebarProps) {
  /**
   * Every time the form is submitted
   * we execute the callback with the input value.
   * 
   * It's not necessary to save this value in any variable.
   * The input value is retrieved directly from the DOM.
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

Magically we have achieved one of the architecture objectives: Decouple each of the pieces that form our software so that they only know their interfaces and ignore implementation details. In the case of `Sidebar`, its interface is something like *"you pass me a function and I'm going to execute it every time the user changes the locale, I'll take care of the rest"*. As a developer, all you need to know is that there is a `<Sidebar />` component that receives an `onLocaleChange` property that contains a function that will be executed with the new `locale` every time the user changes the input value.

In the case of `MainContent`, the interface says something like: *"You pass me a locale and I'll render it"*. What's really important is that as long as we keep these interfaces stable, we can make changes to the different pieces without fear of breaking anything and without needing the dreaded "cascading changes" whereby to make a small change to a component we have to make changes that propagate unexpectedly throughout our application.

### Example 3: Adding Browser Persistence (localStorage)

Now let's move on to another of those topics that have historically posed challenges for frontend developers: persistence management.

Persistence, as its name indicates, involves giving an application the capacity to be persistent, that is, to save and recover a previous state. As we'll see next, there are many ways to achieve this functionality, and each of them has its advantages and disadvantages.

One of the simplest solutions is the [LocalStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) API. This API allows us to persistently save data in the browser. In other words, if we save data in LocalStorage and close the browser, when we open it again, the data will still be available.

In our case, it can be useful to save the locale that the user has selected, so that the next time they open the application they don't have to select it again. Let's see how the code would look:

```ts
export default function App() {
  /**
   * We have a state variable where
   * we store the application's state.
   */
  const [state, setState] = useState({
    /**
     * The initial value of state.locale is obtained from localStorage
     * or set to "en-US" if it doesn't exist.
     */
    locale: localStorage.getItem("locale") || "en-US",
  });

  /**
   * This function executes every time the locale changes.
   */
  function handleLocaleChange(locale: string) {
    // We save the value in the browser every time it changes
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

The only thing we need to keep in mind is that although the data source is localStorage, we still need to use `useState`.

This is because although the `locale` value is obtained from localStorage, the reactive state doesn't automatically update when the `locale` value changes in localStorage and therefore the component won't re-render. If we want to maintain reactivity, we'll have to manually synchronize localStorage with a reactive state (`useState`), so that every time localStorage is modified, the reactive state is also modified, forcing the component to re-render.

In the following code fragment, every time we do a `localStorage.setItem('locale', x)`, React is not aware that the locale value has changed and won't re-render the component. This is precisely the main function of `useState`: to give the programmer reactive getter and setter associated with the component where they are declared so that every time the value of a state variable is modified, React re-renders the component:

```ts
export default function App() {
  const locale = localStorage.getItem("locale") || "en-US";

  /**
   * When the user changes the locale the application
   * doesn't react because React is not aware that
   * the locale value in localStorage has changed.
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

### Example 4: Persisting State in the URL

In the previous example, the application state is saved in the browser using the LocalStorage API. However, as we'll see next, this method has some characteristics that, depending on the case, can be advantages or disadvantages. Let's see an example where using LocalStorage is limiting: Let's imagine we want to modify the previous application so that users can share the link to the application with a determined state. That is, so that I can share a link to my application showing the text `Tuesday, May 2, 9:35:08`.

Currently, if I copy the URL and another person opens it, they will see completely different text depending on the time they open it and their browser's default language. Although this example may seem absurd, let's think about an application like Google Maps, where the ability to share links representing a concrete application state such as coordinates or a specific location is a fundamental feature. How can we achieve this?

One option is to modify the application to save and retrieve the `date` and `locale` from the URL. For this, we can create a `service` that exports a function with these behaviors. First, to get the date from the URL:

```ts
/**
 * Gets the date value from the URL.
 * If the value doesn't exist, it creates and persists it in the URL.
 */
function getDateAndPersistValueInURL(): Date {
  // We get the search parameters internally
  const search = new URLSearchParams(window.location.search);
  // We initialize a variable with the current date
  const now = new Date();
  // We create a search object where query parameters are stored
  const search = new URLSearchParams(window.location.search);
  // We get the "date" query parameter
  const date = search.get("date");
  // If date doesn't exist
  if (!date) {
    // We create a new URL from the current one
    const newUrl = new URL(window.location.href);
    // We add a date parameter to that URL with the value of "now"
    newUrl.searchParams.set("date", now.toISOString());
    // We navigate to that new URL
    window.location.href = newUrl.href;
    return now;
  }
  // If date exists we simply return its associated date
  return new Date(date);
}
```

Another similar one to get the `locale`:

```ts
/**
 * Gets the locale value from the URL.
 * If the value doesn't exist, it creates and persists it in the URL.
 */
function getLocaleAndPersistInURL(): string {
  // We get the search parameters internally
  const search = new URLSearchParams(window.location.search);
  // We get the "locale" query parameter
  const locale = search.get("locale");
  // If locale doesn't exist
  if (!locale) {
    // We create a new URL from the current one
    const newUrl = new URL(window.location.href);
    // We initialize a variable with the current locale
    const currentLocale = navigator.language ?? "en-US";
    // We add a locale parameter to that URL with the current locale value
    newUrl.searchParams.set("locale", currentLocale);
    // We navigate to that new URL
    window.location.href = newUrl.href;
    return currentLocale;
  }
  // If locale exists we simply return it
  return locale;
}
```

Finally, the service will export a function to persist the `locale` in the URL specifically:

```ts
function persistLocale(locale: string) {
  const search = new URLSearchParams(window.location.search);
  // We create a new URL from the current one
  const newUrl = new URL(window.location.href);
  // We save the locale
  newUrl.searchParams.set("locale", locale);
  // We navigate to this URL
  window.location.href = newUrl.href;
}
```

Next, we present the changes in the rest of the application. Broadly speaking, they consist of using this service in the different components, starting with `App`:

```ts
export default function App() {
  const locale = urlService.getLocaleAndPersistInURL();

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

This component will use the service to get the locale and update it when the `Sidebar` calls `onLocaleChange`. In the `Sidebar`, it's necessary to add a new `initialLocale` property through which an initial value will be given to the input state:

```ts
interface ISidebarProps {
  initialLocale: string;
  onLocaleChange: (locale: string) => void;
}

export default function Sidebar(props: ISidebarProps) {
  /**
   * The component's internal state is initialized
   * with the value passed through the property.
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

Finally, `MainContent` is updated to get the date from the service:

```ts
interface IProps {
  locale: string;
}


export default function MainContent(props: IProps) {
  // We get the date from the service directly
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

Thanks to all this, we manage to recreate the application's relevant state from the URL. This technique is known as [deep linking](https://en.wikipedia.org/wiki/Deep_linking).

This technique offers clear advantages from the usability standpoint and, what's more interesting from the development standpoint. Broadly speaking, *Deep Linking* allows us to reproduce a state and, therefore, facilitates application debugging in a relatively simple way.

If we received an error report like: *The user complains that the application doesn't work for them, this is the URL* and after investigating a bit, we see that this is the URL that gives an error: [http://127.0.0.1:5173/?date=2023-05-02T07%3A55%3A39.927Z&locale=jap](http://127.0.0.1:5173/?date=2023-05-02T07%3A55%3A39.927Z&locale=jap). Just by seeing the URL we can see that the `locale` value is `jap`. And investigating a bit we would see that `jap` is not a valid value (the only allowed values for Japanese are `jp` and `ja_JP`).

Traditionally in the URL we simply indicate the *page* where the user is located, `/dashboard`, `/ticket-details`, `/confirm-booking` but we rarely use it to reflect if a menu is expanded, if a modal is open, or even the text entered in a specific field. This makes developers store many more variables than strictly necessary in the state and lose simplicity, development ease, and usability.

An example of deep linking where a large part of the application state is reflected in the URL is Google Maps. Google Maps stores a lot of information in the URL: latitude, longitude, zoom, or even an identifier of a specific restaurant.

For example, if we search for restaurants near `pontevedra` we will have the following URL:

https://www.google.com/maps/search/restaurantes/@42.431465,-8.6459253,17.18z

If I click on one of them, click on the first review and expand the first photo of it, the URL changes to this:

```
https://www.google.com/maps/place/La+Plater%C3%ADa/@42.4318586,-8.645273,3a,75y,90t/data=!3m7!1e2!3m5!1sAF1QipPSM9jLzzaGAmCLTxIFvN3DSG0IbcspxNZyWMH3!2e10!6shttps:%2F%2Flh5.googleusercontent.com%2Fp%2FAF1QipPSM9jLzzaGAmCLTxIFvN3DSG0IbcspxNZyWMH3%3Dw150-h150-k-no-p!7i4032!8i3024!4m11!1m2!2m1!1srestaurantes!3m7!1s0xd2f71c5bbde4b8d:0x56e1b950dc181cf6!8m2!3d42.4318586!4d-8.645273!9m1!1b1!16s%2Fg%2F12ll16gwm
```

and if someone opens it they should see exactly the same pizza photo I'm seeing.

#### So, should we persist all state in the URL?

Absolutely not! Deep linking is a tool that's worth knowing and mastering. In addition to its advantages in user interface and user experience, it also offers development benefits by facilitating application reasoning and debugging. However, there are a series of problems and limitations we must consider, especially the fact that **URL data is public and remains stored in the browser's history.**

Let's imagine a "login" form where developers have decided to persist absolutely everything in the URL, so that as the user types their username and password, this data is stored in the URL. At a given moment, the URL could have this form:

*www.example.com/login?username=iagolast&password=123456*

It's evident that this poses a significant security risk and, furthermore, doesn't provide any advantage in terms of user interface or user experience.

### Example 5: Interacting with the Server

The techniques we've seen previously serve to represent state on the client. However, in most applications, it's necessary to store data on a central server from where it can be retrieved by the client at any time.

Let's think again about Google Maps. Google Maps doesn't store high-resolution photos of the earth on the user's device. Instead, it maps and saves updated data of the earth's surface on its server. Every time a user opens the application, it detects their latitude and longitude, and requests the portion of *map* corresponding to that location from the server.

Another example could be a bank's application, where every time the user opens the application, it requests the updated list of the user's transactions from the bank's server. Transactions are stored on the bank's server and the application downloads and displays them when the user requests them.

Communication with the server is a topic interesting enough to dedicate an entire book to it. However, for now, we'll limit ourselves to studying some general aspects.

First, we'll study the relationship between state and asynchronous communication, using a weather forecast application as an example. To simplify, we'll create an application that simply shows the daily forecast for Pontevedra, using [the Open-Meteo API](https://open-meteo.com/).

Open meteo offers us a `forecast` endpoint that returns the forecast for a specific location. For example, the forecast for Pontevedra can be obtained at the following URL:

*[https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true](https://api.open-meteo.com/v1/forecast?latitude=42.4310000&longitude=-8.6443500&current_weather=true)*

The application will work as follows:

- The user opens the application.
- The application requests the forecast for Pontevedra from the server.
- The server responds with a JSON with the forecast for Pontevedra.
- The application displays the obtained forecast appropriately.

The weather forecast is represented by a [two-digit code whose meaning is given by the WMO](https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM). Where for example `00` means "clear day" and `21` means "rainy".

Following clean architecture principles, we could consider that our business objects will be the `IForecast` forecasts and we can start by generating a service that handles accessing data on the server. This service will be a repository. First, we'll need a service that handles accessing data on the server. And some business objects.

As we said, we'll represent business objects through types:

```ts
// IForecast.d.ts
export interface IForecast {
  temperature: number;
  weathercode: number;
  winddirection: number;
  windspeed: number;
}
```

And we'll create a repository that will offer a `getForecast` function that given a location returns an `IForecast` object:

```ts
// forecast.repository.ts
import { IForecast } from "@/types/forecast";

const BASE_URL = "https://api.open-meteo.com/v1";

interface IGetForecastArgs {
  lat: number;
  lon: number;
}

export function getForecast(args: IGetForecastArgs): Promise<IForecast> {
  return fetch(
    `${BASE_URL}/forecast?latitude=${args.lat}&longitude=${args.lon}&current_weather=true`
  )
    .then((res) => {
      return res.json();
    })
    .then((raw) => {
      const forecast: IForecast = {
        temperature: raw.current_weather.temperature,
        weathercode: raw.current_weather.weathercode,
        winddirection: raw.current_weather.winddirection,
        windspeed: raw.current_weather.windspeed,
      };

      return forecast;
    });
}

export default { getForecast };
```

Next, we'll have to connect the application with this repository. For simplicity, it will always show the weather in the same location. What's interesting is understanding that when we have server calls we'll have asynchrony and it's necessary to consider 3 possible states:

- `success`: Asynchronous calls have completed successfully.
- `error`: An error has occurred in some asynchronous call.
- `pending`: Some asynchronous call is executing.

We therefore have to reflect these 3 states in our application. Since the framework has to be able to react to changes in this state to be able to render the application correctly and it doesn't make sense to reflect it in the URL, we'll use React's `useState` to store a `networkStatus` variable that represents the request state to `getForecast`.

Based on this `networkStatus` we'll show the application in a different state:

{pagebreak}

```ts
import { useState } from "react";

interface IState {
  network: "pending" | "error" | "success";
  forecast: IForecast | null;
}

export default function App() {
  const [state, setState] = useState<IState>({
    network: "pending",
    forecast: null,
  });

  if (state.network === "pending") {
    return <div className="App"> Loading... </div>;
  }

  if (state.network === "error") {
    return <div className="App"> Error... </div>;
  }

  return (
    <div className="App">
      <pre>{JSON.stringify(state.forecast, null, '\t')}</pre>
    </div>
  );
}
```

Next, we'll have to execute the `getForecast` function every time the component renders. For this, in React [the `useEffect` function](https://react.dev/reference/react/useEffect) will be used or in Vue [the onMounted hook](https://vuejs.org/api/composition-api-lifecycle.html#onmounted).

{pagebreak}

```ts
import { useState, useEffect } from "react";
import forecastRepository from "@/repositories/forecast.repository";

interface IState {
  network: "pending" | "error" | "success";
  forecast: IForecast | null;
}

export default function App() {
  const [state, setState] = useState<IState>({
    network: "pending",
    forecast: null,
  });

  useEffect(() => {
    forecastRepository
      .getForecast({
        lat: 42.431,
        lon: -8.64435,
      })
      /**
       * When the call succeeds the forecast is saved
       * and the state is updated.
       */
      .then((forecast) => {
        console.log(forecast);
        setState({ network: "success", forecast });
      })
      /**
       * In case of error the forecast is cleared
       * and error is indicated.
       */
      .catch((err) => {
        console.error(err);
        setState({ network: "error", forecast: null });
      });
      // Only executes on initial render
  }, []);

  if (state.network === "pending") {
    return <div className="App"> Loading... </div>;
  }

  if (state.network === "error") {
    return <div className="App"> Error... </div>;
  }

  return (
    <div className="App">
      <pre>{JSON.stringify(state.forecast, null, "\t")}</pre>
    </div>
  );
}
```

#### Race Conditions

Let's make a few changes to the weather forecast application so the user can see the weather in different cities. To achieve this, it's enough to save the coordinates in the state and create 3 buttons:

```ts
<div>
  <button
    onClick={() => {
      setState((s) => ({ ...s, lat: "42.431", lon: "-8.64435" }));
    }}
  >
    View Pontevedra
  </button>
  <button
    onClick={() => {
      setState((s) => ({ ...s, lat: "41.390205", lon: "2.154007" }));
    }}
  >
    View Barcelona
  </button>
  <button
    onClick={() => {
      setState((s) => ({ ...s, lat: "59.911491", lon: "10.757933" }));
    }}
  >
    View Oslo
  </button>
</div>
```

Every time a button is clicked, the latitude or longitude will change and the effect will be re-executed to get the weather forecast:

```ts
  const [state, setState] = useState<IState>({
    network: "pending",
    forecast: null,
    lat: "42.431",
    lon: "-8.64435",
  });

  useEffect(() => {
    setState((s) => ({ ...s, forecast: null, network: "pending" }));
    forecastRepository
      .getForecast({
        lat: state.lat,
        lon: state.lon,
      })
      .then((forecast) => {
        console.log(forecast);
        setState((s) => ({ ...s, network: "success", forecast }));
      })
      .catch((err) => {
        console.error(err);
        setState((s) => ({ ...s, network: "error", forecast: null }));
      });
  }, [state.lat, state.lon]);
```

However, this approach has a fairly frequent problem: a [race condition](https://en.wikipedia.org/wiki/Race_condition). Let's see it with a sequence diagram:

![sequence](resources/img/7_gestion_de_estado/asincronia.png)

The flow is as follows:

1. The user opens the application and requests the weather in Pontevedra.
2. Without the server responding, the user requests the weather in Oslo.
3. For any reason, the Oslo response is processed before the Pontevedra response.
4. The application shows the weather in Oslo.
5. Subsequently, the Pontevedra request is processed and the response reaches the frontend.
6. The application will show the weather in Pontevedra.

We see a clear case of race condition where the user expects to see the weather in Oslo but instead sees the weather in Pontevedra. This type of problem is relatively frequent in applications that interact with the server and handling them is complex.

This specific problem can be solved by [aborting the initial request when a new one is made](https://developer.mozilla.org/en-US/docs/Web/API/AbortController). Performing this process manually is tedious and error-prone, so it's recommended to use a library like [Tanstack Query](https://tanstack.com/query/latest) that handles asynchronous state and [this type of situation](https://stackoverflow.com/questions/75696558/how-to-prevent-race-conditions-using-react-query) for us.

### Example 6: Adding Authentication and Authorization

Finally, we'll discuss another important topic in state management: authentication. Basically, authentication in the frontend involves storing credentials. These credentials, attached to each request, ensure that the real user is the one making the request, since only they should have access to them.

Generally, we want to be able to reload the page without needing to log in again and it's a bad idea to store these credentials publicly in the URL, so we're only left with localStorage or cookies.

When the user logs in using their username and password, or through [OIDC](https://en.wikipedia.org/wiki/OpenID_Connect), they will somehow obtain a `token` that should subsequently be attached to requests.

```ts
function login(username, password) {
  apiclient.('/login', { username, password } )
  .then(token => {
    sessionStorage.setItem('token', token)
  });
}
```

Subsequently, we can send this token to our API client so it automatically attaches it to our requests:

```ts
// api-client.ts

// We build the API client
export const apiClient = { ... }
// We get the token from sessionStorage
const token = sessionStorage.getItem('token');
apiClient.token = token;

// ...

// If the token exists, requests will be authenticated.
apiClient.getTodos()
```

Generally, we won't generate our API clients and will use libraries like [Axios](https://axios-http.com/docs/intro).

Axios allows us to [create an instance](https://axios-http.com/docs/instance) (a singleton) with which to centralize calls to the backend:

```ts
const client = axios.create({
  baseURL: 'https://some-domain.com/api/',
  timeout: 1000,
  headers: {
    'Content-Type': `application/json`
  }
});
```

Since we generally won't know the token value at the time of creating the `client`, it's common to use [interceptors](https://axios-http.com/docs/interceptors). Interceptors are functions that execute every time a request is made and modify it, for example by adding authentication headers.

```ts
client.interceptors.request.use(
	(config) => {
		const token = localStorage.getItem('token');

		if (token) {
			config.headers['x-authorization'] = `${token}`;
		}

		return config;
	}
);
```

This way we ensure that in each request it's dynamically evaluated whether the token exists and if so, the corresponding header will be added.

## State Lifting

Up to this point, we've explored various ways to persist state:

- Local variables
- Reactive state
- The URL
- Browser storage

Among all these alternatives, the URL and browser variables act as global variables, that is, their value is accessible from any point in the application.

Let's remember that frameworks don't react to changes in these global variables and that only reactive state (created through `useState` or `reactive`) will cause a new rendering of components when their value changes. In the previous examples, we've only used a few components, which makes it relatively simple to understand how state is communicated between them. However, in a real application, there will be numerous components, which will complicate state management and communication, making it a complex task. Over time, various solutions have been proposed such as [Redux](https://redux.js.org/) or [Pinia](https://pinia.vuejs.org/) and more recently [XState](https://stately.ai/docs/xstate).

Personally, I believe that using components' local reactive state appropriately is sufficient in the vast majority of applications. In this section, we'll explore how to carry out proper state management using a technique known as **state lifting**.

### Unidirectional Data Flow

Before going into details, it's important to understand a fundamental concept when talking about frontend applications, known as *unidirectional data flow*, known in English as *"One-way data flow"*. This technique, widely used in functional reactive programming, implies **that data has a single path to be transferred to other parts of the application**. In essence, **child components cannot directly update data from their parent component. Child components only have the ability to notify the parent component that an event has occurred, and it's the parent component who must update the state in response to this notification.** As a result of this update, a new rendering process will be triggered in the child components, thus reflecting the new state.

![Unidirectional data flow](resources/img/7_gestion_de_estado/one_way_data_flow.png)

Unidirectional data flow is a fundamental principle present in several of the main modern frameworks and as programmers we must keep it in mind at all times.

Data that flows from a parent component to its child components is called "props" (properties) or attributes and, generally, child components cannot alter their value. In other words, child components cannot directly update their parent component's state and must use events or `callbacks`. This limitation ensures a predictable architecture regarding data flow as follows:

1. The parent component maintains a state and shares it among its various children through properties.
2. The parent component provides *"callbacks"* to the children through properties.
3. These *callbacks* are functions that children can execute when specific events occur.
4. Child components can execute the functions supplied by the parent.
5. When a function is executed, the parent component updates its state.
6. The framework detects changes in the state and updates the corresponding components.
7. Child components receive the new state and update accordingly.

```ts
function Parent() {
  const [state, setState] = useState({ count: 0 });

  /**
   * Callback that executes when the child notifies a click
   */
  function handleClick() {
    setState((s) => ({ ...s, count: s.count + 1 }));
  }
  /**
   * The parent (App) injects into the child:
   * - The counter value (count) 
   * - The callback (handleClick)
   */
  return <Child onClick={handleClick} count={state.count} />;
}
```

In this example, the child component `<Child/>` doesn't directly modify the parent's state. It triggers the `onClick` event which in turn executes the `handleClick` callback that handles updating the state in the parent.

This is better seen in Vue where instead of passing the `state` to the child and having it modify it on each click...

```ts
import Child from "./components/Child.vue";
import { reactive } from "vue";

const state = reactive({ count: 0 });

function handleClick() {
  state.count = state.count + 1;
}
</script>
```

...we add an eventListener `@click` read *on click* that will execute the `handleClick` function every time the child emits a click event.

```html
<template>
  <div class="App">
    <Child @click="handleClick" :count="state.count" />
  </div>
</template>
```

Unidirectional data flow offers multiple advantages that facilitate application development and maintenance. Some of the most significant are highlighted below:

- **Debugging Ease:** By knowing exactly where data comes from and where it goes, we developers can detect errors more easily.
- **Control and clarity:** By having data flow in one direction, the probability of errors related to state handling is significantly reduced. Unidirectionality provides a clear and predictable structure, which facilitates understanding of data flow in the application.
- **Efficiency:** Since the libraries used are designed taking into account the characteristics of unidirectional flow, resource waste is avoided. Additionally, efficient state and data flow management contributes to better application performance, especially in large-scale scenarios.

In conclusion, unidirectional data flow reduces the cognitive load that developers have to bear when reasoning about an application. As a counterpart, it restricts us when communicating data between sibling components or components that don't maintain a direct descendant relationship, such as those in different branches of the component tree.

### Lifting State Up

Now that we understand the types of available states and how unidirectional data flow works, we can establish a rule for sharing state among the various components of a large-scale application.

As a general rule, **we should locate state as low as possible in the component tree**. This means that state should reside as low and close to the component that requires it as possible and only in cases where we need to share that state between two or more components, should we "lift" said state toward the parent component of all of them.

Let's illustrate this with an example: a password validator.

```ts
export default function PasswordValidator() {
  return (
    <main>
      <h1>Password validator</h1>
      <div>
        <PasswordInput />
      </div>
    </main>
  );
}
```

In this example, we have a parent component called `PasswordValidator`, which contains a child component called `PasswordInput`:

```ts
function PasswordInput() {
  const [state, setState] = useState({
    password: "",
    isPasswordVisible: false,
  });

  return (
    <div>
      <label htmlFor="password">Password</label>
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
        {state.isPasswordVisible ? "Hide" : "Show"}
      </button>
    </div>
  );
}
```

The `PasswordInput` component is an uncontrolled component that has its own state. Said state includes two properties: one to represent the password itself and another to control whether it should be visible to the user or not.

Every time the user modifies the password, the `onChange` callback of the `input` element is triggered, which causes a component rendering process with the new password. Similarly, when the user clicks the button to show/hide the password, the button's `onClick` callback is executed, which triggers another component rendering process with the password visible or hidden.

Now, let's imagine we want to present a message to the user indicating the requirements necessary for the password to be considered secure. This functionality will be implemented in an independent component called `PasswordErrors`, which will be responsible for showing the errors associated with the password. Said component will receive the password and provide an error message if the password doesn't meet the established requirements. For simplicity, the only requirement that will be considered is that the password must contain at least 8 characters.

```ts
interface IPasswordErrorProps {
  password: string;
}

function PasswordErrors(props: IPasswordErrorProps) {
  if (props.password.length >= 8) {
    return null;
  }
  return <p>Password must have at least 8 characters</p>;
}
```

The App component looks like this:

```ts
export default function PasswordValidator() {
  return (
    <main>
      <h1>Password validator</h1>
      <PasswordInput />
      <PasswordErrors />
    </main>
  );
}
```

In this situation, we find ourselves for the first time with the need to share a fragment of state. We must communicate the password entered in `PasswordInput` to the `PasswordErrors` component, so that it can show the corresponding error message.

The simplest technique to achieve this is known as **lifting state up** and involves moving the state fragment we want to share to the nearest common ancestor of the components that need it. In this case, the nearest common ancestor of `PasswordInput` and `PasswordErrors` is `PasswordValidator` itself.

The state fragment we want to share is the password itself. Since the password is in the `PasswordInput` component, we must move it to the `PasswordValidator` component:

```ts
export default function PasswordValidator() {
  /**
   * State is lifted to the parent component
   */
  const [state, setState] = useState({
    password: "",
  });

  return (
    <main>
      <h1>Password validator</h1>
      <PasswordInput
        onChange={(password) => setState((s) => ({ ...s, password }))}
        password={state.password}
      />

      <PasswordErrors password={state.password} />
    </main>
  );
}
```

The parent component will have reactive state where it will store the password. The password value is transmitted to child components through properties. For its part, the `PasswordInput` component will have two new attributes: `password` and `onChange`.

{pagebreak}

The component maintains its own reactive state to know if the password is visible or not.

```ts
interface IPasswordInputProps {
  password: string;
  onChange: (password: string) => void;
}


function PasswordInput(props: IPasswordInputProps) {
  const [state, setState] = useState({
    isPasswordVisible: false,
  });

  return (
    <div>
      <label htmlFor="password">Password</label>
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
        {state.isPasswordVisible ? "Hide" : "Show"}
      </button>
    </div>
  );
}
```

The `PasswordErrors` component simply receives the password value as a parameter and will render errors if they exist.

```ts
interface IPasswordErrorProps {
  password: string;
}

function PasswordErrors(props: IPasswordErrorProps) {
  if (props.password.length >= 8) {
    return null;
  }
  return <p>Password must have at least 8 characters</p>;
}
```

As is usually the case with good solutions, lifting state up seems like an incredibly simple technique, but the reality is that it works without problems in applications much larger than this example and the application rules are exactly the same.

#### Global Reactive State

On special occasions, it may be necessary to share state between multiple components within the component tree. In such cases, the "lifting state up" technique could become tedious, since ultimately the state should be lifted almost to the top component of the component tree, sharing the same variable among all of them. A typical example is the application theme (dark/light). Let's imagine the application has thousands of components in its tree and each of them must know if the user is in dark or light mode to render correctly. Does it make sense for all of them to obligatorily receive a property called `theme`?

In principle, yes, but this can be problematic in terms of maintenance, since the code could become redundant and cumbersome. For this reason, [React provides us with a special API called Context API] and [Vue offers the provide/inject API](https://vuejs.org/guide/components/provide-inject). Both APIs allow the creation of a sort of *"global reactive state"* that can be consumed by any component within the tree, without needing to pass the state through properties across all intermediate component layers.

The web is full of examples on how to use these APIs, so we won't go into details. Instead, we'll reflect on some cases where their use is appropriate and what their purpose is.

The first case where I've seen the use of Context API is to avoid what's known as [prop drilling](https://vuejs.org/guide/components/provide-inject#prop-drilling) (the process of passing the same properties through different elements of an application's component tree).

Let's imagine the following component structure:

```
App > Sidebar > Menu > Profile > Avatar
```

In this case, the `Avatar` component needs to know the user's name initials to be able to render correctly. The `App` component is the one that has access to the user's name, so the state has to be passed through all the components in the component tree until reaching the `Avatar` component.

```ts
function App() {
  // The app has access to the user's name initials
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

It may be tempting to create a context in the `App` component that allows any of its descendants to access these initial properties and, in this way, avoid [prop drilling](https://vuejs.org/guide/components/provide-inject#prop-drilling). However, in cases where we need global values that will be used by numerous application components, and that would generate complications if we tried to pass them manually through properties, it can be an alternative to move them to contexts. However, in my personal experience, it doesn't represent a problem to pass various properties to components along the tree explicitly. In fact, sometimes I even consider this beneficial, since it allows the programmer to quickly identify what properties each component receives and where they come from.

## Derived State

A final concept to discuss in the state management chapter is *derived state*. Derived state is the set of variables whose value can be known from other state variables. Let's see it with an example, let's imagine our task list application again. In this application, we want a screen where tasks are shown and text saying *"You have N pending tasks"* where N will be interpolated to the number of pending tasks.

It could be that someone feels tempted to store all those values in the controller's state:

```ts
function useTodoListController() {
  const [state] = useState({
    tasks: [],
    taskLength: 0,
    taskMessage: `You have ${state.tasks.length} pending tasks`,
  });

  // The controller exposes variables and functions to the view
  return {
    tasks: state.tasks,
    taskLength: state.taskLength,
    taskMessage: state.taskMessage,
  }
}
```

And then use it in the view:

```ts
function TodoListView() {
  // The view uses the controller and gets the necessary variables
  const { tasks, taskLength, taskMessage } = useTodoListController();

  return (
    <main>
      <h1>{{taskMessage}}</h1>
    </main>
  );
}
```

The problem is that **it's not necessary to store all variables in reactive state**. In this example, it's enough to persist the task list and both `taskLength` and `taskMessage` can be derived from the value of `tasks`:

```ts
function useTodoListController() {
  /**
   * Reactive state contains only
   * the really necessary variables
   */
  const [state] = useState({
    tasks: [],
  });

  /**
   * The controller exposes variables and functions to the view
   */
  return {
    tasks: state.tasks,
    taskLength: state.tasks.length,
    taskMessage: `You have ${state.tasks.length} pending tasks`,
  }
}
```

A possible criticism is that we're recalculating values on each render, negatively affecting performance. In the specific case of [React, APIs are offered to avoid performing calculations more times than necessary](https://react.dev/reference/react/useMemo). In Vue, this entire process is performed using [the computed API](https://vuejs.org/guide/essentials/computed) which, similarly, serves to expose values in the view that are recalculated from a *primary state*.

```ts
import { reactive, computed } from 'vue'

/**
 * Reactive state contains only tasks.
 */
const state = reactive({ tasks: [] })

/**
 * Other properties are calculated dynamically.
 */
const taskLength = computed(() => {
  return state.tasks.length;
})
/**
 * Other properties are calculated dynamically.
 */
const taskMessage = computed(() => {
  return `You have ${state.tasks.length} pending tasks`;
})
```

In conclusion, before storing variables in reactive state, it's essential to evaluate whether it's really necessary to do so or if, instead, their value can be derived from other state variables. In situations where the value can be calculated this way, the variable should be treated as derived state and handled correspondingly.

## Conclusion

In this chapter, we have performed a theoretical reflection on how an app can be seen as a function that transforms a state into a graphical interface. This point of view helps us reason and, therefore, organize our code in a way that will facilitate development tasks.

We have seen the types of state variables that can be considered and how to manage them in different scenarios. Finally, we have seen the state lifting technique and how to avoid storing redundant information through derived state.