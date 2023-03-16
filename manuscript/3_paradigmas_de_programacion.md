# Paradigmas de programación

Los paradigmas de programación son una serie de categorías en las que podemos clasificar diferentes filosofías y teorías de programación. Cada uno de ellos tiene sus propios pros y contras. A grandes rasgos podemos decir que un determinado paradigma de programación «limita» lo que se nos permite hacer como programadores.

En este capítulo revisaremos los paradigmas de programación más importantes y estudiaremos su origen, ventajas e inconvenientes. Empezando por orígenes de la programación y terminando por su aplicación en programación _frontend_ moderna donde gracias a lenguajes como Typescript podemos utilizar lo mejor de cada paradigma.

## Un poco de historia

En el año 1936 Reino unido y Alemania se enfrentaban militarmente en lo que hoy en día conocemos como «la segunda guerra mundial». Uno de los grandes dolores de cabeza para el bando Aliado era que los alemanes utilizaban una máquina llamada «Enigma» para cifrar todas sus comunicaciones.

Simplificándolo mucho, podemos decir que la máquina Enigma se trataba de una máquina de escribir que cambiaba las letras en función de la configuración de una serie de rotores. Para descifrar los mensajes escritos con Enigma es suficiente con conocer la configuración original y realizar el proceso inverso, pero si esta configuración se desconoce hay que probar todas las combinaciones posibles hasta que una de ellas resulte en un mensaje con sentido.

