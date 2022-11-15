# Medir para mejorar

> "Lo que no se define no se puede medir. Lo que no se mide, no se puede mejorar. Lo que no se mejora, se degrada siempre"
>
> \- Lord Kelvin

Uno de los primeros pasos que tendremos que dar durante nuestro camino hacia una buena arquitectura es el de establecer una serie de métricas formales que nos ayuden a valorar de forma objetiva su calidad.

Generalmente los programadores hacen referencia a términos como acoplamiento, código espaguetti, dependencias o cohesión de una forma vaga y poco precisa.

Para intentar romper con esta tendencia, vamos a dedicar este capítulo a definir dos métricas. Por un lado los **diagramas de dependencia** y por otro la "connasence", palabra que por cierto, no he logrado traducir.

## Acoplamiento

## Cohesión

## Conacimiento

El connacimiento es un concepto introducido por Mellir Page Jones en su artículo [Comparing Techniques by Means of Encapsulation and Connasence](https://dl.acm.org/doi/pdf/10.1145/130994.131004) y desarrollado en el capítulo 8 de su libro [What Every Programmer Should Know About Object-Oriented Design](https://www.amazon.com/Every-Programmer-Should-Object-Oriented-Design/dp/0932633315).

**Nota sobre el término "conacimiento".**

En el propio paper Mellir hace una mención a la elección del término. Basándome en sus palabras he decidido traducirlo como _"conacimiento"_ ya que me parece una traducción más adecuada que otras alternativas como "conocimiento" o "conciencia".

{width: "70%"}
![](resources/img/2/conacimiento.png)

Terminología aparte, el conacimiento es una métrica formal para evaluar las dependencias de un proyecto de software. En el artículo se define connacimiento de la siguiente forma:

_"Dos elementos de software A y B son connacientes si existe algún cambio en A que haga necesario un cambio en B para preservar el comportamiento del sistema. "_

Aunque esta definición es bastante ambigua y no dista mucho de la definición de dependencia que hemos dado en este texto Mellir se aventura a definir diferentes tipos de conacimiento y define las siguientes características:

- **Fuerza:** La fuerza mide la facilidad con la que el conacimiento puede ser eliminado. Un conacimiento fuerte es más difícil de refactorizar que un conacimiento débil.
- **Localidad:** La localidad mide la distancia a la que dos elementos son connacientes. Dos lineas dentro de un mismo método tendrán una localidad mas cercana que una clase que se utiliza dentro de otro módulo.
- **Grado:** El grado mide el número de entidades que son conacientes entre si. Si una función solo se usa en un lugar tendra un connacimiento de un grado menor que una función que se utilice en miles de lineas en la base de código.

Con estas características podemos establecer una jerarquía en base a la fuerza que nos permite ordenar los diferentes tipos de conacimiento.

### Conacimiento estático

#### Conacimiento de nombre

El conacimiento de nombre se produce cuando múltiples piezas deben estar de acuerdo en un nombre. Los nombres de los métodos, parámetros o las propias variables son ejemplos de esta forma de conacimiento.

Sí el nombre de un método cambia, las piezas que llaman a ese método deben cambiarse para usar el nuevo nombre.

El conacimiento de nombre es el más débil y por lo general no se puede eliminar pero se puede controlar su localidad y su grado.

**Ejemplo: Analizando conacimiento**

```ts
class BookLibrary {
  constructor(name: string, books: Book[]) {}
  addBook(book: Book) {}
}
```

**Ejemplo: Conacimiento de nombre global potencialmente peligroso**

Las variables globales presentan conacimiento de nombre. Por definición su localidad es "global" y cambiarla puede requerir cambios en módulos diferentes. Además su grado puede crecer indefinidamente y por ello su uso se desaconseja.

**Ejemplo: Conacimiento de nombre local inocuo**

```ts
const libros = [];
libros.push("Frontend Architecture");
```

#### Conacimiento de tipo

El conacmiento de tipo se produce cuando múltiples piezas deben estar de acuerdo en el tipo de una entidad. Los argumentos de las funciones son un ejemplo de esta forma de conacimiento.

Si una función espera un array y lo cambiamos a un Set. Las llamadas a la función deben modificarse para preservar el comportamiento del sistema.

**Ejemplo**

Imaginemos un archivo `library.service.ts` que exporta una función `createLibrary` que recibe un array de libros.

```ts
// library.service.ts

export function createLibrary(books: Book[]) {
  // ...
}
```

Imaginemos que esa función es utilizada en otro archivo `file1.ts`

```
// file1.ts
import {createLibrary} from 'library.service.ts';

const book1 = new Book('Frontend Testing');
const book2 = new Book('Frontend Architecture');

const library = createLibrary([book1, book2]); // <-- Conacimiento de tipo
```

Si se produce un cambio de tipo en el parámetro `books` de la función `createLibrary` de forma que reciba un Set en lugar de un Array...

```ts
// library.service.ts

export function createLibrary(books: Set<Book>) {
  // ...
}
```

...se deben realizar cambios en `file1.ts` para mantener el comportamiento del software.

```
// file1.ts
import {createLibrary} from 'library.service.ts';

const book1 = new Book('Frontend Testing');
const book2 = new Book('Frontend Architecture');

const books = new Set([book1, book2]);

const library = createLibrary(books);
```

#### Conacimiento de significado

El conacimiento de significado se produce cuando múltiples piezas deben ponerse de acuerdo en el significado de un valor concreto.

**Ejemplo: Asignando números a roles**

Imaginemos que el código que se encarga de añadir libros a una librería virtual comprueba el rol del usuario antes de decidir si permite añadir el libro:

```
funciton addBookToLibrary(library: ILibrary, book: IBook, user: IUser) {
	if (user.role === 1) {
		throw Error(`You don't have permissions to add a book to the library`);
	}

	if (user.role === 2) {
		throw Error(`You don't have permissions to add a book to the library`);
	}

	library.add(book);
}
```

En este ejemplo los valores primitivos de javascript 1 y 2 se están utilizando para representar roles de usuarios.
Este tipo de conacimiento es más peligroso porque los analizadores sintácticos o Typescript no pueden detectarlo. La buena noticia, es que podemos transformarlo en conacimiento de tipo o de nombre transformándolo en una constante:

```
import { GUEST, READER } from 'constants/roles';

