# Paradigmas de programación

Los paradigmas de programación son categorías que nos permiten clasificar diferentes filosofías y teorías de programación. Cada uno de ellos tiene sus propias ventajas y desventajas, y en términos generales, pueden limitar lo que los programadores pueden lograr. En este capítulo, exploraremos los paradigmas de programación más relevantes, examinando su origen, ventajas e inconvenientes. Comenzaremos con los fundamentos de la programación y concluiremos con su aplicación en el desarrollo frontend moderno, donde, gracias a lenguajes como TypeScript, podemos aprovechar lo mejor de cada paradigma.

Conocer las principales ventajas y desventajas de cada paradigma y la forma en la que evolucionaron a lo largo de la historia nos ayudará a comprender mejor el código que escribimos y a tomar decisiones más informadas sobre cómo abordar los problemas que se nos presentarán en el futuro como programadores.

## Un poco de historia

En 1939, Reino Unido y Alemania se enfrentaron militarmente en lo que hoy conocemos como ["la Segunda Guerra Mundial"](https://es.wikipedia.org/wiki/Segunda_Guerra_Mundial). Uno de los grandes desafíos para el bando Aliado era que los alemanes utilizaban una máquina llamada ["Enigma"](https://es.wikipedia.org/wiki/Enigma_(m%C3%A1quina)) para cifrar todas sus comunicaciones.

Simplificando bastante, podemos decir que la máquina Enigma era especie de máquina de escribir que cifraba mensajes intercambiando las letras en función de la configuración de una serie de rotores. Para descifrar los mensajes escritos con Enigma, era necesario conocer la configuración original y realizar el proceso inverso. Sin embargo, si esta configuración era desconocida, había que probar todas las combinaciones posibles hasta encontrar un mensaje con sentido.

Debido a que probar todas estas combinaciones manualmente en un tiempo razonable era una tarea casi imposible, [Alan Turing](https://es.wikipedia.org/wiki/Alan_Turing), uno de los matemáticos británicos encargados de descifrar los códigos alemanes, se planteó construir una máquina que lo ayudara en su misión.

Como resultado, se creó [el "Bombe"](https://es.wikipedia.org/wiki/Bombe), una máquina que ayudó a los aliados a romper el cifrado de la máquina Enigma, contribuyendo así a ganar la guerra y, suponemos, animando a Turing a continuar con sus investigaciones sobre lo que él llamaba "máquinas de computación". 

La función del Bombe era probar diferentes configuraciones de la máquina Enigma a una velocidad sobrehumana hasta encontrar la correcta y aunque funcionaba correctamente, no podía realizar funciones distintas a su propósito original de descifrar códigos. Turing quería ir más allá y crear una máquina que pudiera realizar cualquier cálculo solicitado.

En 1945, presentó su [propuesta para el desarrollo de un motor de computación automático](https://www.npl.co.uk/getattachment/about-us/History/Famous-faces/Alan-Turing/turing-proposal-Alan-LR.pdf?lang=en-GB), donde describió detalladamente el funcionamiento, las piezas e instrucciones de uno de los primeros ordenadores de la historia.

Una de las ideas brillantes de Turing fue plantear el concepto de lo que hoy en día se conoce como [máquina de Turing universal](https://es.wikipedia.org/wiki/M%C3%A1quina_de_Turing_universal). Un computador que no tiene una función específica, sino que puede ejecutar cualquier programa gracias a que tiene instrucciones y datos mezclados en su memoria.

Gracias a esta universalidad, un programador puede crear un programa arbitrario y hacer que la máquina lo ejecute, ya sea descifrar códigos alemanes, calcular trayectorias de proyectiles o subir fotos a una red social. Este principio de [máquina de Turing universal](https://es.wikipedia.org/wiki/M%C3%A1quina_de_Turing_universal) sigue vigente en los ordenadores modernos. La principal diferencia es que los programas escritos por Turing se almacenaban en forma de tarjetas perforadas, mientras que hoy en día disponemos de potentes lenguajes de programación para comunicarnos con las máquinas.

{width: "40%"}
![Tarjetas perforadas con instrucciones](resources/img/3/punch_cards.png)

Uno de los puntos claves de toda esta historia es que al menos de momento **todos los programas que escribamos tendrán una capacidad de cómputo equivalente a la de una máquina de Turing universal** y, por lo tanto, la forma en que los representemos es secundaria. Los paradigmas, los lenguajes y todas las herramientas que utilizamos como programadores son abstracciones de esta Máquina de Turing diseñadas para facilitar las tareas de programación a los humanos. Sin embargo, en términos prácticos, estas abstracciones no ofrecen ninguna ventaja para las computadoras, ya que, en última instancia, solo entienden unos y ceros.

## Programación imperativa clásica

Los orígenes de la programación imperativa se remontan a la década de 1950, cuando se desarrollaron lenguajes de programación como FORTRAN y COBOL que permitían a los programadores escribir código que se ejecutaba en un orden secuencial utilizando un conjunto reducido de instrucciones.

![Manual de FORTRAN](resources/img/3/fortran_manual.png)

Como resultado, los programas eran prácticamente lineales y no existía el concepto de anidación ni de subrutina. Para alterar la secuencia del programa, se debía "saltar" a las etiquetas de las instrucciones (un número en las cinco primeras columnas de cada línea).

Es interesante observar que el `IF` no se parece a los que estamos acostumbrados actualmente, sino que un `IF` recibía un valor y 3 números que indicaban la instrucción a la cual se transferiría el control si el valor era menor, igual o mayor a cero.

Veamos un pequeño programa escrito en FORTRAN para entender mejor su funcionamiento:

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

Este programa tiene el siguiente comportamiento:

1. Primero, se declara una variable llamada `VALOR` y se le asigna el valor 1.
2. Luego, se realiza un salto condicional utilizando la estructura `IF (condición) sentencia1, sentencia2, sentencia3`. Esto significa que si la condición se cumple (es decir, si `VALOR` es menor que cero), se ejecutará la `sentencia1` (que en este caso es el bloque 200). Si no se cumple y `VALOR` es igual a cero, se ejecutará la `sentencia2` (que en este caso es el bloque 300). Y si no se cumple ni la `sentencia1` ni la `sentencia2` (es decir, si `VALOR` es mayor que cero), se ejecutará la `sentencia3` (que en este caso es el bloque 400).
3. A continuación, se encuentran tres bloques diferentes que se ejecutan dependiendo de si la variable `VALOR` es menor que cero, igual a cero o mayor que cero.
4. En el primer bloque (200), se escribe en la salida estándar (6) el mensaje "MENOR QUE CERO" utilizando un formato específico (201). Luego, se salta al final del programa utilizando la sentencia `GO TO (202)`.
5. En el segundo bloque (300), se escribe en la salida estándar (6) el mensaje "IGUAL QUE CERO" utilizando un formato específico (301). Luego, se salta al final del programa utilizando la sentencia `GO TO (302)`.
6. En el tercer bloque (400), se escribe en la salida estándar (6) el mensaje "MAYOR QUE CERO" utilizando un formato específico (401). Luego, se salta al final del programa utilizando la sentencia `GO TO (403)`.
7. Finalmente, el programa llega al final y se detiene utilizando la sentencia `STOP (500)`.

Como se puede ver, este tipo de programación hace que el flujo sea bastante difícil de seguir y depurar. Esto se evidencia claramente en el programa (sacado de la Wikipedia) que calcula el área de un triángulo dados sus lados. Puedes encontrar el programa en el siguiente enlace: [Programa para calcular el área de un triángulo](https://es.wikipedia.org/wiki/F%C3%B3rmula_de_Her%C3%B3n).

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

En la programación imperativa temprana, uno de los principales problemas era la falta de abstracción y modularidad sobre los que hemos hablado en capítulos anteriores. Esto hacía difícil escribir programas grandes y complejos, ya que todo tenía que ser escrito de manera lineal, utilizando variables globales y con poca o ninguna capacidad para reutilizar código o dividir un programa en piezas más pequeñas y manejables. Veamos un ejemplo comparativo con un programa moderno:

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

En este ejemplo, podemos ver que el programa se compone de una función principal `main` y dos subrutinas: `_checkIfValuesAreValid` y `_computeArea`. Simplemente añadiendo subrutinas etiquetadas (funciones), el programa es mucho más fácil de leer y entender.

Si queremos analizar el comportamiento de `_checkIfValuesAreValid`, podemos hacerlo de forma independiente, sin tener que preocuparnos por el resto del programa. Lo mismo ocurre con `_computeArea`, donde el valor de `área` solamente depende de los tres parámetros de entrada. Además, en la función `main` está claro que solo existen dos caminos posibles: o los valores son válidos y se calcula el área, o los valores no son válidos y se muestra un mensaje de error.

Estas estructuras (funciones y condicionales) que hoy nos parecen evidentes, no lo eran tanto en la programación imperativa temprana cuando el uso de `GOTO` era una de las formas más habituales de controlar el flujo de un programa.

## Programación estructurada

En 1986, Böhm, Corrado y Jacopini Giuseppe publicaron lo que hoy en día se conoce como [teorema de la programación estructurada](https://en.wikipedia.org/wiki/Structured_program_theorem). En este *paper*, demuestran que cualquier función computable puede ser representada por una combinación de tres tipos de instrucciones: secuencia, selección y repetición.

- La secuencia consiste básicamente en ejecutar subprogramas uno tras otro.
- La selección consiste en ejecutar un subprograma si se cumple una condición, y otro si no se cumple.
- La repetición consiste en ejecutar un subprograma mientras se cumpla una condición.

Un subprograma, a su vez no es más que un conjunto de instrucciones que se ejecutan de forma secuencial.

A diferencia de lo que se pueda pensar, este teorema no entra a valorar si se debe o no cambiar el estilo de programación, sino que se limita a demostrar que cualquier función computable, o para que nos entendamos, algoritmo que una máquina de Turing puede calcular, puede ser representada por una combinación de las tres instrucciones anteriores.

Apenas dos años más tarde, [Edsger Dijkstra](https://en.wikipedia.org/wiki/Edsger_W._Dijkstra), uno de los informáticos más influyentes de la historia, publicó un artículo en el que afirmaba que el uso del GOTO era un problema y que debería ser eliminado de los lenguajes de programación modernos. Este planteamiento generó un debate en la comunidad que se prolongó durante varios años y que finalmente respaldó la postura de Dijkstra.

Dijskstra fué una de las primeras personas en denominarse a si mismo "programador", y gracias a su fuerte báse matemática y física contrubiyó a hacer de la programación una disciplina un poco más formal.
Simplificando, Dijskstra buscaba programar de una forma mediante la cual se pudiese demostrar formalmente que un software era correcto. Su visión era tratar de construir software complejo a partir de piezas más sencillas sobre las que existiese una demostración formal de su correctitud.  Esto era mucho más complicado si el software se construía a partir de GOTOs, ya que esta instrucción rompe por completo la secuencialidad del programa y hace que en cualquier momento el flujo pueda saltar a cualquier parte eliminando todo tipo de modularidad.

Por todo esto, Dijsktra propuso utilizar únicamente las tres estructuras que se demostraron suficientes para representar cualquier función computable: secuencia, selección y repetición. Creando software que se pudiese descomponer y verificar formalmente de forma modular. Pese a que expuso sus ideas sobre desarrollo de software utilizando verificación formal en sus libros [A discipline of programming](https://www.goodreads.com/book/show/2276288.A_Discipline_of_Programming) [(resumido en este artículo de Medium)](https://joshuatauberer.medium.com/notes-from-dijkstras-a-discipline-of-programming-bfbc9749f2c) y [A method of programming](https://www.goodreads.com/book/show/3144461-a-method-of-programming), la verificación formal no ha calado en la industria y sigue siendo una práctica minoritaria. Por contra, los desarrolladores en lugar de demostrar que el software es correcto mediante verificación formal, demuestran que es incorrecto mediante tests.

### Conclusión

Un aspecto fundamental que podemos extraer de las investigaciones de Dijkstra es que el desarrollo de software es una tarea extremadamente compleja. Una estrategia para abordar esta complejidad es descomponer el problema en subproblemas más pequeños y manejables. Estos subproblemas se resuelven utilizando tres tipos básicos de instrucciones: secuencia, selección y repetición, y se validan mediante pruebas.

La habilidad de construir pequeñas unidades de software que pueden ser verificadas y refutadas a través de pruebas constituye la esencia del legado de la programación estructurada.


I> Es importante destacar que, en el contexto del desarrollo de software, las pruebas no verifican en el sentido absoluto, sino que más bien buscan refutar. En consonancia con el principio de falsabilidad, propuesto por Karl Popper en el ámbito de la filosofía de la ciencia, las pruebas en programación están diseñadas para encontrar errores o fallos en el software. Si una prueba falla, esto refuta la hipótesis de que el programa funciona correctamente en el escenario probado. Sin embargo, si todas las pruebas pasan, no podemos afirmar con certeza absoluta que el software esté libre de errores; simplemente no hemos encontrado errores con las pruebas realizadas. Esta distinción es crucial y alinea el desarrollo de software con un enfoque científico basado en la falsabilidad, donde el objetivo es continuamente probar y refutar, mejorando así la robustez del software.





## Programación funcional

La programación funcional es un paradigma de programación que se centra en el cálculo y la resolución de problemas mediante la composición y aplicación de funciones matemáticas. Tiene su origen en una ciencia conocida como [cálculo lambda](https://es.wikipedia.org/wiki/C%C3%A1lculo_lambda), el cual fue desarrollado en la década de 1930 por [Alonzo Church](https://es.wikipedia.org/wiki/Alonzo_Church) y [Stephen Kleene](https://es.wikipedia.org/wiki/Stephen_Kleene). Este origen matemático permite crear herramientas formales para razonar sobre el comportamiento del código e incluso demostrar su correctitud.

Las ventajas de la programación funcional incluyen una mayor facilidad para probar y depurar el código, así como una mayor escalabilidad y facilidad para trabajar con concurrencia y paralelismo. Sin embargo, su principal inconveniente es que puede resultar difícil de aprender y comprender para programadores acostumbrados a paradigmas de programación más tradicionales.

Analizar en profundidad este paradigma de programación requeriría un capítulo entero, por lo que nos centraremos en los 3 conceptos que considero más relevantes en el contexto de la programación frontend y en Typescript.

### Funciones como objetos de primera clase

En TypeScript, las funciones se tratan como objetos, lo que significa que, entre otras cosas, se pueden asignar a variables, pasar como parámetros o devolver como resultado de otras funciones. Esta característica, que puede parecer básica, no está presente en otros lenguajes de programación y representa una gran ventaja en términos de arquitectura para los programadores.

Un ejemplo ilustrativo lo podemos ver con el patrón estrategia. El patrón estrategia es un patrón de diseño que permite cambiar el comportamiento de un objeto en tiempo de ejecución. En este patrón, se define una interfaz común para todos los algoritmos y se implementa una clase por cada algoritmo. De esta forma, es posible cambiar el comportamiento de un objeto en tiempo de ejecución simplemente cambiando la implementación de la interfaz. Como la mayoría de patrones sirve para abstraer los detalles de implementación de un algoritmo detras de una interfaz común.

Veamos un ejemplo:

```ts
/**
 * En primer lugar definimos una interfaz común para todas las estrategias.
 * En este caso tenemos una función doblar que recibe un array de números y devuelve un array de números multiplicados por dos.
 */
interface PrintStrategy {
  doblar(array: Array<number>): Array<number>;
}

/**
 * Una primera implementación de este algoritmo utiliza un bucle for.
 */
class ForLoopStrategy implements PrintStrategy {
  doblar(array: Array<number>): Array<number> {
    const result = [];
    for (let i = 0; i < array.length; i++) {
      result.push(array[i] * 2);
    }
    return result;
  }
}

/**
 * Una implementación alternativa usaría un bucle for of
 */
class ForeachLoopStrategy implements PrintStrategy {
  doblar(array: Array<number>): Array<number> {
    const result = [];
    for (const item of array) {
      result.push(item * 2);
    }
    return result;
  }

/**
 * Por último tenemos un contexto. El contexto es el encargado de ejecutar la estrategia y ofrece
 * un método setStrategy para cambiar la estrategia en tiempo de ejecución.
 */
class Context {
  private strategy: PrintStrategy;

  setStrategy(strategy: PrintStrategy) {
    this.strategy = strategy;
  }

  executeStrategy(array: number[]) {
    this.strategy.doblar(array);
  }
}

// Ejemplo
// En primer lugar crearmos un contexto y dos estrategias.
const context = new Context();
const strategyA = new ForLoopStrategy();
const strategyB = new ForeachLoopStrategy();
// Creamos un array de números para probar las estrategias
const array = [1, 2, 3, 4, 5];

// Establecemos y ejecutamos la estrategia A
context.setStrategy(strategyA);
context.executeStrategy(array);
// Establecemos y ejecutamos la estrategia B
context.setStrategy(strategyB);
context.executeStrategy(array);
```

Aunque todo esto pueda parecer muy verboso, hay que recordar que en muchos lenguajes las funciones no pueden almacenarse en variables ni pasarse como parámetro. Por lo que utilizar clases e interfaces es la única forma de conseguir este tipo de comportamientos.

Por suerte, en Typescript las funciones son objetos de primer orden, por lo que podemos simplificar el código anterior de la siguiente forma:

```ts
/**
 * Creamos un contexto.
 *
 * Este contexto contiene una variable llamada strategy que es una función que recibe un array de números y devuelve un array de números multiplicados por dos.
 */
class Context {
  strategy: (array: Array<number>) => Array<number>;

  executeStrategy(array: number[]) {
    this.strategy(array);
  }
}

/**
 * La primera estrategia es una función que utiliza un bucle for.
 */
function doblarForLoop(array: Array<number>): Array<number> {
  const result = [];
  for (let i = 0; i < array.length; i++) {
    result.push(array[i] * 2);
  }
  return result;
}

/**
 * La segunda estrategia es una función que utiliza un bucle for of.
 */
function doblarForOf(array: Array<number>): Array<number> {
  const result = [];
  for (const item of array) {
    result.push(item * 2);
  }
  return result;
}

// Como se puede ver se puede asignar una variable y ejecutar libremente.
const context = new Context();
context.strategy = doblarForLoop;
context.executeStrategy([1, 2, 3, 4, 5]);
context.strategy = doblarForOf;
context.executeStrategy([1, 2, 3, 4, 5]);
```

Aunque este ejemplo es sencillo y puede parecer que ambas aproximaciones son similares. En la práctica, la segunda aproximación es mucho más flexible y permite crear código menos verboso. Por desgracia esta flexibilidad permite a los programadores tomar caminos que pueden llevar a un código inmantenible que algunos de los conceptos abordados en este texto tratan de evitar.

### Funciones puras y efectos secundarios

Una de las características principales de la programación funcional es que las funciones son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico. En otras palabras, una función pura es aquella que, dado un mismo conjunto de parámetros, siempre devuelve el mismo resultado y no modifica el estado de la aplicación.

Veamos un ejemplo:

```ts
const contador = 0;

function incrementar(incremento: number) {
  return contador + incremento;
}
```

Cuando hablamos de funciones puras nos referimos a que el valor de retorno de una función depende exclusivamente de los valores de sus parámetros. En este caso tenemos una función `incrementar` que recibe un número y devuelve el resultado de sumarle el valor de `incremento` al contador. Esta bastante claro que esta función no puede considerarse pura, porque el resultado de la función depende de un estado externo `(contador)` de forma que si llamamos a la función varias veces con los mismos parámetros el resultado podría ser diferente cada vez.

Si vemos esta linea, ¿es posible saber el valor de x?

```ts
const x = incrementar(123);
```

Es imposible saber el valor de `x` sin conocer el valor de `contador` y existe un *conacimiento de valor* que hace que este código sea potencialmente difícil de mantener. La buena noticia es que cualquier función impura puede transformarse en una función pura pasando como parámetros todos los datos que necesita para realizar su trabajo.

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

El hecho de obtener el mismo resultado con los mismos parámetros es necesario pero no suficiente para que una función sea considerada pura.
A continuación se muestra un ejemplo de una función que aunque siempre devuelve el mismo resultado dados los mismos parámetros contiene efectos secundarios.

```ts
const estado = 123;

function fn2(contador: number; incremento: number) {
  estado++;
  return contador + incremento;
}
```

Vemos que la función `fn2` no depende de ningún estado externo y su valor de retorno depende exclusivamente de los valores de los parámetros. Sin embargo, la función modifica una variable externa `estado`. Esto es lo que se conoce como "efecto secundario". Un "efecto secundario" se refiere a cualquier acción o cambio que ocurre fuera del ámbito de una función y que puede afectar al estado del programa. Los efectos secundarios suelen ser cambios en variables globales, modificación de archivos, llamadas a servicios externos, interacciones con la red, entre otros.

Los efectos secundarios no son necesariamente malos, y muchas veces son necesarios para interactuar con el entorno externo y lograr que los programas sean útiles. Sin embargo, es recomendable minimizarlos y controlarlos adecuadamente para evitar comportamientos inesperados y facilitar el mantenimiento del código.

### Inmutabilidad 

Otra de las características fundamentales de la programación funcional es que todos los datos que se manejan son inmutables.

Esto quiere decir que no hay forma de modificar un objeto una vez que se ha creado. En lugar de modificar un objeto, se crea una copia del mismo con los valores modificados. Esto puede parecer ineficiente desde el punto de vista de la memoria, pero en la práctica, salvo en contadas ocasiones, no supone un problema. Por contra, lo que sí suele ser un problema más recurrente es la mutabilidad de los datos. Veamos un ejemplo:

Pongamos en contexto un escenario de "modelos" de un producto. Por ejemplo, un fabricante tiene detalles base para todos los móviles de cierta línea, pero cada móvil individual puede tener pequeños cambios en esos detalles. Al compartir el objeto de detalles, el problema surge cuando intentamos personalizar los detalles de un móvil en particular y terminamos afectando a todos los demás.

```ts
const detallesBaseModelo = {
  fabricante: "EmpresaX",
  sistemaOperativo: "OS 10",
  garantia: "2 años"
};

const modeloA = {
  id: "A123",
  nombre: "Móvil Alpha",
  detalles: detallesBaseModelo
};

const modeloB = {
  id: "B456",
  nombre: "Móvil Beta",
  detalles: detallesBaseModelo
};

/**
 * Esta función muta el objeto modeloA cambiando el valor de la propiedad sistemaOperativo
 */
function actualizarSO(modelo: IModelo, nuevoSO: string) {
  modelo.detalles.sistemaOperativo = nuevoSO;
}

/* 
 * Aunque nuestra intención es actualizar el sistema operativo del modeloA,
 * el modeloB también se ve afectado!
*/

// Actualizamos el valor de la garantía del modeloB
actualizarSO(modeloA, "OS 11");
// OS 11  El valor se actualiza correctamente 
console.log(modeloA.detalles.sistemaOperativo); 
// OS 11  (¡Oops! El modeloB también fue afectado)
console.log(modeloB.detalles.sistemaOperativo); 

/**
 * Lo mismo ocurre si queremos cambiar un campo directamente.  
 */

// Actualizamos el valor de la garantía del modeloA
modeloA.detalles.garantia = "1 año";
// 1 año  El valor se actualiza correctamente
console.log(modeloA.detalles.garantia); 
// 1 año  (¡Oops! El modeloB también fue afectado!)
console.log(modeloB.detalles.garantia); 
```

Para solucionar este problema podemos hacer uso de la inmutabilidad. En lugar de modificar objetos y variables, nuestras funciones devuelven nuevos objetos con los valores modificados. De esta forma podemos asegurarnos de que los datos no se modifican accidentalmente.

```ts
const detallesBaseModelo = {
  fabricante: "EmpresaX",
  sistemaOperativo: "OS 10",
  garantia: "2 años"
};

const modeloA = {
  id: "A123",
  nombre: "Móvil Alpha",
  detalles: detallesBaseModelo
};

const modeloB = {
  id: "B456",
  nombre: "Móvil Beta",
  detalles: detallesBaseModelo
};

/**
 * La nueva versión de la función no muta el objeto.
 * En su lugar devuelve un nuevo objeto con los valores modificados.
 */
function actualizarSO(modelo: IModelo, nuevoSO: string): IModelo {
  return {
    ...modelo,
    detalles: {
      ...modelo.detalles,
      sistemaOperativo: nuevoSO
    }
  };
}

const modeloAActualizado = actualizarSO(modeloA, "OS 11");
// OS 11
console.log(modeloAActualizado.detalles.sistemaOperativo); 
// OS 10 (¡Bien! El modeloB no fue afectado)
console.log(modeloB.detalles.sistemaOperativo); 

// Deberíamos crear una función para actualizar la garantía. 
// En el caso de no hacerlo, crearíamos una copia del modelo B con los valores actualizados.
const modeloBActualizado = { ...modeloB, detalles: { ...modeloB.detalles, garantia: "1 año"}};
// 2 años (¡Bien! El modeloA no fue afectado)
console.log(modeloAActualizado.detalles.garantia);
 // 1 año 
console.log(modeloBActualizado.detalles.garantia);
```

D> Sobre [el spread operator](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Spread_syntax). Este operador permite crear una copia **superficial** de un objeto. Esto quiere decir que únicamente se copian los valores de las claves de primer nivel. Otras funciones como [structuredClone](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone) permiten crear copias profundas de los objetos de forma sencilla.

A grandes rasgos, para tener inmutabilidad en nuestro código simplemente necesitamos asegurarnos de que, una vez que se ha creado un objeto o variable, su estado no pueda ser modificado posteriormente. Esto implica trabajar con copias de objetos o estructuras de datos cuando queremos realizar cambios, en lugar de modificar los originales. Al adoptar este enfoque, no solo protegemos nuestros datos de alteraciones inesperadas, sino que también facilitamos el razonamiento sobre nuestro código, ya que sabemos que, una vez establecido un valor, este permanecerá constante a lo largo de su vida útil.

Esto puede llegar a conseguirse utilizando la palabra reservada `const` en combinación con el tipo de utilidad [ReadOnly](https://www.typescriptlang.org/docs/handbook/utility-types.html#readonlytype). También podríamos utilizar la función [Object.freeze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) que congela un objeto y lo hace inmutable o utilizar alguna librería específica.

La inmutabilidad se presenta como una herramienta esencial en entornos paralelos, donde múltiples hilos de ejecución pueden intentar modificar simultáneamente un mismo objeto. En tales escenarios, si los datos son mutables, se corre el riesgo de que un hilo sobrescriba o altere la información que otro hilo está usando o modificando, lo que puede llevar a comportamientos inesperados y errores difíciles de rastrear. Al asegurarnos de que los datos son inmutables, eliminamos este riesgo, ya que cada hilo trabajará con su propia copia de los datos sin afectar a los demás. Esto no solo garantiza una mayor seguridad y estabilidad en la ejecución del programa, sino que también simplifica la lógica de programación y facilita el razonamiento sobre el comportamiento del sistema en contextos concurrentes.


Por último, recordar que aunque ofrece beneficios notables en ciertos contextos, es simplemente una herramienta más en el amplio arsenal de un desarrollador. No es necesario, ni siempre es conveniente, que todo en un programa sea inmutable. Al igual que cualquier otra herramienta o técnica, su eficacia radica en su aplicación adecuada. Abordar cada situación con la obsesión de hacer todo inmutable puede conducir a complejidades innecesarias. Como es habitual, en lugar de aplicar ciegamente la inmutabilidad, es recomendable evaluar las necesidades específicas de cada proyecto y valorar los pros y contras.

## Programación orientada a objetos

La programación orientada a objetos es un paradigma de programación que se basa en el concepto de "objetos", entidades que sirven para encapsular comportamientos y datos y que, al menos en teoría, ayudan al programador a realizar su tarea.

Personalmente no soy muy fan de aplicar programación orientada a objetos en entornos frontend ya que, como veremos más adelante, existen otras opciones en mi opinión mucho mejores. Con todo, creo que la programación orientada a objetos define una serie de principios y conceptos que es conveniente conocer.

### Clases y Objetos

A diferencia de la programación funcional, donde aplicamos funciones a datos `f(objeto)` en la programación orientada a objetos los propios objetos tienen funciones que se pueden ejecutar `objeto.f()`. Quizá este paradigma hace que para mucha gente la programación sea un proceso más intuitivo, ya que se asemeja más a la forma en que pensamos y nos relacionamos con el mundo real. En programación orientada a objetos una clase puede ser vista como una plantilla o un molde que define la estructura y el comportamiento de los objetos que se crean a partir de ella. Los objetos son cada una de las instancias concretas de una clase.

### Herencia

La herencia es uno de los conceptos fundamentales en orientación a objetos. Mi único comentario al respecto será para advertir al lector de que **no recomiendo hacer uso de la herencia** y mucho menos en Typescript. Salvo por motivos muy específicos la mayoría de veces donde es necesario aplicar herencia, se puede aplicar encapsulación de objetos.

**La herencia crea dependencias implícitas entre clases que pueden no ser evidentes haciendo que el código se vuelva muy complejo de entender.** Además estas relaciones son muy difíciles de deshacer una vez establecidas.

```ts
class Vehiculo {
    velocidad: number;

    constructor(velocidad: number) {
        this.velocidad = velocidad;
    }

    acelerar() {
        this.velocidad += 10;
    }

    frenar() {
        this.velocidad -= 10;
    }
}

class Coche extends Vehiculo {
    marca: string;

    constructor(marca: string, velocidad: number) {
        super(velocidad);
        this.marca = marca;
    }

    tocarBocina() {
        console.log('¡Beep beep!');
    }
}

const miCoche = new Coche("Toyota", 50);
miCoche.acelerar();
console.log(miCoche.velocidad); // 60
```

En el ejemplo, Coche hereda de Vehiculo, lo que significa que Coche tiene acceso a métodos como acelerar y frenar. Este mismo comportamiento lo podemos conseguir *encapsulando* un objeto Vehiculo dentro de un objeto Coche.

```ts
class Vehiculo {
    private velocidad: number;

    constructor(velocidad: number) {
        this.velocidad = velocidad;
    }

    acelerar() {
        this.velocidad += 10;
    }

    frenar() {
        this.velocidad -= 10;
    }

    getVelocidad() {
        return this.velocidad;
    }
}

class Coche {
    private vehiculo: Vehiculo;
    marca: string;

    constructor(marca: string, velocidad: number) {
        this.vehiculo = new Vehiculo(velocidad);
        this.marca = marca;
    }

    acelerar() {
        this.vehiculo.acelerar();
    }

    frenar() {
        this.vehiculo.frenar();
    }

    tocarBocina() {
        console.log('¡Beep beep!');
    }

    getVelocidad() {
        return this.vehiculo.getVelocidad();
    }
}

const miCoche = new Coche("Toyota", 50);
miCoche.acelerar();
console.log(miCoche.getVelocidad()); // 60
```


### Encapsulación

La encapsulación es otro de los pilares fundamentales de la programación orientada a objetos y se refiere a la práctica de restringir el acceso a ciertos componentes de un objeto, ocultando los detalles internos de su implementación. Al encapsular el estado de un objeto (sus atributos) y exponer solo ciertas operaciones (métodos) para interactuar con ese estado, se protege la integridad de los datos y se asegura que sólo puedan ser modificados de maneras predefinidas y controladas. Además, la encapsulación permite que un objeto pueda cambiar su implementación interna sin afectar a otros objetos o código que dependa de él. Esto facilita la modularidad, el mantenimiento y la reutilización del código, ya que los objetos pueden interactuar entre sí a través de interfaces bien definidas sin necesidad de conocer el funcionamiento interno de los demás.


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

En cierta medida, la encapsulación puede ser vista como una forma de conseguir una especie de *"inmutabilidad parcial"* dado que aunque el objeto sigue teniendo un estado mutable es posible limitar su modificación desde fuera obligando a utilizar métodos específicos para modificar el estado del objeto.

### Abstracción

Como ya hemos visto, la abstracción es, para mí, uno de los conceptos fundamentales de la Programación Orientada a Objetos (POO) y de la arquitectura de software en general.

La abstracción en el software se puede definir como una operación mental destinada a aislar conceptualmente una propiedad o función específica de una entidad, ignorando otras propiedades del objeto en cuestión. Si nos centramos en la Programación Orientada a Objetos, estas abstracciones son las llamadas "clases".

Cada clase representa una entidad concreta de nuestra lógica de negocio y se representa mediante un conjunto de atributos, los cuales definen las propiedades de la entidad, y un conjunto de métodos que representan las operaciones que se pueden realizar sobre la entidad.

```ts
class CuentaBancaria {
    private saldo: number;
    private numeroCuenta: string;

    constructor(numeroCuenta: string, saldoInicial: number) {
        this.numeroCuenta = numeroCuenta;
        this.saldo = saldoInicial;
    }

    depositar(cantidad: number): void {
        if (cantidad <= 0) {
            console.log("La cantidad a depositar debe ser positiva.");
            return;
        }
        this.saldo += cantidad;
        console.log(`Depositado: $${cantidad}. Nuevo saldo: $${this.saldo}`);
    }

    retirar(cantidad: number): void {
        if (cantidad <= 0) {
            console.log("La cantidad a retirar debe ser positiva.");
            return;
        }
        if (cantidad > this.saldo) {
            console.log("Saldo insuficiente.");
            return;
        }
        this.saldo -= cantidad;
        console.log(`Retirado: $${cantidad}. Nuevo saldo: $${this.saldo}`);
    }

    consultarSaldo(): number {
        return this.saldo;
    }

    getNumeroCuenta(): string {
        return this.numeroCuenta;
    }
}

// Uso

const cuentaDePedro = new CuentaBancaria("12345", 1000);
cuentaDePedro.depositar(500);         
// Depositado: $500. Nuevo saldo: $1500
cuentaDePedro.retirar(200);
// Retirado: $200. Nuevo saldo: $1300           
console.log(cuentaDePedro.consultarSaldo()); // 1300
console.log(cuentaDePedro.getNumeroCuenta()); // 12345
```

En este ejemplo, la clase `CuentaBancaria` encapsula el estado de una cuenta bancaria. Los atributos `saldo` y `numeroCuenta` son privados y no se pueden acceder o modificar directamente desde fuera de la clase. En su lugar, se proporcionan métodos públicos (como `depositar`, `retirar`, `consultarSaldo`, y `getNumeroCuenta`) que permiten interactuar con estos atributos de una manera controlada y segura, protegiendo la integridad del estado del objeto.

De nuevo, vemos que una y otra vez se repite el principio básico de ocultar los detalles de implementación y crear una abstracción donde se expone solo una interfaz pública bien definida para interactuar con el objeto.

## Typescript, el lenguaje del *frontend*

En el momento de escribir estas líneas, mi lenguaje favorito para la programación frontend es TypeScript. TypeScript ofrece características de programación imperativa, funcional y orientada a objetos, lo que permite a los desarrolladores escribir código según sus preferencias personales.

A continuación se muestran dos consejos que, en mi opinión, pueden ayudar a los desarrolladores a escribir mejor código.

### Utilizar POJOS y funciones puras en lugar de clases

En mi experiencia, considero que no es recomendable utilizar "Objetos" en TypeScript para el desarrollo frontend. En cambio, es preferible optar por funciones puras para implementar la lógica de negocio y [POJOs (Plain Old JavaScript Objects)](https://en.wikipedia.org/wiki/Plain_old_Java_object) para persistir la información.

Un POJO, acrónimo de "Plain Old JavaScript Object" (Objeto JavaScript Simple y Común), es una estructura de datos utilizada en programación para representar información de manera sencilla y legible en el lenguaje JavaScript. Se trata de un objeto que contiene solo propiedades, sin incluir funcionalidades. Los POJOs son una forma común de modelar datos en aplicaciones, ya que son simples, fáciles de entender y no requieren el uso de bibliotecas o frameworks adicionales. 

Estos objetos pueden contener datos y sus respectivas propiedades, lo que los hace ideales para representar entidades y datos en sistemas y aplicaciones.

En TypeScript, podemos modelar POJOs de manera sencilla y con un enfoque más seguro gracias al tipado estático que ofrece el lenguaje. Para crear un POJO, simplemente definimos una interfaz o tipo personalizado utilizando la sintaxis de TypeScript. Por ejemplo, si queremos representar un objeto de tipo "Persona" con nombre, edad y ocupación, podemos hacerlo de la siguiente manera:


```ts
interface IPersona {
  nombre: string;
  edad: number;
  ocupacion: string;
}
```

En este caso, hemos definido una interfaz llamada `IPersona` que especifica las propiedades que debe tener un objeto de este tipo. Luego, podemos crear instancias de este POJO de la siguiente manera:

```ts
const persona1: IPersona = {
  nombre: 'Juan',
  edad: 30,
  ocupacion: 'Diseñador'
};

const persona2: IPersona = {
  nombre: 'María',
  edad: 25,
  ocupacion: 'Ingeniera'
};
```

Toda la lógica de negocio se debe implementar utilizando funciones puras. Estas funciones reciben y devuelven POJOS y no deben tener efectos secundarios ni deben modificar objetos.

Por ejemplo una función para cumplir años quedaría de la siguiente forma:

```ts
function incrementarEdad(persona: IPersona): IPersona {
  return { ...persona, edad: persona.edad + 1};
}
```

Obsérvese que este enfoque choca con la aproximación tradicional orientada a objetos donde estos son los responsables de persistir los datos en su estado interno y de implementar la lógica de negocio en forma de métodos:

En este ejemplo tenemos una clase Rectángulo que guarda su altura y su anchura en propiedades y expone un método `getArea` para calcular el área total.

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

En este otro ejemplo tenemos una función pura `getArea` que recibe un objeto de tipo `Rectangulo` y devuelve el área total.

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



### Aprovecharse de las funciones como objetos de primera clase

Como ya hemos visto, en TypeScript las funciones son objetos de primera clase, lo que significa que pueden ser asignadas a variables, pasadas como parámetros o devueltas como resultado de otras funciones. 

Es cierto que esta flexibilidad puede llevar a los desarrolladores a escribir auténticas aberraciones, pero, si se utilizan de forma adecuada, el código resultante es mucho más elegante que en lenguajes que no soportan este tipo de comportamientos.

El ejemplo típico que le viene a la cabeza a la gente cuando se habla de funciones como objetos de primer orden son las funciones `filter`, `map`, `reduce` o `foreach` utilizadas sobre arrays para, por ejemplo, filtrar sus elementos de acuerdo con un criterio determinado:

```ts
const numbers = [1, 2, 3, 4, 5, 6, 7, 8];
// La funcion de filtrado se inyecta dinamicamente
const evenNumbers = numbers.filter((num) => num % 2 === 0);
console.log(evenNumbers); // Output: [2, 4, 6, 8]
```

Sin embargo el concepto clave que hay que entender es el de tener funciones como objetos facilita enormemente la **inyección de dependencias**.

La Inyección de Dependencias es un patrón de diseño y un concepto fundamental en el desarrollo de software que promueve el desacoplamiento y la modularidad en un sistema. **En lugar de que un componente o clase cree directamente sus dependencias, la Inyección de Dependencias permite que estas dependencias sean proporcionadas desde el exterior**. Esto significa que un componente no necesita conocer las implementaciones concretas de sus dependencias, sino solo sus interfaces. Esto facilita la flexibilidad y el cambio de comportamiento, ya que se pueden intercambiar fácilmente diferentes implementaciones sin afectar la lógica del componente que las utiliza.

Pongamos un ejemplo, supongamos que tenemos una aplicación que tiene dos dependencias, un objeto `Logger` utilizado para guardar logs y un objeto `Repository` que encapsula la capa de acceso a datos.

En este ejemplo la función `createApp` conoce directamente `Logger` y `Repository` dado que los importa y tiene una dependencia explícita con ellos.

```ts
import { Logger } from '@/services/logger.ts'
import { Repository } from '@/repositories'

function createApp() {
  const logger = new Logger();
  const dataService = new Repository();

  return {
    start: () => {
      const data = dataService.fetchData();
      logger.log(`Aplicación iniciada. Datos: ${data.data}`);
    },
  };
}
```

Sin embargo Typescript permite inyectar dependencias para romper ese acoplamiento:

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
      logger.log(`Aplicación iniciada. Datos: ${data.data}`);
    },
  };
}
```

Vemos que la función `createApp` ya no depende de ningún objeto concreto y pasa a depender de interfaces. Además recibe ambos objetos ya inicializados, por lo que no necesita conocer los parámetros que recibe el constructor ni necesita saber nada de como crear estos objetos.


## Resumen

En este apartado, hemos repasado los diferentes paradigmas de programación que han existido a lo largo de la historia.

Empezamos viendo cómo los primeros programadores se enfrentaron a la necesidad de escribir programas cada vez más complejos y cómo los lenguajes evolucionaron para cubrir esa necesidad, dando como resultado tres paradigmas fundamentales: la programación imperativa, la programación funcional y la programación orientada a objetos.

Para cada uno de esos paradigmas, revisamos sus características fundamentales y realizamos una valoración de sus pros y contras.

Finalmente, dado que Typescript ofrece características de todos ellos, ofrecemos una serie de consejos acerca de qué características del lenguaje y qué enfoque utilizar en el desarrollo frontend.


### Puntos clave

- Las máquinas solo entienden binario; los lenguajes y paradigmas están diseñados para ser comprendidos por los humanos.
- La programación estructurada propone que es suficiente con disponer de secuencia, selección y repetición.
- La programación funcional presenta conceptos como la inmutabilidad y las funciones puras, lo que nos ayuda a escribir programas más fáciles de entender y probar.
- La programación orientada a objetos incide en conceptos como la abstracción y la modularidad.
- Lenguajes como Typescript ofrecen diferentes opciones de múltiples paradigmas, pero es importante elegir el enfoque adecuado para cada caso.
