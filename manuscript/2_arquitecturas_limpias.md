# Arquitecturas limpias

A lo largo de la historia de la informática, se han propuesto innumerables principios y patrones para ayudarnos a ordenar las dependencias y, en definitiva, mejorar la arquitectura de un sistema. Por diferentes motivos, la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al *backend*; sin embargo, muchos de esos conceptos pueden considerarse "universales" y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del *frontend*.

«Arquitectura limpia» es el término utilizado para describir una forma de estructurar el *software* mostrada en el [libro homónimo escrito por Robert C Martin](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164). Este tipo de arquitecturas ha sentado las bases para muchas otras, pero sus principios básicos se conservan en todas ellas.

A mi entender, la idea fundamental detrás de las arquitecturas limpias consiste en separar claramente *"el código de nuestras aplicaciones que da dinero"*, tambien llamado **lógica de negocio**, del resto código necesario para que las aplicaciones funcionen.

Veámoslo con un ejemplo que creo que todo el mundo entenderá: "las hipotecas bancarias". A grandes rasgos, podemos decir que los bancos ofrecen préstamos a un determinado tipo de interés durante un número de años y obtienen un beneficio de esto. Dentro del argot bancario, se definen una serie de *"entidades"* como *Préstamo*, *Tipo de interés* o *Cliente* que todo banquero conoce y maneja a diario.

A partir de estas entidades, los banqueros aplicarán diferentes reglas que darán sentido a su negocio y les permitirán ganar dinero. Este conjunto de reglas es lo que se conoce como **lógica de negocio**.

Obsérvese que las hipotecas y los bancos existían mucho antes de que existiese el primer ordenador. Todo lo anteriormente mencionado puede existir sin la necesidad de que existan ordenadores y es perfectamente posible anotar los datos de un cliente en un folio, calcular con papel y bolígrafo las condiciones de su hipoteca, firmarla y generar dinero con ello. Por ello, llamamos a este tipo de reglas **lógica de negocio**.

Por otra parte, el medio por el cual se recolectan los datos del cliente, el medio para calcular las condiciones de la hipoteca y cómo se firma son **detalles** que la lógica de negocio no necesita conocer.

Simplificándolo, la lógica de negocio se limita a establecer reglas que podrán ser implementadas de diferentes formas. Por ejemplo, una regla de negocio sería:

> *"Se notificará mensualmente al cliente de su saldo actual y de su deuda pendiente."*

Esta regla de negocio no nos dice cómo se notificará al cliente. Esa notificación se considera un detalle de implementación. ¿Se envía un correo físico? ¿Un SMS? ¿Estará disponible en la web? ¿Se le llamará por teléfono? ¿O lo haremos mediante un asistente de voz?

Uno de los grandes éxitos de las arquitecturas limpias es que separan claramente la lógica de negocio de los detalles de implementación. En terminos vistos en este texto, las arquitecturas limpias crean abstracciones e interfaces de forma que la lógica de negocio no depende de los detalles de implementación y son estos últimos los que dependen de la lógica de negocio.

## La regla de la dependencia

Uno de los conceptos fundamentales de las arquitecturas limpias es **que la dependencia fluye desde fuera hacia dentro.** En la parte interior se encuentran las entidades. Las entidades no saben nada de las reglas de negocio pero las reglas de negocio si que conocen las entidades. A su vez las reglas de negocio no saben nada de los detalles de implementación. Bajo este enfoque, la forma en la que se guarda la información es un detalle, la interfaz de usuario es un detalle y las comunicaciones con otros sistemas son considerados detalles. A continuación veremos en más profundidad cada una de estas capas.

