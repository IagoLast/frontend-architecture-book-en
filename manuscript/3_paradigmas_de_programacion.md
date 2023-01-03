# Paradigmas de programación

Los paradigmas de programación son una serie de categorías en las que podemos clasificar diferentes filosofías y teorías de programación. Cada uno de ellos tiene sus propios pros y contras. A grandes rasgos podemos decir que un determinado paradigma de programación "limita" lo que se nos permite hacer como programadores.

En este capítulo revisaremos los paradigmas de programación más importantes y estudiaremos su origen, ventajas e inconvenientes.
Empezando por orígenes de la programación y terminando por su aplicación en programación frontend moderna donde gracias a lenguajes como
Typescript podemos utilizar lo mejor de cada paradigma.

## Un poco de historia.

En el año 1936 Reino unido y Alemania se enfrentaban militarmente en lo que hoy en día conocemos como "la segunda guerra mundial". Uno de los grandes dolores de cabeza para el bando Aliado era que los alemanes utilizaban una máquina llamada "Enigma" para cifrar todas sus comunicaciones.

Simplificandolo mucho, podemos decir que la máquina Enigma se trataba de una maquina de escribir que cambiaba las letras en función de la configuración de una serie de rotores. Para descifrar los mensajes escritos con Enigma es suficiente con conocer la configuración original y realizar el proceso inverso, pero si esta configuración se desconoce hay que probar todas las combinaciones posibles hasta que una de ellas resulte en un mensaje con sentido.

