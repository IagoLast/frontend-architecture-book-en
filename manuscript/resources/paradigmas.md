# El estado es el enemigo

Recientemente he tenido que tocar un proyecto en el que se utilizan clases con Typescript y he terminado por formar mi opinión: Hay que evitar en la medida de lo posible utilizar clases y favorecer una programación funcional.

Un objeto (en el contexto de la programación orientada a objetos) es una instancia de una con una serie de atributos y métodos definidos.

```ts
class Person {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  greet(name: string) {
    return `Hi ${name}, my name is ${this.firstName}!`;
  }
}

const alice = new Person("Alice");
const bob = new Person("Bob");

alice.greet("Bob"); // Hi Bob, my name is Alice
bob.greet("Alice"); // Hi Alice, my name is Bob
```

?