# Estado del arte

A lo largo de la historia de la informática se han propuesto inumerables principios y patrones para ayudarnos a ordenar las dependencias y en definitiva mejorar la arquitectura de un sistema. Por diferentes motivos la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al backend, sin embargo muchos de esos conceptos pueden ser considerados "universales" y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del frontend.

En este capítulo vamos a revisar el estado del arte en cuanto a arquitectura de software se refiere. Revisaremos los conceptos y principios más relevantes en este ámbito, así como los patrones y prácticas más utilizados.

En primer lugar, hablaremos de las arquitecturas limpias, que se basan en una serie de principios y reglas que permiten crear sistemas más robustos y fáciles de mantener. Veremos también los principios más conocidos que se aplican en desarrollo software.

Posteriormente, repasaremos algunos patrones en arquitectura de software aplicados a frontend, es decir, las soluciones y estructuras más utilizadas en la actualidad. Estos patrones nos permiten resolver problemas comunes de manera eficiente y evitar errores comunes en el diseño de sistemas.

Por último, haremos un breve repaso sobre los paradigmas de programación y comentaremos las arquitecturas hexagonales en frontend. Estas arquitecturas permiten aislar la lógica de negocio de la interfaz gráfica y facilitan la integración con diferentes plataformas y sistemas.

## Arquitecturas limpias

"Arquitectura limpia" es el término utilizado para describir una forma de estructurar el software descrita en su [libro homónimo](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164). Este tipo de arquitecturas han sentado las bases para otras muchas pero sus principios básicos se conservan en todas ellas.

A mi entender, la idea fundamental detrás de las arquitecturas limpias consiste en separar claramente "el código nuestras aplicaciones que da dinero" (_lógica de negocio_) de el código necesario para que las aplicaciones funcionen.

Veámoslo con un ejemplo que creo que todo el mundo entenderá, _"las hipotecas bancarias."_. A grandes rasgos podemos decir que los bancos ofrecen préstamos a un determinado tipo de interes durante un númeo de años y obtenían un beneficio de esto. Dentro del argot bancario, se definen una serie de entidades cómo, _Préstamo_, `_Tipo de interés_ o _Cliente_ que todo banquero conoce y maneja a diario.

A partir de estas entidades los banqueros aplicarán diferentes reglas que darán sentido a su negocio y les permitirán ganar dinero. Este conjuto de reglas es lo que se conoce como **lógica de negocio**

Obsérvese que las hipotecas y los bancos existían mucho antes de que existiese el primer ordenador. Todo lo anteriormente mencionado pude existir sin la necesidad de que existan ordenadores. Es perféctamente posible anotar los datos de un cliente en un folio, calcular con papel y bolígrafo las condiciones de su hipoteca y firmarla.

Decimos por tanto, que el medio por el cual se recolectan los datos del cliente, el medio para calcular las condiciones de la hipoteca y cómo se firma son **detalles** que lógica de negocio no necesita conocer. La lógica de negocio se limita a establecer reglas que podrán ser implementadas de diferentes formas.

_"Se notificará mensualmente al cliente de la cuota mensual aplicada."_

¿Cómo se notifica? ¿Se envía un correo físico? ¿Un SMS? ¿Estará disponible en la web? ¿Se le llamará por teléfono? ¿O lo haremos mediante un asistente de voz?

### La regla de la dependencia

Como acabamos de ver, el concepto fundamental de las arquitecturas limpias es que la dependencia fluye desde fuera hacia dentro. Las entidades no saben nada de las reglas de negocio y las reglas de negocio no saben nada de los detalles de implementación. Bajo este enfoque, la forma en la que se guarda la información es un detalle, interfaz de usuario es un detalle y las comunicaciones con otros sistemas son considerados detalles.

### Entidades

Siguiendo con el ejemplo de los préstamos ¿Cómo modelamos las entidades en el mundo del frontend?

Las entidades son el núcleo de nuestra arquitectura. Son los cimientos sobre los que se construirá el resto de la aplicación y todo el código dependerá de ellas de una forma u otra.

Idealmente la única dependencia que tendrán las entidades es el lenguaje de programación que elijamos. En el caso de typescript me gusta modelar las entidades utilizando tipos e interfaces.

```ts
// IMortage.d.ts

