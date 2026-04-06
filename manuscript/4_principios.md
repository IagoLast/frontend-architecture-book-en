# Principles

**SOLID** is an acronym coined by [Robert C. Martin](https://en.wikipedia.org/wiki/Robert_C._Martin) that represents five basic ideas that, according to its author, should be followed in object-oriented programming to obtain more maintainable code.

The problem with these principles is that they are quite ambiguous and many people, in an inexplicable effort to apply them in all areas, end up reaching even worse solutions. This situation has led some to write [complete books](https://solid-is-not-solid.com/) criticizing the SOLID principles.

However, I believe it's worth reviewing these principles by focusing on the underlying ideas and concentrating on understanding the problem they're trying to solve. I also want to remind the reader that, ironically, almost nothing in programming is binary, and within each possible decision there are many shades of gray, so none of these principles should be seen as absolute truth, but as guides that in many cases are good ideas to follow.

## Coherence and cohesion

First, let's talk about the difference between coherence and cohesion.

**Cohesion refers to the degree to which components within a module or class relate and work together to fulfill a single responsibility or specific task.** Highly cohesive code has methods and functions that are closely related to the functionality of the module or class in which they're found, without encompassing additional responsibilities that don't correspond to their context. The greater the cohesion, the clearer and more understandable the purpose and functionality of that module or class will be.

**Coherence, on the other hand, refers to the degree to which multiple different concepts belong to the same block of code.** Incoherent code includes multiple concepts mixed together.

Code can be non-cohesive, that is, the same concept can be distributed in different places, or it can be incoherent, that is, concepts that have nothing to do with each other are mixed in the same module. This confusion, explained in the book [SOLID IS NOT SOLID](https://solid-is-not-solid.com/), leads many programmers to fight against lack of cohesion instead of fighting against lack of coherence. Generally, before applying the Single Responsibility Principle (SRP), it's worth asking whether a module has mixed concepts instead of asking whether a module does only one thing or is the responsibility of a single actor.

## Single Responsibility - SRP

This principle is one of the best known but also one of the least understood. Most people, and even Wikipedia, list it as:

> *"A module should do only one thing"*.

However, the definition that Robert C. Martin gives us in his book is:

> *"A module should be the responsibility of a single actor"*.

Looking at this definition, it seems that the problem with this principle is that it's quite generic and can give rise to different interpretations. Let's ask ourselves some questions to clarify its application.

### What is a module?

In the context of computer programming, a module is a code fragment that performs a specific function or set of functions. This can be an independent program, a function library, or a package that contains a collection of related modules.

When we apply this definition to the *frontend* world, we can say that a module can be a function, a class, or simply a file.

### What is a responsibility?

Robert C. Martin defines a responsibility as *a reason to change*. The most common reasons to change software are fixing bugs, adding new features, or improving its quality.

### What is an actor?

This question is quite complex. There's consensus that an actor can be defined as *"an agent of change"*. For example, the *product manager* or the *client* are usually the usual actors.

### Conclusion

The mental effort required to program is high; the more things a programmer has to keep in mind, the more likely they are to make an error. This is an idea that Edsger Dijkstra, one of the first people to call themselves programmers, understood in the second half of the 20th century. Dijkstra advocated a modular approach to software, creating small units that can be verified and understood independently.

SRP seeks to reduce the developer's cognitive load by limiting the concepts they must keep in mind at any given time.

In fact, this approach is based on human intelligence and is how our brain works: creating abstractions that allow us to focus our mental effort on a specific aspect of the task performed.

From my point of view, the single responsibility principle is simply a reminder that unrelated concepts should not be mixed.

Let's imagine the following code fragment. Does it comply with SRP?

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  sendNotificationToTheUser(user);
}
```

Many will argue that yes, while others will argue that sending SMS should be implemented separately. The most purist, among whom I include myself, will perform this *refactor*:

```ts
function createUserAndNotify(data: IUserData) {
  const user = _createUser(data);
  sendNotificationToTheUser(user);
}

function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);
}
```

Others would even create a *plugin*-oriented system where you can dynamically inject behavior into the `createUser` function.

```ts
function createUserAndNotify(data: IUserData) {
  return _createUser(data, sendNotificationToTheUser);
}

