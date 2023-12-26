**# Arquitecturas limpias

A lo largo de la historia de la informática, se han propuesto innumerables principios y patrones para ayudarnos a ordenar las dependencias y, en definitiva, mejorar la arquitectura de un sistema. Por diferentes motivos, la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al _backend_; sin embargo, muchos de esos conceptos pueden considerarse "universales" y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del _frontend_.

«Arquitectura limpia» es el término utilizado para describir una forma de estructurar el _software_ descrita en su [libro homónimo](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164). Este tipo de arquitecturas ha sentado las bases para muchas otras, pero sus principios básicos se conservan en todas ellas.

A mi entender, la idea fundamental detrás de las arquitecturas limpias consiste en separar claramente _"el código de nuestras aplicaciones que da dinero"_ tambien llamado _lógica de negocio_ del resto código necesario para que las aplicaciones funcionen.

Veámoslo con un ejemplo que creo que todo el mundo entenderá: "las hipotecas bancarias". A grandes rasgos, podemos decir que los bancos ofrecen préstamos a un determinado tipo de interés durante un número de años y obtienen un beneficio de esto. Dentro del argot bancario, se definen una serie de _"entidades"_ como _Préstamo_, _Tipo de interés_ o _Cliente_ que todo banquero conoce y maneja a diario.

A partir de estas entidades, los banqueros aplicarán diferentes reglas que darán sentido a su negocio y les permitirán ganar dinero. Este conjunto de reglas es lo que se conoce como **lógica de negocio**.

Obsérvese que las hipotecas y los bancos existían mucho antes de que existiese el primer ordenador. Todo lo anteriormente mencionado puede existir sin la necesidad de que existan ordenadores. Es perfectamente posible anotar los datos de un cliente en un folio, calcular con papel y bolígrafo las condiciones de su hipoteca y firmarla.

Decimos, por tanto, que el medio por el cual se recolectan los datos del cliente, el medio para calcular las condiciones de la hipoteca y cómo se firma son **detalles** que la lógica de negocio no necesita conocer. La lógica de negocio se limita a establecer reglas que podrán ser implementadas de diferentes formas.

Por ejemplo, una regla de negocio sería:

"_Se notificará mensualmente al cliente de su saldo actual y de su deuda pendiente._"

¿Cómo se notifica? ¿Se envía un correo físico? ¿Un SMS? ¿Estará disponible en la web? ¿Se le llamará por teléfono? ¿O lo haremos mediante un asistente de voz?

Las arquitecturas limpias dan una respuesta a cómo estructurar el código de forma que las reglas de negocio sean lo más independientes posibles de los detalles de implementación.

## La regla de la dependencia

Uno de los conceptos fundamentales de las arquitecturas limpias es que la dependencia fluye desde fuera hacia dentro. Las entidades no saben nada de las reglas de negocio y las reglas de negocio no saben nada de los detalles de implementación. Bajo este enfoque, la forma en la que se guarda la información es un detalle, la interfaz de usuario es un detalle y las comunicaciones con otros sistemas son considerados detalles.