Dado que probar todas estas combinaciones a mano en un tiempo razonable era una tarea casi imposible, [Alan Turing](https://es.wikipedia.org/wiki/Alan_Turing), el matemático británico encargado de descifrar los codigos alemanes se planteó construir una máquina que le ayudase en su misión.

Cómo resultado se creo [el "Bombe"](https://es.wikipedia.org/wiki/Bombe), una máquina que ayudó a los aliados a romper el cifrado de la máquina enigma, a ganar la guerra y, suponemos, a animar a Turing a proseguir en sus investigaciones sobre lo que el llamaba "Máquinas de computar". La función del Bombe, era probar diferentes configuraciones de la máquina Enigma una velocidad sobre-humana hasta dar con la correcta.

Aunque esta máquina funcionaba correctamente, no podría realizar funciones diferentes a su propósito original de descifrar códigos. Turing quería ir más allá y crear una máquina que pudiese realizar cualquier cálculo que se le solicitase.

En 1945 presentó su [propuesta para el desarrollo de un motor de computación automático.](https://www.npl.co.uk/getattachment/about-us/History/Famous-faces/Alan-Turing/turing-proposal-Alan-LR.pdf?lang=en-GB) donde se describe detalladamente el funcionamiento y piezas de uno de los primeros ordenadores de la historia.

Una de las ideas brillantes de Turing fué plantear el concepto de lo que hoy en día se conoce como máquina de turing universal. Una máquina que no tiene una función específica si no que puede ejecutar cualquier programa gracias a que en su memoria tiene mezclados instrucciones y datos.

Gracias a esta universalidad, el programador puede crear un programa arbitrario y hacer que la máquina lo ejecute, sea descifrar códigos secretos, calcular trayectorias de proyectiles, o subir una foto a una red social. Este principio de [máquina Turing universal](https://es.wikipedia.org/wiki/M%C3%A1quina_de_Turing_universal) sigue vigente en los ordenadores modernos, la principal diferencia es que los programas escritos por Turing se almacenaban en forma de tarjetas perforadas y hoy en día disponemos de lenguajes de programación que transforman palabras en "lenguaje máquina".

![Tarjetas perforadas con instrucciones](<resources/img//3/Punch_cards_in_tray_for_Pilot_ACE_computer_built_at_the_National_Physical_Laboratory_c._1950_(9672239226).jpg>)

## Sumando números a bajo nivel

Aunque no es estrictamente necesario creo que es interesante entender cómo funciona un ordenador a bajo nivel y cómo un procesador entiende y ejecuta instrucciones en binario. Conocer esto, nos dará perspectiva sobre por que y para qué surgieron los primeros lenguajes de programación y sobre todo, que papel juega la arquitectura de software en todo esto.

### Código binario.

Seguro que el lector ha escuchado cientos de veces la frase de "en la informática todo son unos y ceros" pero ¿realmente se ha parado a pensar cómo funciona todo eso?.
Empecemos por el principio, la numeración binaria no es más que una forma de representar los números utilizando dos símbolos, el uno (1) y el cero (0).
De la misma forma que para representar el numero cinco podemos utilizar diferentes sistemas:

- Palabras: `cinco`
- Números romanos: `V`
- Numeros Árabes: `5`
- Binario: `101`

En mi experiencia, la forma más sencilla de entender el código binario es la metáfora de los cubos de agua.
Imaginemos 4 cubos de agua donde, de derecha a izquierda van doblando su capacidad. Un litro, dos litros, cuatro litros y ocho litros:

![](resources/img/3/water_0.png)

Ahora imaginemos que escribimos un 0 si el cubo está vacío y que escribimos un 1 si el cubo está lleno de agua.

![](resources/img/3/water_1.png)

Si "llenamos los cubos" y sumamos el total de litros, tendremos el número en base 10 correspondiente al número en binario. Por ejemplo
si queremos representar el numero nueve, en binario será `1001`:

![](resources/img/3/water_2.png)

Para representar el número 10 tendremos `1010`:

![](resources/img/3/water_3.png)

Y para representar el 3 tendremos `0011`:

![](resources/img/3/water_4.png)

Obsérvese que al igual que con nuestros "números tradicionales" los ceros a la izquierda se puede ignorar. El número ocho se puede respresentar `8` o `00000008`, en binario el numero uno se puede representar `1` 0 `000000000...000001`.

Dado que hacer computadoras que funcionen con cubos y agua no sería demasiado práctico, hoy en día utilizamos transistores y electricidad, pero la idea esencial es la misma.

### Sumando números binarios

Ahora que conocemos el código binario y sabemos que podemos almacenar números utilziando electricidad y transistores me gustaría hacer un ejercicio mental donde diseñamos un pequeño ordenador que recibe instrucciones en binario y ejecutamos un programa de ejemplo para entender la importancia de los lenguajes de programación.

- Explicar cómo se suman dos números en binario.
- Explicar que esto se hacia mediante tarjetas perforadas.
- Luego apareció el lenguaje ensamblador.
- A continuación aparecieron lenguajes más avanzados (Fortran y COBOL).
- Concluir que los lenguajes de programación existen para facilitar la vida a los programadores.
  - Lo dificil de programar no es esciribir código que funcione, es esciribr código fácil de mantener.
  - La arquitectura juega un papel fundamental en esto.
- Los lenguajes han ido evolucionando y se han presentado lo que llamamos "Paradigmas de programación"

## Programación imperativa clásica. de programación

**Conceptos apartado**

- Explicar los origenes de programación imperativa.
- Era programación lineal, con saltos aleatorios, sin bucles y con variables globales.
- Presentaba muchos problemas cuando los programas crecían.

Los origenes de la programación imperativa se remontan a la década de 1950, cuando se desarrollaron lenguajes de programación como FORTRAN y COBOL que permitían a los programadores escribir código que se ejecutaba en un orden secuencial utilizando un conjunto reducido de instrucciones.

![](resources/img/3/fortran_manual.png)

Como resultado Los programas eran prácticamente lineales y no existia el concepto de anidación ni de subrutina. Para alterar la secuencia del programa había que "Saltar" a las etiquetas de las instrucciones ( un número en las 5 primeras columnas de cada linea.)

Obsérvese que el `IF` no se parece a los que estamos ahora acostumbrados si no que un IF recibe un valor y 3 números indicando la instrucción a la que se transferirá el control si el valor es menor igual o mayor a cero:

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

1. Primero, se declara una variable llamada "VALOR" y se le asigna el valor 1.
2. Luego, se realiza un salto condicional utilizando la estructura IF (condición) sentencia1, sentencia2, sentencia3. Esto significa que si la condición se cumple (es decir, si VALOR es menor que cero), se ejecutará la sentencia1 (que en este caso es el bloque 200), si no se cumple y VALOR es igual a cero, se ejecutará la sentencia2 (que en este caso es el bloque 300), y si no se cumple ni la sentencia1 ni la sentencia2 (es decir, si VALOR es mayor que cero), se ejecutará la sentencia3 (que en este caso es el bloque 400).
3. A continuación, se encuentran tres bloques diferentes que se ejecutan dependiendo de si la variable VALOR es menor que cero, igual a cero o mayor que cero.
4. En el primer bloque (200), se escribe en la salida estándar (6) el mensaje "MENOR QUE CERO" utilizando un formato específico (201). Luego, se salta al final del programa utilizando la sentencia GO TO (202).
5. En el segundo bloque (300), se escribe en la salida estándar (6) el mensaje "IGUAL QUE CERO" utilizando un formato específico (301). Luego, se salta al final del programa utilizando la sentencia GO TO (302).
6. En el tercer bloque (400), se escribe en la salida estándar (6) el mensaje "MAYOR QUE CERO" utilizando un formato específico (401). Luego, se salta al final del programa utilizando la sentencia GO TO (403).
7. Finalmente, el programa llega al final y se detiene utilizando la sentencia STOP (500).

Como se puede ver, este tipo de programación hace que el flujo sea bastante dificil de seguir y de depurar. Esto se ve de forma clara en el siguiente ejemplo, un programa que [calcula el área de un triángulo dados sus lados](https://es.wikipedia.org/wiki/F%C3%B3rmula_de_Her%C3%B3n).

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

En la programación imperativa temprana, uno de los principales problemas era la falta de abstracción y modularidad. Esto hacía difícil escribir programas grandes y complejos, ya que todo tenía que ser escrito de manera lineal, utilizando variables globales y con poca o ninguna capacidad para reutilizar código o dividir un programa en piezas más pequeñas y manejables.

Comparémoslo con un programa moderno:

```ts
function main(a, b, c) {
  _checkValues(a, b, c);
  _computeArea(a, b, c);
}

function _checkValues(a, b, c) {
  if (a === 0 || b === 0 || c === 0) {
    throw Error("Zero value");
  }
}

function _computeArea() {}
```

A medida que los programas se hacían más largos, parecía claro que el uso de `GOTO` suponía un problema bastante grande hasta el punto de que [Edsger Dijkstra](https://es.wikipedia.org/wiki/Edsger_Dijkstra) escribió su famoso arículo [go to considered harmful](https://homepages.cwi.nl/~storm/teaching/reader/Dijkstra68.pdf) donde alertaba del uso de esta instrucción y sentaba las bases de la programación estructurada.

## Programación estructurada de programación

**Conceptos apartado**

- Vistos los problemas de la programación estructurada clásica se producen varios eventos fundamentales:

  - Dijstra publica el GOTO es un problema
  - El teorema de la programación estructurada simplifica todo en 3 grandes instrucciones.
  - Toma fuerza el concepto de proceso o "subrutina". Aparece el concepto de abstracción. Podemos abstraernos de ciertas partes del código generando "funciones".

- https://es.wikipedia.org/wiki/Programaci%C3%B3n_estructurada
- https://desarrolloweb.com/articulos/programacion-estructurada

---

### El problema de la programación imperativa clásica de programación

## Orientado a objetos de programación

**Conceptos apartado**

- La programación orientada a objetos es otro paradigma de programación.
- Se popularizó en la década de los 90
- Se basa en que el código contiene Objetos, que se pueden crear y que comparten una estructura común a su "Clase".
- Los objetos guardan estado en atributos y exponen comportamiento en métodos.
- Los objetos permiten encapsular y abstraer información de forma sencilla.

La programación orientada a objetos es un paradigma de programación que se basa en el concepto de "objetos", los cuales son entidades que tienen características y comportamientos. La programación orientada a objetos busca modelar la realidad en el mundo de la informática, haciendo que el código sea más fácil de entender y mantener.

## Funcional de programación

La programación funcional es un paradigma de programación que se centra en el cálculo y la resolución de problemas a través de la composición y aplicación de funciones matemáticas. Surgió como una forma de mejorar la eficiencia y la legibilidad del código, al enfocarse en el uso de funciones puras y evitar el uso de estado mutable y efectos secundarios.

Las ventajas de la programación funcional incluyen una mayor facilidad para probar y depurar el código, una mayor escalabilidad y una mayor facilidad para trabajar con concurrencia y paralelismo. Sin embargo, su principal inconveniente es que puede ser difícil de aprender y entender para programadores acostumbrados a paradigmas de programación más tradicionales.

La programación funcional es fácil de probar debido a que las funciones en este paradigma son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico. Esto significa que dado un conjunto de entradas, una función funcional siempre producirá el mismo resultado de salida, sin importar el estado del programa en un momento dado.

Esto hace que sea muy fácil probar las funciones, ya que solo se necesita verificar que para un conjunto de entradas se obtiene el resultado esperado, sin tener que preocuparse por el estado del programa o por efectos secundarios en otros componentes del código. Esto permite detectar errores de forma más rápida y eficiente, lo que mejora la calidad del código.

La programación funcional es buena para trabajar concurrentemente debido a que promueve el uso de datos inmutables y evita el uso de estado mutable. Esto significa que los datos no pueden ser modificados una vez que son creados, lo que garantiza que se mantengan en un estado consistente durante toda la ejecución del programa.

Esto facilita la implementación de concurrencia, ya que las funciones pueden trabajar de forma simultánea sobre los mismos datos sin tener que preocuparse por conflictos o interbloqueos. Además, el uso de datos inmutables también permite implementar paralelismo de forma más eficiente, ya que las operaciones pueden ejecutarse en diferentes hilos de forma concurrente sin tener que sincronizar el acceso a los datos.

En Typescript se pueden utilizar características de la programación funcional como la inferencia de tipos, la composición de funciones y el uso de operadores como map, filter y reduce. Además, Typescript también admite el uso de funciones de orden superior y el concepto de tipos de datos inmutables.

## Typescript, el lenguaje del frontend.

- En el momento de escribir estas lineas Typescript es mi lenguaje favorito para programación frontend.
- Ofrece características de programación imperativa, funcional y orientada a objetos.
- ¿Cómo se debe usar Typescript?
  - En mi experiencia es mala idea usar "Objetos" es mejor tener funciones puras y POJOS.
  - Ejemplos y pros y contras.

## Conclusión

- Los lenguajes de programación se inventaron para facilitar la vida de los programadores.
- Las máquinas trabajan estrictamente en binario.
