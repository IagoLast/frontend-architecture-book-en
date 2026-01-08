# Arquitecturas recursivas

Siempre me han interesado las buenas prácticas de programación. Desde mi época universitaria hasta mis últimos trabajos, he observado cómo algunos programadores utilizan la falta de tiempo y la presión como justificación para desarrollar software de calidad cuestionable. Lamentablemente, esta baja calidad del software a menudo ralentiza a los programadores, provocando aún más retrasos y presión. Esto da lugar a un círculo vicioso del que es difícil salir.

De todas las buenas prácticas, me he centrado durante los últimos años en los tests automáticos y las arquitecturas de software. Creo que, hoy en día, ningún buen programador cuestiona la importancia de tener pruebas automáticas, y la mayoría, con mayor o menor éxito, escriben tests unitarios. Sin embargo, tras trabajar en distintas empresas y proyectos, he percibido que, a menudo, la arquitectura de software queda relegada a un segundo plano, y raramente se ofrecen directrices claras sobre cómo estructurar las carpetas, gestionar las dependencias o administrar el estado. La mayoría de intentos al respecto son, en el mejor de los casos, tímidos esfuerzos provenientes de "seniors" que repiten ciegamente *buzzwords* como Redux, Sagas, RXJS, o cualquier tecnología de moda, lo que termina generando problemas más complejos de los que se pretendían solucionar.

Por si fuera poco, la realidad es que las documentaciones de los frameworks más populares hoy en día no profundizan en estos aspectos. Por ende, si quieres profundizar en conceptos de arquitecturas frontend o incluso de testing, es imprescindible hacer un esfuerzo adicional y explorar una variedad de blogs y libros por cuenta propia.

A lo largo de los últimos años, he investigado exhaustivamente sobre arquitecturas de frontend, buscando responder a distintas preguntas y encontrar soluciones óptimas a los problemas que surgían. Como fruto de este esfuerzo, he desarrollado lo que denomino "arquitecturas de frontend recursivas". Estas arquitecturas no son meramente teóricas; han demostrado su eficacia en todos los proyectos reales en los que se han implementado, recibiendo además un feedback positivo por parte de quienes estuvieron involucrados.

Gracias a este feedback, comencé a redactar un documento que detalla las características generales de estas arquitecturas, facilitando así que cualquier desarrollador que se una al equipo pueda comprenderlas y aplicarlas rápidamente. Con el paso del tiempo, este documento ha evolucionado y se ha convertido en el texto que estás leyendo ahora mismo.

Todo lo que has leído en este libro hasta el momento es una suerte de "prólogo" cuyo objetivo es realizar una introducción a las bases y principios que condujeron a las *arquitecturas recursivas* que se detallan en este capítulo.

## Introducción y principios

Las arquitecturas recursivas están basadas en un único principio, **la sencillez**.

Las arquitecturas recursivas tienen este nombre porque organizan los proyectos de una forma que se repite una y otra vez de forma recursiva en cada una de las carpetas correspondientes a las páginas de la aplicación. De esta forma los programadores sólo tienen que recordar una serie de sencillas normas. Estas normas permiten un bajo acoplamiento, una alta cohesión, una mayor testabilidad y facilitan notablemente el *onboarding* de los desarrolladores.

Las arquitecturas recursivas están basadas en las arquitecturas limpias y como estas, las dependencias están organizadas de forma que siempre fluyen desde las capas más externas a las más internas.

![Flujo de la dependencia](resources/img/8/dependencia_ar.png)

En el núcleo de la arquitectura tenemos las entidades u objetos de dominio. Estos objetos representan los conceptos de negocio de nuestra aplicación y no deben tener ningún tipo de dependencia externa. Por ejemplo, si estamos desarrollando una aplicación de gestión de reservas de hoteles, podríamos tener una entidad `Booking` que represente una reserva o una entidad `Hotel` y `Customer` que representen un hotel y un cliente respectivamente.

```ts
interface Booking {
  customerId: string;
  end: Date;
  hotelId: string;
  id: string;
  start: Date;
  status: "pending" | "confirmed" | "cancelled";
}
```

Inmediatamente después, tenemos la lógica de negocio representados mediante servicios. Los servicios serán agrupaciones de funciones puras, fáciles de probar y que únicamente dependen de los objetos de dominio y de las constantes de negocio. Por ejemplo, podríamos tener un servicio `cancelBooking` que reciba una reserva y la cancele.

```ts
function cancelBooking(booking: Booking): Booking {
  return { ...booking, status: "cancelled" };
}
```

A continuación tenemos la capa mas externa, que podemos denominar "frameworks & drivers" donde se encuentran los "detalles". La web es un detalle, la persistencia es un detalle, el framework que se utilice en el frontend es un detalle.

Estos detalles a su vez, se organizan en sub-capas internas donde la dependencia fluye también desde las capas más externas hacia las internas.

En primer lugar tenemos las `vistas`. Componentes escritos en el framework que elijamos que únicamente se encargan de renderizar la UI. Las vistas no tienen ningún tipo de lógica de negocio y obtienen todos los datos que necesitan a través de controladres.

```tsx
// booking.view.tsx
function BookingView() {
  const { query, handleCancelClick } = useBookingController();

  // ...

  return (
    <div>
      <h1>Booking {query.booking.id} </h1>
      <span>{query.booking.start}</span>
      <span>{query.booking.end}</span>
      <span>{query.booking.status}</span>
      <button onClick={handleCancelClick}>Cancel</button>
    </div>
  );
}
```

Los controladores son la capa que se encarga de proveer a la vista de los datos y funciones necesarias para que esta pueda funcionar. Para gestionar la asincronía, los controladores se apoyan en las queries y mutaciones.

```tsx
// booking.controller.ts
export function useBookingController() {
  const { id } = useParams();
  const query = useGetBookingQuery({ id });
  const { cancelBooking } = useCancelBookingMutation();

  function handleCancelClick() {
    return cancelBooking({ id: booking.id });
  }

  return {
    query,
    handleCancelClick,
  };
}
```

