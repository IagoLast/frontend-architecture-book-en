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

La programación funcional es un paradigma de programación que se centra en el cálculo y la resolución de problemas a través de la composición y aplicación de funciones matemáticas. Tiene su origen en el llamado [cálculo lambda](https://es.wikipedia.org/wiki/C%C3%A1lculo_lambda), desarrollado en la década de 1930 por [Alonzo Church](https://es.wikipedia.org/wiki/Alonzo_Church) y [Stephen Kleene](https://es.wikipedia.org/wiki/Stephen_Kleene).

Esta base matemática hace que podamos utilizar herramientas formales para razonar sobre el comportamiento del código e incluso demostrar que se comporta de forma correcta.

Las ventajas de la programación funcional incluyen una mayor facilidad para probar y depurar el código, una mayor escalabilidad y una mayor facilidad para trabajar con concurrencia y paralelismo. Sin embargo, su principal inconveniente es que puede ser difícil de aprender y entender para programadores acostumbrados a paradigmas de programación más tradicionales.

Analizar en detalle todos los pros y contras de cada paradigma de programación nos llevaría capítulos enteros, por lo que nos limitaremos a destacar las ideas clave que es interesante tener en mente cuando trabajemos en aplicaciones _frontend_ con typescript.

### Funciones como objetos de primer orden

En Typescript las funciones son objetos de primer orden lo que significa que podemos asignarlas a variables, pasarlas como parámetros a otras funciones, devolverlas como resultado de otras funciones, etc. Esta característica que puede parecer tan básica no esta presente en otros lenguajes de programación y nos ofrece un mundo de posibilidades.

### Funciones puras y efectos secundarios

Una de las características de la programación funcional es que las funciones son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico, veámoslo con unos ejemplos.

```ts
const contador = 0;

function incrementar(incremento: number) {
  return contador + incremento;
}
```

En este caso tenemos una función `incrementar` que recibe un número y devuelve el resultado de sumarle 1 al contador. Esta función no puede considerarse pura, porque el resultado de la función depende de un estado externo, en este caso la variable `contador`. Si llamamos a la función varias veces, el resultado será diferente cada vez.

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

Otra característica de las funciones puras es que no tienen efectos secundarios, es decir, no modifican el estado del programa. Veamos un ejemplo:

```ts
const estado = {
  valor: 1,
};

function incrementar(estado, incremento) {
  estado.valor += incremento;
}
```

En el ejemplo anterior, la función `incrementar` modifica el estado del programa, en este caso el objeto `estado`.

Esto suele dar muchos problemas, especialmente en programas más grandes donde no es tan obvia la relación entre las funciones y el estado del programa.

```ts
const estado = { valor: 1 };

incrementar(estado, 1);
hacerUnaCosa(estado);
hacerOtraCosa(estado);
incrementar(estado, 10);
```

En el ejemplo anterior ¿Cúal es el valor final de `estado.valor`? En un principio todo apunta a que es `12`. Sin embargo, si `hacerUnaCosa` o `hacerOtraCosa` modifican el estado del programa, el valor final de `estado.valor` podría ser `2`, `11` o cualquier cosa inesperada.

Este es el problema de los efectos secundarios, que la relación entre las funciones y el estado del programa no es obvia y hace que razonar sobre el comportamiento del programa se vuelva un problema muy complejo.

Con todo lo anterior la moraleja que sacamos de la programación funcional es que las funciones deben ser puras y no deben tener efectos secundarios. Veamos un ejemplo:

```ts
function incrementar(estado, valor) {
  return estado.valor + valor,
}
```

Esta aproximación no tiene efectos secundarios y es pura, por lo que podemos usarla sin miedo a sufrir los problemas que se han descrito anteriormente.

```ts
const estado = { valor: 1 };

estado.valor = incrementar(estado, 1);
hacerUnaCosa(estado);
hacerOtraCosa(estado);
estado.valor = incrementar(10);
```

En el ejemplo anterior podemos decir con certeza que si se siguen los principios explicados en esta sección, el valor final de `estado.valor` será `12`, ya que por convención sabemos que `hacerUnaCosa` y `hacerOtraCosa` no modifican el estado del programa.

### Inmutabilidad

Recursos:

- https://stackoverflow.com/questions/34385243/why-is-immutability-so-important-or-needed-in-javascript
- 


- Explicar qué es la inmutabilidad.
- Explicar qué se puso de moda a raíz de _react_. Principalmente por temas de rendimiento.
- Aunque en muchos casos es recomendable, ES UNA HERRAMIENTA MÁS. Y en ocasiones no pasa nada por modificar el estado de ciertos objetos.
- Decir que para condiciones de carrera es muy útil (explicar el _bug_ de CARTO).

---

Para reforzar el concepto de que las funciones deben ser puras y no tener efectos secundarios, la programación funcional hace uso de la inmutabilidad. La inmutabilidad es un concepto que se basa en que los datos no pueden ser modificados, solo pueden ser creados y eliminados. De forma que nuestros programas deben reasignar valores si queremos modificarlos.





La programación funcional es fácil de probar debido a que las funciones en este paradigma son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico. Esto significa que, dado un conjunto de entradas, una función funcional siempre producirá el mismo resultado de salida, sin importar el estado del programa en un momento dado.

Esto hace que sea muy fácil probar las funciones, ya que solo se necesita verificar que para un conjunto de entradas se obtiene el resultado esperado, sin tener que preocuparse por el estado del programa o por efectos secundarios en otros componentes del código. Esto permite detectar errores de forma más rápida y eficiente, lo que mejora la calidad del código.

La programación funcional es buena para trabajar concurrentemente debido a que promueve el uso de datos inmutables y evita el uso de estado mutable. Esto significa que los datos no pueden ser modificados una vez que son creados, lo que garantiza que se mantengan en un estado consistente durante toda la ejecución del programa.

Esto facilita la implementación de concurrencia, ya que las funciones pueden trabajar de forma simultánea sobre los mismos datos sin tener que preocuparse por conflictos o interbloqueos. Además, el uso de datos inmutables también permite implementar paralelismo de forma más eficiente, ya que las operaciones pueden ejecutarse en diferentes hilos de forma concurrente sin tener que sincronizar el acceso a los datos.

En Typescript se pueden utilizar características de la programación funcional como la inferencia de tipos, la composición de funciones y el uso de operadores como _map_, _filter_ y _reduce_. Además, Typescript también admite el uso de funciones de orden superior y el concepto de tipos de datos inmutables.

## Programación orientada a objetos

**Conceptos apartados**

- La programación orientada a objetos es otro paradigma de programación.
- Se popularizó en la década de los 90.
- Se basa en que el código contiene objetos, que se pueden crear y que comparten una estructura común a su «Clase».
- Los objetos guardan estado en atributos y exponen comportamiento en métodos.
- Los objetos permiten encapsular y abstraer información de forma sencilla.

La programación orientada a objetos es un paradigma de programación que se basa en el concepto de «objetos», los cuales son entidades que tienen características y comportamientos. La programación orientada a objetos busca modelar la realidad en el mundo de la informática, haciendo que el código sea más fácil de entender y mantener.

## Typescript, el lenguaje del _frontend_

- En el momento de escribir estas líneas Typescript es mi lenguaje favorito para programación _frontend_.
- Ofrece características de programación imperativa, funcional y orientada a objetos.
- ¿Cómo se debe usar Typescript?
  - En mi experiencia es mala idea usar «Objetos», es mejor tener funciones puras y POJOS.
  - Ejemplos, pros y contras.

## Conclusión

- Los lenguajes de programación se inventaron para facilitar la vida de los programadores.
- Las máquinas trabajan estrictamente en binario.

```

```
