# Medir para mejorar

> *"Lo que no se define no se puede medir. Lo que no se mide, no se puede mejorar. Lo que no se mejora, se degrada siempre."*
>
> \- Lord Kelvin

Uno de los primeros pasos que tendremos que dar durante nuestro camino hacia una buena arquitectura es establecer una serie de métricas formales que nos ayuden a valorar de forma objetiva su calidad. Generalmente, los programadores hacen referencia a términos como acoplamiento, código espagueti, dependencias o cohesión de una forma vaga y poco precisa.

Para intentar romper con esta tendencia, vamos a dedicar este capítulo a analizar conceptos como dependencia, acomplamiento, cohesión, y *conacimiento*, palabra que, por cierto, no he logrado traducir de forma satisfactoria.

## Dependencias

Como hemos visto, una de las principales responsabilidades de la arquitectura de software consiste en organizar y gestionar las dependencias que existen entre los distintos componentes del software. Las dependencias, en este contexto, son conexiones y relaciones entre los diferentes elementos del sistema, sean funciones, clases, módulos o incluso sistemas externos.

Si bien las dependencias son un concepto abstracto, su correcta gestión y estructuración son fundamentales para lograr un sistema robusto y de calidad. Una dependencia puede entenderse como **una relación en la que un componente requiere usar otro para poder funcionar correctamente**. Por ejemplo, una función puede depender de los resultados generados por otra función, una clase puede depender de otra clase para acceder a sus propiedades o métodos.

La forma en que se establecen las dependencias tiene un impacto directo en la arquitectura del sistema. Un diseño adecuado busca minimizar el acoplamiento entre los componentes, es decir, reducir la cantidad de dependencias directas entre ellos. Por otro lado, se busca fomentar la cohesión, que implica agrupar elementos relacionados para garantizar que cada componente tenga una responsabilidad clara.

Para evaluar y comprender las dependencias de un software de manera precisa, es necesario contar con un enfoque formal y herramientas adecuadas. El conocimiento profundo del sistema y su estructura permite identificar y analizar las dependencias existentes, lo que facilita la toma de decisiones informadas durante el diseño y desarrollo del software. Además, medir las dependencias de forma cuantitativa brinda una visión más objetiva de la complejidad del sistema y permite identificar posibles mejoras en términos de acoplamiento y cohesión.

Actualmente, una de las mejores métricas para cuantificar las dependencias de un sistema es el *conacimiento*, que aporta un extra de detalle a las métricas clásicas de acoplamiento y cohesión. Además, veremos cómo podemos utilizar los diagramas de dependencia para visualizar y analizar las dependencias de un sistema de forma gráfica.

## Acoplamiento y Cohesión

Cuando se analiza el sofware, de forma histórica es muy común centrarse en dos métricas: El acoplamiento y la cohesión.