funciton addBookToLibrary(library: ILibrary, book: IBook, user: IUser) {
	if (user.role === GUEST) {
		throw Error(`You don't have permissions to add a book to the library`);
	}

	if (user.role === READER) {
		throw Error(`You don't have permissions to add a book to the library`);
	}

	library.add(book);
}
```

En el código refactorizado podemos ver cómo hemos reducido la fuerza del conacimiento. El código de la función `addbookToLibrary` tendrá que cambiar si cambiamos el nombre o el tipo de las constantes utilizadas para representar los roles pero no tendrá que hacerlo si cambiamos el valor concreto.

**Ejemplo: Unidades monetarias**

Otro ejemplo frecuente de conacimiento de significado aparece de forma recurrente cuando hablamos de dinero. Observemos el siguiente código:

```ts
const price = 10.5;
```

¿En qué moneda se expresa el precio? De forma implícita nuestro código está asumiendo que el significado de el número `price` está expresado en Euros, dolares o cualquier otra divisa. Si el jefe de producto decide expandirse a estados unidos y que los precios estén expresados en dólares por defecto tendremos que hacer cambios en el software por todas partes debido a este conacimiento de significado.

Una solución sencilla es hacer este significado explícito en el código:

```ts
import { Price, USD } from "money";

const price = Price(10.5, USD);
```

#### Conacimiento de posición

El conacimiento de posición se produce cuando múltiples piezas tienen que ponerse de acuerdo en el órden de valores.

**Ejemplo: useState**

Un ejemplo común es la función `useState` de React que devuelve un array con dos posiciones. La primera posición contiene una referencia al estado y la segunda una función que permite actualizarlo de forma reactiva.

```ts
const [state, setState] = useState("dummy_state");
```

Una forma que tendríamos de eliminar este conacimiento sería devolver un objeto. Donde el orden de los valores no importa, transformando el conacimiento de posición en conacimiento de nombre y tipo:

```ts
const { state, setState } = useStateConasence("dummy_state");
```

**Ejemplo: Argumentos de funciones**

Este es un tema bastante polémico. Hay personas que argumentan que el orden de los argumentos que reciben las funciones sirven para representar la importancia de los mismos. En mi caso soy bastante radical y veo conacimiento de nombre por todas partes, por lo que cuando escribo código mis funciones reciben un único parámetro `args`.

```ts
function sendEmail(email: string, subject?: string, body?: string, attachments?: IFile[]) { ... }
```

Cada vez que usemos esa función o leamos código donde se utiliza tendremos que acordarnos de que significan las posiciones de los argumentos. Además si por algún motivo hay que añadir un parámetro obligatorio tendremos que hacer cambios por todas partes.

```ts
sendEmail(
  "dummy@example.com",
  "This contains connasence of position",
  "was this the body?"
);
```

Por eso en mi experiencia personal es buena idea crear un objeto `args` cuando tenemos más de dos parámetros.

```ts
interface ISendEmailargs {
	email: string;
	attachments?: IFile[];
	body?: string;
	subject?: string;
}