function _createUser(data: IUserData, cb: (data: IUserData) => void) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);
  cb(user);
}
```

Actually, all solutions will be equally valid *depending on the context*. This is the beauty of computer science, since there are no absolute truths. Our job is to consider the pros and cons of each decision we make and hope we're following the right path.

In the specific case of SRP we could say **that it's not so much about abstracting small pieces to infinity, but about eliminating those that break coherence**.

In the following example we can see a case where a code fragment breaks the function's coherence:

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  // Let's take the opportunity to clean cards
  cardsDatabase.checkCards({
    // Message to be sent to users
    message: "Your card is about to expire",
    // Cards that expire within 6 months
    date: "PT6M",
  });

  sendNotificationToTheUser(user);
}
```

For some reason, the developer has decided that the `createUser` function should also handle cleaning users' credit cards. This breaks the function's coherence, since now it not only creates users, but also cleans cards.

If we need to change the date field to send the card expiration message, we'll potentially be forced to modify the `createUser` function.

This means that when someone works on the `checkCards` function, they'll have to consider (cognitive load) that any modification can inadvertently affect user creation.

## Open-Closed - OCP

To many people's surprise, this principle was not stated by Robert C. Martin, but by Bertrand Meyer, who expressed it as follows:

> *SOFTWARE ENTITIES (CLASSES, MODULES, FUNCTIONS, ETC.) SHOULD BE OPEN FOR EXTENSION, BUT CLOSED FOR MODIFICATION.*

This statement dates back to the 1980s, when to update the latest version of a library, you had to physically obtain it, and *"breaking changes"* were an even more significant problem than today.

The purpose of this principle is to prevent an apparently small change from resulting in a cascade of modifications in different modules. OCP seeks to promote the design of modules that are **easy to extend without needing to be modified**. When new requirements arise, new code is simply added instead of modifying existing code, thus avoiding these cascading changes.

**Example: CARTO *plugins* System**

During my time at CARTO, I was part of the team responsible for developing Reveal, a platform dedicated to generating geospatial reports on physical locations. This tool allowed us to study various characteristics of both the places themselves and the areas in which they were located. Among the data analyzed were demographic aspects, points of interest, areas accessible on foot, pedestrian traffic, among others.

The system design was based on clean architecture. We had a set of entities (places) and a service that, when receiving an entity, generated a report. This report was not the final web page; it was an intermediate object called "report," which contained the data independently of its visual representation. Subsequently, the report data was sent to a component called "web-renderer," which was responsible for generating the final page from the report.

![Reveal scheme](resources/img/3/reveal.png)

Shortly after, a client requested that we generate the reports in .pdf format. Fortunately, since we had designed the system following the Open/Closed Principle (OCP), we were able to add a new component called "pdf-renderer" without needing to modify the existing code simply by adding a new renderer to generate the reports in .pdf format.

### Conclusion

When applying the Open/Closed Principle (OCP) in software development, it's important to avoid extremes and not go crazy trying to apply it to every detail. Instead, the appropriate approach is to design modules and components that are generally open to extension but closed to modification. This will help avoid the expensive cascades of changes that arise when making modifications to existing code. Additionally, it's crucial to try to anticipate change and foresee possible future functionalities, so that the system is prepared to incorporate them without affecting its stability or requiring significant rewriting. Thus, with a balanced approach and clean architecture, greater flexibility and efficiency in software development can be achieved.

## Liskov Substitution - LSP

