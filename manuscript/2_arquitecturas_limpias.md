# Estado del arte

A lo largo de la historia de la informática se han propuesto inumerables principios y patrones para ayudarnos a ordenar las dependencias y en definitiva mejorar la arquitectura de un sistema. Por diferentes motivos la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al _backend_, sin embargo, muchos de esos conceptos pueden ser considerados «universales» y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del _frontend_.

En este capítulo vamos a revisar el estado del arte en cuanto a arquitectura de _software_ se refiere. Revisaremos los conceptos y principios más relevantes en este ámbito, así como los patrones y prácticas más utilizados.

En primer lugar, hablaremos de las arquitecturas limpias, que se basan en una serie de principios y reglas que permiten crear sistemas más robustos y fáciles de mantener. Veremos también los principios más conocidos que se aplican en desarrollo _software_.

Posteriormente, repasaremos algunos patrones en arquitectura de _software_ aplicados a _frontend_, es decir, las soluciones y estructuras más utilizadas en la actualidad. Estos patrones nos permiten resolver problemas comunes de manera eficiente y evitar errores comunes en el diseño de sistemas.

Por último, haremos un breve repaso sobre los paradigmas de programación y comentaremos las arquitecturas hexagonales en _frontend_. Estas arquitecturas permiten aislar la lógica de negocio de la interfaz gráfica y facilitan la integración con diferentes plataformas y sistemas.

---

# Arquitecturas limpias

«Arquitectura limpia» es el término utilizado para describir una forma de estructurar el _software_ descrita en su [libro homónimo](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164). Este tipo de arquitecturas han sentado las bases para otras muchas pero sus principios básicos se conservan en todas ellas.

A mi entender, la idea fundamental detrás de las arquitecturas limpias consiste en separar claramente «el código de nuestras aplicaciones que da dinero» (_lógica de negocio_) de el código necesario para que las aplicaciones funcionen.

Veámoslo con un ejemplo que creo que todo el mundo entenderá, «las hipotecas bancarias». A grandes rasgos podemos decir que los bancos ofrecen préstamos a un determinado tipo de interés durante un número de años y obtenían un beneficio de esto. Dentro del argot bancario, se definen una serie de entidades como _Préstamo_, _Tipo de interés_ o _Cliente_ que todo banquero conoce y maneja a diario.

A partir de estas entidades, los banqueros aplicarán diferentes reglas que darán sentido a su negocio y les permitirán ganar dinero. Este conjunto de reglas es lo que se conoce como **lógica de negocio**.

Obsérvese que las hipotecas y los bancos existían mucho antes de que existiese el primer ordenador. Todo lo anteriormente mencionado puede existir sin la necesidad de que existan ordenadores. Es perfectamente posible anotar los datos de un cliente en un folio, calcular con papel y bolígrafo las condiciones de su hipoteca y firmarla.

Decimos, por tanto, que el medio por el cual se recolectan los datos del cliente, el medio para calcular las condiciones de la hipoteca y cómo se firma son **detalles** que lógica de negocio no necesita conocer. La lógica de negocio se limita a establecer reglas que podrán ser implementadas de diferentes formas.

_Se notificará mensualmente al cliente de la cuota mensual aplicada._

¿Cómo se notifica? ¿Se envía un correo físico? ¿Un SMS? ¿Estará disponible en la web? ¿Se le llamará por teléfono? ¿O lo haremos mediante un asistente de voz?

## La regla de la dependencia

Como acabamos de ver, el concepto fundamental de las arquitecturas limpias es que la dependencia fluye desde fuera hacia dentro. Las entidades no saben nada de las reglas de negocio y las reglas de negocio no saben nada de los detalles de implementación. Bajo este enfoque, la forma en la que se guarda la información es un detalle, interfaz de usuario es un detalle y las comunicaciones con otros sistemas son considerados detalles.

## Entidades