export interface IMortage {
  interest: number;
  amount: number;
  years: number;
}
```

Hay gente que recomienda utilizar clases, sin embargo como se verá a lo largo de este texto, soy partidario de seguir un estilo de programación bastante influenciado por la programación funcional y por lo tanto prefiero utilizar [POJOS](https://es.wikipedia.org/wiki/Plain_Old_Java_Object) fuertemente tipados en su lugar.

### Casos de uso

Los casos de uso contienen toda la lógica y reglas que podemos aplicar a nuestras endidades para que _el negocio funcione_. Por esto también se conocen como _lógica de negocio._

Los casos de uso sólamente deben conocer a las entidades y nunca, bajo ningún concepto, deben conocer detalles como el framework, la interfaz de usuario o el origen de los datos.

Personalmente me gusta agrupar funciones puras en archivos cohesionados a los que llamo `servicios`, por ejemplo un `mortage.service.ts`

```ts
import IMortage from "types/IMortage";

export function computeTotal(mortage: IMortage): number {
  return mortage.amount * mortage.interest * mortage.years;
}

// ... Otras funciones relacionadas

export default { computeTotal };
```

La ventaja que tiene esta aproximación es que al tratarse de funciones puras la lógica de negocio es múy fácil de probar.

#### ¿Hay lógica de negocio en el frontend?

Aunque por lo general el grueso de la lógica de negocio debería vivir en el backend (por seguridad, coherencia entre los diferentes clientes...etc) la respuesta es clara: **El frontend tiene lógica de negocio.**

Validar un formulario antes de enviarlo puede considerarse lógica de negocio, pintar correctamente un mapa en el cliente utilizando WebGL es lógica de negocio (¡y bastante compleja!) ocultar o mostrar elementos en la UI es lógica de negocio y deshabilitar un botón mientras se ejecuta una petición es lógica de negocio.

Hay gente que argumenta que como esta lógica no es estrictamente necesaria para que exista el negocio, por ejemplo en ejemplo de las hipotecas el requisito _"Deshabilitar el botón de calcular hipoteca mientras no se han introducido todos los datos"_ no debe considerarse como tal. Muchos autores lo denominan _"Logica de presentación"_ o _"lógica de vista"_.

Sin embargo, como habitualmente la forma en la que denominemos a las cosas no afecta a sus características fundamentales. Y es este caso uno de los retos a los que nos enfrentamos los desarrolladores frontend es a no acoplar detalles a la lógica de negocio.

Por suerte existen múltiples patrones y técnicas que desde hace años ofrecen soluciones a este problema.

### Detalles

Una vez tenemos modelado el concepto _Hipoteca_ y tenemos un servicio que nos permite calcular el dinero total una vez pagados los intereses ¿Cómo queremos mostrar esto al usuario?

La maravilla de las arquitecturas limpias es que llegados a este punto tenemos todas las opciones disponibles. El código que hemos escrito hasta ahora podría utilizarse en un servidor de node y ofrecer una API Rest para calcular hipotecas, podríamos implementarla en un asistente de voz y pedirle a Alexa que calcule costes de hipotecas o incluso podríamos utilizarla dentro de nuestra aplicación web hecha en React.

Uno de los aspectos clave de una buena arquitectura es precisamente este. Una buena arquitectura permite, entre otras cosas, retrasar decisiones dando tiempo al equipo a pensar con tiempo la mejor solución posible.

```tsx
import IMortage from "types/IMortage";
import mortageService from "services/mortage.service";