In 1994, [Barbara Liskov](https://en.wikipedia.org/wiki/Barbara_Liskov) and [Jeannette Wing](https://en.wikipedia.org/wiki/Jeannette_Wing) published a *paper* titled [*A Behavioral Notion of Subtyping*](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf), in which they redefined the notion of subtype, emphasizing the semantic relationships that must exist between types and supertypes. Before this work, type and subtype definitions had a vision based solely on tools like [variance and contravariance](<https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)>). However, Liskov and Wing set out to go further and offer a formal definition of the relationship between type and supertype from a semantic and behavioral point of view.

![First page of the Liskov and Wing paper](resources/img/3/LSP.png)

We can understand the Liskov Substitution Principle with an example:

**Example: Stacks and Queues**

Let's imagine we decide to use classes in TypeScript and for some reason decide to create an interface called `DataStructure<T>`, which defines two methods `get` and `put`.

```ts
interface DataStructure<T> {
  get: T;
  set: (item: T) => void;
}
```

Now we create a new `Stack` class that serves to represent [this data structure](<https://en.wikipedia.org/wiki/Stack_(abstract_data_type)>) and a new `Queue` class to represent [Queues](<https://en.wikipedia.org/wiki/Queue_(abstract_data_type)>).

```ts
class Stack implements DataStructure { ... }
class Queue implements DataStructure { ... }
```

We can see that strictly speaking these classes are *[invariant](https://en.wikipedia.org/wiki/Class_invariant)*. We can use a queue and a stack interchangeably and the compiler won't complain. However, **their behavior is different** and this is what Wing and Liskov refer to in their article. It's not enough that it "compiles," since sometimes the type system is not sufficient to capture all possible errors in a system, but you have to reason about the behavior of subtypes to preserve correct behavior. Robert C. Martin read this article and decided it was a good idea to include it as one of his SO**L**ID principles since the author's surname fit perfectly into his acronym.

Robert's reflection is that the subtype definition by Liskov and Wing should apply to any interface: *Any implementation of an interface should preserve behavior*. Additionally, he extends this concept not only to functions, but to interfaces at any level, such as a REST API. To illustrate LSP, Robert uses what he calls *"the rectangle square problem"*.

Let's imagine we have a rectangle class:

```ts
class Rectangle {
  set width(value) {
    this.#width = value;
  }
  set height(value) {
    this.#height = value;
  }
  // The area is calculated by multiplying width by height
  get area() {
    return this.#width * this.#height;
  }
}
```

This class has methods to set its width and height and a `getter` to get the area. This class can be used in some fragment of our code like this:

```ts
const shape = new Rectangle();

shape.width = 2;
shape.height = 3;

shape.area; // 6
```

Now let's imagine we want to create a square class. This class extends rectangle and overrides the `setters` forcing height and width to have the same size.

```ts
class Square extends Rectangle {
  set width(value) {
    this.#width = value;
    this.#height = value;
  }
  set height(value) {
    this.#width = value;
    this.#height = value;
  }
}
```

Does this subclass preserve the previous behavior?

```ts
const shape = new Square();

shape.width = 2;
shape.height = 3;

// This code changes when using a square, breaking LSP
shape.area; // 9
```

According to Robert, this is a flagrant violation of LSP:

> *"Square is not a proper subtype of Rectangle because the height and width of the Rectangle are independently mutable; in contrast, the height and width of the Square must change together. Since the User believes it is communicating with a Rectangle, it could easily get confused."*

#### Conclusion

The Liskov Substitution Principle (LSP) tells us that when implementing an interface, we must ensure **that any implementation of this interface is completely interchangeable**, taking into account both the type system and behavior.

This applies to any level in software. From a function, for example, `Array.sort()` is an interface that implements a sorting algorithm. However, as programmers, we don't know the implementation detail; it could be *quicksort* or *mergesort*. At the system level, `Notifier.sendSMS(message)` could be built using Twilio or it could be a custom implementation.

Again, this principle leads us to create software that's easier to maintain because we'll separate interfaces from concrete implementations with the guarantee that we can use any implementation of the interface without worrying about the implementation detail.

## Interface Segregation - ISP

The Interface Segregation Principle (ISP) has its origin in object orientation and, broadly speaking, establishes that the interfaces implemented by classes should be as small and specific as possible, avoiding including functionalities that are not relevant to all the parts that use them. In the TypeScript world, we can make a double interpretation of this principle: when we talk about classes and interfaces, we must remember that an interface should be concise, but in non-object-oriented contexts we can also interpret that code should not depend on pieces it doesn't need. This implies that we must structure our interfaces specifically and that our modules or functions should be cohesive and not force unnecessary dependencies.

In other words, this principle points out that it's better to have several small and specific interfaces than one large and generic one. The interface segregation principle (ISP) is perhaps one of the easiest to understand. In essence, it tells us that it's generally a bad idea to depend on things we won't need and that, therefore, it's a good idea to divide the concepts we work with, trying to maximize cohesion and minimize coupling. Again, this principle could be applied at any level, from functions to the complete system architecture.

To better illustrate this principle, let's think about a webhook system to manage actions when a reservation is made. Suppose we have a class that needs to execute different actions like sending an email, sending a WhatsApp message, or calling an external endpoint. If we create a large interface that encompasses all these possible actions, we could end up with implementations that don't need all the functionalities, which would violate ISP.

Instead of creating a single generic interface, we could divide the actions into several smaller and more specific interfaces:

```ts
interface IEmailNotifier {
  sendEmail(reservationId: string): void;
}

interface IWhatsAppNotifier {
  sendWhatsApp(reservationId: string): void;
}

interface IEndpointNotifier {
  callEndpoint(reservationId: string): void;
}

class ReservationHandler
  implements IEmailNotifier, IWhatsAppNotifier
{
  sendEmail(reservationId: string): void {
    console.log(`Sending email for reservation ${reservationId}`);
  }

  sendWhatsApp(reservationId: string): void {
    console.log(
      `Sending WhatsApp message for reservation ${reservationId}`
    );
  }
}

class ExternalNotifier implements IEndpointNotifier {
  callEndpoint(reservationId: string): void {
    console.log(
      `Calling external endpoint for reservation ${reservationId}`
    );
  }
}
```

In this example, each class implements only the interfaces it needs. ReservationHandler handles sending emails and WhatsApp messages, while ExternalNotifier only handles calling an external endpoint. This way, we follow the interface segregation principle, keeping the code clean, cohesive, and without unnecessary dependencies.

Similarly, we can apply this principle to the attributes or properties that components receive in a React application. We can consider that components expose an interface composed of the properties (props) they receive. On many occasions, for simplicity, a component depends on a large object when it really only needs some of its properties, which can make the component more complex than necessary and less reusable.

For example, let's imagine we have a UserCard component that displays user information:

```ts
interface IUser {
  id: string;
  name: string;
  email: string;
  address: string;
  phone: string;
}

// This component depends on the entire user object
function UserCard({ user }: { user: IUser }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

In this case, UserCard depends on the entire IUser interface, although it only needs the name and email properties. This violates the interface segregation principle, since the component depends on more information than necessary. A better way to implement this would be to destructure only the required properties:

```tsx
interface IUserCardProps {
  name: string;
  email: string;
}

function UserCard({ name, email }: IUserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
    </div>
  );
}
```

This way, UserCard depends only on the properties it needs, making the component simpler and easier to reuse.

However, it's worth noting that, although strictly speaking a component shouldn't depend on more things than necessary, in practice it can sometimes be tedious to constantly add and remove parameters. As programmers, it can be tempting to share a complete object, like user, to save lines of code and simplify development. This raises a debate about the balance between code simplicity and adherence to design principles, and each situation should be evaluated based on the specific needs of the project.

## Dependency Inversion - DIP

The dependency inversion principle is, from my point of view, the most important of all. This principle says:

> *A system is more flexible if it depends on abstractions instead of depending on details.*

In statically typed languages like Java or Kotlin, applying this principle is as "simple" as making *imports* reference only interfaces or abstract classes instead of concrete implementations. However, in the JavaScript/TypeScript world it's more difficult to implement this principle, and we'll say that we should only depend on *"stable abstractions"*.

The concept of *stable abstraction* is quite subjective, but we can say that an abstraction is stable if it's unlikely to change. For example, in a banking system, the `Card` concept is probably stable and will always have a PAN number, an expiration date, a name, and a security code. In comparison, the library we use to analyze traffic can be considered a much less stable abstraction, since it's likely to change in the future, either because it gets updated or because we decide to change providers. For example, let's imagine our *product manager* wants to send analytics to Google Analytics every time a user clicks a button.

```tsx
function FooComponent() {
  return (
    <button
      onClick={() => googleAnalytics.send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

In this case we're coupling our component to Google Analytics, which means changes in the library will force us to make changes to the component.

Let's imagine that in the new version instead of `googleAnalytics.send` a `googleAnalytics.track` method is generated. This means we'll have to modify all components that send analytics to Google Analytics.

```tsx
import googleAnalytics from '@/analytics/google';

function FooComponent() {
  return (
    <button
      onClick={() => googleAnalytics.track("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

The same would happen if we decided to change analytics providers. To avoid this, we can create a stable interface that represents the behavior we need and use it instead. Let's see an example where dependency injection is used to pass the interface implementation to our component and therefore invert the dependency:

```tsx
/**
 * We define a stable IAnalytics interface.
 * Any concrete implementation of this interface
 * will have a `send` method that allows us to record an event.
 */
interface IAnalytics {
  send: (event: string) => void;
}

/**
 * The component will receive a concrete implementation of the interface
 * at runtime.
 */
interface IProps {
  analytics: IAnalytics;
}

function FooComponent(props: IProps) {
  return (
    <button
      onClick={() => props.analytics.send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

We see that the `FooComponent` component doesn't depend on Google Analytics, but on an interface that represents the behavior we need. This means we can change the interface implementation without needing to modify the component. Another simpler option to decouple the component from the concrete implementation is to create an intermediate service that encapsulates the analytics sending logic behind a stable interface and that components depend only on this service.

On one hand, we create an `analytics.service.ts` file that encapsulates the analytics sending logic and internally uses Google Analytics:

```tsx
// analytics.service.ts

export function send(event: string) {
  // We transform the event to a format that Google Analytics understands
  const googleEvent = mapToGoogleEvent(event);
  googleAnalytics.send(googleEvent);
}
```

On the other hand, our component only knows the stable interface `analytics.service.ts` and doesn't depend directly on Google Analytics:

```tsx
// foo.component.tsx
import { send } from '@services/analytics.service';

function FooComponent() {
  return (
    <button
      onClick={() => send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

This way, if the unstable dependency changed, we would only have to modify the `analytics.service.ts` service and not all components that send analytics.

### How to use `FooComponent` with dependency injection

To clarify how the `FooComponent` component would be used with dependency injection, it's important to show how a concrete implementation of the `IAnalytics` interface is provided and how it's passed to the component during execution. Here's a complete implementation:

```tsx
/**
 * We define the stable IAnalytics interface.
 */
interface IAnalytics {
  send: (event: string) => void;
}

/**
 * We create a concrete implementation of the IAnalytics interface.
 * In this case, GoogleAnalytics would be the class that implements the interface.
 */
class GoogleAnalytics implements IAnalytics {
  send(event: string) {
    console.log(`Sending event to Google Analytics: ${event}`);
    // Here would go the specific Google Analytics logic
  }
}

/**
 * We implement another analytics service as an example.
 */
class AnotherAnalyticsProvider implements IAnalytics {
  send(event: string) {
    console.log(`Sending event to Another Analytics Provider: ${event}`);
    // Logic for the other analytics provider.
  }
}

/**
 * We define the `FooComponent` component that receives an IAnalytics instance
 * through its props.
 */
interface IProps {
  analytics: IAnalytics;
}

function FooComponent(props: IProps) {
  return (
    <button
      onClick={() => props.analytics.send("foo-button-clicked")}
    >
      click me
    </button>
  );
}

/**
 * Somewhere in the application, it's decided which implementation to use
 * and it's passed to the `FooComponent` component.
 */
function App() {
  // We can create a GoogleAnalytics instance and pass it to the component.
  const analyticsInstance = new GoogleAnalytics();

  return (
    <div>
      <h1>Main Application</h1>
      {/* We inject the concrete dependency */}
      <FooComponent analytics={analyticsInstance} />
    </div>
  );
}

export default App;
```

In this example:

1. **Implementation of the `IAnalytics` Interface**: We create two classes that implement the `IAnalytics` interface: `GoogleAnalytics` and `AnotherAnalyticsProvider`. This way, we have two possible implementations that could be injected into the `FooComponent` component.

2. **Use of `FooComponent`**: In the `App` function, an instance of `GoogleAnalytics` (or any other implementation we have) is created. Then, that instance is passed as a prop to the `FooComponent` component.

3. **Manual Injection**: In this case, dependency injection occurs explicitly by passing the concrete implementation (`analyticsInstance`) to the `FooComponent` component through its props. This is a clear and simple way to perform injection without requiring dependency containers.

This example shows how you can decide at runtime which concrete implementation to use and provide it to the component. By doing it this way, `FooComponent` is decoupled from the concrete implementation and it's much easier to change the analytics sending logic without having to modify the component itself.

## Conclusion

In this chapter we've seen the five SOLID principles. These principles have been the ABC of good programming practices for many years and although it's true that there's debate about their validity and usefulness, I think it doesn't hurt to know them and evaluate the fundamental idea underlying all of them: **Define clear interfaces that allow us to work at different levels of abstraction so that at each level it's not necessary to know the implementation details of lower levels.** The **S** tells us not to do too many things at once, the **O** tells us to allow flexibility in code, the **L** tells us that interface implementations must respect expected behavior, the **I** tells us not to depend on things we don't need, and the **D** tells us not to depend on implementation details.

In short, these principles help us create code where programmers can work and reason at a certain level in isolation, reasoning about abstractions and interfaces avoiding the extra cognitive load that knowing all implementation details would entail.