Las queries y las mutaciones son funciones que se encargan de realizar tareas asíncronas, generalmente para interactuar con el servidor. Estan basadas en el [patrón command-query separation](https://es.wikipedia.org/wiki/Command%E2%80%93query_separation) según el cual una función puede ser de dos tipos:

- Una función de consulta (query) que devuelve un valor y no tiene efectos secundarios.
- Una función de comando (command) que no devuelve un valor y tiene efectos secundarios.

```tsx
// booking.queries.ts
import { useQuery, useMutation } from "@tanstack/react-query";
import { read, edit } from "repositories/booking.repository";

export function useGetBookingQuery({ id }: { id: string }) {
  return useQuery({
    queryKey: ["booking", id],
    queryFn: () => read(id),
  });
}

export function useCancelBookingMutation() {
  return useMutation({
    mutationFn: (id: string) => edit(id, { status: "cancelled" }),
  });
}
```

A continuación tenemos los llamados `repositorios`. Los repositorios son funciones que nos permiten realizar operaciones CRUD sobre una fuente de datos. Por ejemplo, podríamos tener un repositorio `bookingsRepository` que nos permita crear, leer, actualizar y eliminar reservas.

```ts
// booking.repository.ts
import { client } from "client";

export function read(id: string): Promise<Booking> {
  return client.get(`/bookings/${id}`).then((res) => res.data);
}

export function edit(
  id: string,
  data: Partial<Booking>
): Promise<Booking> {
  return client
    .patch(`/bookings/${id}`, data)
    .then((res) => res.data);
}
```

## Estructura recursiva de componentes

En ocasiones, una vista estará formada por otros componentes. Por ejemplo, podríamos tener un componente `BookingList` que renderice una lista de reservas.

```tsx
// booking-list.view.tsx
function BookingListView() {
  const { query } = useBookingListController();

  return (
    <div>
      {query.bookings.map((booking) => <BookingItem key={booking.id} booking={booking} />) }
    </div>
  );
}
```

A su vez el componente `BookingItem` podría estar formado de los componentes `BookerData` `BookingDates` y `BookingActions` cada uno formado a su vez por mas componentes. Además, es posible que un componente tenga un controlador y unos tests unitarios, por lo que la carpeta `booking-list` tendría la siguiente estructura de archivos:

```
├── booking-list.controller.ts
├── booking-list.spec.tsx
├── booking-list.view.tsx
```

La regla de oro de las arquitecturas recursivas es que **los componentes únicamente pueden conocer a componentes que estén dentro de su carpeta `components` o de los componentes globales de la aplicación.** En este caso, como `BookingListView` tiene un componente `BookingItem`, este componente debe estar dentro de la carpeta `components` de `BookingListView`.

```
├── booking-list.controller.ts
├── booking-list.view.spec.tsx
├── booking-list.view.tsx
├── components
├──── booking-item
├────── booking-item.controller.ts
├────── booking-item.spec.tsx
├────── booking-item.view.tsx
```

A su vez `BookingItem` tiene 3 componentes hijos `BookerData` `BookingDates` y `BookingActions` por lo que estos componentes deben estar dentro de la carpeta `components` de `BookingItem`.

```
├── booking-list.controller.ts
├── booking-list.view.spec.tsx
├── booking-list.view.tsx
├── components
├──── booking-item
├────── booking-item.controller.ts
├────── booking-item.spec.tsx
├────── booking-item.view.tsx
├────── components
├──────── booker-data (...)
├──────── booking-dates (...)
├──────── booking-actions (...)
```

Esta regla se repite de forma recursiva en cada uno de los componentes de la aplicación y aunque pueda parecer restrictiva o verbosa tiene una serie de ventajas importantes.

En primer lugar indicamos de forma sencilla cómo estructurar los componentes de la aplicación de forma que cualquier desarrollador tarda minutos en entender toda una aplicación independiente de su tamaño.

En segundo lugar, al tener una estructura de carpetas tan clara, es muy fácil encontrar el componente que estamos buscando dada una vista.
 
Por último y lo más importante las dependencias fluye siempre de padres a hijos pero nunca entre componentes "hermanos". Esto se consigue prohibiendo los imports relativos hacia arriba `import foo from '../..'`. 

Gracias a esto sabemos que componentes pueden verse afectados por que cambios. En el ejemplo anterior, cambios en `BookingItem` pueden afectar a `BookingListView`. De la misma forma, cambios dentro de `booker-data` podrían afectar a `booking-item` o a `booking-list` pero en ningún caso cambios en `booking-item` podrán afectar a `booking-dates` o `booking-actions` si se sigue de forma correcta esta gestión de dependencias.

## Reglas estrictas de importación

A lo largo de mi experiencia trabajando con diferentes equipos, he sido testigo de cómo proyectos con estructuras de carpetas aparentemente bien organizadas terminaban convirtiéndose en un laberinto de dependencias. El problema no era la estructura en sí, sino la falta de reglas claras sobre qué componentes podían importar de dónde. Sin estas reglas, los desarrolladores terminaban creando dependencias circulares, importando componentes de carpetas "hermanas", o peor aún, navegando varios niveles hacia arriba con imports como `../../../components/something`.

Las arquitecturas recursivas resuelven este problema mediante un conjunto de reglas estrictas y simples que, si se siguen correctamente, garantizan un flujo de dependencias unidireccional y predecible.

### Imports permitidos y prohibidos

Cada componente en nuestra aplicación puede importar únicamente de tres lugares:

| Tipo de Import | Permitido | Razón |
|----------------|-----------|--------|
| Propio controlador (`./component-name.controller.ts`) | ✅ Sí | El controlador pertenece al componente y contiene su lógica |
| Componentes hijos (`./components/child-component/`) | ✅ Sí | Las dependencias fluyen de padres a hijos |
| Componentes globales (`@/components`) | ✅ Sí | Son componentes compartidos diseñados para uso general |
| Componente padre (`../parent-component`) | ❌ No | Crearía dependencias bidireccionales |
| Componente hermano (`../sibling-component`) | ❌ No | Los hermanos deben estar desacoplados entre sí |
| Cualquier uso de `../../` o superior | ❌ No | Navegar hacia arriba rompe el encapsulamiento |

Veamos un ejemplo concreto de lo que **NO** debemos hacer:

```tsx
// ❌ INCORRECTO
// En: booking-list/components/booking-item/booking-item.view.tsx

// Intento de importar un componente hermano
import BookingCard from '../booking-card/booking-card.view';

// Intento de importar desde el componente padre
import { useBookingListController } from '../../booking-list.controller';

// Navegación excesiva hacia arriba
import SomeUtil from '../../../../utils/some-util';
```

Y así es como **SÍ** debemos estructurar nuestros imports:

```tsx
// ✅ CORRECTO
// En: booking-list/components/booking-item/booking-item.view.tsx

// Import del propio controlador
import { useBookingItemController } from './booking-item.controller';

// Import de un componente hijo
import BookerData from './components/booker-data/booker-data.view';

// Import de un componente global
import Button from '@/components/button/button.view';
```

### Beneficios del aislamiento

Esta restricción puede parecer severa al principio, especialmente para desarrolladores acostumbrados a importar libremente desde cualquier parte del proyecto. Sin embargo, los beneficios son significativos:

**1. Scope de impacto predecible**

Cuando necesitas modificar un componente, sabes exactamente qué otros componentes pueden verse afectados: únicamente sus ancestros en el árbol de componentes. En nuestro ejemplo anterior:

```
booking-list/
├── booking-list.view.tsx           ← Puede ser afectado
└── components/
    └── booking-item/
        ├── booking-item.view.tsx   ← El componente que estamos modificando
        └── components/
            ├── booker-data/        ← Puede ser afectado
            ├── booking-dates/      ← NO será afectado (es hermano de booker-data)
            └── booking-actions/    ← NO será afectado (es hermano de booker-data)
```

Si modificamos `booking-item`, sabemos que puede afectar a `booking-list` (su padre) pero nunca a `booking-dates` o `booking-actions` (sus hijos). De la misma forma, si modificamos `booker-data`, puede afectar a `booking-item` y a `booking-list`, pero jamás a sus hermanos `booking-dates` o `booking-actions`.

**2. Testing más sencillo**

Al tener dependencias unidireccionales, probar un componente es mucho más directo. Solo necesitas mockear sus componentes hijos y sus servicios, nunca te encontrarás con dependencias circulares que compliquen tus tests.

**3. Prevención de dependencias circulares**

Las dependencias circulares son uno de los problemas más comunes y difíciles de debuggear en aplicaciones grandes. Con estas reglas, es imposible crear una dependencia circular entre componentes, ya que la información siempre fluye en una sola dirección.

**4. Refactoring seguro**

Cuando necesitas extraer un componente a una carpeta global o moverlo a otra parte del árbol, las reglas claras de importación hacen que el impacto sea obvio y fácil de rastrear.

### Enforcing automático con ESLint

Por supuesto, confiar únicamente en que los desarrolladores recuerden estas reglas no es suficiente. Podemos configurar ESLint para que valide automáticamente que se cumplan:

```js
// .eslintrc.js
module.exports = {
  rules: {
    'no-restricted-imports': [
      'error',
      {
        patterns: [
          {
            group: ['../**/'],
            message: 'Imports relativos hacia arriba están prohibidos. Solo puedes importar de: 1) Tu propio controlador, 2) Componentes hijos en ./components/, 3) Componentes globales con @/components'
          }
        ]
      }
    ]
  }
};
```

Esta configuración de ESLint detectará cualquier import que utilice `../` y mostrará un error con un mensaje claro explicando las reglas. Si un desarrollador intenta hacer un import prohibido, su editor le mostrará inmediatamente el error, y el pipeline de CI/CD rechazará el commit.

En proyectos donde he implementado esta configuración, la cantidad de tiempo invertido en resolver problemas de dependencias circulares o en entender el impacto de cambios ha disminuido drásticamente. El pequeño coste inicial de aprender estas reglas se ve más que compensado por la claridad y mantenibilidad a largo plazo.

### Componentes globales

Una pregunta que puede surgir en este punto es ¿Qué pasa si un componente, por ejemplo un botón, se utiliza en varias partes de la aplicación? ¿Debería estar duplicado en cada una de las carpetas de los componentes que lo utilizan?

La respuesta es que no. En estos casos, los componentes globales se colocarán en una carpeta `components` en la raíz de la aplicación donde se almacenan todos los componentes globales de la aplicación. Por lo general estos componentes serán componentes de vista, casi si lógica de negocio y sin estado y por supuesto sin peticiones al servidor.

*Ejemplo: Un componente "Tip" que renderiza una caja de texto azul con consejos útiles para el usuario:*

```tsx
import { Box } from '@chakra-ui/layout';
import { PropsWithChildren } from 'react';

export default function Tip(props: PropsWithChildren) {
	return (
		<Box fontSize="sm" mb="4" p="4" background="blue.50" borderRadius="2" borderWidth={1} borderColor="blue.100">
			{props.children}
		</Box>
	);
}
```

## Organización de carpetas

Además de la carpeta `components` existen una serie de carpetas de primer nivel donde se almacenan los distintos tipos de archivos que se utilizan en la aplicación que generalmente serán los siguientes:

```
├── client
├── components
├── constants
├── pages
├── queries
├── repositories
├── services
├── types
```

- `client`: En esta carpeta se almacena el cliente que se utiliza para comunicarse con el servidor. En el caso de que se utilice una API REST, se utilizará `axios` o `fetch` y en el caso de que se utilice graphQL se utilizará `apollo-client` o `relay`.
- `components`: En esta carpeta se almacenan todos los componentes globales de la aplicación como un `Button` o un `Text`
- `constants`: En esta carpeta se almacenan todas las constantes de negocio de la aplicación. Por ejemplo, si estamos desarrollando una aplicación de gestión de reservas de hoteles, podríamos tener una constante `MIN_REQUIRED_PASSWORD_LENGTH` que indique la longitud mínima de una contraseña.
- `queries`: En esta carpeta se almacenan todas las queries y mutaciones que se utilizan en la aplicación.
- `repositories`: En esta carpeta se almacenan todos los repositorios que se utilizan en la aplicación.
- `services`: En esta carpeta se almacenan todos los servicios que se utilizan en la aplicación.
- `types`: En esta carpeta se almacenan todos los tipos que se utilizan en la aplicación.
- `pages`: En esta carpeta se almacenan todas las páginas de la aplicación.

### Páginas

Existen un tipo especial de componentes llamados `páginas`. La peculiaridad de estos componentes es que **estan asociados a una ruta de nuestra aplicación**. Por ejemplo si entramos en www.example.com/bookings se debería renderizar el componente `BookingsPage`.

Recordemos que React nace como una librería de UI para generar componentes de forma declarativa. React no es un frámework y como tal no tiene una forma estándard de definir rutas. En la mayoría de los proyectos SPA se utiliza [React router](https://reactrouter.com/) y creo que el futuro [Tanstack router](https://tanstack.com/router) va a dar bastante que hablar. En última instancia, la función de ambas librerías es mapear una ruta (URL) del navegador a un componente especial que denominaremos "página".

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router-dom";

/**
 * El router se encarga de asociar una ruta (path) a un componente react (element).
 */
const router = createBrowserRouter([
  {
    path: "/",
    element: <div>Hello world!</div>,
  },
  {
    path: "/foo",
    element: <div>FOO</div>,
  },
]);

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>
);
```

En mi caso, me gusta denominar a estos componentes asociados a una ruta como páginas. Estas páginas pueden tener a su vez componentes hijos asociados a una url que también denominaremos `páginas`

```tsx
const router = createBrowserRouter([
  {
    path: "/",
    element: <RootPage />,
    children: [
      {
        path: "events/:id",
        element: <EventPage />,
      },
      {
        path: "profile",
        element: <ProfilePage />,
      },
    ],
  },
]);
```

Esta regla, también recursiva, nos permite tener separados los diferentes dominios de nuestra aplicación. La carpeta `bookings` estará totalmente desacoplada de la carpeta `profile` y será trivial para cualquier desarrollador encontrar el componente que está buscando dada una URL.

Este sistema se está imponiendo en el desarrollo de aplicaciones web y los dos grandes frameworks de aplicaciones como Next.js y Remix ya basan en esta estructura.

De hecho [Remix.run](remix.run) promueve esta característica en su landing page y aunque se centra en las ventajas que ofrece desde un punto de vista de performance y SEO, también es muy interesante desde un punto de vista de desarrollo de software.

![Ruta 1](resources/img/8/remix_0.png)
![Ruta 2](resources/img/8/remix_1.png)
![Ruta 3](resources/img/8/remix_2.png)
![Ruta 4](resources/img/8/remix_3.png)

Next.js por su parte, en su versión 13, sugiere usar lo que llaman *el directorio app* donde cada carpeta se corresponde a un fragmento de la url y estas carpetas pueden contener a su vez otras carpetas que representan otros fragmentos. Se establece por tanto un sistema análogo, con la diferencia de que en el caso de Next.js la relación entre las rutas y los componentes es es implícita y se deduce a partir de una convención de nombres y estructuras de carpetas y en el caso de react router esta relación se define de forma explícita en el código.

Sabiendo esto, y aunque no sea necesario, creo que es muy recomendable que las SPA escritas con diferentes tecnologías sigan una estructura similar a la establecida por Next.js que se puede resumir de la siguiente manera:

1. Tener una carpeta `pages` en el directorio `src` del proyecto.
2. Dentro de esta carpeta crear una carpeta por cada ruta de la aplicación.
3. En el caso de tener rutas anidadas, crear una carpeta pages por cada ruta anidada y repetir recursivamente.

---

## Tipos de archivos en detalle

A continuación se detallan los tipos de archivos que se utilizan en las arquitecturas recursivas y las diferentes normas y recomendaciones que se aplican a cada uno de ellos.

### Core

Estos archivos se corresponden al núcleo interno de las arquitecturas limpias. Donde se encuentran las entidades, los casos de uso y las constantes de negocio.

#### Entidades: Interfaces y tipos

Como se ha comentado a lo largo de este texto, javascript, y por lo tanto typescript, son lenguajes que soportan tanto orientación a objetos como programación funcional. Para muchos programadores, especialmente aquellos con experiencia en lenguajes como Java, los objetos son la forma natural de representar las entidades de dominio. Yo mismo seguía esta aproximación cuando programava en javascript, pero gracias a los tipos, creo que tiene más sentido utilizar POJOs fuertemente tipados para representar las entidades de dominio.

Esto tiene bastantes ventajas. Para empezar separamos los datos (entidades) de las operaciones que se pueden realizar sobre ellos. Además podemos beneficiarnos de características funcionales como la inmutabilidad o la facilidad para escribir pruebas automáticas. Por último y no menos importante, esta aproximación elimina mucha de la verbosidad que se genera al utilizar clases.

```ts
// Aproximación orientada a objetos
class User {
  constructor(public name: string, public birthYear: number) {}

  getAge() {
    return new Date().getFullYear() - this.birthYear;
  }
}

const user1 = new User("alice", 1990);
const user2 = new User("bob", 1995);
```

```ts
// Aproximación "funcional"
export interface IUser {
  name: string;
  birthYear: number;
}

const user1 = { name: "alice", birthYear: 1990 };
const user2 = { name: "bob", birthYear: 1995 };
```

#### Constantes

En esta carpeta se encontrarán agrupadas todas las constantes de negocio que se utilizan en la aplicación. Es importante no confundir estas constantes de negocio con variables constantes definidas utilizando la palabra reservada `const`.

Las constantes son simplemnete variables que no cambian de valor, mientras que las constantes de negocio son valores concretos que tienen algún tipo de significado en nuestra app y se suelen identificar porque están escritas con mayúsculas y separadas por guiones bajos.

```ts
// Constante de negocio.
import { MIN_REQUIRED_PASSWORD_LENGTH } from "constants/passwords";

function checkPasswordLength(value: string): boolean {
  // Constante normal.
  const length = value.length; 
  return length >= MIN_REQUIRED_PASSWORD_LENGTH;
}
```

#### Reglas de negocio: Servicios

En los servicios se encuentra toda la lógica de negocio de la aplicación. Los servicios son archivos que exportan funciones puras que sólamente dependen de los objetos de negocio. Pero en ningún caso del framework o de la vista (regla de la dependencia).

En caso de que una función crezca demasiado, se puede descomponer en funciones privadas más pequeñas dentro del mismo archivo o moverlas a un nuevo servicio que agrupe funcionalidades relacionadas. Además, al tratarse de funciones puras será muy fácil probarlas mediante tests unitarios.

Los servicios deben tener un nombre significativo que representa su dominio, tratando siempre de seguir los principios de bajo acoplamiento y alta cohesión. Por ejemplo, podríamos tener un servicio `passwordService` que se encargue de todo lo relacionado con las contraseñas.

```ts
// password.service.ts

import { MIN_REQUIRED_PASSWORD_LENGTH } from "constants/passwords";

/**
 * Función pura, fácil de probar y entender
 */
function checkPasswordLength(value: string): boolean {
  const length = value.length;
  return length >= MIN_REQUIRED_PASSWORD_LENGTH;
}

// Exportamos un único objeto con todas las funciones públicas del servicio
export default {
  checkPasswordLength,
};
```

> Nota: Personalmente me gusta que los servicios exporten un objeto por defecto con el nombre del servicio y que este objeto tenga dentro una serie de funciones. Aunque esto puede suponer algunas desventajas (tree shaking) considero que el cógido mejora su legibilidad si se agrupan las funciones dentro de un espacio de nombres.Este export por defecto tiene dos ventajas importantes: Por un lado para usar las funciones hay que especificar a qué servicio pertenecen, imaginemos que tuviesemos dos funciones `checkLength` en dos servicios diferentes, si no especificamos a qué servicio pertenece cada una, no sabremos cuál es la que se está utilizando.

```ts
// En primer lugar tendríamos una colisión de nombres que habría que solucionar
import { checkLength } from "password.service";
import { checkLength } from "user.service";

// ... imaginemos un archivo relativamente grande

// Al llegar a esta linea es más complicado saber cual se esta utilizando.
checkLength("123456");
```

Este problema se agrava cuanto más crece la aplicación y se ve más claro con nombres de funciones comúnes como `get` `check` ...etc. Ahora comparémoslo con el mismo archivo, donde los servicios se importan con un espacio de nombres:

```ts
import passwordService from "password.service";
import userService from "user.service";

// ... imaginemos un archivo relativamente grande

// Al llegar a esta linea se sabe perfectamente que se está utilizando la función checkLength del servicio passwordService
passwordService.checkLength("123456");
```

La otra gran ventaja que tienen los servicios es que son funciones puras, fáciles de probar, de entender y de descomponer en funciones más pequeñas.

```ts
describe("passwordService", () => {
  describe("checkPasswordLengh", () => {
    test("should resturn false when the password is shorter the required length", () => {
      const result = passwordService.checkPasswordLength("1234567");
      expect(result).toBe(false);
    });

    test("should resturn true when the password is equal or longer than the required length", () => {
      const result = passwordService.checkPasswordLength("12345678");
      expect(result).toBe(true);
    });

    test("should resturn true when the password longer than the required length", () => {
      const result = passwordService.checkPasswordLength("123456789");
      expect(result).toBe(true);
    });
  });
});
```

Por último, la gran ventaja de tener un export por defecto es que **los servicios son muy fáciles de reemplazar por dobles de pruebas**. Por ejemplo, si queremos probar una función que utiliza el servicio de contraseñas, podemos hacer que este devuelva siempre `true` y así poder probar la función sin tener que preocuparnos por la lógica del servicio:

```ts
import passwordService from "password.service";

test("some test that uses passwordService", () => {
  // La función devolverá siempre true
  spyOn(passwordService, "checkPasswordLength")
    .mockReturnValue(true);

  // ... el resto del test
});
```

Este es un ejemplo relativamente sencillo, pero hay casos en los que los servicios son más complicados y puede ser muy útil poder reemplazarlo por un doble de pruebas. En todo caso, tal y como se explica en el libro de [frontend-testing](wwww.frontend-testing.org), no conviene abusar de dobles de pruebas.

#### Servicios con efectos secundarios

Aunque hemos hablado extensamente sobre funciones puras y servicios sin estado, la realidad del desarrollo frontend nos obliga a ser pragmáticos. Las aplicaciones web reales necesitan interactuar con APIs del navegador como `localStorage`, `sessionStorage`, `cookies`, o incluso `IndexedDB`. Estas interacciones implican efectos secundarios, y sin embargo, siguen siendo lógica de negocio que debe estar organizada y accesible desde toda la aplicación.

Un caso particularmente común es la gestión de la autenticación. Necesitamos almacenar el token de autenticación en algún lugar persistente del navegador, verificar si un usuario está autenticado, y limpiar esa información cuando cierra sesión. Todo esto son operaciones con efectos secundarios, pero claramente pertenecen al dominio de nuestro negocio, no a la capa de comunicación HTTP.

Veamos cómo podemos implementar un servicio de autenticación manteniendo los principios de arquitectura limpia:

```typescript
// services/auth.service.ts

const TOKEN_STORAGE_KEY = 'auth_token';

/**
 * Obtiene el token de autenticación almacenado
 * @returns El token o null si no existe
 */
function getToken(): string | null {
  return localStorage.getItem(TOKEN_STORAGE_KEY);
}

/**
 * Almacena el token de autenticación
 * @param token - El token JWT a almacenar
 */
function setToken(token: string): void {
  localStorage.setItem(TOKEN_STORAGE_KEY, token);
}

/**
 * Elimina el token de autenticación
 */
function clearToken(): void {
  localStorage.removeItem(TOKEN_STORAGE_KEY);
}

/**
 * Verifica si existe un token de autenticación
 * @returns true si el usuario está autenticado
 */
function isAuthenticated(): boolean {
  return getToken() !== null;
}

/**
 * Decodifica el token JWT para extraer información del usuario
 * (Función pura que no tiene efectos secundarios)
 */
function decodeToken(token: string): { userId: string; email: string; exp: number } | null {
  try {
    const base64Url = token.split('.')[1];
    const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
    const jsonPayload = decodeURIComponent(
      atob(base64)
        .split('')
        .map(c => '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2))
        .join('')
    );
    return JSON.parse(jsonPayload);
  } catch (error) {
    return null;
  }
}

export default {
  getToken,
  setToken,
  clearToken,
  isAuthenticated,
  decodeToken,
};
```

Observa cómo este servicio mezcla funciones con efectos secundarios (`getToken`, `setToken`, `clearToken`) con funciones puras (`decodeToken`, `isAuthenticated`). Todas siguen siendo funciones sencillas, testables y bien definidas.

**Separación de responsabilidades: Auth Service vs HTTP Client**

Un error común que he visto en muchos proyectos es colocar la lógica de autenticación dentro del cliente HTTP. Por ejemplo:

```typescript
// ❌ INCORRECTO - Lógica de negocio en el cliente HTTP
import axios from 'axios';

export const client = axios.create({ baseURL: BASE_URL });

// Estas funciones NO deberían estar aquí
export function login(token: string) {
  localStorage.setItem('token', token); // ← Lógica de negocio en la capa incorrecta
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

export function logout() {
  localStorage.removeItem('token'); // ← Lógica de negocio en la capa incorrecta
  delete client.defaults.headers.common["Authorization"];
}
```

El problema con este enfoque es que estamos mezclando dos responsabilidades diferentes: la gestión del token (lógica de negocio) y la configuración de las cabeceras HTTP (detalle de implementación de transporte). Esto viola el principio de separación de capas de las arquitecturas limpias.

La forma correcta es separar claramente estas responsabilidades:

```typescript
// client/index.ts
import axios from 'axios';
import { BASE_URL } from '@/constants/api';
import authService from '@/services/auth.service';

// Creamos el cliente
export const client = axios.create({ baseURL: BASE_URL });

/**
 * Configura la cabecera de autorización con el token proporcionado
 */
function setAuthHeader(token: string): void {
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

/**
 * Elimina la cabecera de autorización
 */
function clearAuthHeader(): void {
  delete client.defaults.headers.common["Authorization"];
}

/**
 * Inicializa el cliente con el token almacenado si existe
 * Esta función se ejecuta al cargar la aplicación
 */
function initializeAuth(): void {
  const token = authService.getToken();
  if (token) {
    setAuthHeader(token);
  }
}

// Inicializamos la autenticación al cargar el módulo
initializeAuth();

/**
 * Función de utilidad que combina guardar el token y configurar el header
 * Esta es la función que se usa típicamente después de un login exitoso
 */
export function setAuthToken(token: string): void {
  authService.setToken(token);  // ← Guarda en localStorage (lógica de negocio)
  setAuthHeader(token);           // ← Configura HTTP client (detalle de transporte)
}

/**
 * Función de utilidad que combina limpiar el token y el header
 * Esta es la función que se usa típicamente al hacer logout
 */
export function clearAuthToken(): void {
  authService.clearToken();  // ← Elimina de localStorage (lógica de negocio)
  clearAuthHeader();          // ← Limpia HTTP client (detalle de transporte)
}
```

Con esta estructura, la lógica de negocio (gestión del token) permanece en el servicio de autenticación, y el cliente HTTP solo se encarga de configurar las cabeceras necesarias para las peticiones. Si mañana decidimos cambiar de `localStorage` a `sessionStorage`, o de `axios` a `fetch`, el cambio está perfectamente aislado.

Desde un componente o controlador, usaríamos estas funciones así:

```typescript
// login-page.controller.ts
import { setAuthToken, clearAuthToken } from '@/client';
import authService from '@/services/auth.service';
import { useLoginMutation } from '@/queries/auth.queries';

export function useLoginController() {
  const loginMutation = useLoginMutation();

  async function handleLogin(email: string, password: string) {
    try {
      const response = await loginMutation.mutateAsync({ email, password });
      // Guardamos el token y configuramos el cliente
      setAuthToken(response.token);
      // Ahora podemos navegar al dashboard
      navigate('/dashboard');
    } catch (error) {
      // Manejar error
    }
  }

  function handleLogout() {
    clearAuthToken();
    navigate('/login');
  }

  // Verificar si el usuario está autenticado
  const isAuthenticated = authService.isAuthenticated();

  return {
    handleLogin,
    handleLogout,
    isAuthenticated,
  };
}
```

**Testing de servicios con efectos secundarios**

Una ventaja de encapsular los efectos secundarios en servicios bien definidos es que se vuelven muy fáciles de testear. Podemos usar mocks del `localStorage` o verificar que las funciones se llamen correctamente:

```typescript
// auth.service.spec.ts
import authService from './auth.service';

describe('authService', () => {
  beforeEach(() => {
    // Limpiar localStorage antes de cada test
    localStorage.clear();
  });

  describe('setToken', () => {
    it('should store the token in localStorage', () => {
      const token = 'my-test-token';
      authService.setToken(token);

      expect(localStorage.getItem('auth_token')).toBe(token);
    });
  });

  describe('getToken', () => {
    it('should return null when no token is stored', () => {
      expect(authService.getToken()).toBeNull();
    });

    it('should return the stored token', () => {
      const token = 'my-test-token';
      localStorage.setItem('auth_token', token);

      expect(authService.getToken()).toBe(token);
    });
  });

  describe('isAuthenticated', () => {
    it('should return false when no token exists', () => {
      expect(authService.isAuthenticated()).toBe(false);
    });

    it('should return true when a token exists', () => {
      authService.setToken('some-token');
      expect(authService.isAuthenticated()).toBe(true);
    });
  });

  describe('clearToken', () => {
    it('should remove the token from localStorage', () => {
      authService.setToken('some-token');
      authService.clearToken();

      expect(authService.getToken()).toBeNull();
    });
  });
});
```

Los servicios con efectos secundarios son una necesidad práctica en el desarrollo frontend. Lo importante es mantenerlos bien organizados, claramente documentados, y separados de otros detalles de implementación. De esta forma, aunque no sean funciones puras en el sentido estricto, siguen los principios de las arquitecturas limpias y son fáciles de mantener y testear.

### Aplicación

En estos archivos encontramos todos los *detalles de implementación* necesarios para el correcto funcionamiento de la aplicación como la persistencia, la comunicación con el servidor y la interfaz de usuario.

La regla de la dependencia también se aplica en esta sección, de forma que las vistas y el framework se encuentran en la capa más externa y las capas de acceso a datos, como los repositorios, se encuentran en la capa más interna totalmente agnósticas del framework y de los detalles de implementación de la vista gracias a que los controladores actúan como una capa intermedia.

#### Cliente

El cliente es el objeto que se encarga de comunicarse con el servidor. Dado que frecuentemente tendremos que realizar algún tipo de autenticación, como por ejemplo añadir cabeceras a las peticiones, el cliente será uno de los pocos objetos que tendrá estado en nuestra aplicación.

Herramientas como `axios` permiten crear una única instancia de un objeto cliente y permiten añadir interceptores que se ejecutan antes de cada petición para por ejemplo añadir cabeceras de autenticación.

```ts
import axios from "axios";
import { BASE_URL } from "constants/api";

// Exportamos el singleton "client" para que pueda ser utilizado desde el resto de la aplicación.

export const client = axios.create({ baseURL: BASE_URL });

// Exportamos dos funciones para que se pueda gestionar el estado del cliente

export function login(token: string) {
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

export function logout(token: string) {
  client.defaults.headers.common["Authorization"] = undefined;
}
```

En ocasiones podemos tener un cliente que utiliza tecnologías como `graphQL`.

```ts
import { ApolloClient, InMemoryCache } from "@apollo/client";

// Exportamos un único objeto cliente que se puede utilizar desde el resto de la aplicación
export const client = new ApolloClient({
  // Exaple url
  uri: "www.example.com/graphql",
  cache: new InMemoryCache(),
});
```

En ambos casos, el cliente actuará como capa que nos permite abstraernos de la implementación concreta de la comunicación con el servidor.

#### Repositorios

Los repositorios son una serie de servicios que se encargan de realizar operaciones sobre una fuente de datos. Por ejemplo, podríamos tener un repositorio `bookingsRepository` que nos permita crear, leer, actualizar y eliminar reservas.

Los repositorios únicamente conocen al cliente dentro de la capa de aplicación y a los objetos de negocio y servicios dentro del core. Los repositorios son abstracciones que nos permiten desacoplar el resto de la aplicación de los detalles de implementación de la persistencia. Además pueden actuar como adaptadores transformando los objetos externos a la app devueltos por el servidor, en objetos de negocio conocidos por la aplicación.

```ts
// bookings.repository.ts
import client from "client";
import { EP_BOOKINGS } from "constants/endpoints";
import IBooking from "types/IBooking";

/**
 * Función que permite obtener un listado de reservas.
 * Devuelve una promesa que se resuelve con un array de reservas.
 * Además, transforma el objeto devuelto por el servidor (raw) en un objeto de negocio (IBooking)
 * Observese que init pasa a ser start y finish_date pasa a ser end.
 */
async function list(): Promise<Array<IBooking>> {
  return client.get(EP_BOOKINGS)
    .then(res => res.data)
    .then(raw => raw.bookings.map(booking => ({...boking, start: new Date(booking.init), end: new Date(booking.finish_date)});
}

/**
 * El repositorio también permite realizar operaciones como cancelar una reserva.
 */
async function cancelBooking(id: string): Promise<IBooking> {
  return client
    .post(`${EP_BOOKINGS}/${id}/cancellation`)
    .then((res) => res.data);
}
```

#### Queries y mutaciones

Como hemos visto anteriormente, muchas de las funcionalidades expuestas en los repositorios son asíncronas. Por ejemplo, cuando queremos obtener un listado de reservas, tenemos que realizar una petición al servidor y esperar a que este nos devuelva los datos. Muchos programadores ignoran esta asincronía y sus aplicaciones no funcionan correctamente cuando la conexión a internet es lenta o cuando el servidor tarda en responder.

Estas operaciones asíncronas pueden clasificarse en dos grandes grupos: Operaciones que solicitan datos al servidor y operaciones que causan modificaciones en los datos del servidor. Además estas operaciones pueden estar en tres estados diferentes:

- **Loading**: La operación está en curso y todavía no se ha resuelto.
- **Success**: La operación se ha resuelto correctamente.
- **Error**: La operación ha fallado.

Manejar correctamente todos estos estados puede suponer un gran esfuerzo y es muy fácil cometer errores. Por suerte, existen librerías como [tanstack-query](https://tanstack.com/query/latest/) que nos permiten gestionar de forma sencilla la asincronía y los diferentes estados de las operaciones. El objetivo de este libro no es explicar en profundidad el funcionamiento de tanstack-query, pero por lo que recomiendo al lector que lea la documentación oficial de la librería y entienda sus ventajas y casos de uso.

Para el caso que nos ocupa, basta con decir que las queries y las mutaciones son funciones que permiten realizar tareas asíncronas de forma sencilla, manejando automáticamente los diferentes estados de la operación. Además tansctack-query nos permite definir un sistema de caché que nos permite recargar o invalidar datos según sea necesario.

Por ejemplo, si tenemos una query para listar reservas `useListBookings` y una mutación para crear una reserva `useCreateBooking` puede ser interesante que cada vez que se genere una nueva reserva se invalide y se actualice la lista de reservas que ya teníamos.

```tsx
// booking.queries.ts
import { useQuery, useMutation } from "@tanstack/react-query";
import bookingsRepository from "@/repositories/bookings.repository";

/**
 * query que nos permite obtener una lista de reservas
 */
export function useListBookings() {
  return useQuery({
    queryKey: ["bookings", 'list']
    queryFn: bookingsRepository.list,
  });
}

/**
 * Mutación para crear una reserva.
 * Cuando se ejecuta correctamente se invalida
 * la lista de reservas de forma que siempre estará actualizada.
 */
export function useCreateBookingMutation() {
  return useMutation({
    mutationFn: bookingsRepository.create,
    onSuccess: () => {
      queryClient.invalidateQueries(["bookings", 'list']);
    },
  });
}
```

#### Controladores

Un controlador es la pieza que une la vista con el resto del código, concretamente las consultas, mutaciones y servicios. Tanto en React como en Vue, los controladores pueden implementarse mediante lo que se conocen como `hooks`. Personalmente, me gusta asociar a cada vista un `hook` que exponga todas las variables y funciones que esta requiera.

Los controladores contarán con funciones privadas auxiliares destinadas a realizar tareas como la validación de datos o la gestión de errores. Además, se apoyarán en las queries y las mutaciones para llevar a cabo las tareas asíncronas mencionadas anteriormente.

```ts
// change_password.page.ts
function ChangePasswordPage() {
  const { password, handleChange, passwordError } =
    useChangePasswordComponent();
  return (
    <div>
      <input
        type="password"
        value={password}
        onChange={handleChange}
        isInvalid={!!passwordError}
      />
      {passwordError ? <span>{passwordError}</span> : null}
    </div>
  );
}
```

En este ejemplo, observamos un componente de React que presenta un `input` para ingresar la contraseña y un mensaje de error que se muestra cuando la contraseña es demasiado corta. En el componente, notamos que gran parte del código se centra en la vista (HTML). El comportamiento definido por `handleChange`, así como las variables `password` y `passwordError`, son proporcionadas por el hook `useChangePasswordComponent`.

Esta forma de estructurar el código permite desacoplar la vista de cualquier tipo de lógica, logrando una arquitectura limpia que tiene la vista en la capa más externa y se conecta con el resto de la aplicación a través de los controladores. Por su parte el controlador tendría este aspecto:

```ts
// change_password.controller.ts

import passwordService from "services/password.service";

export function useChangePasswordComponent() {
  const [password, setPassword] = useState("");

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setPassword(e.target.value);
  }

  return {
    password,
    handleChange,
    passwordError: passwordService.checkPasswordLength(password)
      ? ""
      : "Password too short",
  };
}
```

Vemos que el controlador no tiene conocimiento de lo que sucede en la vista y simplemente mantiene una variable reactiva `password` y proporciona una función `handleChange` que la vista puede utilizar para actualizar el valor de `password`. Es importante mencionar que `passwordError` no se almacena en un estado, sino que se deriva dinámicamente a partir del estado de `password` utilizando el servicio de contraseñas.

#### Vistas y componentes

Por último, en la capa más externa de la arquitectura se encuentran las vistas. Las vistas son componentes cuya función principal es renderizar la UI. En el caso de React, las vistas son componentes funcionales que reciben los datos y las funciones que necesitan a través de sus propiedades.

Idealmente la vista no debería tener ningún tipo de lógica y esta debería estar encapsulada en los controladores, sin embargo en la práctica las vistas tendrán lo que se conoce como `lógica de vista` que generalmente se limitará a mostrar u ocultar elementos en función a ciertos datos o iterar sobre una lista de elementos para renderizarlos.

```tsx
// calendar_events.page.tsx

export default function CalendarEvents() {
  const { events, isLoading } = useCalendarEvents();

  if (isLoading) {
    return <AppLoader />;
  }

  return (
    <div>
      {events.map((event) => (
        <EventItem key={event.id} event={event} />
      ))}
    </div>
  );
}
```

En este ejemplo vemos un componente `CalendarEvents` que utiliza el controlador para obtener una lista de eventos `events` y una variable `isLoading` que determina si se están cargando datos.

En este caso la vista tiene una lógica muy sencilla que consiste en mostrar un loader mientras se cargan los datos y una lista de eventos cuando los datos se han cargado. Cuando estamos ante lógicas más complejas, es recomendable extraer la lógica de vista para mantenerla lo más sencilla posible.

##### Componentes con estado

Uno de los objetivos fundamentales de la arquitectura del software es definir cómo se organiza la gestión de estado. Este tema se explicará de forma detallada en su sección correspondiente. Por ahora, basta con decir que podemos distinguir dos tipos de componentes: Componentes con estado y componentes "puros". A grandes rasgos podemos decir que los componentes puros son aquellos cuya UI resultante depende exclusivamente de sus propiedades.

```tsx
function Saludar(props: PropsWithChildren<{ name: string }>) {
  return <div>Hola {props.name}</div>;
}
```

Este componente tiene un comportamiento determinista que depende exclusivamente del valor de `nombre`:

```tsx
<Saludar nombre="alice" /> // => <div>Hola alice</div>
<Saludar nombre="bob" /> // => <div>Hola bob</div>
```

Por el contrario podríamos crear un componente `Counter` que tiene un estado interno que se incrementa cada vez que se hace click en un botón:

```tsx
function Counter() {
  // Para complicarlo mas, se inicializa con un valor aleatorio entre 0 y 100
  const [count, setCount] = useState(Math.floor(Math.random() * 100));

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <span>{count}</span>
    </div>
  );
}
```

Al renderizar el Counter es imposible saber el valor que tendrá el contador:

```tsx
<Counter /> // => <div><button>Increment</button><span>???</span></div>
```

Este ejemplo puede parecer trivial, pero el problema radica en que estamos estableciendo una relación oculta entre el estado y la UI resultante. Imaginemos el caos que podría representar encontrar un error originado por un estado incorrecto en una aplicación con un árbol de más de 1000 componentes, todos interactuando entre sí.

No es intrínsecamente malo que los componentes tengan estado, pero es esencial seguir ciertas normas para que las dependencias sean lo más explícitas y claras posible. La norma general sugiere:

**Mantén el estado lo más cerca posible de la UI que lo utiliza. Si dos componentes comparten el mismo estado, trasládalo al primer componente padre e inyéctalo mediante atributos.**

##### Componentes puros

Cualquier componente con estado puede transformarse en un componente funcional (puro) de forma sencilla siguiendo los siguientes pasos:

1. Identificar el estado que se utiliza en el componente.
2. Identificar los métodos que modifican el estado.
3. Crear un componente puro que reciba el estado y los métodos como atributos.
4. Crear un componente contenedor que se encargue de gestionar el estado y pasarle comunicárselo al componente puro.

```tsx
/**
 * Componente contenedor cuya función es gestionar el estado.
 */
function CounterContainer() {
  const [count, setCount] = useState(Math.floor(Math.random() * 100));
  return (
    <Counter count={count} increment={() => setCount(count + 1)} />
  );
}

/**
 * Componente puro que recibe el estado y los métodos como atributos.
 * No tiene estado interno y su resultado depende exclusivamente de sus propiedades.
 * Emite eventos que el componente contendedor puede utilizar para modificar el estado.
 */
function Counter(
  props: PropsWithChildren<{ count: number; increment: () => void }>
) {
  return (
    <div>
      <button onClick={props.increment}>Increment</button>
      <span>{props.count}</span>
    </div>
  );
}
```

Trabajar con componentes puros ofrece varias ventajas. Para comenzar, un componente puro es muy sencillo de probar unitariamente. Simplemente hay que renderizarlo con un conjunto de propiedades conocidas y verificar que el resultado sea el esperado. Para probar los _callbacks_, basta con asegurarse de que se ejecuten cuando el usuario interactúa con el componente de una manera específica.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test('Counter should render "123" when count is 123', () => {
  render(<Counter count={123} increment={jest.fn()} />);
  expect(screen.getByText("123")).toBeVisible();
});

test("Counter call the increment spy when the increment button is clicked", async () => {
  const spy = jest.fn();
  render(<Counter count={123} increment={spy} />);
  await userEvent.click(screen.getByText("Increment"));
  expect(spy).toHaveBeenCalled();
});
```

Es importante recordar que, en muchas ocasiones, no resulta complicado realizar las pruebas desde el componente contenedor. Si ese es el caso, es preferible hacerlo desde ese punto. Esto se debe a que los tests deben parecerse, en la medida de lo posible, al código de producción, lo que implica minimizar el uso de "test doubles" o dobles de prueba.

En este escenario específico, el principal desafío radica en conocer el estado inicial. Sin embargo, podemos inyectar un _stub_ en el método `Math.random` para que siempre retorne el mismo valor. De esta manera, podremos predecir el valor inicial del contador dentro del entorno de prueba. Conociendo esto, es posible probar el componente contenedor de la siguiente manera:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test('Counter should render "123" when count is 123', async () => {
  // Inyectamos un stub en Math.random para que siempre devuelva el mismo valor 0.123
  jest.spyOn(Math, "random").mockReturnValue(0.123);
  render(<CounterContainer />);
  // Comprobamos que el contador se ha inicializado correctamente
  expect(screen.getByText("123")).toBeVisible();
  // Incrementamos el contador
  await userEvent.click(screen.getByText("Increment"));
  // Comprobamos que el contador se ha incrementado correctamente
  expect(screen.getByText("124")).toBeVisible();
});
```

De nuevo, y como ocurre en muchos aspectos de la ingeniería, no se debe aplicar una regla de manera ciega y convertir todos nuestros componentes en componentes puros con un contenedor. Incluso [Dan Abramov reniega parcialmente de esta práctica](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) porque considera que la gente la aplica de forma dogmática y sin sentido.

## Routing y navegación

Uno de los aspectos que más confunde a desarrolladores que se incorporan a un proyecto es cómo están organizadas las rutas. En aplicaciones pequeñas esto puede no ser un problema, pero en proyectos con decenas o incluso cientos de páginas, la falta de una estructura clara para gestionar el routing puede convertirse en una pesadilla.

He trabajado en proyectos donde todas las rutas estaban definidas en un único archivo gigante de 500+ líneas, mezclando rutas públicas, privadas, anidadas, y redirects sin ningún tipo de organización. Encontrar qué componente se renderizaba para una URL específica requería una búsqueda detective que podía tomar varios minutos.

Las arquitecturas recursivas solucionan esto aplicando los mismos principios de organización recursiva que hemos visto con los componentes. Cada página conoce sus propias rutas y las de sus hijos, pero no las de sus hermanas o padres.

### Estructura de rutas y archivos

Como mencionamos en la sección de páginas, cada ruta de nuestra aplicación se corresponde con una página, y cada página vive en su propia carpeta siguiendo la estructura recursiva. Para hacer esto aún más claro y mantenible, adoptamos una convención: **cada página tiene su propio archivo de ruta** con el sufijo `.route.tsx`.

```
pages/
├── login-page/
│   ├── login-page.route.tsx    # Configuración de la ruta
│   ├── login-page.view.tsx     # Componente de la página
│   ├── login-page.controller.ts
│   └── login-page.spec.tsx
├── dashboard-page/
│   ├── dashboard-page.route.tsx
│   ├── dashboard-page.view.tsx
│   ├── dashboard-page.controller.ts
│   └── components/
│       ├── sidebar/
│       └── header/
└── customer-details-page/
    ├── customer-details-page.route.tsx
    ├── customer-details-page.view.tsx
    └── customer-details-page.controller.ts
```

Cada archivo `.route.tsx` exporta un objeto de tipo `RouteObject` (de React Router) que contiene toda la configuración necesaria para esa ruta: el path, el componente a renderizar, loaders para data fetching, y las rutas hijas si las tiene.

Veamos un ejemplo completo de una ruta de login:

```typescript
// pages/login-page/login-page.route.tsx
import type { RouteObject } from "react-router-dom";
import { ROUTE_LOGIN } from "@/constants/routes";
import i18next from "i18next";
import { NS_LOGIN } from "@/constants/namespaces";
import LoginPage from "./login-page.view";

export const loginRoute: RouteObject = {
  path: ROUTE_LOGIN,
  element: <LoginPage />,
  loader() {
    // Pre-cargar las traducciones de esta página
    return i18next.loadNamespaces([NS_LOGIN]).then(() => null);
  },
};
```

Este enfoque tiene varias ventajas:

1. **Colocalización**: La configuración de la ruta está junto al componente que renderiza
2. **Encapsulación**: Cada página gestiona su propia configuración de routing
3. **Facilidad de navegación**: Si estás viendo una URL y quieres encontrar su código, simplemente buscas la página correspondiente
4. **Testing**: Cada ruta puede testearse de forma independiente

### Constantes de rutas

Para evitar errores tipográficos y facilitar el refactoring, todas las rutas se definen como constantes en un archivo centralizado `constants/routes.ts`. Estas constantes se construyen de forma jerárquica:

```typescript
// constants/routes.ts

// Rutas base
export const ROUTE_ROOT = "/";
export const ROUTE_LOGIN = "/login";
export const ROUTE_REGISTER = "/register";
export const ROUTE_DASHBOARD = "/d";

// Rutas anidadas bajo dashboard, construidas a partir de la base
export const ROUTE_DASHBOARD_CUSTOMERS = `${ROUTE_DASHBOARD}/customers`;
export const ROUTE_DASHBOARD_CUSTOMER_DETAILS = `${ROUTE_DASHBOARD}/customers/:id`;

// Rutas con múltiples niveles de anidación
export const ROUTE_DASHBOARD_CUSTOMER_PHOTOS = `${ROUTE_DASHBOARD}/customers/:id/photos`;
export const ROUTE_DASHBOARD_CUSTOMER_METRICS = `${ROUTE_DASHBOARD}/customers/:id/metrics`;
```

Esta estructura jerárquica tiene varios beneficios:

- **DRY (Don't Repeat Yourself)**: Si decides cambiar `/d` a `/dashboard`, solo modificas `ROUTE_DASHBOARD` y todas las rutas hijas se actualizan automáticamente
- **Autocompletado**: Tu editor puede sugerirte las rutas disponibles
- **Type safety**: Si una ruta no existe, TypeScript te lo hará saber
- **Refactoring seguro**: Puedes renombrar rutas con confianza usando las herramientas de refactoring de tu IDE

### Configuración del router principal

El router principal (`router.tsx`) importa y ensambla todas las rutas exportadas por las páginas:

```typescript
// router.tsx
import { createBrowserRouter, Outlet, redirect } from "react-router-dom";
import type { RouteObject } from "react-router-dom";
import { ROUTE_ROOT, ROUTE_DASHBOARD } from "@/constants/routes";
import { loginRoute } from "@/pages/login-page/login-page.route";
import { registerRoute } from "@/pages/register-page/register-page.route";
import { dashboardRoute } from "@/pages/dashboard-page/dashboard-page.route";

export const routes: RouteObject[] = [
  {
    path: ROUTE_ROOT,
    element: <Outlet />, // Permite renderizar rutas hijas
    children: [
      loginRoute,
      registerRoute,
      dashboardRoute,
      // ... otras rutas
    ],
    loader(args) {
      // Lógica de la ruta raíz: redirect si estamos en "/"
      const url = new URL(args.request.url);
      if (url.pathname === ROUTE_ROOT) {
        return redirect(ROUTE_DASHBOARD);
      }
      return null;
    },
  },
];

export const router = createBrowserRouter(routes);
```

Observa cómo el archivo principal del router es extremadamente simple: solo importa y ensambla. Toda la lógica específica de cada ruta está en su archivo correspondiente.

### Rutas protegidas con loaders

Uno de los patrones más potentes de React Router v6 son los loaders. Los loaders son funciones que se ejecutan antes de renderizar una ruta, y pueden:

1. Cargar datos necesarios para la página
2. Verificar autenticación
3. Pre-cargar recursos (como traducciones)
4. Redirigir a otra página si es necesario

Veamos un ejemplo de una ruta protegida que requiere autenticación:

```typescript
// pages/dashboard-page/dashboard-page.route.tsx
import type { RouteObject } from "react-router-dom";
import { redirect } from "react-router-dom";
import { ROUTE_DASHBOARD, ROUTE_LOGIN } from "@/constants/routes";
import { NS_DASHBOARD } from "@/constants/namespaces";
import i18next from "i18next";
import authService from "@/services/auth.service";
import DashboardPage from "./dashboard-page.view";
import { customersRoute } from "../customers-page/customers-page.route";

export const dashboardRoute: RouteObject = {
  path: ROUTE_DASHBOARD,
  element: <DashboardPage />,
  children: [
    customersRoute,
    // ... otras rutas anidadas
  ],
  async loader() {
    // 1. Pre-cargar las traducciones necesarias
    await i18next.loadNamespaces([NS_DASHBOARD]);

    // 2. Verificar autenticación
    if (!authService.isAuthenticated()) {
      // Si no está autenticado, redirigir al login
      return redirect(ROUTE_LOGIN);
    }

    // 3. Todo OK, permitir acceso
    return null;
  },
};
```

Este patrón es extremadamente potente porque:

- **La autenticación es declarativa**: Miras la ruta y sabes inmediatamente que requiere autenticación
- **No hay flickering**: El componente nunca se renderiza si el usuario no está autenticado
- **Separa responsabilidades**: La lógica de autenticación no contamina el componente

### Rutas anidadas

Las rutas anidadas son una de las características más potentes de las arquitecturas recursivas aplicadas al routing. Permiten que las páginas tengan subpáginas, y estas a su vez tengan sus propias subpáginas, todo de forma recursiva.

Imaginemos que tenemos una página de detalle de cliente que tiene varias sub-páginas: fotos, métricas, y planes de entrenamiento. La estructura sería:

```
pages/
└── customer-details-page/
    ├── customer-details-page.route.tsx
    ├── customer-details-page.view.tsx
    └── sub-pages/
        ├── photos/
        │   ├── photos.route.tsx
        │   └── photos.view.tsx
        ├── metrics/
        │   ├── metrics.route.tsx
        │   └── metrics.view.tsx
        └── planner/
            ├── planner.route.tsx
            └── planner.view.tsx
```

Y la configuración de rutas sería:

```typescript
// pages/customer-details-page/customer-details-page.route.tsx
import type { RouteObject } from "react-router-dom";
import { ROUTE_DASHBOARD_CUSTOMER_DETAILS } from "@/constants/routes";
import CustomerDetailsPage from "./customer-details-page.view";
import { photosRoute } from "./sub-pages/photos/photos.route";
import { metricsRoute } from "./sub-pages/metrics/metrics.route";
import { plannerRoute } from "./sub-pages/planner/planner.route";

export const customerDetailsRoute: RouteObject = {
  path: ROUTE_DASHBOARD_CUSTOMER_DETAILS, // "/d/customers/:id"
  element: <CustomerDetailsPage />,
  children: [
    photosRoute,    // "/d/customers/:id/photos"
    metricsRoute,   // "/d/customers/:id/metrics"
    plannerRoute,   // "/d/customers/:id/planner"
  ],
  loader() {
    // Loader común para todas las sub-páginas
    return i18next.loadNamespaces([NS_CUSTOMER_DETAILS]).then(() => null);
  },
};
```

El componente padre (`CustomerDetailsPage`) debe renderizar un `<Outlet />` para mostrar las rutas hijas:

```typescript
// pages/customer-details-page/customer-details-page.view.tsx
import { Outlet, useParams } from "react-router-dom";
import { useCustomerDetailsController } from "./customer-details-page.controller";

export default function CustomerDetailsPage() {
  const { id } = useParams<{ id: string }>();
  const { customer, isLoading } = useCustomerDetailsController(id);

  if (isLoading) return <Spinner />;

  return (
    <div>
      <h1>{customer.name}</h1>
      <Navigation>
        <NavLink to="photos">Photos</NavLink>
        <NavLink to="metrics">Metrics</NavLink>
        <NavLink to="planner">Planner</NavLink>
      </Navigation>

      {/* Aquí se renderizarán las rutas hijas */}
      <Outlet />
    </div>
  );
}
```

Esta estructura recursiva de rutas mantiene la misma filosofía que hemos aplicado a los componentes: cada nivel es auto-contenido, las dependencias fluyen de padres a hijos, y la estructura del código refleja la estructura de URLs.

### Integración con internacionalización

Como habrás notado en los ejemplos anteriores, usamos los loaders de las rutas para pre-cargar los namespaces de traducción necesarios para cada página. Esto garantiza que cuando un componente se renderiza, todas sus traducciones ya están disponibles, evitando el problema común de ver claves de traducción parpadeando en la pantalla.

```typescript
loader() {
  return i18next.loadNamespaces([NS_LOGIN, NS_COMMON]).then(() => null);
}
```

Este patrón crea una relación clara entre rutas y traducciones: cada ruta conoce qué traducciones necesita. Si mañana decides dividir una página grande en varias más pequeñas, solo necesitas actualizar qué namespaces carga cada loader.

El sistema de routing en las arquitecturas recursivas no es solo una forma de mapear URLs a componentes, es una extensión natural de todos los principios que hemos discutido: estructura recursiva, dependencias unidireccionales, separación de responsabilidades, y facilidad de mantenimiento. Cuando un desarrollador nuevo se une al equipo y pregunta "¿dónde está el código de la página X?", la respuesta es siempre predecible y directa.

## Internacionalización (i18n)

La internacionalización es a menudo tratada como una ocurrencia tardía en muchos proyectos, algo que se añade al final cuando alguien menciona "ah, por cierto, esto también tiene que funcionar en francés". He visto equipos enteros teniendo que refactorizar aplicaciones completas porque las traducciones se implementaron como parches sobre parches, sin una estrategia clara.

Lo frustrante de muchos sistemas de i18n no es la tecnología en sí (librerías como i18next son excelentes), sino las decisiones arquitectónicas alrededor de cómo se organizan las traducciones, cómo se cargan, y cómo se integran con el resto de la aplicación. Las arquitecturas recursivas ofrecen una solución clara y escalable a estos problemas.

### Filosofía de traducción: las claves son el texto en inglés

Una de las decisiones más importantes, y a menudo más debatidas, es cómo nombrar las claves de traducción. Tradicionalmente, muchos proyectos usan claves abstractas:

```json
{
  "user.profile.welcome.title": "Welcome back",
  "user.profile.welcome.subtitle": "Here's what happened today",
  "actions.save": "Save",
  "actions.cancel": "Cancel"
}
```

Este enfoque tiene varios problemas:

1. **Mapping mental constante**: Tienes que mirar el archivo de traducciones para saber qué dice realmente
2. **Claves huérfanas**: Es difícil saber si una clave se está usando o no
3. **Fallback complicado**: Si falta una traducción, ves la clave abstracta en pantalla
4. **No es self-documenting**: El código no se explica a sí mismo

Después de probar varios enfoques, en las arquitecturas recursivas adoptamos una convención diferente: **las claves de traducción son el texto en inglés**. Sí, exactamente lo que lees:

```json
{
  "Welcome back": "Bienvenido de nuevo",
  "Here's what happened today": "Esto es lo que pasó hoy",
  "Save": "Guardar",
  "Cancel": "Cancelar"
}
```

Al principio esto puede parecer extraño, pero tiene ventajas enormes:

1. **Self-documenting**: El código se lee naturalmente en inglés
2. **Fallback automático**: Si falta una traducción, se muestra el inglés (mejor que `user.profile.welcome.title`)
3. **No mapping mental**: Sabes exactamente qué dice sin consultar archivos
4. **Menos errores**: Es imposible tener una clave mal escrita sin darte cuenta

Veamos cómo se ve en el código:

```typescript
import { t } from "i18next";

export function WelcomeMessage() {
  const ns = "ns-dashboard";

  return (
    <div>
      <h1>{t("Welcome back", { ns })}</h1>
      <p>{t("Here's what happened today", { ns })}</p>
      <Button>{t("Save", { ns })}</Button>
      <Button variant="secondary">{t("Cancel", { ns })}</Button>
    </div>
  );
}
```

Compara esto con la alternativa:

```typescript
// ❌ Menos legible
<h1>{t("user.profile.welcome.title", { ns })}</h1>
<p>{t("user.profile.welcome.subtitle", { ns })}</p>
```

El código con texto en inglés como clave se lee naturalmente, incluso si no miras el archivo de traducciones. Para alguien que no conoce español, el primer ejemplo sigue siendo completamente comprensible.

### Namespaces por feature

Con una aplicación grande, no queremos cargar todas las traducciones de todas las páginas al inicio. Esto sería lento e ineficiente. En su lugar, organizamos las traducciones en **namespaces** que se corresponden con las features o páginas de la aplicación.

La estructura de carpetas de traducciones se vería así:

```
public/locales/
├── en/
│   ├── ns-login.json
│   ├── ns-dashboard.json
│   ├── ns-customer-details.json
│   ├── ns-profile.json
│   └── ns-common.json
└── es/
    ├── ns-login.json
    ├── ns-dashboard.json
    ├── ns-customer-details.json
    ├── ns-profile.json
    └── ns-common.json
```

Cada namespace contiene las traducciones específicas de esa feature:

```json
// public/locales/es/ns-customer-details.json
{
  "Customer Profile": "Perfil del Cliente",
  "Edit customer": "Editar cliente",
  "Delete customer": "Eliminar cliente",
  "Are you sure you want to delete this customer?": "¿Estás seguro de que quieres eliminar este cliente?",
  "Photos": "Fotos",
  "Metrics": "Métricas",
  "Training Plan": "Plan de Entrenamiento"
}
```

Para evitar errores tipográficos y facilitar el refactoring, todos los namespaces se definen como constantes en un archivo centralizado:

```typescript
// constants/namespaces.ts
export const NS_LOGIN = "ns-login";
export const NS_DASHBOARD = "ns-dashboard";
export const NS_CUSTOMER_DETAILS = "ns-customer-details";
export const NS_PROFILE = "ns-profile";
export const NS_COMMON = "ns-common";
```

Luego, en cualquier parte de la aplicación, importamos y usamos estas constantes:

```typescript
import { t } from "i18next";
import { NS_CUSTOMER_DETAILS } from "@/constants/namespaces";

export function CustomerDetailsView() {
  return (
    <div>
      <h1>{t("Customer Profile", { ns: NS_CUSTOMER_DETAILS })}</h1>
      <Button>{t("Edit customer", { ns: NS_CUSTOMER_DETAILS })}</Button>
    </div>
  );
}
```

### Integración con routing: carga de traducciones en loaders

Como vimos en la sección de routing, los loaders son funciones que se ejecutan antes de renderizar una página. Este es el lugar perfecto para cargar las traducciones necesarias para esa página, garantizando que cuando el componente se monte, todas las traducciones ya estén disponibles.

```typescript
// pages/customer-details-page/customer-details-page.route.tsx
import type { RouteObject } from "react-router-dom";
import { ROUTE_DASHBOARD_CUSTOMER_DETAILS } from "@/constants/routes";
import { NS_CUSTOMER_DETAILS, NS_COMMON } from "@/constants/namespaces";
import i18next from "i18next";
import CustomerDetailsPage from "./customer-details-page.view";

export const customerDetailsRoute: RouteObject = {
  path: ROUTE_DASHBOARD_CUSTOMER_DETAILS,
  element: <CustomerDetailsPage />,
  async loader() {
    // Cargar los namespaces necesarios para esta página
    await i18next.loadNamespaces([NS_CUSTOMER_DETAILS, NS_COMMON]);
    return null;
  },
};
```

Este patrón tiene varias ventajas:

1. **No flickering**: El usuario nunca ve claves de traducción sin traducir
2. **Carga optimizada**: Solo se cargan las traducciones de la página actual
3. **Declarativo**: Mirando el loader sabes qué traducciones usa la página
4. **Facilita testing**: Puedes pre-cargar namespaces en tests fácilmente

Si una página necesita múltiples namespaces (por ejemplo, usa traducciones comunes además de las específicas), simplemente los listamos todos:

```typescript
loader() {
  return i18next.loadNamespaces([
    NS_DASHBOARD,
    NS_PROFILE,
    NS_COMMON,
  ]).then(() => null);
}
```

### Uso del hook t en componentes

Para usar las traducciones en los componentes, importamos la función `t` directamente desde i18next:

```typescript
import { t } from "i18next";
import { NS_LOGIN } from "@/constants/namespaces";

export default function LoginPage() {
  return (
    <div>
      <h1>{t("Sign in to your account", { ns: NS_LOGIN })}</h1>
      <Input placeholder={t("Email address", { ns: NS_LOGIN })} />
      <Input type="password" placeholder={t("Password", { ns: NS_LOGIN })} />
      <Button type="submit">{t("Sign in", { ns: NS_LOGIN })}</Button>
      <Link to="/register">
        {t("Don't have an account?", { ns: NS_LOGIN })}
      </Link>
    </div>
  );
}
```

**¿Por qué usar `t` directamente en lugar del hook `useTranslation`?**

Aunque i18next ofrece el hook `useTranslation`, preferimos usar la función `t` directa por varias razones:

1. **Funciona en cualquier contexto**: No solo en componentes React, también en servicios, utils, etc.
2. **Más simple**: Un import menos y menos verbosidad
3. **Consistencia**: El mismo patrón en toda la aplicación
4. **Menor bundle size**: Aunque mínimo, es una optimización más

El único "coste" es que debemos especificar el namespace en cada llamada a `t`, pero esto es realmente una ventaja: hace explícito de dónde vienen las traducciones.

### Traducciones con variables

Para traducciones que requieren interpolación de variables, usamos el siguiente patrón:

```json
{
  "Welcome, {{name}}!": "¡Bienvenido, {{name}}!",
  "You have {{count}} unread messages": "Tienes {{count}} mensajes sin leer"
}
```

Y en el código:

```typescript
const userName = "Alice";
const unreadCount = 5;

return (
  <div>
    <h1>{t("Welcome, {{name}}!", { ns: NS_DASHBOARD, name: userName })}</h1>
    <p>{t("You have {{count}} unread messages", { ns: NS_DASHBOARD, count: unreadCount })}</p>
  </div>
);
```

### Pluralización

i18next tiene soporte built-in para pluralización. La convención es agregar sufijos `_one`, `_other` a las claves:

```json
{
  "You have one message": "Tienes un mensaje",
  "You have {{count}} messages": "Tienes {{count}} mensajes"
}
```

Y i18next automáticamente elegirá la versión correcta basada en el count:

```typescript
// Si count es 1, usa "You have one message"
// Si count es diferente, usa "You have {{count}} messages"
t("You have {{count}} messages", { ns: NS_DASHBOARD, count: messageCount });
```

### Namespace común para traducciones compartidas

Algunas traducciones se usan en múltiples páginas (botones como "Save", "Cancel", "Delete", etc.). Para evitar duplicación, creamos un namespace `ns-common` que contiene estas traducciones compartidas:

```json
// public/locales/es/ns-common.json
{
  "Save": "Guardar",
  "Cancel": "Cancelar",
  "Delete": "Eliminar",
  "Edit": "Editar",
  "Close": "Cerrar",
  "Confirm": "Confirmar",
  "Yes": "Sí",
  "No": "No",
  "Loading...": "Cargando...",
  "Error": "Error",
  "Success": "Éxito"
}
```

Este namespace generalmente se carga en el loader de la ruta raíz para que esté disponible en toda la aplicación:

```typescript
// router.tsx
{
  path: ROUTE_ROOT,
  element: <Outlet />,
  loader() {
    // Cargar traducciones comunes para toda la app
    return i18next.loadNamespaces([NS_COMMON]).then(() => null);
  },
  children: [
    // ... rutas
  ],
}
```

### Ventajas del sistema i18n en arquitecturas recursivas

Este sistema de internacionalización se integra perfectamente con los principios de las arquitecturas recursivas:

1. **Recursivo**: Cada página conoce sus propias traducciones y las de sus hijos
2. **Declarativo**: Los loaders hacen explícito qué traducciones usa cada ruta
3. **Escalable**: Añadir un nuevo idioma es simplemente copiar la estructura de carpetas
4. **Mantenible**: Las claves legibles hacen obvio qué traducción está faltando
5. **Type-safe**: Las constantes de namespaces previenen errores tipográficos
6. **Performante**: Solo cargamos las traducciones que necesitamos
7. **Testeable**: Es trivial pre-cargar namespaces en tests

La internacionalización ya no es una preocupación secundaria que añadimos al final, sino una parte integral de la arquitectura desde el principio.

## Manejo de formularios

Los formularios son probablemente el elemento más común en las aplicaciones web y, paradójicamente, uno de los más problemáticos. He visto developers senior luchar con formularios complejos, creando un mar de `useState`, validaciones manuales dispersas por el componente, y lógica de submit mezclada con lógica de presentación. El resultado suele ser código difícil de testear, imposible de mantener, y lleno de bugs sutiles.

El problema no es que los formularios sean intrínsecamente difíciles, sino que sin una estrategia clara y herramientas adecuadas, la complejidad se nos escapa de las manos rápidamente. Las arquitecturas recursivas, combinadas con bibliotecas modernas como `react-hook-form`, ofrecen una solución elegante y escalable.

### El problema con el enfoque tradicional

Antes de ver la solución, entendamos por qué el enfoque tradicional es problemático. Un formulario típico con estado manual se vería así:

```typescript
// ❌ Enfoque tradicional - difícil de mantener
export default function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [emailError, setEmailError] = useState("");
  const [passwordError, setPasswordError] = useState("");
  const [isSubmitting, setIsSubmitting] = useState(false);

  function validateEmail(value: string) {
    if (!value) {
      setEmailError("Email is required");
      return false;
    }
    if (!/\S+@\S+\.\S+/.test(value)) {
      setEmailError("Email is invalid");
      return false;
    }
    setEmailError("");
    return true;
  }

  function validatePassword(value: string) {
    if (!value) {
      setPasswordError("Password is required");
      return false;
    }
    if (value.length < 8) {
      setPasswordError("Password must be at least 8 characters");
      return false;
    }
    setPasswordError("");
    return true;
  }

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const isEmailValid = validateEmail(email);
    const isPasswordValid = validatePassword(password);

    if (!isEmailValid || !isPasswordValid) {
      return;
    }

    setIsSubmitting(true);
    try {
      await loginUser({ email, password });
    } catch (error) {
      // manejar error
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <Input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        onBlur={() => validateEmail(email)}
      />
      {emailError && <span>{emailError}</span>}

      <Input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        onBlur={() => validatePassword(password)}
      />
      {passwordError && <span>{passwordError}</span>}

      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Logging in..." : "Log in"}
      </Button>
    </form>
  );
}
```

Este código tiene múltiples problemas:

1. **Lógica mezclada con presentación**: Validación, estado, y UI en el mismo lugar
2. **Difícil de testear**: Tendrías que renderizar el componente completo para probar la validación
3. **No escalable**: Añadir un campo nuevo requiere duplicar mucho código
4. **Validación manual**: Fácilmente se pueden introducir bugs
5. **Sin type-safety real**: Los tipos no garantizan que los datos sean válidos

### La solución: Controller + View con react-hook-form

Las arquitecturas recursivas aplican el mismo principio de separación que hemos usado en todos los componentes: **Controller + View**. El controller gestiona toda la lógica del formulario (estado, validación, submit), y la view solo se encarga de renderizar.

Para la gestión del formulario usamos `react-hook-form`, una biblioteca ligera y potente que maneja el estado del form de forma eficiente. Para la validación, usamos bibliotecas de schemas tipados como `arktype` o `zod`.

Veamos el mismo formulario de login implementado correctamente:

```typescript
// login-page.controller.ts
import { useForm } from "react-hook-form";
import { arktypeResolver } from "@hookform/resolvers/arktype";
import { type } from "arktype";
import { useLoginMutation } from "@/queries/auth.queries";
import { setAuthToken } from "@/client";
import { useNavigate } from "react-router-dom";
import { ROUTE_DASHBOARD } from "@/constants/routes";

// Definimos el schema de validación usando arktype
const LoginForm = type({
  email: "string.email",
  password: "string>=8",
});

// Inferimos el tipo de TypeScript desde el schema
type LoginFormData = typeof LoginForm.infer;

export function useLoginPageController() {
  const navigate = useNavigate();
  const loginMutation = useLoginMutation();

  // Configuramos react-hook-form con el resolver de arktype
  const form = useForm<LoginFormData>({
    resolver: arktypeResolver(LoginForm),
    defaultValues: {
      email: "",
      password: "",
    },
  });

  // Función de submit que recibe datos ya validados
  async function onSubmit(data: LoginFormData) {
    try {
      const response = await loginMutation.mutateAsync(data);
      setAuthToken(response.token);
      navigate(ROUTE_DASHBOARD);
    } catch (error) {
      // react-hook-form puede manejar errores del servidor también
      form.setError("root", {
        message: "Invalid email or password",
      });
    }
  }

  return {
    form,
    onSubmit: form.handleSubmit(onSubmit),
    isSubmitting: form.formState.isSubmitting,
  };
}
```

```typescript
// login-page.view.tsx
import { Box, Button, Input, Text, VStack } from "@chakra-ui/react";
import { useLoginPageController } from "./login-page.controller";

export default function LoginPage() {
  const { form, onSubmit, isSubmitting } = useLoginPageController();

  return (
    <Box>
      <VStack as="form" onSubmit={onSubmit} spacing={4}>
        <Box width="full">
          <Input
            {...form.register("email")}
            placeholder="Email"
            isInvalid={!!form.formState.errors.email}
          />
          {form.formState.errors.email && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.email.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Input
            {...form.register("password")}
            type="password"
            placeholder="Password"
            isInvalid={!!form.formState.errors.password}
          />
          {form.formState.errors.password && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.password.message}
            </Text>
          )}
        </Box>

        {form.formState.errors.root && (
          <Text color="red.500" fontSize="sm">
            {form.formState.errors.root.message}
          </Text>
        )}

        <Button type="submit" width="full" isLoading={isSubmitting}>
          Log in
        </Button>
      </VStack>
    </Box>
  );
}
```

Observa las diferencias fundamentales:

1. **Separación clara**: Controller tiene toda la lógica, view solo renderiza
2. **Validación tipada**: El schema de arktype define tanto la validación como los tipos
3. **Type safety real**: TypeScript sabe que `data` en `onSubmit` es válido
4. **Menos código**: react-hook-form maneja estado, validación, y submit automáticamente
5. **Fácil de testear**: Puedes testear el controller sin renderizar nada

### Schemas de validación con arktype

Arktype (o alternativamente zod) nos permite definir schemas de validación que son simultáneamente validadores en runtime y generadores de tipos en compile time:

```typescript
import { type } from "arktype";

// Schema simple
const UserForm = type({
  name: "string",
  age: "number>0",
  email: "string.email",
});

// Schema con validaciones complejas
const RegistrationForm = type({
  username: "string>=3<=20",
  email: "string.email",
  password: "string>=8",
  confirmPassword: "string",
  acceptTerms: "boolean",
  age: "number>=18",
  country: "'US' | 'UK' | 'ES'", // Union de literales
});

// Schema con campos opcionales
const ProfileUpdateForm = type({
  name: "string",
  bio: "string?", // opcional
  website: "string.url?", // opcional y debe ser URL
  phone: "(string | number)?", // opcional, string o número
});

// Podemos crear validadores custom también
const PasswordMatchForm = type({
  password: "string>=8",
  confirmPassword: "string",
}).narrow((data, ctx) => {
  if (data.password !== data.confirmPassword) {
    return ctx.error("Passwords must match");
  }
  return true;
});
```

Los beneficios de usar schemas son enormes:

- **Single source of truth**: La validación y los tipos vienen del mismo lugar
- **Validación consistente**: Mismas reglas en cliente y servidor
- **Mensajes de error claros**: arktype genera mensajes descriptivos automáticamente
- **Reutilizables**: Puedes componer schemas para crear validaciones complejas

### Regla importante: No destructurar

Un detalle importante al usar react-hook-form es **no destructurar el objeto `form`**. Siempre usa `form.register` y `form.formState.errors` directamente:

```typescript
// ✅ CORRECTO
<Input {...form.register("email")} />
{form.formState.errors.email && <Text>{form.formState.errors.email.message}</Text>}

// ❌ INCORRECTO - no destructurar
const { register, formState } = form;
<Input {...register("email")} />
```

La razón es que react-hook-form usa Proxies para detectar qué campos se están usando y optimizar re-renders. Destructurar rompe esta optimización y puede causar problemas sutiles de performance.

### Formulario completo con múltiples campos

Veamos un ejemplo más complejo - un formulario de registro de usuario con múltiples validaciones:

```typescript
// register-page.controller.ts
import { useForm } from "react-hook-form";
import { arktypeResolver } from "@hookform/resolvers/arktype";
import { type } from "arktype";
import { useRegisterMutation } from "@/queries/auth.queries";

const RegisterForm = type({
  username: "string>=3<=20",
  email: "string.email",
  password: "string>=8",
  confirmPassword: "string",
  firstName: "string>=2",
  lastName: "string>=2",
  acceptTerms: "boolean",
}).narrow((data, ctx) => {
  if (data.password !== data.confirmPassword) {
    return ctx.error({
      path: ["confirmPassword"],
      message: "Passwords must match",
    });
  }
  if (!data.acceptTerms) {
    return ctx.error({
      path: ["acceptTerms"],
      message: "You must accept the terms and conditions",
    });
  }
  return true;
});

type RegisterFormData = typeof RegisterForm.infer;

export function useRegisterPageController() {
  const registerMutation = useRegisterMutation();

  const form = useForm<RegisterFormData>({
    resolver: arktypeResolver(RegisterForm),
    defaultValues: {
      username: "",
      email: "",
      password: "",
      confirmPassword: "",
      firstName: "",
      lastName: "",
      acceptTerms: false,
    },
    // Validar al cambiar (onBlur por defecto)
    mode: "onBlur",
  });

  async function onSubmit(data: RegisterFormData) {
    try {
      await registerMutation.mutateAsync({
        username: data.username,
        email: data.email,
        password: data.password,
        firstName: data.firstName,
        lastName: data.lastName,
      });
      // Redirigir o mostrar success
    } catch (error: any) {
      // Manejar errores del servidor
      if (error.code === "USERNAME_TAKEN") {
        form.setError("username", {
          message: "This username is already taken",
        });
      } else if (error.code === "EMAIL_TAKEN") {
        form.setError("email", {
          message: "This email is already registered",
        });
      }
    }
  }

  return {
    form,
    onSubmit: form.handleSubmit(onSubmit),
  };
}
```

```typescript
// register-page.view.tsx
import { Box, Button, Checkbox, Input, Text, VStack } from "@chakra-ui/react";
import { useRegisterPageController } from "./register-page.controller";
import { t } from "i18next";
import { NS_REGISTER } from "@/constants/namespaces";

export default function RegisterPage() {
  const { form, onSubmit } = useRegisterPageController();

  return (
    <Box maxW="md" mx="auto" p={8}>
      <VStack as="form" onSubmit={onSubmit} spacing={4}>
        <Box width="full">
          <Input {...form.register("username")} placeholder={t("Username", { ns: NS_REGISTER })} />
          {form.formState.errors.username && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.username.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Input {...form.register("email")} placeholder={t("Email", { ns: NS_REGISTER })} />
          {form.formState.errors.email && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.email.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Input {...form.register("firstName")} placeholder={t("First Name", { ns: NS_REGISTER })} />
          {form.formState.errors.firstName && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.firstName.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Input {...form.register("lastName")} placeholder={t("Last Name", { ns: NS_REGISTER })} />
          {form.formState.errors.lastName && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.lastName.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Input
            {...form.register("password")}
            type="password"
            placeholder={t("Password", { ns: NS_REGISTER })}
          />
          {form.formState.errors.password && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.password.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Input
            {...form.register("confirmPassword")}
            type="password"
            placeholder={t("Confirm Password", { ns: NS_REGISTER })}
          />
          {form.formState.errors.confirmPassword && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.confirmPassword.message}
            </Text>
          )}
        </Box>

        <Box width="full">
          <Checkbox {...form.register("acceptTerms")}>
            {t("I accept the terms and conditions", { ns: NS_REGISTER })}
          </Checkbox>
          {form.formState.errors.acceptTerms && (
            <Text color="red.500" fontSize="sm" mt={1}>
              {form.formState.errors.acceptTerms.message}
            </Text>
          )}
        </Box>

        <Button
          type="submit"
          width="full"
          isLoading={form.formState.isSubmitting}
          colorScheme="blue"
        >
          {t("Create Account", { ns: NS_REGISTER })}
        </Button>
      </VStack>
    </Box>
  );
}
```

### Ventajas del enfoque Controller + View en formularios

Este patrón se integra perfectamente con las arquitecturas recursivas:

1. **Testeable**: El controller puede testearse sin renderizar UI
2. **Reutilizable**: La lógica del formulario se puede reutilizar en diferentes vistas
3. **Type-safe**: Validación y tipos van de la mano
4. **Performante**: react-hook-form minimiza re-renders
5. **Escalable**: Añadir campos es agregar líneas al schema y al template
6. **Mantenible**: La lógica está centralizada y organizada
7. **Consistente**: Mismo patrón que todos nuestros otros componentes

Los formularios ya no son el dolor de cabeza que eran antes. Con el patrón Controller + View y herramientas modernas como react-hook-form y arktype, se convierten en una parte más de nuestra arquitectura, siguiendo los mismos principios de separación, type-safety, y mantenibilidad que aplicamos en el resto de la aplicación.

---

Con esto completamos nuestra exploración de las arquitecturas recursivas. Hemos visto cómo un conjunto simple de principios - recursividad, separación de responsabilidades, dependencias unidireccionales, y type-safety - se aplican consistentemente en todos los niveles de una aplicación frontend moderna, desde la estructura de carpetas hasta el manejo de formularios complejos. Esta consistencia es lo que hace que estas arquitecturas sean tan potentes y fáciles de adoptar por equipos de cualquier tamaño.


