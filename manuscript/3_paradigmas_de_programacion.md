# Programming Paradigms

Programming paradigms are categories that allow us to classify different programming philosophies and theories. Each has its own advantages and disadvantages, and in general terms, they can limit what programmers can achieve. In this chapter, we'll explore the most relevant programming paradigms, examining their origin, advantages, and disadvantages. We'll start with the fundamentals of programming and conclude with their application in modern frontend development, where, thanks to languages like TypeScript, we can leverage the best of each paradigm.

Knowing the main advantages and disadvantages of each paradigm and how they evolved throughout history will help us better understand the code we write and make more informed decisions about how to approach the problems we'll face in the future as programmers.

## A bit of history

In 1939, the United Kingdom and Germany faced each other militarily in what we now know as ["World War II"](https://en.wikipedia.org/wiki/World_War_II). One of the great challenges for the Allied side was that the Germans used a machine called ["Enigma"](https://en.wikipedia.org/wiki/Enigma_machine) to encrypt all their communications.

Simplifying quite a bit, we can say that the Enigma machine was a kind of typewriter that encrypted messages by swapping letters based on the configuration of a series of rotors. To decrypt messages written with Enigma, it was necessary to know the original configuration and perform the reverse process. However, if this configuration was unknown, you had to try all possible combinations until finding a meaningful message.

Since trying all these combinations manually in a reasonable time was an almost impossible task, [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing), one of the British mathematicians in charge of deciphering German codes, considered building a machine to help him in his mission.

As a result, [the "Bombe"](https://en.wikipedia.org/wiki/Bombe) was created, a machine that helped the Allies break the Enigma machine's encryption, thus contributing to winning the war and, we assume, encouraging Turing to continue his research on what he called "computing machines."

The Bombe's function was to try different Enigma machine configurations at superhuman speed until finding the correct one. Although it worked correctly, it couldn't perform functions other than its original purpose of deciphering codes. Turing wanted to go further and create a machine that could perform any requested calculation.

In 1945, he presented his [proposal for the development of an automatic computing engine](https://www.npl.co.uk/getattachment/about-us/History/Famous-faces/Alan-Turing/turing-proposal-Alan-LR.pdf?lang=en-GB), where he described in detail the operation, parts, and instructions of one of the first computers in history.

One of Turing's brilliant ideas was to propose the concept of what is now known as a [universal Turing machine](https://en.wikipedia.org/wiki/Universal_Turing_machine). A computer that doesn't have a specific function, but can execute any program thanks to having instructions and data mixed in its memory.

Thanks to this universality, a programmer can create an arbitrary program and make the machine execute it, whether it's deciphering German codes, calculating projectile trajectories, or uploading photos to a social network. This principle of [universal Turing machine](https://en.wikipedia.org/wiki/Universal_Turing_machine) remains current in modern computers. The main difference is that programs written by Turing were stored in the form of punched cards, while today we have powerful programming languages to communicate with machines.

{width: "40%"}
![Punched cards with instructions](resources/img/3/punch_cards.png)

One of the key points of this entire story is that at least for now **all programs we write will have a computing capacity equivalent to that of a universal Turing machine** and, therefore, the way we represent them is secondary. Paradigms, languages, and all the tools we use as programmers are abstractions of this Turing Machine designed to facilitate programming tasks for humans. However, in practical terms, these abstractions offer no advantage for computers, since ultimately, they only understand ones and zeros.

## Classic imperative programming

The origins of imperative programming date back to the 1950s, when programming languages like FORTRAN and COBOL were developed, allowing programmers to write code that executed in sequential order using a reduced set of instructions.

![FORTRAN Manual](resources/img/3/fortran_manual.png)

As a result, programs were practically linear and there was no concept of nesting or subroutines. To alter the program sequence, one had to "jump" to instruction labels (a number in the first five columns of each line).

It's interesting to observe that the `IF` doesn't resemble what we're used to today, but rather an `IF` received a value and 3 numbers that indicated the instruction to which control would be transferred if the value was less than, equal to, or greater than zero.

Let's look at a small program written in FORTRAN to better understand its operation:

```fortran
C WE DECLARE A VARIABLE "VALUE"
  100 VALUE = 1
C CONDITIONAL JUMP DEPENDING ON VALUE
  IF (VALUE) 200, 300, 400
C BLOCK WHEN VALUE IS LESS THAN ZERO
  200 WRITE(6, 201)
  201 FORMAT("LESS THAN ZERO")
  202 GO TO 500
C BLOCK WHEN VALUE EQUALS ZERO
  300 WRITE(6, 301)
  301 FORMAT("EQUAL TO ZERO")
  302 GO TO 500
C BLOCK WHEN VALUE IS GREATER THAN ZERO
  400 WRITE(6, 401)
  401 FORMAT("GREATER THAN ZERO")
  403 GO TO 500
C END OF PROGRAM
  500 STOP
```

This program has the following behavior:

1. First, a variable called `VALUE` is declared and assigned the value 1.
2. Then, a conditional jump is made using the `IF (condition) statement1, statement2, statement3` structure. This means that if the condition is met (i.e., if `VALUE` is less than zero), `statement1` will be executed (which in this case is block 200). If it's not met and `VALUE` equals zero, `statement2` will be executed (which in this case is block 300). And if neither `statement1` nor `statement2` is met (i.e., if `VALUE` is greater than zero), `statement3` will be executed (which in this case is block 400).
3. Next, there are three different blocks that execute depending on whether the `VALUE` variable is less than zero, equal to zero, or greater than zero.
4. In the first block (200), the message "LESS THAN ZERO" is written to standard output (6) using a specific format (201). Then, it jumps to the end of the program using the `GO TO (202)` statement.
5. In the second block (300), the message "EQUAL TO ZERO" is written to standard output (6) using a specific format (301). Then, it jumps to the end of the program using the `GO TO (302)` statement.
6. In the third block (400), the message "GREATER THAN ZERO" is written to standard output (6) using a specific format (401). Then, it jumps to the end of the program using the `GO TO (403)` statement.
7. Finally, the program reaches the end and stops using the `STOP (500)` statement.

As can be seen, this type of programming makes the flow quite difficult to follow and debug. This is clearly evidenced in the program (taken from Wikipedia) that calculates the area of a triangle given its sides. You can find the program at the following link: [Program to calculate the area of a triangle](https://en.wikipedia.org/wiki/Heron%27s_formula).

```fortran
C AREA OF A TRIANGLE - HERON'S FORMULA
C INPUT - CARD READER UNIT 5, INTEGER INPUT, ONE BLANK CARD FOR END-OF-DATA
C OUTPUT - LINE PRINTER UNIT 6, REAL OUTPUT
C INPUT ERROR DISPLAY ERROR MESSAGE ON OUTPUT
  501 FORMAT(3I5)
  601 FORMAT(4H A= ,I5,5H  B= ,I5,5H  C= ,I5,8H  AREA= ,F10.2,
     $13H SQUARE UNITS)
  602 FORMAT(10HNORMAL END)
  603 FORMAT(23HINPUT ERROR, ZERO VALUE)
      INTEGER A,B,C
   10 READ(5,501) A,B,C
      IF(A.EQ.0 .AND. B.EQ.0 .AND. C.EQ.0) GO TO 50
      IF(A.EQ.0 .OR.  B.EQ.0 .OR.  C.EQ.0) GO TO 90
      S = (A + B + C) / 2.0
      AREA = SQRT( S * (S - A) * (S - B) * (S - C) )
      WRITE(6,601) A,B,C,AREA
      GO TO 10
   50 WRITE(6,602)
      STOP
   90 WRITE(6,603)
      STOP
      END
```

In early imperative programming, one of the main problems was the lack of abstraction and modularity that we discussed in previous chapters. This made it difficult to write large and complex programs, since everything had to be written linearly, using global variables and with little or no ability to reuse code or divide a program into smaller, more manageable pieces. Let's see a comparative example with a modern program:

```ts
function main(a, b, c) {
  if (!_checkIfValuesAreValid(a, b, c)) {
    return "Invalid values, cannot compute area!";
  }
  return _computeArea(a, b, c);
}

function _checkIfValuesAreValid(a, b, c) {
  return a >= 0 && b >= 0 && c >= 0;
}

function _computeArea(a, b, c) {
  const s = (a + b + c) / 2;
  const area = Math.sqrt(s * (s - a) * (s - b) * (s - c));
  return area;
}
```

In this example, we can see that the program consists of a main function `main` and two subroutines: `_checkIfValuesAreValid` and `_computeArea`. Simply by adding labeled subroutines (functions), the program is much easier to read and understand.

If we want to analyze the behavior of `_checkIfValuesAreValid`, we can do so independently, without having to worry about the rest of the program. The same happens with `_computeArea`, where the `area` value only depends on the three input parameters. Additionally, in the `main` function it's clear that only two possible paths exist: either the values are valid and the area is calculated, or the values are invalid and an error message is displayed.

These structures (functions and conditionals) that seem obvious to us today, weren't so obvious in early imperative programming when using `GOTO` was one of the most common ways to control program flow.

## Structured programming

In 1966, Böhm, Corrado and Jacopini Giuseppe published what is now known as the [structured program theorem](https://en.wikipedia.org/wiki/Structured_program_theorem). In this *paper*, they prove that any computable function can be represented by a combination of three types of instructions: sequence, selection, and repetition.

- Sequence basically consists of executing subprograms one after another.
- Selection consists of executing a subprogram if a condition is met, and another if it's not met.
- Repetition consists of executing a subprogram while a condition is met.

A subprogram, in turn, is nothing more than a set of instructions that are executed sequentially.

Contrary to what one might think, this theorem doesn't evaluate whether the programming style should be changed or not, but is limited to demonstrating that any computable function, or to make ourselves understood, algorithm that a Turing machine can calculate, can be represented by a combination of the three previous instructions.

Barely two years later, [Edsger Dijkstra](https://en.wikipedia.org/wiki/Edsger_W._Dijkstra), one of the most influential computer scientists in history, published an article stating that the use of GOTO was a problem and should be eliminated from modern programming languages. This approach generated a debate in the community that lasted for several years and ultimately supported Dijkstra's position.

Dijkstra was one of the first people to call himself a "programmer," and thanks to his strong mathematical and physical background, he contributed to making programming a somewhat more formal discipline. Simplifying, Dijkstra sought to program in a way that could formally prove that software was correct. His vision was to try to build complex software from simpler pieces about which there was formal proof of their correctness. This was much more complicated if the software was built from GOTOs, since this instruction completely breaks the program's sequentiality and makes it possible for the flow to jump to any part at any time, eliminating all types of modularity.

For all this, Dijkstra proposed using only the three structures that were proven sufficient to represent any computable function: sequence, selection, and repetition. Creating software that could be decomposed and formally verified in a modular way. Although he exposed his ideas about software development using formal verification in his books [A discipline of programming](https://www.goodreads.com/book/show/2276288.A_Discipline_of_Programming) [(summarized in this Medium article)](https://joshuatauberer.medium.com/notes-from-dijkstras-a-discipline-of-programming-bfbc9749f2c) and [A method of programming](https://www.goodreads.com/book/show/3144461-a-method-of-programming), formal verification hasn't caught on in the industry and remains a minority practice. In contrast, developers instead of proving that software is correct through formal verification, prove that it's incorrect through tests.

### Conclusion

A fundamental aspect we can extract from Dijkstra's research is that software development is an extremely complex task. A strategy to address this complexity is to decompose the problem into smaller, more manageable subproblems. These subproblems are solved using three basic types of instructions: sequence, selection, and repetition, and are validated through tests.

The ability to build small software units that can be verified and refuted through tests constitutes the essence of structured programming's legacy.

I> It's important to note that, in the context of software development, tests don't verify in the absolute sense, but rather seek to refute. In line with the principle of falsifiability, proposed by Karl Popper in the field of philosophy of science, tests in programming are designed to find errors or failures in software. If a test fails, this refutes the hypothesis that the program works correctly in the tested scenario. However, if all tests pass, we can't assert with absolute certainty that the software is error-free; we simply haven't found errors with the tests performed. This distinction is crucial and aligns software development with a scientific approach based on falsifiability, where the goal is to continuously test and refute, thus improving software robustness.

## Functional programming

Functional programming is a programming paradigm that focuses on calculation and problem-solving through the composition and application of mathematical functions. It has its origin in a science known as [lambda calculus](https://en.wikipedia.org/wiki/Lambda_calculus), which was developed in the 1930s by [Alonzo Church](https://en.wikipedia.org/wiki/Alonzo_Church) and [Stephen Kleene](https://en.wikipedia.org/wiki/Stephen_Kleene). This mathematical origin allows creating formal tools to reason about code behavior and even prove its correctness.

The advantages of functional programming include greater ease in testing and debugging code, as well as greater scalability and ease in working with concurrency and parallelism. However, its main disadvantage is that it can be difficult to learn and understand for programmers accustomed to more traditional programming paradigms.

Analyzing this programming paradigm in depth would require an entire chapter, so we'll focus on the 3 concepts I consider most relevant in the context of frontend programming and TypeScript.

### Functions as first-class objects

In TypeScript, functions are treated as objects, which means that, among other things, they can be assigned to variables, passed as parameters, or returned as results of other functions. This feature, which may seem basic, is not present in other programming languages and represents a great advantage in terms of architecture for programmers.

An illustrative example can be seen with the strategy pattern. The strategy pattern is a design pattern that allows changing an object's behavior at runtime. In this pattern, a common interface is defined for all algorithms and a class is implemented for each algorithm. This way, it's possible to change an object's behavior at runtime simply by changing the interface implementation. Like most patterns, it serves to abstract the implementation details of an algorithm behind a common interface.

Let's see an example:

```ts
/**
 * First we define a common interface for all strategies.
 * In this case we have a double function that receives an array of numbers and returns an array of numbers multiplied by two.
 */
interface PrintStrategy {
  double(array: Array<number>): Array<number>;
}

/**
 * A first implementation of this algorithm uses a for loop.
 */
class ForLoopStrategy implements PrintStrategy {
  double(array: Array<number>): Array<number> {
    const result = [];
    for (let i = 0; i < array.length; i++) {
      result.push(array[i] * 2);
    }
    return result;
  }
}

/**
 * An alternative implementation would use a for of loop
 */
class ForeachLoopStrategy implements PrintStrategy {
  double(array: Array<number>): Array<number> {
    const result = [];
    for (const item of array) {
      result.push(item * 2);
    }
    return result;
  }
}

/**
 * Finally we have a context. The context is responsible for executing the strategy and offers
 * a setStrategy method to change the strategy at runtime.
 */
class Context {
  private strategy: PrintStrategy;

  setStrategy(strategy: PrintStrategy) {
    this.strategy = strategy;
  }

  executeStrategy(array: number[]) {
    this.strategy.double(array);
  }
}

// Example
// First we create a context and two strategies.
const context = new Context();
const strategyA = new ForLoopStrategy();
const strategyB = new ForeachLoopStrategy();
// We create an array of numbers to test the strategies
const array = [1, 2, 3, 4, 5];

// We set and execute strategy A
context.setStrategy(strategyA);
context.executeStrategy(array);
// We set and execute strategy B
context.setStrategy(strategyB);
context.executeStrategy(array);
```

Although all this may seem very verbose, it's important to remember that in many languages functions cannot be stored in variables or passed as parameters. So using classes and interfaces is the only way to achieve this type of behavior.

Fortunately, in TypeScript functions are first-class objects, so we can simplify the previous code as follows:

```ts
/**
 * We create a context.
 *
 * This context contains a variable called strategy that is a function that receives an array of numbers and returns an array of numbers multiplied by two.
 */
class Context {
  strategy: (array: Array<number>) => Array<number>;

  executeStrategy(array: number[]) {
    this.strategy(array);
  }
}

/**
 * The first strategy is a function that uses a for loop.
 */
function doubleForLoop(array: Array<number>): Array<number> {
  const result = [];
  for (let i = 0; i < array.length; i++) {
    result.push(array[i] * 2);
  }
  return result;
}

/**
 * The second strategy is a function that uses a for of loop.
 */
function doubleForOf(array: Array<number>): Array<number> {
  const result = [];
  for (const item of array) {
    result.push(item * 2);
  }
  return result;
}

// As can be seen, you can assign a variable and execute freely.
const context = new Context();
context.strategy = doubleForLoop;
context.executeStrategy([1, 2, 3, 4, 5]);
context.strategy = doubleForOf;
context.executeStrategy([1, 2, 3, 4, 5]);
```

Although this example is simple and it may seem that both approaches are similar, in practice, the second approach is much more flexible and allows creating less verbose code. Unfortunately, this flexibility allows programmers to take paths that can lead to unmaintainable code that some of the concepts addressed in this text try to avoid.

### Pure functions and side effects

One of the main characteristics of functional programming is that functions are pure, that is, they have no side effects and their behavior is deterministic. In other words, a pure function is one that, given the same set of parameters, always returns the same result and doesn't modify the application's state.

Let's see an example:

```ts
const counter = 0;

function increment(increment: number) {
  return counter + increment;
}
```

When we talk about pure functions we mean that a function's return value depends exclusively on the values of its parameters. In this case we have an `increment` function that receives a number and returns the result of adding the `increment` value to the counter. It's quite clear that this function can't be considered pure, because the function's result depends on an external state `(counter)` so that if we call the function several times with the same parameters the result could be different each time.

If we see this line, is it possible to know the value of x?

```ts
const x = increment(123);
```

It's impossible to know the value of `x` without knowing the value of `counter` and there is *connascence* of value that makes this code potentially difficult to maintain. The good news is that any impure function can be transformed into a pure function by passing as parameters all the data it needs to perform its work.

```ts
function incrementPure(counter: number, increment: number) {
  return counter + increment;
}
```

In this case the `incrementPure` function doesn't depend on any external state and its return value depends exclusively on the parameter values.

```ts
const x = increment(0, 8);
const y = increment(2, 4);
const z = increment(4, 6);
```

In this code fragment we can know the expected values of `x`, `y` and `z` by knowing the argument values.

Getting the same result with the same parameters is necessary but not sufficient for a function to be considered pure. The following shows an example of a function that although it always returns the same result given the same parameters contains side effects.

```ts
const state = 123;

function fn2(counter: number, increment: number) {
  state++;
  return counter + increment;
}
```

We see that the `fn2` function doesn't depend on any external state and its return value depends exclusively on the parameter values. However, the function modifies an external variable `state`. This is what's known as a "side effect." A "side effect" refers to any action or change that occurs outside a function's scope and that can affect the program's state. Side effects are usually changes in global variables, file modification, calls to external services, network interactions, among others.

Side effects aren't necessarily bad, and are often necessary to interact with the external environment and make programs useful. However, it's recommended to minimize and adequately control them to avoid unexpected behaviors and facilitate code maintenance.

### Immutability

Another fundamental characteristic of functional programming is that all data handled is immutable.

This means there's no way to modify an object once it has been created. Instead of modifying an object, a copy of it is created with the modified values. This may seem inefficient from a memory perspective, but in practice, except in rare occasions, it's not a problem. On the contrary, what is usually a more recurring problem is data mutability. Let's see an example:

Let's put in context a scenario of "models" of a product. For example, a manufacturer has base details for all phones of a certain line, but each individual phone can have small changes in those details. By sharing the details object, the problem arises when we try to customize the details of a particular phone and end up affecting all the others.

```ts
const baseModelDetails = {
  manufacturer: "CompanyX",
  operatingSystem: "OS 10",
  warranty: "2 years"
};

const modelA = {
  id: "A123",
  name: "Alpha Phone",
  details: baseModelDetails
};

const modelB = {
  id: "B456",
  name: "Beta Phone",
  details: baseModelDetails
};

/**
 * This function mutates the modelA object by changing the operatingSystem property value
 */
function updateOS(model: IModel, newOS: string) {
  model.details.operatingSystem = newOS;
}

/* 
 * Although our intention is to update modelA's operating system,
 * modelB is also affected!
*/

// We update modelA's operating system value
updateOS(modelA, "OS 11");
// OS 11  The value is updated correctly 
console.log(modelA.details.operatingSystem); 
// OS 11  (Oops! modelB was also affected)
console.log(modelB.details.operatingSystem); 

/**
 * The same happens if we want to change a field directly.  
 */

// We update modelA's warranty value
modelA.details.warranty = "1 year";
// 1 year  The value is updated correctly
console.log(modelA.details.warranty); 
// 1 year  (Oops! modelB was also affected!)
console.log(modelB.details.warranty); 
```

To solve this problem we can use immutability. Instead of modifying objects and variables, our functions return new objects with the modified values. This way we can ensure that data isn't accidentally modified.

```ts
const baseModelDetails = {
  manufacturer: "CompanyX",
  operatingSystem: "OS 10",
  warranty: "2 years"
};

const modelA = {
  id: "A123",
  name: "Alpha Phone",
  details: baseModelDetails
};

const modelB = {
  id: "B456",
  name: "Beta Phone",
  details: baseModelDetails
};

/**
 * The new version of the function doesn't mutate the object.
 * Instead it returns a new object with the modified values.
 */
function updateOS(model: IModel, newOS: string): IModel {
  return {
    ...model,
    details: {
      ...model.details,
      operatingSystem: newOS
    }
  };
}

const updatedModelA = updateOS(modelA, "OS 11");
// OS 11
console.log(updatedModelA.details.operatingSystem); 
// OS 10 (Good! modelB was not affected)
console.log(modelB.details.operatingSystem); 

// We should create a function to update the warranty. 
// If we don't, we would create a copy of model B with the updated values.
const updatedModelB = { ...modelB, details: { ...modelB.details, warranty: "1 year"}};
// 2 years (Good! modelA was not affected)
console.log(updatedModelA.details.warranty);
 // 1 year 
console.log(updatedModelB.details.warranty);
```

D> About [the spread operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax). This operator allows creating a **shallow** copy of an object. This means that only the values of first-level keys are copied. Other functions like [structuredClone](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone) allow creating deep copies of objects easily.

Broadly speaking, to have immutability in our code we simply need to ensure that, once an object or variable has been created, its state cannot be subsequently modified. This implies working with copies of objects or data structures when we want to make changes, instead of modifying the originals. By adopting this approach, we not only protect our data from unexpected alterations, but we also facilitate reasoning about our code, since we know that, once a value is established, it will remain constant throughout its lifetime.

This can be achieved using the `const` reserved word in combination with the [ReadOnly](https://www.typescriptlang.org/docs/handbook/utility-types.html#readonlytype) utility type. We could also use the [Object.freeze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) function that freezes an object and makes it immutable or use some specific library.

Immutability is presented as an essential tool in parallel environments, where multiple execution threads may try to simultaneously modify the same object. In such scenarios, if data is mutable, there's a risk that one thread overwrites or alters information that another thread is using or modifying, which can lead to unexpected behaviors and hard-to-trace errors. By ensuring that data is immutable, we eliminate this risk, since each thread will work with its own copy of the data without affecting others. This not only guarantees greater security and stability in program execution, but also simplifies programming logic and facilitates reasoning about system behavior in concurrent contexts.

Finally, remember that although it offers notable benefits in certain contexts, it's simply another tool in a developer's broad arsenal. It's not necessary, nor always convenient, for everything in a program to be immutable. Like any other tool or technique, its effectiveness lies in its proper application. Approaching each situation with the obsession of making everything immutable can lead to unnecessary complexities. As usual, instead of blindly applying immutability, it's recommended to evaluate the specific needs of each project and weigh the pros and cons.

## Object-oriented programming

Object-oriented programming is a programming paradigm based on the concept of "objects," entities that serve to encapsulate behaviors and data and that, at least in theory, help the programmer perform their task.

Personally, I'm not a big fan of applying object-oriented programming in frontend environments since, as we'll see later, there are other options that are, in my opinion, much better. However, I believe that object-oriented programming defines a series of principles and concepts that are worth knowing.

### Classes and Objects

Unlike functional programming, where we apply functions to data `f(object)`, in object-oriented programming the objects themselves have functions that can be executed `object.f()`. Perhaps this paradigm makes programming a more intuitive process for many people, since it more closely resembles the way we think and relate to the real world. In object-oriented programming, a class can be seen as a template or mold that defines the structure and behavior of objects created from it. Objects are each of the concrete instances of a class.

### Inheritance

Inheritance is one of the fundamental concepts in object orientation. My only comment in this regard will be to warn the reader that **I don't recommend using inheritance** and much less in TypeScript. Except for very specific reasons, most times where inheritance is necessary, object encapsulation can be applied.

**Inheritance creates implicit dependencies between classes that may not be evident, making code very complex to understand.** Additionally, these relationships are very difficult to undo once established.

```ts
class Vehicle {
    speed: number;

    constructor(speed: number) {
        this.speed = speed;
    }

    accelerate() {
        this.speed += 10;
    }

    brake() {
        this.speed -= 10;
    }
}

class Car extends Vehicle {
    brand: string;

    constructor(brand: string, speed: number) {
        super(speed);
        this.brand = brand;
    }

    honk() {
        console.log('Beep beep!');
    }
}

const myCar = new Car("Toyota", 50);
myCar.accelerate();
console.log(myCar.speed); // 60
```

In the example, Car inherits from Vehicle, which means Car has access to methods like accelerate and brake. We can achieve this same behavior by *encapsulating* a Vehicle object within a Car object.

```ts
class Vehicle {
    private speed: number;

    constructor(speed: number) {
        this.speed = speed;
    }

    accelerate() {
        this.speed += 10;
    }

    brake() {
        this.speed -= 10;
    }

    getSpeed() {
        return this.speed;
    }
}

class Car {
    private vehicle: Vehicle;
    brand: string;

    constructor(brand: string, speed: number) {
        this.vehicle = new Vehicle(speed);
        this.brand = brand;
    }

    accelerate() {
        this.vehicle.accelerate();
    }

    brake() {
        this.vehicle.brake();
    }

    honk() {
        console.log('Beep beep!');
    }

    getSpeed() {
        return this.vehicle.getSpeed();
    }
}

const myCar = new Car("Toyota", 50);
myCar.accelerate();
console.log(myCar.getSpeed()); // 60
```

### Encapsulation

Encapsulation is another fundamental pillar of object-oriented programming and refers to the practice of restricting access to certain components of an object, hiding the internal details of its implementation. By encapsulating an object's state (its attributes) and exposing only certain operations (methods) to interact with that state, data integrity is protected and it's ensured that they can only be modified in predefined and controlled ways. Additionally, encapsulation allows an object to change its internal implementation without affecting other objects or code that depends on it. This facilitates modularity, maintenance, and code reuse, since objects can interact with each other through well-defined interfaces without needing to know the internal workings of others.

```ts
class Person {
  private yearOfBirth: number;

  constructor(yearOfBirth: number) {
    this.yearOfBirth = yearOfBirth;
  }

  public getAge() {
    const currentYear = new Date().getFullYear();
    const age = currentYear - this.yearOfBirth;
    return age;
  }
}

let person = new Person(1990);
const age = person.getAge();

person.yearOfBirth = 1991; // This does not work.
```

To some extent, encapsulation can be seen as a way to achieve a kind of *"partial immutability"* since although the object still has a mutable state, it's possible to limit its modification from outside by forcing the use of specific methods to modify the object's state.

### Abstraction

As we've already seen, abstraction is, for me, one of the fundamental concepts of Object-Oriented Programming (OOP) and software architecture in general.

Abstraction in software can be defined as a mental operation intended to conceptually isolate a specific property or function of an entity, ignoring other properties of the object in question. If we focus on Object-Oriented Programming, these abstractions are called "classes."

Each class represents a concrete entity of our business logic and is represented by a set of attributes, which define the entity's properties, and a set of methods that represent the operations that can be performed on the entity.

```ts
class BankAccount {
    private balance: number;
    private accountNumber: string;

    constructor(accountNumber: string, initialBalance: number) {
        this.accountNumber = accountNumber;
        this.balance = initialBalance;
    }

    deposit(amount: number): void {
        if (amount <= 0) {
            console.log("The amount to deposit must be positive.");
            return;
        }
        this.balance += amount;
        console.log(`Deposited: $${amount}. New balance: $${this.balance}`);
    }

    withdraw(amount: number): void {
        if (amount <= 0) {
            console.log("The amount to withdraw must be positive.");
            return;
        }
        if (amount > this.balance) {
            console.log("Insufficient balance.");
            return;
        }
        this.balance -= amount;
        console.log(`Withdrawn: $${amount}. New balance: $${this.balance}`);
    }

    checkBalance(): number {
        return this.balance;
    }

    getAccountNumber(): string {
        return this.accountNumber;
    }
}

// Usage

const pedrosAccount = new BankAccount("12345", 1000);
pedrosAccount.deposit(500);         
// Deposited: $500. New balance: $1500
pedrosAccount.withdraw(200);
// Withdrawn: $200. New balance: $1300           
console.log(pedrosAccount.checkBalance()); // 1300
console.log(pedrosAccount.getAccountNumber()); // 12345
```

In this example, the `BankAccount` class encapsulates the state of a bank account. The `balance` and `accountNumber` attributes are private and cannot be accessed or modified directly from outside the class. Instead, public methods are provided (like `deposit`, `withdraw`, `checkBalance`, and `getAccountNumber`) that allow interacting with these attributes in a controlled and safe manner, protecting the object's state integrity.

Again, we see that the basic principle of hiding implementation details and creating an abstraction where only a well-defined public interface is exposed to interact with the object is repeated over and over.

## TypeScript, the language of *frontend*

At the time of writing these lines, my favorite language for frontend programming is TypeScript. TypeScript offers imperative, functional, and object-oriented programming features, allowing developers to write code according to their personal preferences.

Below are two tips that, in my opinion, can help developers write better code.

### Use POJOs and pure functions instead of classes

In my experience, I consider it inadvisable to use "Objects" in TypeScript for frontend development. Instead, it's preferable to opt for pure functions to implement business logic and [POJOs (Plain Old JavaScript Objects)](https://en.wikipedia.org/wiki/Plain_old_Java_object) to persist information.

A POJO, acronym for "Plain Old JavaScript Object," is a data structure used in programming to represent information in a simple and readable way in the JavaScript language. It's an object that contains only properties, without including functionalities. POJOs are a common way to model data in applications, since they're simple, easy to understand, and don't require the use of additional libraries or frameworks.

These objects can contain data and their respective properties, making them ideal for representing entities and data in systems and applications.

In TypeScript, we can model POJOs simply and with a safer approach thanks to the static typing the language offers. To create a POJO, we simply define an interface or custom type using TypeScript syntax. For example, if we want to represent a "Person" type object with name, age, and occupation, we can do it as follows:

```ts
interface IPerson {
  name: string;
  age: number;
  occupation: string;
}
```

In this case, we've defined an interface called `IPerson` that specifies the properties that an object of this type must have. Then, we can create instances of this POJO as follows:

```ts
const person1: IPerson = {
  name: 'John',
  age: 30,
  occupation: 'Designer'
};

const person2: IPerson = {
  name: 'Mary',
  age: 25,
  occupation: 'Engineer'
};
```

All business logic should be implemented using pure functions. These functions receive and return POJOs and should not have side effects or modify objects.

For example, a function to have a birthday would look like this:

```ts
function incrementAge(person: IPerson): IPerson {
  return { ...person, age: person.age + 1};
}
```

Note that this approach clashes with the traditional object-oriented approach where these are responsible for persisting data in their internal state and implementing business logic in the form of methods:

In this example we have a Rectangle class that stores its height and width in properties and exposes a `getArea` method to calculate the total area.

```ts
class Rectangle {
  constructor(private width: number, private height: number) {}

  getArea(): number {
    return this.width * this.height;
  }
}

const rectangle = new Rectangle(4, 6);
console.log(rectangle.getArea());
```

In this other example we have a pure `getArea` function that receives a `Rectangle` type object and returns the total area.

```ts
interface Rectangle {
  width: number;
  height: number;
}

function getArea(rectangle: Rectangle): number {
  return rectangle.width * rectangle.height;
}

const rectangle: Rectangle = { width: 4, height: 6 };
console.log(getArea(rectangle));
```

### Take advantage of functions as first-class objects

As we've already seen, in TypeScript functions are first-class objects, which means they can be assigned to variables, passed as parameters, or returned as results of other functions.

It's true that this flexibility can lead developers to write true aberrations, but if used properly, the resulting code is much more elegant than in languages that don't support this type of behavior.

The typical example that comes to mind when talking about functions as first-class objects are the `filter`, `map`, `reduce`, or `forEach` functions used on arrays to, for example, filter their elements according to a specific criterion:

```ts
const numbers = [1, 2, 3, 4, 5, 6, 7, 8];
// The filtering function is injected dynamically
const evenNumbers = numbers.filter((num) => num % 2 === 0);
console.log(evenNumbers); // Output: [2, 4, 6, 8]
```

However, the key concept to understand is that having functions as objects greatly facilitates **dependency injection**.

Dependency Injection is a design pattern and a fundamental concept in software development that promotes decoupling and modularity in a system. **Instead of a component or class directly creating its dependencies, Dependency Injection allows these dependencies to be provided from outside**. This means that a component doesn't need to know the concrete implementations of its dependencies, but only their interfaces. This facilitates flexibility and behavior change, since different implementations can be easily swapped without affecting the logic of the component that uses them.

Let's take an example. Suppose we have an application that has two dependencies: a `Logger` object used to save logs and a `Repository` object that encapsulates the data access layer.

In this example, the `createApp` function directly knows `Logger` and `Repository` since it imports them and has an explicit dependency on them.

```ts
import { Logger } from '@/services/logger.ts'
import { Repository } from '@/repositories'

function createApp() {
  const logger = new Logger();
  const dataService = new Repository();

  return {
    start: () => {
      const data = dataService.fetchData();
      logger.log(`Application started. Data: ${data.data}`);
    },
  };
}
```

However, TypeScript allows injecting dependencies to break that coupling:

```ts
interface ILogger {
  log: (message: string) => void;
}

interface IRepository<TData> {
  fetchData: () => TData;
}

function createApp(logger: ILogger, repository: IRepository) {
  return {
    start: () => {
      const data = repository.fetchData();
      logger.log(`Application started. Data: ${data.data}`);
    },
  };
}
```

We see that the `createApp` function no longer depends on any concrete object and now depends on interfaces. Additionally, it receives both objects already initialized, so it doesn't need to know the parameters the constructor receives or need to know anything about how to create these objects.

## Summary

In this section, we've reviewed the different programming paradigms that have existed throughout history.

We started by seeing how the first programmers faced the need to write increasingly complex programs and how languages evolved to meet that need, resulting in three fundamental paradigms: imperative programming, functional programming, and object-oriented programming.

For each of these paradigms, we reviewed their fundamental characteristics and made an assessment of their pros and cons.

Finally, since TypeScript offers features from all of them, we offer a series of tips about which language features and which approach to use in frontend development.

### Key points

- Machines only understand binary; languages and paradigms are designed to be understood by humans.
- Structured programming proposes that it's sufficient to have sequence, selection, and repetition.
- Functional programming presents concepts like immutability and pure functions, which help us write programs that are easier to understand and test.
- Object-oriented programming emphasizes concepts like abstraction and modularity.
- Languages like TypeScript offer different options from multiple paradigms, but it's important to choose the right approach for each case.