function MortageComponent(props: IMortage) {
  return (
    <section>
      <h2>Calculador de hipoteca </h2>
      <span>Cantidad prestada: {props.amount}</span>
      <span>Tipo de interes: {props.interest}</span>
      <span>Años de duración: {props.years}</span>
      <span>Total: {mortageService.computeTotal(props.amount)}</span>
    </section>
  );
}
```

## Paradigmas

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

### Programación imperativa clásica.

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

### Programación estructurada

- El goto plantea un problema.
- No hay una clara separación entre funciones, todo se basa en variables globales y GOTO
- Aparece el concepto de abstracción. Podemos abstraernos de ciertas partes del código generando "funciones".

- https://es.wikipedia.org/wiki/Programaci%C3%B3n_estructurada
- https://desarrolloweb.com/articulos/programacion-estructurada

#### El problema de la programación imperativa clásica

### Orientado a objetos

La programación orientada a objetos es un paradigma de programación que se basa en el concepto de "objetos", los cuales son entidades que tienen características y comportamientos. La programación orientada a objetos busca modelar la realidad en el mundo de la informática, haciendo que el código sea más fácil de entender y mantener.

### Funcional

La programación funcional es un paradigma de programación que se centra en el cálculo y la resolución de problemas a través de la composición y aplicación de funciones matemáticas. Surgió como una forma de mejorar la eficiencia y la legibilidad del código, al enfocarse en el uso de funciones puras y evitar el uso de estado mutable y efectos secundarios.

Las ventajas de la programación funcional incluyen una mayor facilidad para probar y depurar el código, una mayor escalabilidad y una mayor facilidad para trabajar con concurrencia y paralelismo. Sin embargo, su principal inconveniente es que puede ser difícil de aprender y entender para programadores acostumbrados a paradigmas de programación más tradicionales.

La programación funcional es fácil de probar debido a que las funciones en este paradigma son puras, es decir, no tienen efectos secundarios y su comportamiento es determinístico. Esto significa que dado un conjunto de entradas, una función funcional siempre producirá el mismo resultado de salida, sin importar el estado del programa en un momento dado.

Esto hace que sea muy fácil probar las funciones, ya que solo se necesita verificar que para un conjunto de entradas se obtiene el resultado esperado, sin tener que preocuparse por el estado del programa o por efectos secundarios en otros componentes del código. Esto permite detectar errores de forma más rápida y eficiente, lo que mejora la calidad del código.

La programación funcional es buena para trabajar concurrentemente debido a que promueve el uso de datos inmutables y evita el uso de estado mutable. Esto significa que los datos no pueden ser modificados una vez que son creados, lo que garantiza que se mantengan en un estado consistente durante toda la ejecución del programa.

Esto facilita la implementación de concurrencia, ya que las funciones pueden trabajar de forma simultánea sobre los mismos datos sin tener que preocuparse por conflictos o interbloqueos. Además, el uso de datos inmutables también permite implementar paralelismo de forma más eficiente, ya que las operaciones pueden ejecutarse en diferentes hilos de forma concurrente sin tener que sincronizar el acceso a los datos.

En Typescript se pueden utilizar características de la programación funcional como la inferencia de tipos, la composición de funciones y el uso de operadores como map, filter y reduce. Además, Typescript también admite el uso de funciones de orden superior y el concepto de tipos de datos inmutables.

## Principios

**SOLID** es un acrónimo ideado por Robert C Martin que representa cinco ideas básicas de que, según su autor, deberían seguirse en programación orientada a objetos para obtener un código más mantenible.

El problema de estos principios es que son bastante ambiguos y mucha gente, en un esfuerzo inexplicable por aplicarlos por todas partes acaba llegando a soluciones todavía peores.

Esta situación ha llevado a algunos a escribir [libros completos](https://solid-is-not-solid.com/) muy críticos con estos principios.

Con todo, creo que vale la pena repasar estos principios poniendo el foco en las ideas subyacentes y centrándonos en entender el problema que se intenta solucionar. También quiero recordar al lector/a que, irónicamente, en la programación casi nada es binario, y que dentro de cada posible decisión hay muchas gamas de grises por lo que ninguno de estos principios debe verse como una verdad absoluta, si no como unas guías que en muchos casos es buena idea seguir.

### Single responsibility

Este principio es de los más conocidos y a la vez el de los menos comprendidos. La mayoría de la gente, e incluso la Wikipedia enumeran este principio como:

> _"Un módulo debería hacer una sola cosa"_

Sin embargo, la definición que nos da Robert C Martin en su libro es:

> _"Un módulo debería ser responsabilidad de un único actor"_

Viendo esta definición, parece que que el problema de este principio es que es bastante genérico y puede dar lugar a diferentes de interpretaciones. Empecemos por hacernos algunas preguntas.

#### ¿Qué es un módulo?

En el contexto de la programación informática, un módulo es un pedazo de código que realiza una función específica o conjunto de funciones. Esto podría ser un programa independiente, una biblioteca de funciones o un paquete que contiene una colección de módulos relacionados.

Cuando aplicamos esta definición al mundo del frontend podemos decir que un módulo es una función, una clase, o simplemente un archivo.

#### ¿Qué es una responsabilidad?

Una responsabilidad, también según el propio Robert, puede definirse como _un motivo para cambiar_. Los motivos más habituales para cambiar software es arreglar errores, añadir nuevas funcionalidades o mejorar su calidad.

#### ¿Qué es un actor?

Esta es de las preguntas más complejas. Existe un consenso acerca de que un actor puede definirse como `un agente del cambio`. El product manager puede ser un actor, el desarrollador encargado de esa parte del software es un actor...etc

Lo importante aquí es entender que existen diferentes niveles de abstracción que afectarán a diferentes actores. Al product manager no le importan los detalles de implementación y se centrará en el comportamiento del software mientras que los programadores conocerán los nombres de las funciones y cómo interactuan entre ellas.

### Coherencia y Cohesión:

El código puede estar no-cohesionado, es decir, un mismo concepto puede estar repartido en distintos lugares o puede ser incoherente, es decir conceptos que no tienen nada que ver están mezclados en un mismo módulo.

Mi consejo es centrarse en luchar contra lo segundo en lugar de hacer una sola cosa infinitamente. Por lo general, antes de aplica SPR conviente preguntarse si un módulo tiene conceptos mezclados en lugar de preguntarse si un módulo hace una sola cosa, o si es resonsabilidad de un único actor.

#### Conclusión

El esfuerzo mental necesario para programar es elevado, cuantas más cosas tenga que tener un programador en la cabeza más probable es que cometa un error. Esto es algo de lo que una de las primeras personas en llamarse programadoras, [Edsger Dijkstra](https://es.wikipedia.org/wiki/Edsger_Dijkstra), calló en la cuenta en la segunda mitad del siglo XX. Edsger defendía un enfoque modular del software creando pequeñas unidades que se puedan verificar y comprender de forma independiente.

Esto es lo que buscamos con el SRP, reducir la carga cognitiva del desarrollador limitando los conceptos que tenga que tener en la cabeza en un determinado momento. En realidad esto es en lo que se basa la inteligencia humana y es la forma de funcionar de nuestro cerebro, crear abstracciones que nos permitan enfocar nuestro esfuerzo mental en un aspecto concreto de la tarea realizada.

Desde mi punto de vista el principio de responsabilidad única simplemente es un recordatorio de que no se deben mezclar conceptos no relacionados.

Imaginemos el siguiente fragmento de código: ¿Cúmple SRP?

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  sendNotificationToTheUser(user);
}
```