function sendEmail(args: ISendEmailargs) {...}
```

De esta forma queda claro al utilizar la función que valor tiene cada parámetro y no dependemos del orden cuando lo utilizamos:

```ts
sendEmail({
  email: "dummy@email.com",
  subject: "This has no connasence",
});
```

#### Conacimiento de algoritmo

El conacimeinto de algoritmo se produce cuando múltiples piezas deben ponerse de acuerdo en un determinado algoritmo para funcionar.

**Ejemplo Comprobar número DNI**

```ts
funciton addCheckDigit(dni: number): string {
	// ... Calcular el valor de la letra del DNI
	return dni + letraDNI;
}


function checkDNI(dni: string): boolean {
	// ... Comprobar el valor de la letra del DNI
	return isValid;
}

```

**Ejemplo: Encoding**

El ejemplo clásico de conacimiento de algoritmo es el de algoritmos de codificación y decodificación. Por ejemplo a la hora de abrir un archivo en node hay que especificar el la coficicación (encoding).

```js
const contents = await readFile(filePath, { encoding: "utf8" });
```

### Conacimiento dimámico

El conacimiento dinámico sólo puede ser detectado en tiempo de ejecución, por lo que es más fuerte que el estático.

#### Conacimiento de ejecución

El conacimiento de ejecución se produce cuando dos piezas deben ponerse de acuerdo en el orden de ejecución de un determinado conjunto de instrucciones.

- Muy común en programación imperativa
- Poco común en programación funcional
- En muchas ocasiones no se puede eliminar.
- No pasa nada cuando es local
  - Los problemas aparecen cuando es global

**Ejemplo: Bucle**

```ts
while (i < numbers.length) {
  total += numbers[i];
  i++;
}
```

```ts
const total = numbers.reduce((sum, n) => sum + n, 0);
```

#### Conacimiento de tiempo

El conacimiento de tiempo se produce cuando múltiples elementos deben ponerse de acuerdo en el tiempo en el que se ejecutarán ciertas órdenes.

**Ejemplo: Refresh token de oauth**

**Ejemplo: Mostrar y esconder un toast**

```ts
const toast = new Toast("Cambios guardados con éxito");
toast.show();
toast.hide();
```

#### Conacimiento de valor

El conacimiento de valor se produce cuando múltiples piezas tienen que ponerse de acuerdo en cómo debe cambiar un cierto valor. Es importante no confundir este tipo de conacimiento es diferente con el conacimiento de significado.

**Ejemplo Valores hard-coded:**

Un ejemplo clásico para ilustrar el conacimiento de valor es el de los tests, donde es habitual jugar con ciertos valores predefinidos para comprobar si el resultado de un tests es el adecuado.

Imaginemos que estamos probando una función que suma un array de números de la siguiente forma:

```ts
test("should sum two numbers when the numbers are positive integers", () => {
  const actual = sum([1, 4]);
  expect(actual).toEqual(5);
});
```

Existe un conacimiento local entre la el valor 5 de la linea 3 y los valores 1 y 4 de la linea 2. Cabe destacar que ninguno de estos números tiene un significado asociado y es su valor el que genera el conacimiento entre las diferentes instrucciones.

#### Conacimiento de identidad

El conacimiento de identidad se produce cuando múltiples piezas tienen que ponerse de acuerdo en las referencias a un objeto. Es históricamente una de las causas más frecuentes de bugs en javascript, haste el punto de que muchas personas adoptan un estilo de programación en el que solo se utilizan objetos inmutables donde cada operación generará nuevos objetos en lugar de modificar los existentes.

**Ejemplo: Referencias a objetos**

En javascript se pasan objetos por valor o por referencia.

## Diagramas de dependencias

- https://github.com/pahen/madge
- https://github.com/dyatko/arkit