{width: "40%"}
![El flujo de las dependencias en las arquitecturas limpias.](resources/img//2_arquitectura/arquitectura_limpia.png)

## Entidades

En el marco de las Arquitecturas Limpias las entidades son los objetos de software que representan los elementos esenciales del negocio. Un `Préstamo`, un `Cliente`, o un `Tipo de interés` serían ejemplos de entidades.

Por lo general las entidades presentan las siguientes características:

1. **Entidad intrínseca:** Como su propio nombre indica, las entidades son conceptos que pueden existir por sí mismos y no dependen de la informática para existir. El concepto *Cuenta bancaria* y *Historial de movimientos* existen aunque no existiesen los ordenadores. Decimos por tanto que tienen entidad por si mismos. Por otra parte un archivo que transforma datos a XML para que lo entienda otro sistema no se considera una entidad de negocio.
2. **Independencia de detalles:** Las entidades son independientes de cualquier detalle de implementación.
   1. El framework: El framework elegido para desarrollar una aplicación se considera un un detalle de implementación por lo que las entidades no deben depender de él ni conocerlo de ninguna manera.
   2. La UI: De forma similar, la interfaz de usuario elegida para mostrar las entidades es un detalle de implementación. Las entidades no deben saber si se muestran en una página con texto verde en mayúsculas o en un canvas con gráficos 3D.
   3. La persistencia: Las entidades no deben saber cómo se almacenan y recuperan. Nuestra aplicación puede utilizar una API REST, GraphQL o RPC. En cualquier caso, las entidades no deben conocer los detalles de implementación de la persistencia.
3. **Resistencia al Cambio:** Las entidades son menos susceptibles a cambios en comparación con otras capas de la aplicación. Una librería de validación de formularios o de analíticas puede cambiar cada cierto tiempo, pero el concepto `Usuario` se mantendrá más estable a lo largo del tiempo.

Las entidades son los cimientos sobre los que se construirá el resto de la aplicación y todo el código dependerá de ellas de una forma u otra. Por esto tienen que ser bastante estables y la única dependencia que tendrán en el caso ideal es el propio lenguaje de programación que elijamos. En el caso de *TypeScript*, me gusta modelar las entidades utilizando tipos e interfaces definidos en [archivos de declaraciones de tipos](https://www.typescriptlang.org/docs/handbook/2/type-declarations.html#dts-files).

Por ejemplo, para modelar el concepto de hipoteca, podríamos crear un archivo `IMortage.d.ts` con el siguiente contenido:

```ts
// IMortage.d.ts

export interface IMortage {
  interest: number;
  amount: number;
  years: number;
}
```

D> Hay personas que recomiendan utilizar clases; sin embargo, a lo largo de este texto se verá que soy partidario de seguir un estilo de programación ampliamente influenciado por la programación funcional. Por lo tanto, prefiero utilizar [POJOs](https://es.wikipedia.org/wiki/Plain_Old_Java_Object) fuertemente tipados en su lugar. En el contexto de este texto, un POJO no es más que un objeto literal cuyo propósito es almacenar y transmitir datos.

## Reglas de negocio

Aunque en el libro de clean architecture [Robert C Martin hace una distinción más precisa entre reglas de negocio, reglas de negocio críticas y casos de uso](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), en este texto trataremos con una versión resumida de las mismas.

Consideraremos lógica de negocio a todas esas reglas que permiten que "el negocio funcione" y que **existen independientemente de la informática**. Por ejemplo, calcular el total de una hipoteca o mover dinero de una cuenta a otra serían ejemplos reglas de negocio porque tanto el concepto de hipoteca como el de movimiento bancario existían desde muchos años antes de que se construyera el primer computador y permitían a los bancos ganar dinero.

De acuerdo con la regla de la dependencia la lógica de negocio estará limitada a conocer únicamente las entidades y nunca, bajo ninguna circunstancia, deben tener conocimiento de detalles como el framework, la interfaz de usuario o el origen de los datos.

Personalmente, me gusta agrupar la lógica de negocio en funciones puras dentro de archivos cohesionados a los que llamo `servicios`, por ejemplo, un archivo llamado `mortage.service.ts` contendrá la lógica de negocio relacionados con las hipotecas.

```ts
// Importamos las entidades necesarias
import { IMortage } from "types/IMortage";

/**
 * Caso de uso: Calcular el total de una hipoteca
 */
export function computeTotal(mortage: IMortage): number {
  return mortage.amount * mortage.interest * mortage.years;
}

/**
 * Caso de uso: Conceder una hipoteca a un cliente
 */
export function grant(mortage: IMortage, userId: string): IMortage {}

/**
 * Caso de uso: Cancelar una hipoteca
 */
export function cancel(mortage: IMortage): IMortage {}
```

La ventaja de esta aproximación es que, al tratarse de funciones puras, la lógica de negocio es muy fácil de probar. Por ejemplo la función `computeTotal` es una función pura que recibe una hipoteca y devuelve un número. Por lo tanto, podemos probarla de la siguiente forma:

```ts
import { computeTotal } from "services/mortage.service";

describe("mortage.service", () => {
  describe("computeTotal", () => {
    it("should compute the total of a mortage", () => {
      const mortage = {
        amount: 100000,
        interest: 0.05,
        years: 30,
      };

      const total = computeTotal(mortage);

      expect(total).toBe(150000);
    });
  });
});
```

Una vez tenemos las entidades y los la lógiaca de negocio definidos y probados, podemos empezar a hablar de los detalles de implementación. Entre estos detalles se encuentran la interfaz de usuario, la persistencia de datos, la comunicación con otros sistemas, etc.

La parte interesante de las arquitecturas limpias es que desacoplan la lógica de negocio de los detalles de implementación. Por lo tanto, podemos cambiar los detalles de implementación sin que la lógica de negocio se vea afectada reduciendo la carga cognitiva que soportan los programadores.

### ¿Existe lógica de negocio en el frontend?

Una de las preguntas que más debate ha generado mientras escribía este texto es si existe o no lógica de negocio en el frontend.

Es evidente que, por diversas razones (seguridad, coherencia entre múltiples clientes, etc.), la mayor parte de la lógica de negocio debería residir en el backend. Sin embargo, existen pequeños fragmentos de funcionalidad en el frontend que podríamos (y en mi opinión, deberíamos) considerar como lógica de negocio.

¿Cómo validamos un formulario antes de enviarlo? ¿Debemos mostrar un campo vacío como erróneo? ¿Deberíamos indicar que el correo electrónico es incorrecto cada vez que se escriba un carácter o al perder el foco? ¿Debemos deshabilitar el botón de enviar hasta que el formulario sea válido?

Algunas personas argumentan que, dado que esta lógica no es estrictamente necesaria para el funcionamiento del negocio, por ejemplo, en el caso de hipotecas, el requisito "Deshabilitar el botón de calcular hipoteca mientras no se han introducido todos los datos" no debe considerarse como tal. Muchos autores lo denominan "lógica de presentación" o "lógica de vista".

En el otro extremo, tenemos aplicaciones como Google Maps, cuya lógica de vista es tan compleja y aporta tanto valor que puede considerarse como lógica de negocio.

Independientemente de la denominación, lo que sí parece claro es que el frontend tiene una serie lógica que debe programarse de forma correcta para que que la aplicación ofrezca una buena experiencia de usuario. En mi experiencia si la tratamos como lógica de negocio desde un punto de vista arquitectónico y la separamos de los detalles de implementación, el código resultante es más fácil de mantener y evolucionar.

## Detalles

Una vez modelado el concepto de `Hipoteca` como entidad, y un servicio que nos permite calcular el dinero total y los intereses pagados como lógica de negocio. ¿Cómo queremos mostrar estos al usuario?

La maravilla de las arquitecturas limpias es que, en este punto, tenemos todas las opciones disponibles. El código que hemos escrito hasta ahora podría utilizarse en un servidor de *Node.js* y ofrecer una API REST para calcular hipotecas. Podríamos implementarlo en un asistente de voz y pedirle que calcule los costes de las hipotecas, e incluso podríamos utilizarlo dentro de nuestra aplicación web desarrollada en React, Angular o Vue.

Precisamente, uno de los aspectos clave de una buena arquitectura, presentado en el primer capítulo, es este. Una buena arquitectura permite, entre otras cosas, retrasar decisiones y brindar tiempo al equipo para pensar en la mejor solución posible.

De nuevo, en términos formales, podemos decir que la lógica de negocio y las entidades son totalmente independientes de los detalles de implementación. Ambos se limitan a ofrecer una interfaz conocida de forma que pueden ser utilizados por cualquier otra pieza de código.

Por ejemplo, un componente escrito en React podría utilizar el servicio de hipotecas para calcular el total de una hipoteca y mostrarlo en pantalla.

```tsx
import IMortage from "types/IMortage";
import mortageService from "services/mortage.service";

interface IMortageComponentProps {
  mortage: IMortage;
}

function MortageComponent(props: IMortageComponentProps) {
  return (
    <section>
      <h2>Calculador de hipoteca </h2>
      <span>Cantidad prestada: {props.mortage.amount}</span>
      <span>Tipo de interes: {props.mortage.interest}</span>
      <span>Años de duración: {props.mortage.years}</span>
      <span>Total: {mortageService.computeTotal(props.mortage)}</span>
    </section>
  );
}
```

Es importante destacar que, en este punto, el componente no sabe cómo se calcula el total de la hipoteca. Desde el punto de vista del componente, esto es un detalle de implementación. El componente solo sabe que, si le pasamos la entidad `Hipoteca`, el servicio de hipotecas nos devolverá un número que representa el coste total.

![Diagrama de dependencias del calculador de hipotecas](resources/img/2_arquitectura/arquitectura_2.png)

Por lo tanto, decimos que existe un *conacimiento* estático de nombre y tipo entre el `MortageComponent` y la entidad `IMortage`, ya que ambas partes deben ponerse de acuerdo en los nombres y tipos de las entidades que se intercambian.

Si `IMortage` pasa a llamarse `Mortage` o `Hipoteca`, el programa dejará de funcionar. Si `IMortage` pasa a tener un campo `amount` de tipo `string` en lugar de `number`, el programa también dejará de funcionar.

Estos tipos de *conacimiento* son prácticamente inevitables y son los más débiles que podemos tener en un sistema. Debido a que se trata de un *conacimiento* estático, el compilador o herramientas como [ESLint](https://eslint.org/) pueden detectarlos y prevenirlos antes de que el programa se ejecute.

## Resumen

En este capítulo hemos visto que las arquitecturas limpias proponen separar la lógica de negocio de los detalles de implementación. A su vez la lógica de negocio se divide en dos grupos, las entidades y las reglas de negocio. Las entidades representan los conceptos clave del negocio y la lógica de negocio representan las reglas que se aplican a esas entidades. Por último, los detalles de implementación son los encargados de realizar todas las tareas restantes como mostrar la información al usuario, persistir los datos, gestionar una caché o comunicarse con otros sistemas.
