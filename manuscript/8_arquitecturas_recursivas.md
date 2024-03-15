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

![](/img/8/remix_0.png)
![](/img/8/remix_1.png)
![](/img/8/remix_2.png)
![](/img/8/remix_3.png)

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


## Ejemplos

### Autenticación

Some text here

#### _Auth0_

Some text here

#### _Firebase_

Some text here

#### _Oauth_

Some text here

### Enrutado

Some text here

### Formularios

Some text here

### _Modals_ y _tooltips_

Some text here
