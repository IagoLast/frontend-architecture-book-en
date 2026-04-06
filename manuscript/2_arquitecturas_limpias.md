# Clean Architectures

Throughout the history of computer science, countless principles and patterns have been proposed to help us organize dependencies and, ultimately, improve a system's architecture. For various reasons, most of this literature has almost always been oriented exclusively toward the *backend*; however, many of these concepts can be considered "universal" and can be used as a starting point to propose different solutions adapted to the *frontend* world.

"Clean Architecture" is the term used to describe a way of structuring *software* shown in [the homonymous book written by Robert C. Martin](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164). This type of architecture has laid the foundation for many others, but its basic principles are preserved in all of them.

In my understanding, the fundamental idea behind clean architectures is to clearly separate *"the code in our applications that makes money"*, also called **business logic**, from the rest of the code necessary for applications to function.

Let's see this with an example that I think everyone will understand: "bank mortgages". Broadly speaking, we can say that banks offer loans at a certain interest rate for a number of years and make a profit from this. Within banking jargon, a series of *"entities"* are defined such as *Loan*, *Interest rate*, or *Client* that every banker knows and handles daily.

From these entities, bankers will apply different rules that will give meaning to their business and allow them to make money. This set of rules is what's known as **business logic**.

Note that mortgages and banks existed long before the first computer existed. Everything mentioned above can exist without the need for computers to exist, and it's perfectly possible to write down a client's data on paper, calculate their mortgage conditions with pen and paper, sign it, and generate money from it. Therefore, we call this type of rules **business logic**.

On the other hand, the means by which client data is collected, the means to calculate mortgage conditions, and how it's signed are **details** that the business logic doesn't need to know.

Simplifying, business logic is limited to establishing rules that can be implemented in different ways. For example, a business rule would be:

> *"The client will be notified monthly of their current balance and pending debt."*

This business rule doesn't tell us how the client will be notified. That notification is considered an implementation detail. Is a physical letter sent? An SMS? Will it be available on the web? Will they be called by phone? Or will we do it through a voice assistant?

One of the great successes of clean architectures is that they clearly separate business logic from implementation details. In terms seen in this text, clean architectures create abstractions and interfaces so that business logic doesn't depend on implementation details, and it's the latter that depend on business logic.

## The dependency rule

One of the fundamental concepts of clean architectures is **that dependency flows from outside to inside.** On the inside are the entities. Entities know nothing about business rules, but business rules do know about entities. In turn, business rules know nothing about implementation details. Under this approach, the way information is stored is a detail, the user interface is a detail, and communications with other systems are considered details. Next, we'll see each of these layers in more depth.