Siguiendo con el ejemplo de los préstamos ¿Cómo modelamos las entidades en el mundo del _frontend_?

Las entidades son el núcleo de nuestra arquitectura. Son los cimientos sobre los que se construirá el resto de la aplicación y todo el código dependerá de ellas de una forma u otra.

Idealmente la única dependencia que tendrán las entidades es el lenguaje de programación que elijamos. En el caso de _typescript_ me gusta modelar las entidades utilizando tipos e interfaces.

```ts
// IMortage.d.ts

export interface IMortage {
  interest: number;
  amount: number;
  years: number;
}
```

Hay gente que recomienda utilizar clases, sin embargo, como se verá a lo largo de este texto, soy partidario de seguir un estilo de programación bastante influenciado por la programación funcional y por lo tanto prefiero utilizar [POJOS](https://es.wikipedia.org/wiki/Plain_Old_Java_Object) fuertemente tipados en su lugar.

## Casos de uso

Los casos de uso contienen toda la lógica y reglas que podemos aplicar a nuestras endidades para que _el negocio funcione_. Por esto, también se conocen como _lógica de negocio_.

Los casos de uso solamente deben conocer a las entidades y nunca, bajo ningún concepto, deben conocer detalles como el _framework_, la interfaz de usuario o el origen de los datos.

Personalmente, me gusta agrupar funciones puras en archivos cohesionados a los que llamo `servicios`, por ejemplo un `mortage.service.ts`

```ts
import IMortage from "types/IMortage";

export function computeTotal(mortage: IMortage): number {
  return mortage.amount * mortage.interest * mortage.years;
}

// ... Otras funciones relacionadas

export default { computeTotal };
```

La ventaja que tiene esta aproximación es que al tratarse de funciones puras la lógica de negocio es muy fácil de probar.

### ¿Hay lógica de negocio en el _frontend_?

Aunque por lo general el grueso de la lógica de negocio debería vivir en el _backend_ (por seguridad, coherencia entre los diferentes clientes, etc.) la respuesta es clara: **El _frontend_ tiene lógica de negocio**.

Validar un formulario antes de enviarlo puede considerarse lógica de negocio; pintar correctamente un mapa en el cliente utilizando WebGL es lógica de negocio (¡y bastante compleja!); ocultar o mostrar elementos en la UI es lógica de negocio; y deshabilitar un botón mientras se ejecuta una petición es lógica de negocio.

Hay gente que argumenta que como esta lógica no es estrictamente necesaria para que exista el negocio, por ejemplo, el ejemplo de las hipotecas el requisito «Deshabilitar el botón de calcular hipoteca mientras no se han introducido todos los datos» no debe considerarse como tal. Muchos autores lo denominan «lógica de presentación» o «lógica de vista».

Sin embargo, habitualmente la forma en la que denominemos a las cosas no afecta a sus características fundamentales. Y es este caso uno de los retos a los que nos enfrentamos los desarrolladores _frontend_, no acoplar detalles a la lógica de negocio.

Por suerte, existen múltiples patrones y técnicas que desde hace años ofrecen soluciones a este problema.

## Detalles

Una vez modelado el concepto _Hipoteca_, tengamos un servicio que nos permite calcular el dinero total y estén pagados los intereses ¿Cómo queremos mostrar esto al usuario?

La maravilla de las arquitecturas limpias es que llegados a este punto tenemos todas las opciones disponibles. El código que hemos escrito hasta ahora podría utilizarse en un servidor de _node_ y ofrecer una API Rest para calcular hipotecas, podríamos implementarla en un asistente de voz y pedirle a Alexa que calcule costes de hipotecas o incluso podríamos utilizarla dentro de nuestra aplicación web hecha en React.

Uno de los aspectos clave de una buena arquitectura es precisamente este. Una buena arquitectura permite, entre otras cosas, retrasar decisiones dando tiempo al equipo para pensar la mejor solución posible.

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