Muchos argumentarán que si y otros discutiran que enviar SMS debería implementarse de forma separada. Los más puristas (entre los que me incluyo) harán este refactor:

```ts
function createUserAndNotify(data: IUserData) {
  const user = _createUser(data);
  sendNotificationToTheUser(user);
}

function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);
}
```

Otros incluso crearían un sistema orientado a plugins donde puedes inyectarle dinámicamente un comportamiento a la función createUser.

```ts
function createUserAndNotify(data: IUserData) {
  return _createUser(data, sendNotificationToTheUser);
}

function _createUser(data: IUserData, cb: (data: IUserData) => void) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);
  cb(user);
}
```

Lo cierto es que todas las soluciones serán igual de válidas **dependiendo del contexto**. Esa es la belleza de la informática, como no hay verdades absolutas nuestro trabajo consiste en pensar los pros y los contras de cada decisión que tomemos y rezar por estar tomando el camino correcto.

Cómo conclusión decir que en mi opinión el SRP no trata tanto de abstraer pequeñas piezas hasta el infinito, si no de eliminar aquellas que rompen la cohesión:

```ts
function createUser(data: IUserData) {
  if (!checkIfDataIsValid(data)) {
    throw Error("Invalid data");
  }

  const user = usersRepository.save(data);

  // Aprovechamos para limpiar tarjetas
  cardsDatabase.checkCards({
    // Mensaje que se enviará a los usuarios
    mesage: "Su tarjeta está a punto de expirar",
    // Tarjetas que expiran dentro de 6 meses
    date: "PT6M",
  });

  sendNotificationToTheUser(user);
}
```

En el ejemplo de arriba vemos un caso exagerado pero tristemente frecuente de código que claramente no pertenece a la función rompiendo totalmente su cohesión. Si queremos cambiar la fecha con la que se envía el mensaje de caducidad de las tarjetas tendríamos que modificar la función `createUser`. O cuando alguien trabaje en la función `checkCards` tendrá que tener en cuenta (carga cognitiva) que puede romper la creación de usuarios sin querer.

### Open Closed

Para sorpresa de muchos, este principio no ha sido enunciado por Robert C Martin, lo enunció Beltran Mayers y lo hizo de la siguiente forma:

> _"SOFTWARE ENTITIES (CLASSES, MODULES, FUNCTIONS, ETC.) SHOULD BE OPEN FOR EXTENSION, BUT CLOSED FOR MODIFICATION."_

Por dar un poco de contexto, esta frase fue escrita en los años 80, cuando para actualizar a la última versión de una librería tenías que conseguirla físicamente e introducir breaking changes era un problema incluso más grande que ahora.