Estos términos fueron originalmente introducidos en la década de los 70 por [Wayne Stevens](<https://en.wikipedia.org/wiki/Wayne_Stevens_(software_engineer)>), [Glenford Myers
](https://en.wikipedia.org/wiki/Glenford_Myers) y [Larry Constantine](https://en.wikipedia.org/wiki/Larry_Constantine) en su artículo [Structured design](https://ieeexplore.ieee.org/document/5388187) y explicados en detalle en el libro homónimo [Structured Design: Fundamentals of a Discipline of Computer Program and Systems Design](https://www.amazon.com/Structured-Design-Fundamentals-Discipline-Computer/dp/0138544719). Concretamente en los capítulos 6 y 7 se explica en detalle el concepto de acoplamiento y cohesión.

A grande rasgos, podemos decir que el acoplamiento mide la fuerza de las dependencias que existen entre diferentes módulos de un sistema y la cohesión mide la fuerza de las dependencias dentro de un mismo módulo. Por lo general una buena arquitectura buscará un acoplamiento bajo y una cohesión alta.

### Acoplamiento

El acoplamiento, se define originalmente como *"la medida de la fuerza de la asociación establecida por una conexión de un módulo a otro."*, en otras palabras, dado un módulo A y un módulo B, el acoplamiento mide cuanto necesita el modulo A conocer sobre el modulo B para funcionar correctamente.

En el grado más bajo de acomplamiento encontramos módulos totalmente independientes, es decir, módulos que no necesitan conocer nada sobre otros módulos para funcionar correctamente. Por ejemplo un módulo que se encarga de sumar dos números no necesita conocer nada sobre el módulo que se encarga de multiplicar dos números.

```ts
// sumar.ts
function sum(a: number, b: number): number {
  return a + b;
}
```

```ts
// multiplicar.ts
function multiply(a: number, b: number): number {
  return a * b;
}
```

Un ejemplo de acoplamiento ligeramente superior sería un archivo `Calculadora.ts` que depende de los módulos `sumar.ts` y `multiplicar.ts` para funcionar correctamente.

```ts
// Calculadora.ts
import { sum } from "./sumar";
import { multiply } from "./multiplicar";

// ...
```

Cambios en los módulos `sumar.ts` y `multiplicar.ts` pueden afectar al módulo `calculadora.ts` por lo que decimos que existe un acoplamiento entre ellos.

### Cohesión

La cohesión es una métrica que mide la fuerza de la relación entre las piezas de dentro de un mismo módulo. Es decir, un módulo tiene alta cohesión si todas sus piezas están *relacionadas* entre sí y baja cohesión en caso contrario.

Por ejemplo, un archivo `calculadora.js` tendrá alta cohesión si todas sus funciones están relacionadas con el cálculo de operaciones matemáticas.

```ts
// calculadora.ts
function sum(a: number, b: number): number {
  return a + b;
}

function multiply(a: number, b: number): number {
  return a * b;
}

function divide(a: number, b: number): number {
  return a / b;
}
```

Sin embargo, si añadimos una función `login` que se encarga de obtener un token de inicio de sesión, el módulo `calculadora.ts` perderá cohesión porque empezaremos a tener conceptos mezclados.

```ts
// calculadora.ts
function sum(a: number, b: number): number {
  return a + b;
}

function multiply(a: number, b: number): number {
  return a * b;
}

function divide(a: number, b: number): number {
  return a / b;
}

function login(username: string, password: string): void {
  return fetch("https://api.example.com/login", {
    method: "POST",
    body: JSON.stringify({ username, password }),
  });
}
```

Por desgracia en el propio libro reconocen que la única forma de balancear correctamente acoplamiento y cohesión es mediante la experiencia y el sentido común. En mi caso, tras haber trabajado con diferentes equipos y en diferentes proyectos, he desarrollado una serie de intuiciones que me ayudan a tomar decisiones, pero por mucho que lo intente no soy capaz de escribir una heurística objetiva.

En general nos interesa que nuestros módulos tengan un acoplamiento bajo y una cohesión alta. Para lo primero buscamos "módulos predecibles", es decir, módulos con un comportamiento fácil de adivinar y con unas interfaces intuitivas que no requieran demasiado esfuerzo por parte del programador. Para lo segundo buscamos "sentido común". Si un código se encarga de acceder a los datos de los usuarios en el servidor probablemente tenga sentido situarlo en `users-repository.ts` y no en `calculadora.ts`.

También es interesante separar el sistema por *capas* y no mezclar interfaz de usuario con acceso a datos.


Acoplamiento y cohesión son conceptos relativamente abstractos y rara vez se miden de forma objetiva. Por ello, en el siguiente apartado veremos una métrica, que en mi opinión, ofrece una forma efectiva para razonar sobre las dependencias existentes en un sistema.

## *Conacimiento*

El *conacimiento* es un concepto introducido por Mellir Page Jones en su artículo [Comparing Techniques by Means of Encapsulation and Connasence](https://dl.acm.org/doi/pdf/10.1145/130994.131004) y desarrollado en el capítulo 8 de su libro [What Every Programmer Should Know About Object-Oriented Design](https://www.amazon.com/Every-Programmer-Should-Object-Oriented-Design/dp/0932633315).

**Nota sobre el término *conacimiento***

En el propio *paper* Mellir hace una mención a la elección del término. Basándome en sus palabras he decidido traducirlo como *conacimiento* ya que me parece una traducción más adecuada que otras alternativas como "conocimiento" o "conciencia".

{width: "70%"}
![alt_text](resources/img/2/conacimiento.png)

Terminología aparte, el *conacimiento* es una métrica formal para evaluar las dependencias de un proyecto de *software*. En el artículo se define *conacimiento* de la siguiente forma:

> *Dos elementos de software A y B son connacientes si existe algún cambio en A que haga necesario un cambio en B para preservar el comportamiento del sistema.*

Aunque esta definición sigue siendo bastante ambigua y no dista mucho de la definición de dependencia que hemos dado en este texto, Mellir la completa definiendo diferentes tipos de *conacimiento* en función de las siguientes características:

- **Fuerza:** Cuanto más fuerte sea el conacimiento más difícil es de eliminar y más complicado será de refactorizar. Nos interesa tener un conacimiento débil cuando sea posible.
- **Localidad:** La localidad mide la distancia a la que dos elementos son *conacientes*. Dos líneas dentro de un mismo método tendrán una localidad más cercana que una clase que se utiliza dentro de otro módulo.
- **Grado:** El grado mide el número de entidades que son *conacientes* entre sí. Si una función solo se usa en un lugar tendrá un *conacimiento* de un grado menor que una función que se utilice en miles de líneas en la base de código.

Con estas características podemos establecer una jerarquía en base a la fuerza que nos permite ordenar los diferentes tipos de *conacimiento*.

- Conacimiento estático
  - Conacimiento de nombre
  - Conacimiento de tipo
  - Conacimiento de significado
  - Conacimiento de posición
  - Conacimiento de algoritmo
- Conacimiento dinámico
  - Conacimiento de ejecución
  - Conacimiento de tiempo
  - Conacimiento de valor
  - Conacimiento de referencia

### *Conacimiento* estático

El *conacimiento* estático es aquel que **se puede detectar sin ejecutar el código**, simplemente leyendo el código fuente. A su vez, se distinguen diferentes formas de *conacimiento* estático que listaremos por orden de fuerza creciente.

#### *Conacimiento* de nombre

El *conacimiento* de nombre se produce cuando **múltiples piezas de software deben estar de acuerdo en un nombre o identificador**. Los nombres de los métodos, parámetros o las propias variables son ejemplos de esta forma de *conacimiento*. Si el nombre de un método, de una clase o de unos parámetros cambia, las piezas que lo utilizan deben cambiarse para usar el nuevo nombre. El *conacimiento* de nombre es el más débil y, por lo general, no se puede eliminar, pero se puede controlar su localidad y su grado.

**Ejemplo 1: *Conacimiento* de nombre en el mismo módulo**

```ts
const libros = [];
libros.push("Frontend Architecture");
```

En este ejemplo creamos una variable libros y en la siguiente linea añadimos un libro a la lista.

La primera linea y la segunda tienen *conacimiento* de nombre porque la segunda línea debe conocer el identificador de la variable declarada en la primera linea para funcionar correctamente. O lo que es lo mismo, cambios en el nombre de la variable `libros` obligarán a realizar cambios en la siguiente línea si queremos preservar el comportamiento correcto del sistema.

En este caso el *conacimiento* tiene una localidad muy cercana (se produce en dos líneas consecutivas) y un grado muy bajo (únicamente hay dos lineas involucradas) por lo que es un *conacimiento* muy débil prácticamente imposible de eliminar.

**Ejemplo 2: *Conacimiento* de nombre entre distintos módulos**

En el siguiente fragmento de código vemos la definición de una clase `BookLibrary`. Esta clase tiene un método `addBook` que recibe un parámetro `book` de tipo `Book` que, suponemos, añadirá un libro a la biblioteca.

```ts
export class BookLibrary {
  constructor(name: string, books: Book[]) {}
  addBook(book: Book) {}
}
```

Si queremos crear y usar un nuevo objeto BookLibrary desde otro módulo B. Es necesario que este módulo B conozca al menos el nombre de la clase y sus métodos para poder utilizarla.

```ts
import { BookLibrary } from "./BookLibrary";

const library1 = new booklibrary(); // Error
const library1 = new BookLibrary(); // correcto

library1.pushBook(book1); // Error
library1.addBook(book1); // correcto
```

Decimos que existe un *conacimiento* de nombre entre ambos módulos porque si cambiamos los nombres de `BookLibrary` o `addBook` tendremos que cambiar el código del módulo B para que siga funcionando correctamente.

De nuevo estamos ante un *conacimiento* de una fuerza débil, pero en este caso la localidad es mayor (se produce entre dos módulos diferentes) y el grado es potencialmente infinito, dado que muchos módulos podrían importar `BookLibrary` y tener que cambiar su código si cambiamos el nombre de la clase o de sus métodos.

Por suerte, herramientas como *Typescript* nos permiten detectar errores relacionados en tiempo de compilación, por lo que el *conacimiento* de nombre es relativamente fácil de controlar.

**Ejemplo 3: Variables globales**

Uno de los ejemplos clásicos para ilustrar un *conacimiento* de nombre potencialmente peligroso son las variables globales. Las variables globales presentan *conacimiento* de nombre (dado que para utilizarlas es necesario conocer su identificador) y, por definición, su localidad es «global». Además su grado es potencialmente infinito porque pueden ser utilizadas desde cualquier parte del código. Por todo esto, en una variable global puede requerir cambios en N módulos diferentes.

Imaginemos que la `bookLibrary` es una variable global y que la utilizamos en diferentes módulos. El archivo `library.ts` la inicializa 

```ts
// library.ts

window.bookLibrary = new BookLibrary();
```

y el archivo `file1.ts` la utiliza para añadir un libro.

```ts
// file1.ts
window.bookLibrary.addBook(book1);
```

En este caso, si tenemos typescript utilizado de forma correcta podriamos llegar a detectar errores en tiempo de compilación. Pero en caso contrario, si cambiamos el nombre de la variable `bookLibrary` o de sus métodos, es posible que algun archivo utilice la variable global de forma incorrecta y no se detecte hasta tiempo de ejecución o incluso que otro archivo sin querer sobreescriba esa variable global cambiando por completo el comportamiento del sistema.


#### *Conacimiento* de tipo

El *conacmiento* de tipo se produce cuando **múltiples piezas deben estar de acuerdo en el tipo de datos de una entidad.** Los argumentos de las funciones son un ejemplo sencillo de esta forma de *conacimiento*. Por ejemplo, si una función originalmente acepta un *array* de elementos y se modifica para recibir un conjunto (*set*) en su lugar, todas las llamadas a esa función deben ser ajustadas para asegurar que el sistema siga funcionando correctamente.

**Ejemplo: Conacimiento de tipo**

Imaginemos un archivo `library.service.ts` que exporta una función `createLibrary` que recibe un *array* de libros.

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

// La función createLibrary espera un array de libros
const library = createLibrary([book1, book2]); 
```

Si se produce un cambio de tipo en el parámetro `books` de la función `createLibrary` de forma que reciba un conjunto en lugar de un *array*...

```ts
// library.service.ts

export function createLibrary(books: Set<Book>) {
  // ...
}
```

...se deben realizar cambios en `file1.ts` para mantener el comportamiento del *software*.

```ts
// file1.ts
import { createLibrary } from "library.service.ts";

const book1 = new Book("Frontend Testing");
const book2 = new Book("Frontend Architecture");

// El array es sustituido por un conjunto
const library = createLibrary(new Set([book1, book2]));
```

Este tipo de *conacimiento* es muy similar al de nombre y por lo general es difícil de eliminar. Además no supone un gran problema dado que los analizadores estáticos pueden detectar errores relacionados en tiempo de compilación.

#### *Conacimiento* de significado

El *conacimiento* de significado se produce cuando **múltiples piezas deben ponerse de acuerdo en el significado de un valor concreto.**.

A diferencia de los tipos o de los nombres, los errores en el significado de los valores no se puede detectar de forma automática. Una variable "volumen" con un valor 1 podría ser correcta o incorrecta en función del significado que le demos a ese valor. 

Si el volumen es un valor entre 1 y 100 y queremos representar el volumen mínimo, el valor 1 sería correcto. Sin embargo, si el volumen es un valor entre 0 y 1 y queremos representar el volumen mínimo, el valor 1 sería incorrecto.


**Ejemplo 1: Asignando números a roles**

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

En este ejemplo los valores primitivos `1` y `2` se están utilizando para representar roles de usuarios. De forma implícita, el código está asumiendo que los valores `1` y `2` representan los roles de `invitado` y de `lector` respectivamente y que esos roles no tienen permiso para añadir libros a la librería.

Decimos por tanto que hay un *conacimiento* de significado en estos valores, dado que las diferentes piezas de nuestro software deben conocer el significado de estos valores para funcionar correctamente de forma que si cambiamos la asignación de roles y decidimos que `1` significa «lector» y `2` significa «administrador» tendremos que cambiar el código de la función `addBookToLibrary` para que siga funcionando correctamente.

Este tipo de *conacimiento* es más peligroso que los anteriores porque los analizadores estáticos no pueden detectarlo. La buena noticia es que podemos transformarlo en *conacimiento* de tipo o *conacimiento* de nombre de diferentes formas, por ejemplo transformándo los valores en constantes:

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

En el código refactorizado podemos ver cómo hemos reducido la fuerza del *conacimiento*. Tras el refactor, el código de la función `addbookToLibrary` tendrá que cambiar si cambiamos el nombre o el tipo de las constantes utilizadas para representar los roles, pero no tendrá que hacerlo si cambiamos sus valores concretos.

**Ejemplo 2: Unidades monetarias**

Otro ejemplo frecuente de *conacimiento* de significado aparece de forma recurrente cuando hablamos de dinero. Observemos el siguiente código:

```ts
const price = 10.5;
```

¿En qué moneda se expresa el precio? De forma implícita nuestro código está asumiendo que el significado del número `price` está expresado en euros. Si de un día para otro el equipo de producto decide que hay que expandirse a Estados Unidos y que tenemos que modificar el código para que los precios estén expresados en dólares y en euros es posible que tengamos que hacer cambios todas partes debido a este *conacimiento* de significado.

Una posible solución (que puede traer problemas de [YAGNI](https://es.wikipedia.org/wiki/YAGNI)) es hacer este significado explícito en el código, por ejemplo creando un objeto `Price` que incluya de forma explícita la divisa y la cantidad.

```ts
import { Price, USD, EUR } from "money";

const priceUSD = Price(10.5, USD);
const priceEUR = Price(9.5, EUR);
```

#### *Conacimiento* de posición

El *conacimiento* de posición se produce cuando **múltiples piezas tienen que ponerse de acuerdo en el órden de valores.**

Veámoslo con ejemplos.

**Ejemplo: *Conacimiento* de posición en React *useState***

Un ejemplo de *conacimiento* de posición lo tenemos en [la función `useState` de React](https://es.react.dev/reference/react/useState). Esta función devuelve un *array* con dos posiciones. La primera posición contiene una referencia al estado y la segunda una función que permite actualizarlo de forma reactiva.

```ts
const [state, setState] = useState("dummy_state");
```

Cualquier pieza que utilice la función `useState` tiene que saber que el primer parámetro contiene el estado y el segúndo contiene un setter. Es necesario por tanto, conocer el órden de los valores para poder utilizarlos de forma correcta.

En Typescript se podría eliminar este *conacimiento* de forma sencilla devolviendo en lugar de un *array* un objeto donde el orden de los valores no importa. De esta forma transformamos el *conacimiento* de posición en *conacimiento* de nombre y tipo.

```ts
const { state, setState } = useStateConnasence("dummy_state");
```

**Ejemplo: Argumentos de funciones**

Este es un tema bastante polémico. Hay personas que argumentan que el orden de los argumentos que reciben las funciones sirven para representar la importancia de los mismos. En mi caso soy bastante radical y veo conacimiento de posición por todas partes, por lo que cuando escribo código, en muchas ocasiones mis funciones reciben un único parámetro `args`.

Imaginemos una función `sendEmail` con diferentes parámetros ordenados:

```ts
function sendEmail(
	email: string,
	subject?: string,
	body?: string,
	attachments?: IFile[]) { ... }
```

Cada vez que usemos esa función o leamos código donde se utiliza tendremos que acordarnos de que significan las posiciones de los argumentos. Además, si por algún motivo hay que añadir un parámetro obligatorio tendremos que hacer cambios en la firma de la función y en todas las llamadas a la misma.

```ts
sendEmail(
  "dummy@example.com",
  "This contains connasence of position",
  "was this the body?"
);
```

Para evitar todo esto, suelo utilizar un único parámetro `args` donde incluyo todos los argumentos que necesitan mis funciones:

```ts
interface ISendEmailargs {
	email: string;
	attachments?: IFile[];
	body?: string;
	subject?: string;
}

function sendEmail(args: ISendEmailargs) {...}
```

De esta forma queda claro al utilizar la función que valor tiene cada parámetro, el orden no importa y se pueden añadir nuevos argumentos sin problema.

```ts
sendEmail({
  email: "dummy@email.com",
  subject: "This has no connasence",
});
```

#### *Conacimiento* de algoritmo

El *conacimiento* de algoritmo se produce cuando **múltiples piezas deben ponerse de acuerdo en un determinado algoritmo para funcionar.** Aunque este *conacimiento* puede parecer obvio, puede causar errores, ya que es bastante difícil de detectar.

**Ejemplo: Comprobar número DNI**

Todos los ciudadanos españoles tienen asignado un número asociado a su *Documento Nacional de Identidad* o DNI acompañado de un dígito de control. Para obtener el dígito de control basta [realizar el módulo 23 del número del DNI y asignar la letra correspondiente](https://es.wikibooks.org/wiki/Algoritmia/Algoritmo_para_obtener_la_letra_del_NIF) de la siguiente lista: `TRWAGMYFPDXBNJZSQVHLCKE`.

Si en nuestro código tenemos una función llamada `addControlDigit` y otra función llamada `checkDNI`. La primera se encarga de añadir el dígito de control y la segunda de comprobar si el DNI es válido. 

```ts
function addControlDigit(dni: number): string {
	// ... Calcular el valor de la letra del DNI
	return dni + letraDNI;
}


function checkDNI(dni: string): boolean {
	// ... Comprobar el valor de la letra del DNI
	return isValid;
}

```
Podemos decir que incluso aunque no exista una dependencia explícita entre ambas funciones existe un *conacimiento* de algoritmo entre ellas ya que si se decide cambiar el algoritmo tendrán que cambiarse ambas funciones a la vez para preservar la corrección del sistema.

**Ejemplo: Codificación y decodificación de caracteres**

Otro ejemplo clásico de *conacimiento* de algoritmo es la codificación y decodificación de caracteres. Por ejemplo, a la hora de abrir un archivo en *node.js* hay que especificar la codificación utilizando el parámetro `encoding`.

Si un archivo se guarda en formato `base64` y se decodifica utilizando otra codificación `utf8` es probable que nos encontremos con errores, a causa de un *conacimiento* de algoritmo entre los módulos `readFile` y `writeFile`.

```js
const contents = await readFile(filePath, { encoding: "utf8" });
```

### *Conacimiento* dimámico

El *conacimiento* dinámico solo puede ser detectado en tiempo de ejecución, por lo que es más fuerte que el estático. Aunque personalmente considero que el *conacimiento* de algoritmo entraría sin problemas dentro de esta categoría, la mayoría de la literatura solamente incluye el *conacimiento* de ejecución, el de tiempo, el de valor y el de referencia.

#### *Conacimiento* de ejecución

El *conacimiento* de ejecución se produce cuando **dos piezas deben ponerse de acuerdo en el orden de ejecución de un determinado conjunto de instrucciones.** Este tipo de *conacimiento* es, por definición, muy común en programación imperativa y casi inexistente en programación funcional. Es importante destacar que en muchas ocasiones es imposible de eliminar y es perfectamente válido tenerlo a nivel local.

**Ejemplo 1: Bucles**

En el siguiente bucle tenemos un *conacimiento* de ejecución entre la línea 3 y la línea 4 dado que al intercambiar estas instrucciones variaríamos el comportamiento del sistema.

```ts
while (i < numbers.length) {
  total += numbers[i];
  i++;
}
```

**Ejemplo 2: Condiciónes de carrera**

Imaginemos este componente en *React*. Cada vez que cambia la propiedad `id` se ejecutará el *callback* de `useEffect` y se actualizará el estado con nuevos datos.

```tsx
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

Sin embargo, este código presenta una pequeña condición de carrera. Nadie nos garantiza que el *fetch* se resuelva en orden y se puede dar el caso de que una primera petición se resuelva después de una segunda petición.

![alt_text](resources/img/2/race_condition.png)

1. El componente padre cambia la propiedad ID del DataDisplayer.
2. DataDisplayer lanza una petición al servidor con id:1.
3. Inmediatamente después el componente padre vuelve a cambiar el ID a `2`.
4. DataDisplayer lanza otra petición con id:2.
5. Por algún motivo de red (¡más habitual de lo que pensamos!) la petición 2 se resuelve primero.
6. A continuación se resuelve la petición con id:1.
7. El componente se queda en un estado inconsistene debido a el orden de las respuestas.

#### *Conacimiento* de tiempo

El *conacimiento* de tiempo se produce cuando **múltiples elementos deben ponerse de acuerdo en el tiempo en el que se ejecutarán ciertas órdenes**. A diferencia del *conacimiento* de la sección previa, donde solamente importa el orden de ejecución, en el *conacimiento* de tiempo se tiene en cuenta el momento exacto o la duración de algún acontecimiento concreto.

**Ejemplo: Refresh tokens**

Cuando nos autenticamos contra un sistema utilizando OAuth es frecuente que obtengamos una respuesta como esta:

```json
{
  "access_token": "AYjcyMzY3ZDhiNmJkNTY",
  "refresh_token": "RjY2NjM5NzA2OWJjuE7c",
  "token_type": "bearer",
  "expires": 3600
}
```

El hecho de que obtengamos un campo llamado `refresh_token` y otro llamado `expires` nos indica que el *token* de acceso caducará después de 3600 segundos (1h). Si estamos utilizando un *token* de acceso para hacer peticiones a una API existe un conacimiento temporal desde el momento en el que obtenemos el *token*.

Este tipo de *conacimiento* es muy difícil de detectar y está escondido en el código. Por ejemplo, un cliente de una API podría estar utilizando un *token* de acceso caducado sin saberlo y no darse cuenta hasta que reciba un error de la API.

```ts
// The client will obtain an access token internally
const client = await ApiClient.create(credentials);
// This call needs to be done before the token expires.
client.getSomeData();
```

**Ejemplo: Mostrar y esconder un *toast***

Otro ejemplo de *conacimiento* temporal más sencillo de entender puede darse en los modales o los *toasts*, donde tenemos que esperar un tiempo concreto antes de esconderlo para que el usuario tenga tiempo a leer su contenido.

```ts
async function showSavedChangesToast() {
  const toast = new Toast("Cambios guardados con éxito");
  // This line and the following one have a temporal connasence.
  await toast.show(2000);
  // We cannot hide the toast before 2 seconds have passed.
  await toast.hide();
}
```

#### *Conacimiento* de valor

El *conacimiento* de valor se produce cuando **existe una condición permanente que obliga a múltiples piezas a ponerse de acuerdo en cómo debe cambiar un cierto valor**. No debemos confundir este tipo de *conacimiento* con el de significado. Mientras el *conacimiento* de significado establece una convención por la cual un valor cualquiera representa un concepto de nuestra lógica de negocio, el *conacimiento* de valor hace referencia a un valor en concreto.

Con el *conacimiento* de significado podemos decir que 1 significa «abierto» y 0 significa «cerrado» e inmediatamente después cambiar la convención y decir que `true` significa «abierto» y `false` significa «cerrado». Con el «conacimiento» de valor diríamos que «la función devolvera un `1` o que la función devolverá un `0`», haciendo referencia a estos valores concretos y no a sus significados. Todo esto se entiende mejor con un ejemplo.

**Ejemplo: Valores relacionados**

Imaginemos una tienda online donde por simplicidad, tenemos un estado donde se almacena el número de items en una tienda física `totalItemsInStore` y el número total de items `totalItems`.

En este caso, `totalItemsInStore` y `totalItems` son valores cuyo cambio debe ser sincronizado. Cada vez que se realiza una venta `sellItem`, ambos, el total de artículos y los artículos en el almacén, deben decrementarse de manera coherente. Similarmente, al recibir nuevo stock `receiveNewStock`, ambos valores deben incrementarse.

Esta sincronización asegura que el estado del inventario refleje con precisión tanto los recursos disponibles en la tienda como los almacenados, manteniendo la integridad de los datos del sistema de inventario. La falta de atención a esta forma de conacimiento puede llevar a inconsistencias en el inventario, como tener más artículos vendidos que los disponibles o más en el almacén de lo que se ha registrado, lo cual subraya la importancia de diseñar cuidadosamente estas interdependencias.

En este caso es relativamente fácil de detectar porque es un conacimiento local, pero la cosa podría complicarse mucho si este tipo de conacimiento se produce en piezas aparentemente inconexas del sistema.

```ts
type InventoryState = {
    totalItemsInStore: number;
    totalItems: number;
};

function sellItem(state: InventoryState): InventoryState {
    return {
        totalItemsInStore: state.totalItemsInStore - 1,
        totalItems: state.totalItems - (state.totalItems - 1),
    };
}

function receiveNewStock(state: InventoryState, quantity: number): InventoryState {
    return {
        totalItemsInStore: state.totalItemsInStore + quantity,
        totalItems: state.totalItems + quantity,
    };
}
```

**Ejemplo: Valores *hard-coded** en los tests*

Un ejemplo clásico para ilustrar el *conacimiento* de valor es el de los test, donde es habitual jugar con ciertos valores predefinidos para comprobar si el resultado de un test es el adecuado. Por ejemplo, el siguiente fragmento de código contiene un test unitario de una función `sum` que suma los valores de un *array*:

```ts
test("should sum array values", () => {
  const actual = sum([1, 4]);
  expect(actual).toEqual(5);
});
```

Obsérvese que **no hay ningún significado asociado a los números y son los valores concretos los que dan coherencia al código**. Decimos, por tanto, que existe un *conacimiento* local entre el valor 5 de la línea 3 y los valores 1 y 4 de la línea 2. Es, por tanto, el valor exacto de cada número el que genera el *conacimiento* entre las diferentes instrucciones.

#### *Conacimiento* de identidad

El *conacimiento* de identidad se produce cuando **múltiples piezas tienen que ponerse de acuerdo en las referencias a un objeto concreto**. Es históricamente una de las causas más frecuentes de errores en Javascript, hasta el punto de que muchas personas adoptan un estilo de programación inmutable.

**Ejemplo: Referencias a objetos**

En este ejemplo, `crearUsuario` crea un nuevo usuario con una configuración predeterminada. Sin embargo, ambos usuarios, `usuario1` y `usuario2`, están utilizando la misma referencia al objeto `configuracionPorDefecto`. Cuando `usuario1` cambia su tema a 'oscuro', este cambio también afecta a `usuario2`, ya que ambos comparten la misma referencia de configuración.


```ts
function crearUsuario(nombre, configuracion) {
    return {
        nombre: nombre,
        configuracion: configuracion
    };
}

let configuracionPorDefecto = {
    idioma: 'español',
    tema: 'claro'
};

let usuario1 = crearUsuario('Alice', configuracionPorDefecto);
let usuario2 = crearUsuario('Bob', configuracionPorDefecto);

console.log('Configuración inicial de Alice:', usuario1.configuracion);
console.log('Configuración inicial de Bob:', usxuario2.configuracion);

// Cambio de tema en el usuario1 afecta al usuario2 !
usuario1.configuracion.tema = 'oscuro';

console.log('Configuración de Alice después del cambio:', usuario1.configuracion);
console.log('Configuración de Bob después del cambio de Alice:', usuario2.configuracion);
```

Decimos por tanto que existe un *conacimiento* de identidad entre `usuario1` y `usuario2` porque ambos comparten la misma referencia al objeto `configuracionPorDefecto`. Si queremos evitar este *conacimiento* podemos crear una nueva referencia al objeto `configuracionPorDefecto` clonando este objeto cada vez que llamamos a `crearUsuario`.


### Reglas del conacimiento

Una vez hemos visto los diferentes tipos de conacimiento y antes de hablar sobre consideraciones de diseño, es esencial comprender las reglas fundamentales que rigen el concepto de conacimiento. Estas reglas, derivadas y expandidas por Jim Weirich a partir de las guías de Meilir Page-Jones, forman la base para evaluar y mejorar la calidad del código en cualquier proyecto de software.

#### Regla de Fuerza (RoS)

Esta regla nos insta a crear el conacimiento más débil posible dentro de nuestro código. La "fuerza" de el conacimiento se mide por lo difícil que es detectar y refactorizar la dependencia. En el contexto de TypeScript, esto significa preferir dependencias explícitas y fácilmente identificables, como las tipificaciones fuertes y claras, sobre las implícitas o menos obvias.

#### Regla de Localidad (RoL)

La RoL sugiere que el código estrechamente relacionado puede tener formas más fuertes de conacimiento, mientras que el código más distante debe esforzarse por tener una conacimiento más débil. Esta regla impacta directamente en cómo estructuramos nuestro código en archivos y carpetas, promoviendo una organización que refleje la proximidad de las relaciones entre componentes. En proyectos de frontend, esto puede traducirse en agrupar componentes estrechamente relacionados en el mismo módulo o paquete.

#### Regla de Grado (RoD)

La Regla de Grado (RoD) establece que elementos con un alto grado de conacimiento son más difíciles de comprender y modificar que aquellos con un grado bajo. En TypeScript, esto se traduce en esforzarse por mantener las variables con un [scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope) lo más local posible.

#### Regla de Estabilidad (RoS)

Esta última regla es particularmente útil cuando no es posible seguir las primeras tres reglas. Indica que si un elemento tiene una forma fuerte, baja localidad y alto grado de conacimiento, entonces debería cambiar muy poco, si es que cambia. Esto subraya la importancia de programar utilizando interfaces y APIs que sean estables y predecibles a lo largo del tiempo.

## Diagramas de dependencias

Tras haber explorado el concepto de dependencias y establecido una métrica formal para cuantificarlas, es crucial introducir una herramienta que nos permita representarlas gráficamente: el diagrama de dependencias.

Los diagramas de dependencias son representaciones gráficas que ilustran las relaciones de dependencia entre los distintos componentes de un sistema de software. Estos diagramas facilitan la visualización de cómo los elementos del sistema se interconectan y dependen mutuamente, proporcionando una visión clara y concisa de la estructura del sistema.

Estos diagramas se componen de dos elementos fundamentales:

- **Nodos**: Representan los componentes del sistema, tales como funciones, clases, módulos, o incluso sistemas externos.
- **Flechas:** Ilustran las dependencias entre los nodos. Una flecha que va de A a B indica que A depende de B.


Al utilizar diagramas de dependencias, se pueden identificar de forma rápida y visual las interdependencias entre los componentes del sistema. Esto proporciona una comprensión clara de cómo los cambios en un componente pueden afectar a otros componentes relacionados. Además, los diagramas de dependencias facilitan la identificación de componentes altamente acoplados o con dependencias excesivas, lo que puede indicar oportunidades de mejora en la arquitectura del sistema.

![Diagrama de dependencias](resources/img/1/dependencias.png)


Aunque existen herramientas y librerías diseñadas para analizar el código fuente y construir automáticamente diagramas de dependencias, a día de hoy, no he encontrado ninguna que cumpla completamente con mis expectativas. No obstante, [Madge](https://github.com/pahen/madge) puede ser una opción útil para obtener una visión general rápida de las dependencias entre módulos en proyectos frontend.

Sin embargo, en muchas situaciones, especialmente cuando se busca entender con precisión las dependencias complejas o se desea analizar específicamente los tipos de conacimiento en el diseño de software, mi recomendación es optar por el dibujo manual de los diagramas. Una herramienta para esto es [Excalidraw](https://excalidraw.com/) donde tendremos una pizarra virtual sobre la que representar diagramas de dependencias personalizados.


## Resumen

En este capítulo, hemos visto la importancia de definir métricas formales para evaluar la calidad de la arquitectura de software. Nos hemos centrado en conceptos críticos como dependencia, acoplamiento, cohesión, y conacimiento, ofreciendo una perspectiva detallada sobre cómo estas métricas influyen en la robustez y calidad del sistema. Hemos hecho énfasis en la necesidad de comprender y gestionar adecuadamente las dependencias entre componentes del software, argumentando que una gestión eficaz de estas relaciones es fundamental para minimizar el acoplamiento y maximizar la cohesión, conduciendo así a una arquitectura más limpia y mantenible.

Hemos introducido el conacimiento como una métrica avanzada para cuantificar las dependencias, destacando su utilidad para evaluar el acoplamiento y la cohesión de manera más detallada. Además, hemos mencionado los diagramas de dependencias como herramienta gráfica para visualizar las relaciones de alto nivel entre las piezas de un sistema.