{width: "40%"}
![The flow of dependencies in clean architectures.](resources/img//2_arquitectura/arquitectura_limpia.png)

## Entities

In the framework of Clean Architectures, entities are software objects that represent the essential elements of the business. A `Loan`, a `Client`, or an `Interest rate` would be examples of entities.

Generally, entities present the following characteristics:

1. **Intrinsic entity:** As their name indicates, entities are concepts that can exist by themselves and don't depend on computer science to exist. The concept *Bank account* and *Transaction history* exist even if computers didn't exist. We therefore say they have entity by themselves. On the other hand, a file that transforms data to XML so another system can understand it is not considered a business entity.
2. **Independence from details:** Entities are independent of any implementation detail.
   1. The framework: The framework chosen to develop an application is considered an implementation detail, so entities shouldn't depend on it or know about it in any way.
   2. The UI: Similarly, the user interface chosen to display entities is an implementation detail. Entities shouldn't know if they're shown on a page with green text in uppercase or on a canvas with 3D graphics.
   3. Persistence: Entities shouldn't know how they're stored and retrieved. Our application can use a REST API, GraphQL, or RPC. In any case, entities shouldn't know the implementation details of persistence.
3. **Resistance to change:** Entities are less susceptible to changes compared to other application layers. A form validation or analytics library can change from time to time, but the concept `User` will remain more stable over time.

Entities are the foundation on which the rest of the application will be built, and all code will depend on them in one way or another. That's why they have to be quite stable, and the only dependency they'll have in the ideal case is the programming language we choose. In the case of *TypeScript*, I like to model entities using types and interfaces defined in [type declaration files](https://www.typescriptlang.org/docs/handbook/2/type-declarations.html#dts-files).

For example, to model the concept of a mortgage, we could create an `IMortgage.d.ts` file with the following content:

```ts
// IMortgage.d.ts

export interface IMortgage {
  interest: number;
  amount: number;
  years: number;
}
```

D> There are people who recommend using classes; however, throughout this text you'll see that I'm in favor of following a programming style widely influenced by functional programming. Therefore, I prefer to use strongly typed [POJOs](https://en.wikipedia.org/wiki/Plain_old_Java_object) instead. In the context of this text, a POJO is nothing more than a literal object whose purpose is to store and transmit data.

## Business rules

Although in the clean architecture book [Robert C. Martin makes a more precise distinction between business rules, critical business rules, and use cases](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), in this text we'll deal with a summarized version of them.

We'll consider business logic to be all those rules that allow "the business to function" and that **exist independently of computer science**. For example, calculating the total of a mortgage or moving money from one account to another would be examples of business rules because both the concept of a mortgage and bank transactions existed many years before the first computer was built and allowed banks to make money.

According to the dependency rule, business logic will be limited to knowing only entities and should never, under any circumstances, have knowledge of details like the framework, user interface, or data source.

Personally, I like to group business logic into pure functions within cohesive files that I call `services`. For example, a file called `mortgage.service.ts` will contain business logic related to mortgages.

```ts
// Import necessary entities
import { IMortgage } from "types/IMortgage";

/**
 * Use case: Calculate the total of a mortgage
 */
export function computeTotal(mortgage: IMortgage): number {
  return mortgage.amount * mortgage.interest * mortgage.years;
}

/**
 * Use case: Grant a mortgage to a client
 */
export function grant(mortgage: IMortgage, userId: string): IMortgage {}

/**
 * Use case: Cancel a mortgage
 */
export function cancel(mortgage: IMortgage): IMortgage {}
```

The advantage of this approach is that, being pure functions, business logic is very easy to test. For example, the `computeTotal` function is a pure function that receives a mortgage and returns a number. Therefore, we can test it as follows:

```ts
import { computeTotal } from "services/mortgage.service";

describe("mortgage.service", () => {
  describe("computeTotal", () => {
    it("should compute the total of a mortgage", () => {
      const mortgage = {
        amount: 100000,
        interest: 0.05,
        years: 30,
      };

      const total = computeTotal(mortgage);

      expect(total).toBe(150000);
    });
  });
});
```

Once we have the entities and business logic defined and tested, we can start talking about implementation details. Among these details are the user interface, data persistence, communication with other systems, etc.

The interesting part of clean architectures is that they decouple business logic from implementation details. Therefore, we can change implementation details without the business logic being affected, reducing the cognitive load that programmers bear.

### Does business logic exist in the frontend?

One of the questions that has generated the most debate while writing this text is whether business logic exists in the frontend or not.

It's evident that, for various reasons (security, consistency between multiple clients, etc.), most business logic should reside in the backend. However, there are small fragments of functionality in the frontend that we could (and in my opinion, should) consider as business logic.

How do we validate a form before sending it? Should we show an empty field as incorrect? Should we indicate that the email is incorrect every time a character is typed or when it loses focus? Should we disable the send button until the form is valid?

Some people argue that, since this logic is not strictly necessary for the business to function, for example, in the case of mortgages, the requirement "Disable the calculate mortgage button while not all data has been entered" should not be considered as such. Many authors call it "presentation logic" or "view logic."

On the other extreme, we have applications like Google Maps, whose view logic is so complex and provides so much value that it can be considered business logic.

Regardless of the denomination, what does seem clear is that the frontend has a series of logic that must be programmed correctly so that the application offers a good user experience. In my experience, if we treat it as business logic from an architectural point of view and separate it from implementation details, the resulting code is easier to maintain and evolve.

## Details

Once we've modeled the concept of `Mortgage` as an entity, and a service that allows us to calculate the total money and interest paid as business logic, how do we want to show these to the user?

The beauty of clean architectures is that, at this point, we have all options available. The code we've written so far could be used in a *Node.js* server and offer a REST API to calculate mortgages. We could implement it in a voice assistant and ask it to calculate mortgage costs, and we could even use it within our web application developed in React, Angular, or Vue.

Precisely, this is one of the key aspects of good architecture, presented in the first chapter. Good architecture allows, among other things, delaying decisions and giving the team time to think about the best possible solution.

Again, in formal terms, we can say that business logic and entities are totally independent of implementation details. Both are limited to offering a known interface so they can be used by any other piece of code.

For example, a component written in React could use the mortgage service to calculate the total of a mortgage and display it on screen.

```tsx
import IMortgage from "types/IMortgage";
import mortgageService from "services/mortgage.service";

interface IMortgageComponentProps {
  mortgage: IMortgage;
}

function MortgageComponent(props: IMortgageComponentProps) {
  return (
    <section>
      <h2>Mortgage Calculator</h2>
      <span>Amount borrowed: {props.mortgage.amount}</span>
      <span>Interest rate: {props.mortgage.interest}</span>
      <span>Years duration: {props.mortgage.years}</span>
      <span>Total: {mortgageService.computeTotal(props.mortgage)}</span>
    </section>
  );
}
```

It's important to highlight that, at this point, the component doesn't know how the mortgage total is calculated. From the component's point of view, this is an implementation detail. The component only knows that, if we pass it the `Mortgage` entity, the mortgage service will return a number that represents the total cost.

![Mortgage calculator dependency diagram](resources/img/2_arquitectura/arquitectura_2.png)

Therefore, we say there is static *connascence* of name and type between the `MortgageComponent` and the `IMortgage` entity, since both parties must agree on the names and types of the entities that are exchanged.

If `IMortgage` becomes `Mortgage` or `Hipoteca`, the program will stop working. If `IMortgage` has an `amount` field of type `string` instead of `number`, the program will also stop working.

These types of *connascence* are practically inevitable and are the weakest we can have in a system. Because it's static *connascence*, the compiler or tools like [ESLint](https://eslint.org/) can detect and prevent them before the program runs.

## Summary

In this chapter we've seen that clean architectures propose separating business logic from implementation details. In turn, business logic is divided into two groups: entities and business rules. Entities represent the key concepts of the business and business logic represents the rules that apply to those entities. Finally, implementation details are responsible for performing all remaining tasks such as displaying information to the user, persisting data, managing a cache, or communicating with other systems.