Dado que probar todas estas combinaciones a mano en un tiempo razonable era una tarea casi imposible, [Alan Turing](https://es.wikipedia.org/wiki/Alan_Turing), el matemático británico encargado de descifrar los códigos alemanes se planteó construir una máquina que le ayudase en su misión.

Como resultado se creó [el "Bombe"](https://es.wikipedia.org/wiki/Bombe), una máquina que ayudó a los aliados a romper el cifrado de la máquina Enigma, a ganar la guerra y, suponemos, a animar a Turing a proseguir en sus investigaciones sobre lo que él llamaba «Máquinas de computar». La función del Bombe era probar diferentes configuraciones de la máquina Enigma una velocidad sobrehumana hasta dar con la correcta.

Aunque esta máquina funcionaba correctamente, no podría realizar funciones diferentes a su propósito original de descifrar códigos. Turing quería ir más allá y crear una máquina que pudiese realizar cualquier cálculo que se le solicitase.

En 1945 presentó su [propuesta para el desarrollo de un motor de computación automático](https://www.npl.co.uk/getattachment/about-us/History/Famous-faces/Alan-Turing/turing-proposal-Alan-LR.pdf?lang=en-GB) donde se describe detalladamente el funcionamiento y piezas de uno de los primeros ordenadores de la historia.

Una de las ideas brillantes de Turing fue plantear el concepto de lo que hoy en día se conoce como «máquina de turing universal». Una máquina que no tiene una función específica, sino que puede ejecutar cualquier programa gracias a que en su memoria tiene mezclados instrucciones y datos.

Gracias a esta universalidad, el programador puede crear un programa arbitrario y hacer que la máquina lo ejecute, sea descifrar códigos secretos, calcular trayectorias de proyectiles o subir una foto a una red social. Este principio de [máquina Turing universal](https://es.wikipedia.org/wiki/M%C3%A1quina_de_Turing_universal) sigue vigente en los ordenadores modernos, la principal diferencia es que los programas escritos por Turing se almacenaban en forma de tarjetas perforadas y hoy en día disponemos de lenguajes de programación que transforman palabras en «lenguaje máquina».

![Tarjetas perforadas con instrucciones](<resources/img//3/Punch_cards_in_tray_for_Pilot_ACE_computer_built_at_the_National_Physical_Laboratory_c._1950_(9672239226).jpg>)

## Sumando números a bajo nivel

Aunque no es estrictamente necesario creo que es interesante entender cómo funciona un ordenador a bajo nivel y cómo un procesador entiende y ejecuta instrucciones en binario. Conocer esto nos dará perspectiva sobre por qué y para qué surgieron los primeros lenguajes de programación y, sobre todo, qué papel juega la arquitectura de _software_ en todo esto.

### Código binario

Seguro que el lector ha escuchado cientos de veces la frase de «en la informática todo son unos y ceros», pero ¿realmente se ha parado a pensar cómo funciona todo eso? ¿Cómo funciona el código binario? En realidad es muy sencillo, la numeración binaria no es más que una forma de representar los números utilizando dos símbolos, el uno (1) y el cero (0).

En mi experiencia la forma más sencilla de entender el código binario utilizando cubos de agua. Imaginemos 4 cubos de agua que de derecha a izquierda van doblando su capacidad (un litro, dos litros, cuatro litros y ocho litros). Para que sea más claro escribimos un 0 debajo del cubo si este está vacío y escribimos un 1 si está lleno.

![alt_text](resources/img/3/water_1.png)

Al «llenar los cubos» y sumar el total de litros, tendremos el número en base a 10 correspondiente al número en binario escrito debajo. Por ejemplo, si queremos representar el número nueve, en binario será `1001`:

![alt_text](resources/img/3/water_2.png)

Para representar el número 10 tendremos `1010`:

![alt_text](resources/img/3/water_3.png)

Y para representar el 3 tendremos `0011`:

![alt_text](resources/img/3/water_4.png)

Obsérvese que al igual que con nuestros «números tradicionales» los ceros a la izquierda se pueden ignorar. El número ocho se puede respresentar `8` o `00000008`, en binario el número uno se puede representar `1` o `000000000...000001`.

Dado que hacer computadoras que funcionen con cubos y agua no sería demasiado práctico, hoy en día utilizamos transistores y electricidad, pero la idea esencial es la misma.

### Sumando números binarios

Ahora que conocemos el código binario y sabemos que podemos almacenar números utilizando electricidad y transistores me gustaría hacer un ejercicio mental donde diseñamos un pequeño ordenador que recibe instrucciones en binario y ejecutamos un programa de ejemplo para entender la importancia de los lenguajes de programación.

- Explicar cómo se suman dos números en binario.
- Explicar que esto se hacía mediante tarjetas perforadas.
- Luego apareció el lenguaje ensamblador.
- A continuación aparecieron lenguajes más avanzados (Fortran y COBOL).
- Concluir que los lenguajes de programación existen para facilitar la vida a los programadores.
  - Lo difícil de programar no es esciribir código que funcione, es escribir código fácil de mantener.
  - La arquitectura juega un papel fundamental en esto.
- Los lenguajes han ido evolucionando y se han presentado lo que llamamos «Paradigmas de programación».

## Programación imperativa clásica

**Conceptos apartados**

- Explicar los orígenes de programación imperativa.
- Era programación lineal, con saltos aleatorios, sin bucles y con variables globales.
- Presentaba muchos problemas cuando los programas crecían.

Los orígenes de la programación imperativa se remontan a la década de 1950, cuando se desarrollaron lenguajes de programación como FORTRAN y COBOL que permitían a los programadores escribir código que se ejecutaba en un orden secuencial utilizando un conjunto reducido de instrucciones.

![alt_text](resources/img/3/fortran_manual.png)

Como resultado, los programas eran prácticamente lineales y no existía el concepto de anidación ni de subrutina. Para alterar la secuencia del programa había que «saltar» a las etiquetas de las instrucciones (un número en las cinco primeras columnas de cada línea).

Obsérvese que el `IF` no se parece a los que estamos ahora acostumbrados, sino que un IF recibe un valor y 3 números indicando la instrucción a la que se transferirá el control si el valor es menor, igual o mayor a cero:

```fortran
C DECLARAMOS UNA VARIABLE "VALOR"
  100 VALOR = 1
C SALTO CONDICIONAL DEPENDIENDO VALOR
  IF (VALOR) 200, 300, 400
C BLOQUE CUANDO EL VALOR ES MENOR A CERO
  200 WRITE(6, 201)
  201 FORMAT("MENOR QUE CERO")
  202 GO TO 500
C BLOQUE CUANDO VALOR ES IGUAL A CERO
  300 WRITE(6, 301)
  301 FORMAT("IGUAL QUE CERO")
  302 GO TO 500
C BLOQUE CUANDO VALOR ES MAYOR A CERO
  400 WRITE(6, 401)
  401 FORMAT("MAYOR QUE CERO")
  403 GO TO 500
C FINAL DEL PROGRAMA
  500 STOP
```

1. Primero, se declara una variable llamada «VALOR» y se le asigna el valor 1.
2. Luego, se realiza un salto condicional utilizando la estructura IF (condición) sentencia1, sentencia2, sentencia3. Esto significa que si la condición se cumple (es decir, si VALOR es menor que cero), se ejecutará la sentencia1 (que en este caso es el bloque 200), si no se cumple y VALOR es igual a cero, se ejecutará la sentencia2 (que en este caso es el bloque 300), y si no se cumple ni la sentencia1 ni la sentencia2 (es decir, si VALOR es mayor que cero), se ejecutará la sentencia3 (que en este caso es el bloque 400).
3. A continuación, se encuentran tres bloques diferentes que se ejecutan dependiendo de si la variable VALOR es menor que cero, igual a cero o mayor que cero.
4. En el primer bloque (200), se escribe en la salida estándar (6) el mensaje «MENOR QUE CERO» utilizando un formato específico (201). Luego, se salta al final del programa utilizando la sentencia GO TO (202).
5. En el segundo bloque (300), se escribe en la salida estándar (6) el mensaje «IGUAL QUE CERO» utilizando un formato específico (301). Luego, se salta al final del programa utilizando la sentencia GO TO (302).
6. En el tercer bloque (400), se escribe en la salida estándar (6) el mensaje «MAYOR QUE CERO» utilizando un formato específico (401). Luego, se salta al final del programa utilizando la sentencia GO TO (403).
7. Finalmente, el programa llega al final y se detiene utilizando la sentencia STOP (500).

Como se puede ver, este tipo de programación hace que el flujo sea bastante difícil de seguir y de depurar. Esto se ve de forma clara en el programa (sacado de la Wikipedia) que [calcula el área de un triángulo dados sus lados](https://es.wikipedia.org/wiki/F%C3%B3rmula_de_Her%C3%B3n).

```fortran
C AREA OF A TRIANGLE - HERON'S FORMULA
C INPUT - CARD READER UNIT 5, INTEGER INPUT, ONE BLANK CARD FOR END-OF-DATA
C OUTPUT - LINE PRINTER UNIT 6, REAL OUTPUT
C INPUT ERROR DISPAY ERROR MESSAGE ON OUTPUT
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

En la programación imperativa temprana, uno de los principales problemas era la falta de abstracción y modularidad. Esto hacía difícil escribir programas grandes y complejos, ya que todo tenía que ser escrito de manera lineal, utilizando variables globales y con poca o ninguna capacidad para reutilizar código o dividir un programa en piezas más pequeñas y manejables. Comparémoslo con un programa moderno:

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

En este ejemplo, podemos ver que el programa se compone de una función principal `main` y dos subrutinas: `_checkIfValuesAreValid` y `_computeArea`. Esto hace que el programa sea mucho más fácil de leer y de entender, ya que cada función tiene un propósito concreto.

Si queremos analizar el comportamiento de `_checkIfValuesAreValid`, podemos hacerlo de forma independiente, sin tener que preocuparnos por el resto del programa, lo mismo ocurre con `_computeArea` donde el valor de `área` solamente depende del valor de los tres parámetros de entrada. Además, en la función _main_ está claro que solo existen dos caminos posibles: o bien los valores son válidos y se calcula el área, o bien los valores no son válidos y se devuelve un mensaje de error.

Estas estructuras (funciones y condicionales) que hoy nos parecen evidentes, no lo eran tanto en la programación imperativa temprana. De hecho, el GOTO era de las formas más habituales de controlar el flujo de un programa.

## Programación estructurada

En 1986 BÖhm, Corrado y Jacopini Guiseppe publicaron lo que hoy en día se conoce como [teorema de la programación estructurada](https://en.wikipedia.org/wiki/Structured_program_theorem). En este _paper_ demuestran que cualquier función computable puede ser representada por una combinación de tres tipos de instrucciones: secuencia, selección y repetición.

- La secuencia consiste básicamente en un subprograma (conjunto de instrucciones) uno tras otro.
- La selección consiste en ejecutar un subprograma si se cumple una condición, y otra si no se cumple.
- La repetición consiste en ejecutar una subprograma mientras se cumpla una condición.

* Un subprograma no es más que un conjunto de instrucciones que se ejecutan de forma secuencial.

Al contrario de lo que se pueda pensar, este teorema no entra a valorar si se debe o no cambiar el estilo de programación, sino que se limita a demostrar que cualquier función computable puede ser representada por una combinación de las tres instrucciones anteriores.

No obstante, apenas dos años más tarde, [Edsger Dijkstra](https://en.wikipedia.org/wiki/Edsger_W._Dijkstra) publicó un artículo en el que afirmaba que el uso del GOTO era un problema y que debería ser eliminado de los lenguajes de programación modernos. Esto abrió un debate en la comunidad que duró varios años y que acabó dándole la razón a Dijkstra y es quizá el motivo por el que lenguajes como Typescript no contemplan el uso del GOTO.

Quizá la lección que podemos aprender de todo esto es que el GOTO permite saltar desde una instrucción a literalmente cualquier parte del programa, para luego realizar sucesivos saltos similares. Esto produce sobre el programador una carga cognitiva muy alta, ya que para entender el flujo de un programa con GOTOs, es necesario tener en mente el estado de todas las variables y rehacer todos esos saltos mentalmente.

Hoy en día no existe el GOTO, pero seguimos teniendo saltos en el _software_ mediante el uso de instrucciones condicionales. La complejidad de estos saltos se puede medir utilizando la llamada [complejidad ciclomática](https://es.wikipedia.org/wiki/Complejidad_ciclom%C3%A1tica), una medida de la complejidad de un programa basada en el número de caminos posibles que puede tomar un programa.

## Programación funcional

La programación funcional es un paradigma de programación que se centra en el cálculo y la resolución de problemas a través de la composición y aplicación de funciones matemáticas. Tiene su origen en un área de las matemáticas denominada [cálculo lambda](https://es.wikipedia.org/wiki/C%C3%A1lculo_lambda), desarrollado en la década de 1930 por [Alonzo Church](https://es.wikipedia.org/wiki/Alonzo_Church) y [Stephen Kleene](https://es.wikipedia.org/wiki/Stephen_Kleene). Este origen matemático facilita la creación de herramientas formales para razonar sobre el comportamiento del código e incluso demostrar que se comporta de forma correcta.

Las ventajas de la programación funcional incluyen una mayor facilidad para probar y depurar el código, una mayor escalabilidad y una mayor facilidad para trabajar con concurrencia y paralelismo. Sin embargo, su principal inconveniente es que puede ser difícil de aprender y entender para programadores acostumbrados a paradigmas de programación más tradicionales.

Analizar en profundidad este paradigma de programación nos podría llevar un capítulo entero, por lo que nos vamos a centrar en los 3 conceptos que, en mi opinión, tienen una aplicación directa en el mundo del frontend y en Typescript.

### Funciones como objetos de primer orden

En Typescript las funciones son tratadas como objetos. Lo que significa que entre otras cosas podemos asignarlas a variables, pasarlas como parámetros o devolverlas como resultado de otras funciones. Esta característica que puede parecer tan básica no esta presente en otros lenguajes de programación y supone una gran ventaja para el programador en términos de arquitectura.

> TODO: Ejemplo de como en Java es una liada inyectar implementaciones y como en typescript es simplemente pasar una función.

### Funciones puras y efectos secundarios

Una de las características de la programación funcional es que las funciones son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico, veámoslo con unos ejemplos.

```ts
const contador = 0;

function incrementar(incremento: number) {
  return contador + incremento;
}
```

En primer lugar tenemos que aclarar que cuando hablamos de funciones puras nos referimos a que el valor de retorno de una función depende exclusivamente de los valores de sus parámetros. En este caso tenemos una función `incrementar` que recibe un número y devuelve el resultado de sumarle 1 al contador. Esta función no puede considerarse pura, porque el resultado de la función depende de un estado externo, en este caso la variable `contador`. Si llamamos a la función varias veces, el resultado será diferente cada vez.

```ts
const x = incrementar(123);
```

Viendo esa línea es imposible conocer el valor de x.

Como hemos visto, ya en la programación imperativa temprana se desaconseja el uso de variables globales. Por lo general, cualquier función impura puede transformarse en una función pura pasando como parámetros todos los datos que necesita para realizar su trabajo.

```ts
function incrementarPura(contador: number, incremento: number) {
  return contador + incremento;
}
```

En este caso la función `incrementarPura` no depende de ningún estado externo y su valor de retorno depende exclusivamente de los valores de los parámetros.

```ts
const x = incrementar(0, 8);
const y = incrementar(2, 4);
const z = incrementar(4, 6);
```

En este fragmento de código podemos conocer los valores esperados de `x`, `y` y `z` conociendo los valores de los argumentos.

### Inmutabilidad

Decimos que una estructura de datos es inmutable si sus propiedades no pueden ser modificadas una vez creadas.
Es decir, una vez que se crea un objeto o una variable, su valor no puede ser alterado.

Las ventajas de la inmutabilidad se entienden mejor con un ejemplo ilustrado:

Imaginemos que tenemos que implementar dos funciones `venderConDescuentoPorcentual` y `venderConDescuentoFijo`, ambas funciones reciben un objeto `Producto` y ejecutan la función `charge` para cobrar al usuario el precio final aplicando el descuento indicado.

Una versión mutable y propensa a errores del código puede ser esta:

```ts
const product1 = {
  nombre: 'Producto 1',
  price: {
    value: 10,
    currency: 'EUR'
    discount: 0,
    final: 10
  }
};

function venderConDescuentoPorcentual(userEmail, product, discount) {
  product.price.discount = discount;
  // Calculamos el precio final
  const product.price.final = product.price.value * product.price.discount;
  // Cobramos al usuario el precio final
  charge(product, userEmail);
}

function venderConDescuentoFijo(userEmail, product, discount){
  product.price.final = product.price.value - discount;
  // Cobramos al usuario el precio final
  charge(product, userEmail);
}
```

Es posible que este código se utilice de esta forma:

```ts
const product1 = {
  nombre: 'Producto 1',
  price: {
    value: 10,
    currency: 'EUR'
    discount: 0,
    final: 10
  }
};

// Al usuario1 se le cobran 5€ y se sobreescribe el valor del producto.
venderConDescuentoFijo('user1@example.com', product1, 5);
// Al usuario2 se le cobran 4€ y se sobreescribe el precio final del producto a 4€
venderConDescuentoPorcentual('user2@example.com', product1, .8);
```

O de esta:

```ts
const product1 = {
  nombre: 'Producto 1',
  price: {
    value: 10,
    currency: 'EUR'
    discount: 0,
    final: 10
  }
};

// Al usuario2 se le cobran 8€ y se sobrescribe el precio final
venderConDescuentoPorcentual('user2@example.com', product1, .8);
// Al usuario se le cobran 3€ y se vuelve a sobreescribir el precio final del producto.
venderConDescuentoFijo('user1@example.com', product1, 5);
```

En este ejemplo vemos una versión exagerada de los problemas que puede ocasionar la mutabilidad. Es interesante ver como incluso pasando un producto como parámetro el hecho de mutarlo hace que aparezcan efectos no deseados en el resto del código que hacen que sea una locura de mantener.

Vamos a ver el mismo código siguiento una aproximación funcional:

```ts

const product1 = {
  nombre: 'Producto 1',
  price: {
    value: 10,
    currency: 'EUR'
    discount: 0,
    final: 10
  }
};

function venderConDescuentoPorcentual(userEmail, product, discount) {
  const productCopy = structuredClone(product);

  productCopy.price.discount = discount;
  productCopy.price.final = product.price.value * product.price.discount;

  charge(productCopy, userEmail);
}

function venderConDescuentoFijo(userEmail, product, discount){
  const productCopy = structuredClone(product);
  productCopy.price.final = product.price.value - discount;

  // Cobramos al usuario el precio final
  charge(productCopy, userEmail);
}
```

En esta versión hemos cambiado el código para que cree una copia del producto antes de realizar cualquier operación. De esta forma tan sencilla el producto que se pasa por parámetro no se modifica permaneciendo inmutable.

```ts
const p1 = {
  nombre: 'Producto 1',
  price: {
    value: 10,
    currency: 'EUR'
    discount: 0,
    final: 10
  }
};

// Al usuario1 se le cobran 5€ siempre.
venderConDescuentoFijo('user1@example.com', p1, 5);
// Al usuario2 se le cobran 8€ siempre
venderConDescuentoPorcentual('user2@example.com', p1, .8);
```

```ts
const p1 = {
  nombre: 'Producto 1',
  price: {
    value: 10,
    currency: 'EUR'
    discount: 0,
    final: 10
  }
};

// Al usuario2 se le cobran 8€ siempre
venderConDescuentoPorcentual('user2@example.com', p1, .8);
// Al usuario1 se le cobran 5€ siempre.
venderConDescuentoFijo('user1@example.com', p1, 5);
```

Siendo formales, con este pequeño cambio hemos eliminado conacimiento de identidad y de ejecución. Dos formas de conacimiento dinámico muy difícil de detectar.

> TODO:
>
> - Explicar que la inmutabilidad es muy util en entornos paralelos, donde multiples hilos de ejecución pueden estar modificando el mismo objeto.
> - Explicar que se trata de una herramienta más y que no hay que volverse locos haciendo que todo sea inmutable.

---

## Programación orientada a objetos

La programación orientada a objetos es un paradigma de programación que se basa en el concepto de "objetos", entidades que sirven para encapsular comportamientos y datos y que, al menos en teoría, ayudan al programador a realizar su tarea.

Personalmente no soy muy fan de aplicar programación orientada a objetos en entornos frontend ya que, como veremos más adelante, existen otras opciones en mi opinión mucho mejores.
Con todo, creo que la programación orientada a objetos define una serie de principios y conceptos que es conveniente conocer.

### Clases y Objetos

En programación orientada a objetos una clase puede ser vista como una plantilla o un molde que define la estructura y el comportamiento de los objetos que se crean a partir de ella. Los objetos son cada una de las instancias concretas de una clase.

### Herencia

La herencia es una propiedad que tienen los lenguajes orientados a objetos que permite a un objeto heredar propiedades y comportamientos de otro objeto. En Typescript se puede definir una clase que herede de otra clase usando la palabra reservada `extends`.

La herencia en Typescrip/Javascript se implementa mediante el uso de prototipos y estrictamente hablando no existen clases, son todo objetos que tienen una propiedad especial llamada prototipo que apunta a otro objeto.

Personalmente no recomiendo hacer uso de la herencia. La herencia crea dependencias entre clases que pueden no ser evidentes haciendo que el código se vuelva muy complejo de entender y que por lo general son difíciles de deshacer.

### Encapsulación

Uno de los grandes principios de la programación orientada a objetos es el de la encapsulación. Como hemos visto en el apartado correspondiente los primeros programas definian una serie de variables "globales" y todo el estado del programa estaba mezclado y accesible desde todas partes.

La encapsulación busca agrupar los datos y los comportamientos que dependen de esos datos en un mismo para que puedan ser fácilmente utilizados desde dentro pero que no puedan ser accedidos desde fuera.

```ts
class Persona {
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

let persona = new Persona(1990);
const edad = persona.getAge();

persona.yearOfBirth = 1991; // This does not work.
```

En cierta medida, la encapsulación puede ser vista como una forma de conseguir una especie de _"inmutabilidad parcial"_ dado que aunque el objeto sigue teniendo un estado mutable es posible limitar
su modificación desde fuera.

### Abstracción

La abstracción es para mi, uno de los conceptos fundamentales de orientación a objetos y de arquiectura de software en general.

La abstracción en software se puede definir como una operación mental destinada a aislar conceptualmente una propiedad o función concreta de una entidad ignorando otras propiedades del objeto en cuestión. Si nos centramos en orientación a objetos, estas abstracciones son las llamadas "clases".

Cada clase representa una entidad concreta de nuestra lógica de negocio y representia mediante un conjunto de atributos las propiedades de la entidad y un conjunto de métodos que representan las operaciones que podemos realizar sobre la entidad.

```ts
class Person {
  constructor() {}

  public getFullName(): string {}
}

class PersonFromSpain extends Person {
  constructor(private nombre, private apellidos: Array<string>) {
    super();
  }

  public getFullName() {
    return this.nombre + " " + this.apellidos.join(" ");
  }
}

class PersonFromUSA extends Person {
  constructor(
    private firstName,
    private middleName,
    private lastName
  ) {
    super();
  }

  public getFullName() {
    return (
      this.firstName + " " + this.middleName + " " + this.lastName
    );
  }
}
```

En este ejemplo tenemos dos clases que representan personas, una persona de España y otra de USA. Cada una de estas clases tiene un método `getFullName` que devuelve el nombre completo de la persona. Sin embargo, la forma en la que se construye el nombre completo es diferente en cada uno de los paises.

Sin embargo hemos creado una abstracción `Person` que contiene un método `getFullName()` que nos devolverá un string con el nombre completo independientemente del país de la persona. Esto hace que podamos usarlo ignorando los "detalles".

```ts
function sayHi(person: Person) {
  return `Hi ${person.getFullName()}`;
}
```

En este ejemplo hemos creado una función `sayhi` que sencillamente devuelve un string saludando a una persona por su nombre completo.
La función `sayHi` depende exclusivamente de la clase `Person`, pero no de la clase `PersonFromSpain` o `PersonFromUSA`. Esto nos permite cambiar la implementación de `PersonFromSpain` o `PersonFromUSA` sin que la función `sayHi` se vea afectada.

Como he dicho anteriormente, no me gusta demasiado la programación orientada a objetos porque es relativamente fácil crear las abstracciones equivocadas y crear dependencias entre clases que pueden ser difíciles de deshacer. Pero si me parece útil poner ejemplos para entender el concepto de abstracción de forma sencilla.

### Modularidad

Otro concepto arraigado en la orientación a objetos es el de la modularidad. La modularidad se podría definir como la tendencia a dividir un sistema complejo en partes más pequeñas donde cada parte tiene una alta cohesión interna y una baja dependencia con el resto de partes.

Al hablar de alta cohesión nos referimos a que las piezas de cada módulo tienen una relación estrecha entre sí. Mientras que al hablar de bajo acoplamiento nos referimos a que las piezas de cada módulo no dependen demasiado de las demás.

Volviendo a nuestro ejemplo anterior, podríamos tener un módulo de recursos humanos, que conociese perfectamente todos los detalles de todos los tipos de `Persona` que podemos tener en nuestro sistema y por otra parte tener un módulo de `OnboardingDePersonas` que se encargase de dar la bienvenida a las personas que se incorporan a la empresa pero que no conoce nada de los detalles de cada tipo de persona.

> TODO: Dibujo con un diagrama de dependencias?

## Typescript, el lenguaje del _frontend_

En el momento de escribir estas líneas, TypeScript es mi lenguaje favorito para programación frontend. Como un superconjunto tipado de JavaScript, TypeScript ofrece características de programación imperativa, funcional y orientada a objetos, que permiten a los desarrolladores escribir código seguún sus preferencias personales.

En mi experiencia, es mala idea usar "Objetos" en TypeScript para el desarrollo frontend. En lugar de eso, es preferible optar por funciones puras y [POJOs (Plain Old JavaScript Objects)](https://en.wikipedia.org/wiki/Plain_old_Java_object). Esto significa que debemos priorizar el uso de funciones que no tengan efectos secundarios ni dependan de un estado mutable, y objetos simples que se comporten como estructuras de datos.

```ts
class Rectangulo {
  constructor(private ancho: number, private alto: number) {}

  getArea(): number {
    return this.ancho * this.alto;
  }
}

const rectangulo = new Rectangulo(4, 6);
console.log(rectangulo.getArea());
```

```ts
interface Rectangulo {
  ancho: number;
  alto: number;
}

function getArea(rectangulo: Rectangulo): number {
  return rectangulo.ancho * rectangulo.alto;
}

const rectangulo: Rectangulo = { ancho: 4, alto: 6 };
console.log(getArea(rectangulo));
```

**Pros:**

1. **Simplicidad:** Al usar funciones puras y POJOs, el código es más fácil de leer y entender. Las funciones puras son más predecibles, ya que siempre devuelven el mismo resultado para los mismos argumentos.
2. **Testabilidad:** Las funciones puras y los POJOs son más fáciles de probar, ya que no dependen del estado interno de un objeto. Esto facilita la escritura de pruebas unitarias y reduce la probabilidad de errores.
3. **Reusabilidad:** Las funciones puras y los POJOs son más fáciles de reutilizar en diferentes partes de la aplicación o incluso en otros proyectos, ya que no están atados a una instancia específica de un objeto. Además el llamado duck typing permite que podamos cambiar los objetos con mucha más flexibilidad que si usaramos clases.

**Contras:**

1. **Mayor cantidad de código:** Al no utilizar objetos y métodos, es posible que se necesite escribir más código para manejar el estado y la lógica de la aplicación.
2. **Menor encapsulamiento:** Al utilizar funciones puras y POJOs, la responsabilidad de mantener y gestionar el estado se traslada al desarrollador, lo que puede resultar en un menor encapsulamiento de la lógica de negocio.

## Conclusión

En este apartado hemos repasado los diferentes paradigmas de programación que han existido a lo largo de la historia.
Hemos empezado viendo cómo los primeros programadores se enfrentaron a la necesitad de esciribr programas cada vez más complejos y como los lenguajes evolucionaron para cubrir esa necesiadd dando como resultado tres paradigmas fundamentales: la programación imperativa, la programación funcional y la programación orientada a objetos.

De cada uno de esos paradigmas hemos repasado sus características fundamentales y hemos hecho una valoración de sus pros y sus contras.

Por último y dado que Typescript ofrece características de todos ellos, hemos dado una serie de consejos acerca de qué características del lenguaje y que enfoque usar en el desarrollo frontend.
