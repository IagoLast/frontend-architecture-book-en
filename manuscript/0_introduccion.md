{sample: true}
# Introduction

There's an unwritten law that establishes that every programming book that discusses architecture must offer its own definition of that concept. Since I don't want to be an exception, my definition will be etymological.

The word architecture comes from adding the suffix *"-ure"*, which indicates an activity, to the Greek word ἀρχιτέκτων, which is composed of two parts: ἀρχι, meaning something like the one who guides, the one who commands, and τέκτων, meaning the one who builds or, in this case, the one who programs.

Therefore, I would like to propose the following definition of software architecture:

> *"Software architecture is the activity that is responsible for guiding the construction of software."*

This definition is intentionally ambiguous, but as Richard Feynman says: *"The names of things don't matter too much as long as we understand their properties and qualities"*. In the case of software architecture, I believe the fundamental thing is that we understand its utility and purpose instead of fighting to find a perfect definition. Perhaps a better introduction to this book would be: *"Why is architecture necessary?"*

## Why is architecture necessary?

In my opinion, **the great advantage of having good architecture boils down to** one thing: **being more productive** and, therefore, saving our time and the company's money. Software with good architecture is easier to maintain; the process of onboarding new programmers is considerably reduced; dependencies are updated without too many problems; new features and bug fixes can be implemented in less time; and, in general, writing tests will be much simpler.

