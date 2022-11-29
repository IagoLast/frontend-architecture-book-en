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

Aunque esta definición es bastante ambigua y no dista mucho de la definición de dependencia que hemos dado en este texto, Mellir se aventura a definir diferentes tipos de conacimiento y establece las siguientes características:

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

```ts
// file1.ts
import { createLibrary } from "library.service.ts";

const book1 = new Book("Frontend Testing");
const book2 = new Book("Frontend Architecture");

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

```ts
function addBookToLibrary(
  library: ILibrary,
  book: IBook,
  user: IUser
) {
  if (user.role === 1) {
    throw Error(`You don't have permissions`);
  }

  if (user.role === 2) {
    throw Error(`You don't have permissions`);
  }

  library.add(book);
}
```

En este ejemplo los valores primitivos de javascript 1 y 2 se están utilizando para representar roles de usuarios.
Este tipo de conacimiento es más peligroso porque los analizadores sintácticos o Typescript no pueden detectarlo. La buena noticia, es que podemos transformarlo en conacimiento de tipo o de nombre transformándolo en una constante:

```ts
import { GUEST, READER } from "constants/roles";

function addBookToLibrary(
  library: ILibrary,
  book: IBook,
  user: IUser
) {
  if (user.role === GUEST) {
    throw Error(`You don't have permissions`);
  }

  if (user.role === READER) {
    throw Error(`You don't have permissions`);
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

Un ejemplo claro de conacimiento de posición lo tenemos en la función `useState` de React. Esta función devuelve un array con dos posiciones. La primera posición contiene una referencia al estado y la segunda una función que permite actualizarlo de forma reactiva.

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
function sendEmail(
	email: string,
	subject?: string,
	body?: string,
	attachments?: IFile[]) { ... }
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

El conacimeinto de algoritmo se produce cuando múltiples piezas deben ponerse de acuerdo en un determinado algoritmo para funcionar. Aunque este conacimiento puede parecer obvio, puede causar errores ya que es bastante difícil de detectar.

**Ejemplo Comprobar número DNI**

Todos los ciudadanos españoles tienen asignado un número asociado a su _Documento Nacional de Identidad_ o DNI. Este número se suele acompañar de un dígito de control.

Para obtener el dígito de control basta realizar el módulo 23 del número del DNI y asignar el la letra correspondiente de la siguiente lista: `TRWAGMYFPDXBNJZSQVHLCKE`.

Si en nuestro código tenemos una función llamada `addCheckDigit` y otra función llamada `checkDNI` estas dos funciones son conacientes entre sí incluso aunque no existan dependencias explícitas entre ellas.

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

Si se decide cambiar el algoritmo tendrán que cambiarse ambas funciones a la vez para preservar la corrección del sistema.

**Ejemplo: Encoding**

Otro ejemplo clásico de conacimiento de algoritmo es la codificación y decodificación. Por ejemplo a la hora de abrir un archivo en node hay que especificar el la coficicación utilizando el parámetro `encoding`.

Si un archivo se guarda en formato `ascii` y se decodifica utilizando otra codificación es probable que nos encontremos con errores por lo que tendremos conacimiento de algoritmo entre `readFile` y `writeFile`.

```js
const contents = await readFile(filePath, { encoding: "utf8" });
```

### Conacimiento dimámico

El conacimiento dinámico sólo puede ser detectado en tiempo de ejecución, por lo que es más fuerte que el estático. Aunque personalmente considero que el conacimiento de algoritmo entraría dentro de esta categoría, la mayoría de la literatura sólamente incluye el conacimiento de ejecución, de tiempo, de valor y de referencia.

#### Conacimiento de ejecución

El conacimiento de ejecución se produce cuando dos piezas deben ponerse de acuerdo en el orden de ejecución de un determinado conjunto de instrucciones. Este tipo de conacimiento es, por definición, muy común en programación imperativa y casi inexistente en programación funcional.

Es importante recordar que en muchas ocasiones es imposible de eliminar y es perfectamente válido tenerlo a nivel local.

**Ejemplo: Bucle**

En el siguiente bucle tenemos un conacimiento de ejecución entre la linea 3 y la línea 4 dado que al intercambiar estas instrucciones variaríamos el comportamiento del sistema.

```ts
while (i < numbers.length) {
  total += numbers[i];
  i++;
}
```

**Ejemplo: Condición de carrera**

Imaginemos este componente en react. Cada vez que cambia la propiedad `id` se ejecutará el callback de `useEffect` y se actualizará el estado con nuevos datos.

```jsx
export default function DataDisplayer(props) {
  const [data, setData] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      const response = await fetch(
        `https://swapi.dev/api/people/${props.id}/`
      );
      const newData = await response.json();
      setData(newData);
    };

    fetchData();
  }, [props.id]);

  if (data) {
    return <div>{data.name}</div>;
  }
  return null;
}
```

Sin embargo este código presenta una pequeña condición de carrera. Nadie nos garantiza que el fetch se resuelva en orden y se puede dar el caso de que una primera petición se resuelva después de una segunda petición.

![](resources/img/2/race_condition.png)

1. El componente padre cambia la propiedad ID del DataDisplayer
2. DataDisplayer lanza una petición al servidor con id:1
3. Inmediatamente después el componente padre vuelve a cambiar el ID a `2`
4. Data displayer lanza otra petición con id:2
5. Por algún motivo de red (más habitual de lo que pensamos!) la petición 2 se resuelve primero.
6. A continuación se resuelve la petición con id:1
7. El componente se queda en un estado inconsistene debido a el orden de las respuestas.

#### Conacimiento de tiempo

El conacimiento de tiempo se produce cuando múltiples elementos deben ponerse de acuerdo en el tiempo en el que se ejecutarán ciertas órdenes. A diferencia del conacimiento de la sección previa donde sólamente importa el orden de ejecución, en el conacimiento de tiempo se tiene en cuenta el momento exacto o la duración de algún acontecimiento concreto.

**Ejemplo: Refresh token de oauth**

Cuando nos autenticamos contra un sistema utilizando Oauth es frecuente que obtengamos una respuesta como esta:

```json
{
  "access_token": "AYjcyMzY3ZDhiNmJkNTY",
  "refresh_token": "RjY2NjM5NzA2OWJjuE7c",
  "token_type": "bearer",
  "expires": 3600
}
```

El hecho de que obtengamos un campo llamado `refresh_token` y otro llamado `expires` nos indica que el token de acceso caducará después de 3600 segundos (1h). Si estamos utilizando un token de acceso para hacer peticiones a una API existe un conacimiento temporal desde el momento en el que obtenemos el token.

Este tipo de conacimiento es muy difícil de detectar y está escondido en el código.

```ts
// The client will obtain an access token internally
const client = await ApiClient.create(credentials);
// This call needs to be done before the token expires.
client.doSomething();
```

**Ejemplo: Mostrar y esconder un toast**

Otro ejemplo de conacimiento temporal más sencillo de entender puede darse en los modales o los toasts. Donde tenemos que esperar un tiempo concreto antes de esconderlo para que el usuario tenga tiempo a leer su contenido.

```ts
async function showSavedChangesToast() {
  const toast = new Toast("Cambios guardados con éxito");
  // This line and the following one have a temporal connasence.
  await toast.show(2000);
  // We cannot hide the toast before 2 seconds have passed.
  await toast.hide();
}
```

#### Conacimiento de valor

El conacimiento de valor se produce cuando múltiples piezas tienen que ponerse de acuerdo en cómo debe cambiar un cierto valor. No debemos confundir este tipo de conacimiento con el conacimiento de significado.

Mientras el conacimiento de significado establece una convención por la cual un valor cualquiera representa un concepto de nuestra lógica de negocio el conacimiento de valor hace referencia a un valor concreto.

Con el conacimiento de significado te puedo decir que 1 significa "abierto" y "0" significa cerrado e inmediatamente después cambiar la convención y decir que `true` significa abierto y `false` significa cerrado. Con el conacimiento de valor dirámos que "la función devolvera un `1` o que la función devolverá un `0`, haciendo referencia a valores concretos.

**Ejemplo Valores hard-coded:**

Un ejemplo clásico para ilustrar el conacimiento de valor es el de los tests, donde es habitual jugar con ciertos valores predefinidos para comprobar si el resultado de un tests es el adecuado.

Imaginemos que estamos probando una función que suma un array de números de la siguiente forma:

```ts
test("should sum two numbers when the numbers are positive integers", () => {
  const actual = sum([1, 4]);
  expect(actual).toEqual(5);
});
```

Obsérvese que no hay ningún significado asociado a los números y son los valores concretos los que dan coherencia al programa. Decimos por tanto que existe un conacimiento local entre la el valor 5 de la linea 3 y los valores 1 y 4 de la linea 2. Es por tanto, el valor exacto de cada número el que genera el conacimiento entre las diferentes instrucciones.

#### Conacimiento de identidad

El conacimiento de identidad se produce cuando múltiples piezas tienen que ponerse de acuerdo en las referencias a un objeto. Es históricamente una de las causas más frecuentes de bugs en javascript, haste el punto de que muchas personas adoptan un estilo de programación inmutables.

**Ejemplo: Referencias a objetos**

En javascript se pasan objetos por valor o por referencia. Esto quiere decir

```ts
let a = [1, 2];
let b = a;

b.push(3);

console.log(a); // [1, 2, 3]
```

## Diagramas de dependencias

En este libro se van a utilizar dos tipos de diagramas.

- Diagramas de dependencia. 
  - Simplemente tienen "Piezas" o "Elementos", representados por rectángulos.
  - Relaciones de dependencia. 
    - Representadas por una flecha donde la dirección de la flecha coincide con la de la dependencia.
- Diagramas de secuencia
  - Siguiendo el estandard UML

- https://github.com/pahen/madge
- https://github.com/dyatko/arkit