La idea detrás de este principio es evitar que un cambio, en teoría pequeño, resulte en una cascada de cambios en diferentes módulos.

El OCP intenta aboga por el diseño de módulos que sean **fáciles de extender sin necesidad de ser modificados** de forma que cuando aparecen nuevos requisitos simplemente hay que añadir nuevo código en lugar de modificar el existente evitando estos cambios en cascada. Veámoslo con un ejemplo.

**Ejemplo: Sistema de plugins CARTO**

==TODO: Pedir permiso a CARTO para este fragmento==

Cuando trabajé en CARTO formé parte del equipo encargado de Reveal, una plataforma que generaba informes geoespaciales sobre lugares físicos. Esta plataforma permitía estudiar diferentes características de estos lugares y de la zona en la que estaban ubicados, como datos demográficos, puntos de interés, área accesible a pie, tráfico peatonal, entre otros.

Diseñamos el sistema siguiendo una arquitectura limpia, donde teníamos las entidades (Lugar) y un servicio que, dada una entidad, generaba un informe. Este informe no era la página web final; era un objeto intermedio llamado "report" que contenía los datos de forma independiente a su representación visual. Los datos del informe se enviaban a un "web-reporter" que generaba la página web a partir del informe.

![Esquema de Reveal](resources/img/3/carto_reveal_scheme_0.png)

Al poco tiempo, un cliente nos solicitó generar los informes en formato .pdf, y gracias a que habíamos diseñado el sistema con el principio de Open/Closed (OCP) en mente, pudimos añadir un nuevo "pdf-reporter" sin tener que modificar el código existente. Esto nos permitió agregar la nueva funcionalidad de forma rápida y sencilla.

#### Conclusión

- No volverse locos aplicando este principio.
- Lo que se busca es evitar cascadas de cambios.
- Hay que intentar anticiparse al cambio.

### LSP