One of the best examples that helps visualize the importance of architecture and having well-organized code is extracted from [a Pusher post](https://pusher.com/tutorials/clean-architecture-introduction/). In this post, the following image is presented along with the text:

> *"In the image below, if you want to replace the scissors with a knife, what do you have to do? You have to untie the strings that go to the pen, the inkwell, the ribbon, and the compass. Then, you have to tie those items back to a knife. Maybe that works for the knife, but what if the pen and ribbon say: 'Wait, we needed scissors'? So now the pen and ribbon don't work and have to be changed, which in turn affects the objects tied to them. It's a disaster..."*

![Metaphor of bad architecture](resources/img/1/0.png)

And it compares it with this other image, which symbolizes a "clean" architecture:

> *"Now, how do we replace the scissors? We just have to pull the scissors' string from under the post-it notes and add a new string that ties to a knife. Much easier. The post-it notes don't care because the string wasn't even tied."*

![Metaphor of good architecture](resources/img/1/1.png)

### Dependencies

Through this simple metaphor, we can get an intuitive idea of the concept of **dependency**, which we will mention multiple times throughout this text. For now, it's enough to say that a dependency exists between a piece of software "A" and a piece "B" when piece "A" needs to know piece "B" in some way to perform its function. In our metaphor, the dependencies are those small strings that connect each of the office objects. Just as to change the scissors in the image we would need to untie knots in the pen and stapler, if we wanted to make changes to piece "B" of software, we might have to "untie knots" in the pieces that depend on it.

### Abstractions, details, and interfaces

We can say that **good architecture seeks to minimize the cognitive load that developers bear.** To achieve this objective, **architectures, among other things, organize dependencies by generating interfaces and abstractions that hide implementation details.**

But what is an interface? What are implementation details? What is an abstraction? How do these concepts relate to software architecture?

Let's try to illustrate these concepts with some examples that I hope everyone will understand.

First, the example of faucets in our homes, where we can apply the concept of dependency and the idea of simplified interfaces in software architecture. In our homes, most people are completely unaware of the complex workings of the water cycle. What we know and use intuitively are the simple faucet interfaces: by turning the red faucet we get hot water, and by turning the blue faucet we get cold water.

This interface hides the so-called **implementation details** and gives us an intuitive and uncomplicated user experience. We don't need to know how the water heating system works, how it's distributed through the pipes, or what processes are involved. We simply interact with the interface presented to us, turning the corresponding faucet according to our needs.

Another example can be observed in the context of automobiles. As drivers, we don't need to know the implementation details of the engine, such as displacement, how injectors work, or the alloy used for the alternator. We simply interact with the interface formed by three pedals and a steering wheel to accelerate, brake, and control the vehicle's direction.

However, a mechanic who handles car maintenance and repair needs to have different knowledge about the technical characteristics of the engine, suspension systems, or brakes, among other aspects. We say that the mechanic is at another "level of abstraction". This other level of abstraction will also have its own interfaces. For example, if the mechanic finds that a light bulb is burned out, they can order a replacement part and change it simply by knowing its serial number and model, but without needing to know the implementation details of the bulb, such as the exact manufacturing process of the glass or the type of gas it contains. In turn, these implementation details are known by an engineer specialized in automotive headlight manufacturing, who needs to have detailed knowledge about material properties, optics, regulatory lighting requirements...

We see in all these examples three well-differentiated concepts: abstractions, details, and interfaces, which we define below:

- **Abstraction** (from Latin *abstrahere*, 'to draw away, subtract, separate') is a mental operation intended to conceptually isolate a specific property or function of an object, and think about what it consists of, ignoring other properties of the object in question.
- **Detail** is a part, fact, or circumstance that contributes to forming or completing something, but is not indispensable to it.
- **Interface** is the functional connection between two systems, programs, devices, or components of any type, which provides communication at different levels of abstraction, allowing information exchange.

Generally, any driver knows that by turning the steering wheel clockwise the car will turn right, and by pressing the center pedal the car will brake. For the "driver" level of abstraction, the steering wheel and pedals are an interface that the car exposes to be able to drive it. While the exact engine model or wheel size are implementation details, since it's not necessary to know what engine model a car has to drive it.

What would happen if the automotive industry had decided to expose wrong interfaces? What would happen if to drive a car we had to know exactly all the implementation details? First, we would have to study for months all the details of each existing car model, and furthermore, all that invested time would be useless if we changed car models.

Now let's go back to *software*.

As programmers, we will be constantly jumping between different levels of abstraction. The graphical interface is not the same as the layer that sends data to the server. When we do a `console.log()`, we are taking a leap of faith. Functions themselves are an abstraction of which we simply need to know their interface (combination of name and parameters) to perform a task. How that task is performed is an implementation detail.

Therefore, one of the objectives of good architecture is to correctly organize and define the interfaces and details that will exist at each level of abstraction to manage dependencies. Returning to our example, now that we know the difference between detail and interface, we can clarify and say that **the dependency between two pieces of *software* is given by the interface that the pieces expose, and the rest will be considered implementation details.**

If we manage to keep a piece's interface stable, it will act as a barrier that prevents changes from propagating through the code every time we modify the implementation. Let's take a simple example: If we consider a function that receives an array of strings and returns the same array but with all elements in uppercase, we can observe the distinction between interface and implementation.

The interface of this function is defined by its name and parameters: for example, we could call it `convertToUppercase(array)`. The interface establishes what the function is expected to do, in this case, convert the array elements to uppercase, and what parameters it needs to do it, in this case, an array of strings.

The implementation, on the other hand, refers to how the desired result is achieved. There are different possible approaches to implement this function. One possible implementation could use the `map` function:

```js
function convertToUppercase(array) {
  return array.map((element) => element.toUpperCase());
}
```

Another possible implementation could use the `forEach` function:

```js
function convertToUppercase(array) {
  const uppercaseArray = [];
  array.forEach((element) => {
    uppercaseArray.push(element.toUpperCase());
  });
  return uppercaseArray;
}
```

In these cases, the interface of the `convertToUppercase` function remains the same: receive an array of strings and return an array with the elements in uppercase. The difference lies in the implementation, that is, how the element transformation is performed internally.

By keeping the interface constant, we can change the implementation according to our needs or preferences, without affecting the code that uses this function. This can lead us to the following conclusion: **a stable interface acts as a barrier that allows changes in implementation, without affecting other components that depend on it.**

## Other aspects of good architecture

The job of an architect, according to Robert C. Martin, is to minimize the amount of human resources needed to maintain a *software* system. In my experience, the aspect that consumes the most resources is dependency management, and this is what we will dedicate most time to in this text. However, there are numerous other aspects of good architecture that would also be beneficial to mention.

### Development

Good architecture prescribes a series of tools and practices that help developers be more productive. Although this is a fairly generic statement, we'll try to illustrate it with some examples.

How difficult is it to start the project after cloning the repository? How long does it take to install dependencies? How long does it take a developer to be able to "set up" the project? Connect to a test database, have test users, etc. How long does it take to run tests? Is there a code standard? Does it have tools that allow auto-formatting? Does it have tests that help us find errors? Is there a branch naming policy? Is there a workflow with GIT? Are dependencies up to date?

All these aspects must be considered by the team and must be optimized to achieve good architecture for the project.

### Deployment

Related to the previously mentioned aspects, good architecture ensures that deploying a project is simple and efficient. I have witnessed projects where deploying to production is as easy as merging a commit into the main branch. However, I have also seen cases where a person must manually execute scripts for hours, connecting to a server through SSH and hoping not to make errors in any step.

The effectiveness of a software system is intrinsically linked to its ability to be deployed easily. The higher the deployment cost, the less useful the system becomes. Therefore, a key objective of software architecture should be to facilitate deployment that can be performed effortlessly, ideally in a single step.

Unfortunately, deployment strategy is rarely considered during initial development. This leads to architectures that can facilitate development, but significantly complicate deployment. A classic example is the use of microservices architecture in the initial stages. Although this architecture can simplify development thanks to clear component boundaries and stable interfaces, deployment can become a challenge due to the large number of microservices and the complexity of configuring their connections and initialization.

If architects had considered deployment problems from the beginning, they might have opted for fewer services, a combination of services and in-process components, and more integrated methods to manage interconnections. Therefore, it's essential that deployment ease be a priority from the start of any software project, ensuring that the architecture is not only favorable for development, but also for efficient and error-free implementation.

### Operation

A well-designed software architecture is essential for efficient system operation. Key questions that should be considered include: How long does it take to identify and fix an error? Are we aware of memory consumption and the number of clients affected by failures? How agile is the process to revert problematic changes? Do we have clear observability of system events? Do we have accurate metrics on user behavior?

While the impact of architecture on system operation is usually less dramatic than on development, deployment, and maintenance, its importance should not be underestimated. Often, operational problems are solved by increasing hardware resources, which can be effective in the short term. However, this approach may not be sustainable in the long term, especially considering that hardware, while cheaper than personnel, still represents a cost.

An effective software architecture greatly facilitates system operation, and its efficiency is enhanced through the use of specialized tools. Tools like [Datadog](https://www.datadoghq.com/), [Clarity](https://clarity.microsoft.com/), and [Sentry](https://sentry.io/) are useful for providing a clear view of what is happening inside the system. These platforms allow real-time performance monitoring, error tracking, and understanding user interaction, offering information that helps in operational decision-making. Additionally, ticket management systems like [Jira](https://www.atlassian.com/software/jira) are useful for efficiently identifying and managing problems reported by clients. These tools not only help diagnose and resolve problems quickly, but also facilitate communication between development and operations teams, improving the agility and efficiency of the system maintenance and operation process. Together, these tools transform a system's architecture into a more dynamic and responsive entity, continuously adjusting to operational needs and improving the overall user experience.

### Maintenance

Of all the elements that make up a software system, [maintenance is usually the most expensive](https://www.oreilly.com/library/view/97-things-every/9780596805425/ch34.html). This reality manifests in the constant addition of new features and the inevitable sequence of defects and corrections, which consume a significant amount of human resources. The main cost of maintenance lies in exploration and risk. Exploration involves the challenge of investigating within existing software to determine the most appropriate place and strategy to add a new feature or repair a defect. When making these changes, there is always the probability of generating unintended defects, thus increasing the cost associated with risk.

A well-planned architecture can greatly mitigate these costs. By dividing the system into components and isolating these components through stable interfaces, it's possible to clarify the routes for future features and significantly reduce the risk of inadvertent failures. Therefore, maintenance is not just another phase in the software lifecycle, but a critical aspect that must be considered from the beginning of any software system's architecture.

### Keeping options open

An effective software architecture is characterized by keeping all possible options open for as long as possible. This approach aligns with the principle of ["Last Responsible Moment" from the Lean movement](https://www.oreilly.com/library/view/software-architects-handbook/9781788624060/a844b94f-be9e-456d-8ef0-cd9b46b41c33.xhtml), which advocates for delaying decisions until the most opportune moment, when maximum possible information is available, emphasizing the importance of flexibility in software design to adapt to future changes.

In practice, this means that some decisions, such as choosing a specific framework, should be approached with caution, as they are difficult to change once implemented. For example, migrating a project from React to Vue can be complex. However, a well-designed architecture facilitates modifying certain decisions in the future.

Let's take, for example, an analytics system: the choice between Google Analytics and Heap.io could be abstracted within an analytics interface. This allows a change in provider (concrete implementation) in the future without major complications. This design approach keeps options open and allows for greater agility and adaptability.

By prioritizing policy (business rules and procedures) over technical details (such as IO devices, databases, servers, and communication protocols), software architecture becomes more resistant to changes in the latter. The key is to recognize that details are necessary facilitators, but should not influence or limit the system's central policy. This way, decisions about specific details, such as data persistence or authentication provider, can be postponed until it's absolutely necessary to make them, thus maximizing software flexibility and responsiveness to changing needs.

A good architect maximizes the number of unmade decisions, keeping the architecture open to changes and future adaptations. This not only facilitates initial development, but also ensures greater longevity and relevance of the software in a constantly evolving technological environment.

## Summary

In this first chapter we have seen a definition of *software architecture* and have reflected on the fundamental aspects of good architecture. In general, we can say that architecture helps reduce the cognitive effort that programmers bear when working on a project, and one of its fundamental characteristics is dependency organization. Architectures organize a project's dependencies by defining interfaces that allow abstracting implementation details.

We have also seen other important aspects of good architecture, such as ease of development, deployment, operation, and maintenance of a software system, as well as the ability to keep all options open for as long as possible.
{sample: false}