![El flujo de las dependencias en las arquitecturas limpias.](resources/img//2_arquitectura/arquitectura_limpia.png)

## Entidades

Las entidades son el núcleo de nuestra arquitectura. Son los cimientos sobre los que se construirá el resto de la aplicación y todo el código dependerá de ellas de una forma u otra. Siguiendo con el ejemplo de los préstamos, ¿cómo modelaríamos las entidades en el mundo del _frontend_?

Idealmente, la única dependencia que tendrán las entidades es el lenguaje de programación que elijamos. En el caso de _TypeScript_, me gusta modelar las entidades utilizando tipos e interfaces definidos en [archivos de declaraciones de tipos](https://www.typescriptlang.org/docs/handbook/2/type-declarations.html#dts-files).

```ts
// IMortage.d.ts

export interface IMortage {
  interest: number;
  amount: number;
  years: number;
}
```

Hay personas que recomiendan utilizar clases; sin embargo, a lo largo de este texto se verá que soy partidario de seguir un estilo de programación ampliamente influenciado por la programación funcional. Por lo tanto, prefiero utilizar [POJOs](https://es.wikipedia.org/wiki/Plain_Old_Java_Object) fuertemente tipados en su lugar.

## Casos de uso

Los casos de uso engloban toda la lógica y las reglas que podemos aplicar a nuestras entidades para que "el negocio funcione". Por esta razón, también se les conoce como "lógica de negocio".

Los casos de uso deben estar limitados a conocer únicamente las entidades y nunca, bajo ninguna circunstancia, deben tener conocimiento de detalles como el framework, la interfaz de usuario o el origen de los datos.

Personalmente, me gusta agrupar funciones puras en archivos cohesionados a los que llamo `servicios`, por ejemplo, un `mortage.service.ts`.

```ts
// Importamos las entidades necesarias
import { IMortage } from "types/IMortage";

/**
 * Los servicios definen funciones puras que realizan operaciones sobre las entidades
 */
export function computeTotal(mortage: IMortage): number {
  return mortage.amount * mortage.interest * mortage.years;
}
```

La ventaja de esta aproximación es que, al tratarse de funciones puras, la lógica de negocio es muy fácil de probar.

### ¿Existe lógica de negocio en el frontend?

Una de las preguntas que más debate ha generado mientras escribía este texto es si existe o no lógica de negocio en el frontend.

Es evidente que, por diversas razones (seguridad, coherencia entre múltiples clientes, etc.), la mayor parte de la lógica de negocio debería residir en el backend. Sin embargo, existen pequeños fragmentos de funcionalidad en el frontend que podríamos (y en mi opinión, deberíamos) considerar como lógica de negocio.

¿Cómo validamos un formulario antes de enviarlo? ¿Debemos mostrar un campo vacío como erróneo? ¿Deberíamos indicar que el correo electrónico es incorrecto cada vez que se escriba un carácter o al perder el foco? ¿Debemos deshabilitar el botón de enviar hasta que el formulario sea válido?

Algunas personas argumentan que, dado que esta lógica no es estrictamente necesaria para el funcionamiento del negocio, por ejemplo, en el caso de hipotecas, el requisito "Deshabilitar el botón de calcular hipoteca mientras no se han introducido todos los datos" no debe considerarse como tal. Muchos autores lo denominan "lógica de presentación" o "lógica de vista".

Independientemente de la denominación, lo que sí parece claro es que el frontend tiene una serie de reglas que deben cumplirse para que la aplicación funcione correctamente, y estas reglas no son triviales. Por lo tanto, en mi opinión, es necesario separarlas del resto de la aplicación y tratarlas como lógica de negocio desde un punto de vista arquitectónico.

## Detalles

Una vez modelado el concepto de _Hipoteca_ como entidad, y un servicio que nos permite calcular el dinero total y los intereses pagados como lógica de negocio. ¿Cómo queremos mostrar estos al usuario?

La maravilla de las arquitecturas limpias es que, en este punto, tenemos todas las opciones disponibles. El código que hemos escrito hasta ahora podría utilizarse en un servidor de _node_ y ofrecer una API REST para calcular hipotecas. Podríamos implementarlo en un asistente de voz y pedirle que calcule los costes de las hipotecas, e incluso podríamos utilizarlo dentro de nuestra aplicación web desarrollada en React.

Precisamente, uno de los aspectos clave de una buena arquitectura, presentado en el primer capítulo, es este. Una buena arquitectura permite, entre otras cosas, retrasar decisiones y brindar tiempo al equipo para pensar en la mejor solución posible.

En términos formales, podemos decir que la lógica de negocio y las entidades son totalmente independientes de los detalles de implementación. Ambos se limitan a ofrecer una interfaz conocida de forma que pueden ser utilizados por cualquier otra pieza de código.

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

Por lo tanto, decimos que existe un _conacimiento_ estático de nombre y tipo entre el `MortageComponent` y la entidad `IMortage`, ya que ambas partes deben ponerse de acuerdo en los nombres y tipos de las entidades que se intercambian.

Si `IMortage` pasa a llamarse `Mortage` o `Hipoteca`, el programa dejará de funcionar. Si `IMortage` pasa a tener un campo `amount` de tipo `string` en lugar de `number`, el programa también dejará de funcionar.

Estos tipos de _conacimiento_ son prácticamente inevitables y son los más débiles que podemos tener en un sistema. Debido a que se trata de un _conacimiento_ estático, el compilador o herramientas como ESLint pueden detectarlos y prevenirlos antes de que el programa se ejecute.
**
