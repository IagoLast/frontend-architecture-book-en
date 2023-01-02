# Paradigmas de programación

Los paradigmas de programación son una serie de categorías en las que podemos clasificar diferentes filosofías y teorías de programación. Cada uno de ellos tiene sus propios pros y contras. A grandes rasgos podemos decir que un determinado paradigma de programación "limita" lo que se nos permite hacer como programadores.

- Mencionar a ada lovelace como primera programadora
- Mencionar a Konrad Zuse como primer programador práctico (?) o al menos el primero que vió los resultados de su código.
  - https://www.youtube.com/watch?v=aUXnhVrT4CI
- En última instancia los programas son largas cadenas de unos y ceros.
  - Como dato curioso, cualquier programa puede ser reducido a un número.
- Si existen lenguajes de programación no es para las máquinas, los lenguajes existen para que los humanos sean más productivos.
- A lo largo de la historia los lenguajes han ido evolucionando.
- El kaos, la programación funcional y la programación orientada a objetos.
- Intentar dar un poco de historia.
- Fortran + Cobol
- Dijstra + Teorema de la programación estructurada
  - Todo programa puede reducirse a secuencia, condicion y bucle.
- Lisp basado en lambda cálculo
  - Conceptos de la programación funcional son extremadamente útiles.
- Programación orientada a objetos.
- Programación declarativa:

  - Por ejemplo: React --> Decimos qué queremos pero el motor de React se encarga de servirlo.

- Conclusiónes

  - A lo largo de la historia han surgido diferentes paradigmas de programación que recomiendan no hacer ciertas cosas.
  - El objetivo final es producir código más mantenible.
  - Typescript puede considerarse multi-paradigma y ofrece herramientas de los paradigmas mencionados.

- **Programación imperativa:** se enfoca en cómo ejecutar una tarea específica utilizando instrucciones específicas y cambiando el estado de la memoria del programa.
- **Programación declarativa:** se enfoca en qué se quiere hacer en lugar de cómo hacerlo, permitiendo a la computadora deducir el mejor método para realizar la tarea.
- **Programación orientada a objetos:** se enfoca en la creación de objetos que contienen datos y métodos, permitiendo una mayor modularidad y reutilización de código.
- **Programación funcional:** se enfoca en el uso de funciones matemáticas y el manejo de datos en forma de expresiones y no de instrucciones imperativas.
- **Programación lógica:** se enfoca en la utilización de reglas lógicas para resolver problemas de manera declarativa.
- **Programación reactiva:**

## Programación imperativa clásica. de programación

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

- El goto plantea un problema.
- No hay una clara separación entre funciones, todo se basa en variables globales y GOTO
- Aparece el concepto de abstracción. Podemos abstraernos de ciertas partes del código generando "funciones".

- https://es.wikipedia.org/wiki/Programaci%C3%B3n_estructurada
- https://desarrolloweb.com/articulos/programacion-estructurada

### El problema de la programación imperativa clásica de programación

## Orientado a objetos de programación

La programación orientada a objetos es un paradigma de programación que se basa en el concepto de "objetos", los cuales son entidades que tienen características y comportamientos. La programación orientada a objetos busca modelar la realidad en el mundo de la informática, haciendo que el código sea más fácil de entender y mantener.

## Funcional de programación

La programación funcional es un paradigma de programación que se centra en el cálculo y la resolución de problemas a través de la composición y aplicación de funciones matemáticas. Surgió como una forma de mejorar la eficiencia y la legibilidad del código, al enfocarse en el uso de funciones puras y evitar el uso de estado mutable y efectos secundarios.

Las ventajas de la programación funcional incluyen una mayor facilidad para probar y depurar el código, una mayor escalabilidad y una mayor facilidad para trabajar con concurrencia y paralelismo. Sin embargo, su principal inconveniente es que puede ser difícil de aprender y entender para programadores acostumbrados a paradigmas de programación más tradicionales.

La programación funcional es fácil de probar debido a que las funciones en este paradigma son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico. Esto significa que dado un conjunto de entradas, una función funcional siempre producirá el mismo resultado de salida, sin importar el estado del programa en un momento dado.

Esto hace que sea muy fácil probar las funciones, ya que solo se necesita verificar que para un conjunto de entradas se obtiene el resultado esperado, sin tener que preocuparse por el estado del programa o por efectos secundarios en otros componentes del código. Esto permite detectar errores de forma más rápida y eficiente, lo que mejora la calidad del código.

La programación funcional es buena para trabajar concurrentemente debido a que promueve el uso de datos inmutables y evita el uso de estado mutable. Esto significa que los datos no pueden ser modificados una vez que son creados, lo que garantiza que se mantengan en un estado consistente durante toda la ejecución del programa.

Esto facilita la implementación de concurrencia, ya que las funciones pueden trabajar de forma simultánea sobre los mismos datos sin tener que preocuparse por conflictos o interbloqueos. Además, el uso de datos inmutables también permite implementar paralelismo de forma más eficiente, ya que las operaciones pueden ejecutarse en diferentes hilos de forma concurrente sin tener que sincronizar el acceso a los datos.

En Typescript se pueden utilizar características de la programación funcional como la inferencia de tipos, la composición de funciones y el uso de operadores como map, filter y reduce. Además, Typescript también admite el uso de funciones de orden superior y el concepto de tipos de datos inmutables.