En 1994 [Barbara Liskov](https://es.wikipedia.org/wiki/Barbara_Liskov) y [Jeannette Wing](https://es.wikipedia.org/wiki/Jeannette_Wing) publicaron un paper titulado [A behavioral notion of subtyping](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf) en el que redefinen la noción de subtipo haciendo incapié en las relaciones semánticas que deben de tener los tipos y los supertipos. Haciendo sobre-simplificación (probablemente incorrecta), podríamos decir que hasta este trabajo las definiciones de tipo y subtipo tenían una visión exclusivamente formal utilizando herramientas [la varianza y la contravarianza](<https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)>). Sin embargo Liskov y Wing se proponen ir más alla y dar una definición foral de la relación entre tipo y supertipo desde un punto de vista semántico y conductual.

![Primera página del paper de Liskov y Wing](resources/img/3/LSP.png)

Veámoslo con unos ejemplos:

**Pilas y Colas**

Imaginemos que nos hemos vuelto locos y decidimos utilizar clases en Typescript. Imaginemos también que por algun motivo el arquitecto decide crear una interfaz llamada `DataStructure<T>`, que define dos métodos `get` y `put`

```ts
interface Datastructure<T> {
  get: T;
  set: (item: T) => void;
}
```

Ahora creamos una nueva clase `Pila` que nos sirve para representar [esta estructura de datos](<https://es.wikipedia.org/wiki/Pila_(inform%C3%A1tica)#:~:text=Una%20pila%20(stack%20en%20ingl%C3%A9s,%2C%20primero%20en%20salir%C2%BB).>) y una nueva clase `Cola` para representar [Colas](<https://es.wikipedia.org/wiki/Cola_(inform%C3%A1tica)>).

```ts
class Stack implements Datastructure { ... }
class Queue implements Datastructure { ... }
```

Podemos ver que estrictamente hablando estas clases son invariantes. Podemos usar una cola y una pila indistintamente y el compilador no va a protestar. Sin embargo **su coportamiento es diferente** y es esto a lo que hacen referencia Wing y Liskov en su artículo. No solo basta con que "compile", ya que el sistema de tipos no es suficiente para capturar todos los errores posibles de un sistema si no que hay que razonar sobre el comportamiento de los subtipos para preservar el comportamiento correcto.

Robert C Martin leyó este artículo y decidió que era buena idea incluirlo como uno de sus principios SO**L**ID ya que el apellido de la autora le encajaba perfectamente a su acrónimo.

La reflexión que hace Robert es que la definición de subtipos de Liskov y Wing debería aplicarse a cualquier interfaz: _"Cualquier implementación de un interfaz debería preservar el comportamiento"_. Además extiende este concepto no sólo a funciones si no a interfaces de cualquier nivel, como por ejemplo una API REST.

Para ilustrar LSP utiliza lo que llama el problema del cuadrado rectángulo. Imaginemos que tenemos una clase rectángulo:

```ts
class Rectangle {
  set width(value) {
    this.#width = value;
  }
  set height(value) {
    this.#height = value;
  }
  // El área se calcula multuplicando anchura por altura
  get area() {
    return this.#width * this.#height;
  }
}
```

Esta clase tiene métodos para establecer su anchura (width) y su altura (height) y un getter para obtener el área. Esta clase puede utilizarse en algún fragmento de nuestro código así:

```ts
const figura = new Rectangle();

figura.width = 2;
figura.height = 3;

figura.area; // 6
```

Ahora imaginemos que queremos crear una clase cuadrado, esta clase extiende de rectángulo y sobreescribe los setters obligando a que altura y anchura tengan el mismo tamaño.

```ts
class Square extends Rectangle {
  set width(value) {
    this.#width = value;
    this.#height = value;
  }
  set height(value) {
    this.#width = value;
    this.#height = value;
  }
}
```

¿Preserva esta subclase el comportamiento anterior?

```ts
const figura = new Square();

figura.width = 2;
figura.height = 3;

// Este código cambia al utilizar un cuadado rompiendo el LSP
figura.area; // 9
```

Como podemos ver en el código superior el comportamiento cambia y por tanto decimos que no cumple LSP.

##### Conclusión

El LSP nos dice simplemente que **a la hora de implementar una interfaz tenemos que asegurarnos de que cualquier implementación de esta interfaz es totalmente intercambiable. Esto implica que los detalles de implementación no van a exponerse nunca "hacia arriba".**

Esto es aplicable a cualquier nivel en el software. Desde una función, por ejemplo, `Array.sort()` es una interfaz que implementa un algoritmo de ordenación, sin embargo como programadores no sabemos el detalle de implementación, podría ser quicksort o mergesort. O a nivel de sistema, `Notifier.sendSMS(message)` podría estar montando utilizando Twillio o podría ser una implementación propia.

### ISP

---

El principio de segregación de interfaces (Interface Segregation Principle) establece que las interfaces deben ser lo más pequeñas y específicas posibles, evitando definir métodos que no sean utilizados por todas las clases que la implementan. En otras palabras, este principio señala que es mejor tener varias interfaces pequeñas y específicas que una sola gran y genérica.

De esta manera, se evita la creación de interfaces muy grandes y poco específicas que obliguen a las clases que las implementen a implementar métodos que no utilizan, lo que genera código innecesario y dificulta la mantenibilidad del sistema. Además, esto permite que las clases puedan implementar solo las interfaces que necesiten, lo que mejora la flexibilidad y la reutilización de código.

---

El principio se segregación de interfaces (ISP) es quizá uno de los más sencillos de entender. En esencia, nos dice que por lo general es mala idea depender de cosas que no vamos a necesitar y que por lo tanto es buena idea dividir los conceptos con los que trabajamos tratando de maximizar la cohesión y minimizar el acoplamiento.

De nuevo este principio se puede aplicar a cualquier nivel, desde funciones hasta la arquitectura del sistema completo.

===TODO===

Ejemplo, mostrar tambien diagrama en el que procesar pago conozca demasiadas cosas.

```ts
interface IProps {}

function calcularPrecioTotal(props: IProps) {
  return (
    <article>
      <div> {props.nombre} </div>
      <div>{props.precio * props.impuestos - props.descuento}</div>
    </article>
  );
}
```

### DIP

El principio de inversión de dependencias es desde mi punto de vista el más importante de todos, este principio dice:

> _"Un sistema es más flexible si depende de abstracciones en lugar de depender de detalles"_

En lenguajes tipados estáticamente como Java o Kotlin, esto se traduce a que los imports deberían hacer referencia a interfaces o clases abstractas.

Sin embargo en el mundo del Javascript / Typescript es más difícil de implementar este principio y donde diremos que sólo deberíamos depender de "abstracciones estables".

Por ejemplo, imaginemos que nuestro product manager quiere enviar analíticas a Google Analytics cada vez que un usuario haga click en un botón.

```ts
function FooComponent() {
  return (
    <button
      onClick={() => googleAnalytics.send("foo-button-clicked")}
    >
      click me
    </button>
  );
}
```

### Conclusión

===TODO===

Todo gira en torno a lo mismo: Definir interfaces claras que nos permitan trabajar a diferentes niveles de abstracción. Evitar que las dependencias se propaguen en exceso permitiendo a los programadores razonar sobre pequeños problemas de forma asilada. Evitar añadir carga cognitiva con detalles y razonar sobre abstracciones (interfaces) siempre que sea posible.

### Principios aplicados a componentes

En el libro de clean architecture se habla de principios de componentes y menciona acoplamiento y cohesión.

#### Cohesion

#### Acoplamiento

## Patrones

Los patrones de diseño en software son soluciones típicas a problemas comunes que se presentan en el diseño de aplicaciones y sistemas de software. Estos patrones proporcionan una forma estructurada y probada de abordar y resolver estos problemas de manera eficiente, y son ampliamente utilizados por los desarrolladores de software para mejorar la calidad y la fiabilidad de sus sistemas.

Hay varios tipos diferentes de patrones de diseño, como los patrones de creación, que se utilizan para controlar la forma en que se crean y se utilizan los objetos en una aplicación; los patrones de comportamiento, que se enfocan en la interacción entre los objetos en un sistema; y los patrones de estructura, que se centran en cómo se organizan y se relacionan los diferentes elementos de un sistema.

Los patrones de diseño son una herramienta valiosa para los desarrolladores de software ya que les permiten aplicar soluciones probadas a problemas comunes en lugar de tener que inventar soluciones desde cero, lo que puede ahorrar tiempo y esfuerzo y ayudar a garantizar la calidad y la estabilidad del sistema resultante. Además, los patrones de diseño también pueden facilitar la comunicación y la colaboración entre desarrolladores, ya que proporcionan un lenguaje común para hablar sobre el diseño de software.

### Patrones clásicos (Gang of Four)

- Explicar en que contexto se definieron estos patrones
- Estos patrones estan muy orientados a programación orientada a objetos y la mayoría de la literatura es java-oriented
- Eso hace que no tenga sentido aplicar muchos de ellos a typescript directamente sin embargo merece la pena repasar las ideas detrás de ellos para extraer su esencia.

#### Patrones creacionales

[https://refactoring.guru/es/design-patterns/creational-patterns](https://refactoring.guru/es/design-patterns/creational-patterns)

##### Factoría

##### Factoría asbtracta

##### Builder

##### Prototype

##### Singleton

#### Patrones estructurales

##### Adaptador

##### Bridge

##### Composite

##### Decorator

##### Facade

##### Flyweight

##### Proxy

#### Patrones de comportamiento

##### Chain of Responsibility

##### Command

##### Iterator

##### Mediator

##### Memento

##### Observer

##### State

##### Strategy

##### Template Method

##### Visitor

### MVC

El patrón de diseño de software modelo-vista-controlador es uno de los patrones de diseño más populares y ampliamente utilizados en el desarrollo de aplicaciones de software. Este patrón se basa en la separación de responsabilidades en tres componentes principales: la vista, el controlador y el modelo.

La vista es la parte de la aplicación que se encarga de presentar la interfaz de usuario al usuario final. Esta parte de la aplicación se encarga de recoger la entrada del usuario, procesarla y mostrarla en la interfaz de usuario.

El controlador es la parte de la aplicación que se encarga de gestionar las interacciones entre la vista y el modelo. El controlador recibe la entrada del usuario desde la vista, la procesa y la envía al modelo para que realice la acción correspondiente.

El modelo es la parte de la aplicación que se encarga de almacenar y gestionar la información de la aplicación. El modelo es el encargado de llevar a cabo las operaciones necesarias sobre la información y devolver el resultado al controlador para que sea presentado al usuario a través de la vista.

El patrón vista-controlador permite separar las responsabilidades de cada componente de la aplicación, lo que facilita el mantenimiento y extensión del código. Además, permite reutilizar fácilmente componentes individuales en diferentes aplicaciones.

Uno de los principales beneficios del patrón vista-controlador es que permite a los desarrolladores cambiar la interfaz de usuario de la aplicación sin tener que modificar el resto del código. Esto es especialmente útil en aplicaciones que requieren ser adaptadas a diferentes dispositivos o plataformas.

En resumen, el patrón vista-controlador es un patrón de diseño de software muy útil para desarrollar aplicaciones que requieren una interfaz de usuario y una gestión eficiente de la información. Gracias a la separación de responsabilidades en los componentes vista, controlador y modelo, el patrón vista-controlador facilita el mantenimiento y extensión del código y permite una fácil reutilización de componentes individuales.

### MVVM

El patrón de diseño de software Modelo-Vista-VistaModelo (MVVM en inglés) es una variante del patrón vista-controlador que se ha vuelto muy popular en el desarrollo de aplicaciones de interfaz de usuario.

Al igual que el patrón vista-controlador, MVVM separa la aplicación en tres componentes principales: la vista, el modelo y el vista modelo. La vista se encarga de presentar la interfaz de usuario al usuario final y recoger su entrada. El modelo almacena y gestiona la información de la aplicación.

La principal diferencia entre MVVM y vista-controlador es el componente vista modelo, que se encarga de gestionar las interacciones entre la vista y el modelo. En lugar de enviar directamente la entrada del usuario al modelo como en el patrón vista-controlador, en MVVM el vista modelo recibe la entrada de la vista y la procesa antes de enviarla al modelo.

Esta arquitectura permite una mayor separación de responsabilidades entre los componentes de la aplicación, lo que facilita el mantenimiento y extensión del código. Además, al tener un componente dedicado a gestionar las interacciones entre la vista y el modelo, MVVM permite una mayor flexibilidad en la interfaz de usuario y una mejor reutilización de componentes individuales.

En resumen, el patrón MVVM es una variante del patrón vista-controlador que se ha vuelto muy popular en el desarrollo de aplicaciones de interfaz de usuario. MVVM permite una mayor separación de responsabilidades entre los componentes de la aplicación, lo que facilita el mantenimiento y extensión del código, y permite una mayor flexibilidad y reutilización de componentes individuales.

### MVVC

El patrón de diseño de software Modelo-Vista-Controlador-Vista (MVVC en inglés) es una variante del patrón vista-controlador que se ha vuelto popular en el desarrollo de aplicaciones web.

Al igual que en el patrón vista-controlador, en MVVC la aplicación se divide en tres componentes principales: la vista, el modelo y el controlador. La vista se encarga de presentar la interfaz de usuario al usuario final y recoger su entrada. El modelo almacena y gestiona la información de la aplicación. El controlador gestiona las interacciones entre la vista y el modelo.

La principal diferencia entre MVVC y vista-controlador es la inclusión de un cuarto componente llamado vista controlador. Este componente se encarga de gestionar las interacciones entre la vista y el controlador, permitiendo una mayor separación de responsabilidades y facilitando el mantenimiento y extensión del código.

En resumen, el patrón MVVC es una variante del patrón vista-controlador que se ha vuelto popular en el desarrollo de aplicaciones web. MVVC incluye un cuarto componente, la vista controlador, que permite una mayor separación de responsabilidades y facilita el mantenimiento y extensión del código.

### Patron observador

El patrón observador es un patrón de diseño muy útil en el desarrollo de aplicaciones frontend, ya que permite que diferentes partes de una interfaz de usuario se comuniquen y actualicen de manera dinámica. Por ejemplo, si tenemos un formulario que permite al usuario ingresar una dirección de correo electrónico y un botón de envío, el patrón observador nos permitiría verificar la validez del correo electrónico en tiempo real y habilitar o deshabilitar el botón de envío en función de si el correo es válido o no.

Otro ejemplo podría ser una aplicación que muestra una lista de elementos y una barra de búsqueda. Cuando el usuario escribe en la barra de búsqueda, el patrón observador nos permitiría actualizar la lista de elementos en tiempo real para mostrar solo aquellos que coinciden con la búsqueda.

En general diremos que el patrón observador es un patrón de diseño de software que permite que un objeto reciba notificaciones de cambios en otro objeto. Esto se logra mediante la definición de una interfaz común para los objetos que deseen recibir notificaciones (observadores) y una forma para que los objetos que realizan cambios (sujetos) notifiquen a los observadores cuando ocurren cambios.

La idea detrás del patrón observador es permitir que diferentes objetos en una aplicación se comuniquen entre sí **sin necesidad de conocerse directamente.** Esto facilita la adición, eliminación y actualización de objetos en una aplicación de manera dinámica, ya que los objetos solo necesitan implementar la interfaz de observador y registrarse para recibir notificaciones de cambios en el sujeto.

[https://refactoring.guru/design-patterns/observer/typescript/example](https://refactoring.guru/design-patterns/observer/typescript/example)

## Arquitectura Hexagonal & ports and adapters

Revisar con Codely
