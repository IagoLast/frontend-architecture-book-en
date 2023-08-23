# Arquitecturas recursivas

Siempre me han interesado las buenas prácticas de programación. Desde mi época universitaria hasta mis últimos trabajos, he observado cómo algunos programadores utilizan la falta de tiempo y la presión como justificación para desarrollar software de calidad cuestionable. Lamentablemente, esta baja calidad del software a menudo ralentiza a los programadores, provocando aún más retrasos y presión. Esto da lugar a un círculo vicioso del que es difícil salir.

De todas las buenas prácticas, me he centrado durante los últimos años en los tests automáticos y las arquitecturas de software . Creo que, hoy en día, ningún buen programador cuestiona la importancia de tener pruebas automáticas, y la mayoría, con mayor o menor éxito, escriben tests unitarios. Sin embargo, tras trabajar en distintas empresas y proyectos, he percibido que, a menudo, la arquitectura de software queda relegada a un segundo plano, y raramente se ofrecen directrices claras sobre cómo estructurar las carpetas, gestionar las dependencias o administrar el estado. La mayoría de intentos al respecto son, en el mejor de los casos, tímidos esfuerzos provinientes de "seniors" que repiten ciegamente _buzzwords_ como Redux, Sagas, RXJS, o cualquier tecnología de moda, lo que termina generando problemas más complejos de los que se pretendían solucionar.

Por si fuera poco, la realidad es que las documentaciones de los frameworks más populares hoy en día no profundizan en estos aspectos. Por ende, si quieres profundizar en conceptos de arquitecturas frontend o incluso de testing, es imprescindible hacer un esfuerzo adicional y explorar una variedad de blogs y libros por cuenta propia.

A lo largo de los últimos años, he investigado exhaustivamente sobre arquitecturas de frontend, buscando responder a distintas preguntas y encontrar soluciones óptimas a los problemas que surgían. Como fruto de este esfuerzo, he desarrollado lo que denomino "arquitecturas de frontend recursivas". Estas arquitecturas no son meramente teóricas; han demostrado su eficacia en todos los proyectos reales en los que se han implementado, recibiendo además un feedback positivo por parte de quienes estuvieron involucrados.

Gracias a este feedback, comencé a redactar un documento que detalla las características generales de estas arquitecturas, facilitando así que cualquier desarrollador que se una al equipo pueda comprenderlas y aplicarlas rápidamente. Con el paso del tiempo, este documento ha evolucionado y se ha convertido en el texto que estás leyendo ahora mismo.

Todo lo que has leído en este libro hasta el momento es una suerte de "prólogo" cuyo objetivo es realizar una introducción las bases y principios que condujeron a las _arquitecturas recursivas_ que se detallan en este capítulo.

## Introducción y principios

Las arquitecturas recursivas están basadas en un principio muy simple, **la sencillez**.

Las arquitecturas recursivas tienen este nombre porque organizan los proyectos de una forma que se repite una y otra vez de forma recursiva en cada una de las carpetas correspondientes a las páginas de la aplicación. De esta forma los programadores sólo tienen que recordar una serie de sencillas normas. Estas normas permiten un bajo acoplamiento, una alta cohesión, una mayor testabilidad y facilitan notablemente el onboarding de los desarrolladores.

Las arquitecturas recursivas estan basadas en las arquitecturas limpias y como estas, las dependencias estan organizadas de forma que siempre fluyen desde las capas más externas a las más internas.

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

Inmediatamente después, tenemos los casos de uso representados mediante servicios. Los servicios serán funciones puras, fáciles de probar y que únicamente dependen de los objetos de dominio y de las constantes de negocio. Por ejemplo, podríamos tener un servicio `cancelBooking` que reciba una reserva y la cancele.

```ts
function cancelBooking(booking: Booking): Booking {
  return { ...booking, status: "cancelled" };
}
```

A continuación tenemos la capa mas externa, que podemos denominar "frameworks & drivers" donde se encuentran los "detalles". La web es un detalle, la persistencia es un detalle, el framework que se utilice en el frontend es un detalle.

Estos detalles a su vez, se organizan en sub-capas internas donde la dependencia fluye también desde las capas más externas hacia las internas.

En primer lugar tenemos las `vistas`. Las vistas son componentes escritos en el framework que elijamos que únicamente se encargan de renderizar la UI. Las vistas no tienen ningún tipo de lógica de negocio y obtienen todos los datos que necesitan a través de controladres.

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
// booking_list.view.tsx
function BookingListView() {
  const { query } = useBookingListController();

  return (
    <div>
      {query.bookings.map((booking) => (
        <BookingItem key={booking.id} booking={booking} />
      ))}
    </div>
  );
}
```

A su vez el componente `BookingItem` podría estar formado de los componentes `BookerData` `BookingDates` y `BookingActions` cada uno formado a su vez por mas componentes.

Además, es común que un componente tenga un controlador y unos tests unitarios, por lo que la carpeta `BookingList` tendría la siguiente estructura de archivos:

```
├── booking_list.controller.ts
├── booking_list.spec.tsx
├── booking_list.view.tsx
```

La segunda regla de las arquitecturas recursivas es que los componentes únicamente pueden conocer a componentes que estén dentro de su carpeta `components` o de los componentes globales de la aplicación. En este caso, como `BookingListView` tiene un componente BookinItem, este componente debe estar dentro de la carpeta `components` de `BookingListView`.

```
├── booking_list.controller.ts
├── booking_list.view.spec.tsx
├── booking_list.view.tsx
├── components
├──── booking_item
├────── booking_item.controller.ts
├────── booking_item.spec.tsx
├────── booking_item.view.tsx
```

A su vez `BookingItem` tiene 3 componentes hijos `BookerData` `BookingDates` y `BookingActions` por lo que estos componentes deben estar dentro de la carpeta `components` de `BookingItem`.

```
├── booking_list.controller.ts
├── booking_list.view.spec.tsx
├── booking_list.view.tsx
├── components
├──── booking_item
├────── booking_item.controller.ts
├────── booking_item.spec.tsx
├────── booking_item.view.tsx
├────── components
├──────── booker_data (...)
├──────── booking_dates (...)
├──────── booking_actions (...)
```

Esta regla se repite de forma recursiva en cada uno de los componentes de la aplicación. Aunque pueda parecer restrictiva tiene una serie de ventajas importantes:

En primer lugar indicamos de forma sencilla cómo estructurar los componentes de la aplicación. En segundo lugar, al tener una estructura de carpetas tan clara, es muy fácil encontrar el componente que estamos buscando. Por último y lo más importante la dependencia fluye siempre de padres a hijos pero nunca entre componentes "hermanos".

En el ejemplo anterior parece evidente que cambios en bookingItem pueden afectar a bookingListView. De la misma forma, cambios dentro de `booker_data` podrían afectar a `booking_item` o a `booking_list` pero en ningún caso `booking_item` podría afectar a `booking_dates` o `booking_actions`.

### Componentes globales

Una pregunta que puede surgir en este punto es ¿Qué pasa si un componente, por ejemplo un botón, se utiliza en varias partes de la aplicación? ¿Debería estar duplicado en cada una de las carpetas de los componentes que lo utilizan?

La respuesta es que no. En estos casos, los componentes globales se colocarán en una carpeta `components` en la raíz de la aplicación donde se almacenan todos los componentes globales de la aplicación.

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

Existen un tipo especial de componentes llamados `páginas`. La peculiaridad de estos componentes es que estan asociados a una ruta de nuestra aplicación. Por ejemplo si entramos en example.com/bookings se debería renderizar el componente `BookingsPage`.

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

Next.js por su parte, en su versión 13, sugiere usar lo que llaman _el directorio app_ donde cada carpeta se corresponde a un fragmento de la url y estas carpetas pueden contener a su vez otras carpetas que representan otros fragmentos. Se establece por tanto un sistema análogo, con la diferencia de que en el caso de Next.js la relación entre las rutas y los componentes es es implícita y se deduce a partir de una convención de nombres y estructuras de carpetas y en el caso de react router esta relación se define de forma explícita en el código.

Sabiendo esto, y aunque no sea necesario, creo que es muy recomendable que las SPA escritas con diferentes tecnologías sigan una estructura similar a la establecida por Next.js que se puede resumir de la siguiente manera:

1. Tener una carpeta `pages` en el directorio `src` del proyecto.
2. Dentro de esta carpeta crear una carpeta por cada ruta de la aplicación.
3. En el caso de tener rutas anidadas, crear una carpeta pages por cada ruta anidada y repetir recursivamente.

---

## Tipos de archivos en detalle

### Modelo de dominio: Interfaces y tipos

Los tipos son los elementos básicos de nuestra aplicación. Como se ha comentado personalmente no me gusta trabajar con clases y prefiero utilizar objetos tipados para representar las entidades de dominio.

Por lo general tengo todos los tipos dentro de esta carpeta de forma plana, o en algunas ocasiones agrupados en subcarpetas.

```ts
export interface IUser {
  name: string;
  birthYear: number;
}
```

### Client

En mi caso, cuando el servidor expone una API REST me gusta utilziar `axios` para tener un único objeto p _client_ que se encarga de la comunicación con el servidor.
El cliente es una de las pocas excepciones en las que tendremos un objeto con estado, pero se realiza esta concesión para evitar escribir código de autenticación o cabeceras en todas las peticiones que realicemos.

Al tener estado es importante que podamos sincronizarlo con el resto de la aplicación. El caso de uso más común será añadir algún tipo de token de autenticación cuando el usuario está logueado y eliminarlo cuando cierra sesión.

```ts
import axios from "axios";
import { BASE_URL } from "constants/api";

// Exportamos el cliente para que pueda ser utilizado desde el resto de la aplicación.

export const client = axios.create({ baseURL: BASE_URL });

// Exportamos dos funciones para que se pueda gestionar el estado del cliente

export function login(token: string) {
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

export function logout(token: string) {
  client.defaults.headers.common["Authorization"] = undefined;
}
```

Otra opción viable para generar el cliente podría ser graphQL o incluso gRPC, ambas autogeneran este código en gran parte.

> TODO: Ejemplos con graphQL y gRPC

### Repositorios

En esta carpeta encontramos toda la parte de comunicación con el servidor encapsulada en funciones puras que conocen únicamente objetos de negocio.

```ts
// bookings.repository.ts
import client from "client";
import { EP_BOOKINGS } from "constants/endpoints";
import IBooking from "types/IBooking";

/**
 *
 */
async function cancelBooking(id: string): Promise<IBooking> {
  return client
    .post(`${EP_BOOKINGS}/${id}/cancellation`)
    .then((res) => res.data);
}
```

En este ejemplo vemos una función `cancelarReserva` dentro del repositorio de reservas. Para cancelar una reserva únicamente hace falta el identificador de la misma `string`. Vemos además que se devuelve una promesa que se resuelve con un objeto reserva _(`IBooking`)_.

## Constantes

En esta carpeta se encontrarán agrupadas todas las constantes de negocio que se utilizan en la aplicación. Es importante no confundir estas constantes de negocio variables constantes definidas utilizando la palabra reservada `const`.

Las constantes de negocio son valores concretos que tienen algún tipo de significado en nuestra app y se suelen identificar porque están escritas con mayúsculas y separadas por guiones bajos.

```ts
import { MIN_REQUIRED_PASSWORD_LENGTH } from "constants/passwords";

function checkPasswordLength(value: string): boolean {
  const length = value.length; // Esta constante no es una constante de negocio.
  return length >= MIN_REQUIRED_PASSWORD_LENGTH;
}
```

## Servicios

En la carpeta `servicios` se encuentra toda la lógica de negocio de la aplicación. Los servicios son funciones puras, fáciles de probar que sólamente dependen de los objetos de negocio y las constantes. Pero e ningún caso del framework o de la vista.

Personalmente me gusta que los servicios exporten un objeto por defecto con el nombre del servicio y que este objeto tenga dentro una serie de funciones.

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

Este export por defecto tiene dos ventajas importantes: Por un lado para usar las funciones hay que especificar a qué servicio pertenecen, imaginemos que tuviesemos dos funciones `checkLength` en dos servicios diferentes, si no especificamos a qué servicio pertenece cada una, no sabremos cuál es la que se está utilizando.

```ts
// En primer lugar tendríamos una colisión de nombres que habría que solucionar
import { checkLength } from "password.service";
import { checkLength } from "user.service";

// ... imaginemos un archivo relativamente grande

// Al llegar a esta linea es más complicado saber cuñal se esta utilizando.
checkLength("123456");
```

Ahora comparémoslo con:

```ts
import passwordService from "password.service";
import userService from "user.service";

// ... imaginemos un archivo relativamente grande

// Al llegar a esta linea es más fácil saber cuál se esta utilizando.
passwordService.checkLength("123456");
```

Por otro lado, al tratarse de funciones puras son fáciles de probar unitariamente:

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

Y al al tener un default export son fácilmente reemplazables por mocks en los tests.

```ts
import passwordService from "password.service";

test("some test that uses passwordService", () => {
  // Podemos hacer que la función checkPasswordLength del passwordService devuelva siempre true
  jest
    .spyOn(passwordService, "checkPasswordLength")
    .mockReturnValue(true);

  // ... el resto del test
});
```

Este es un ejemplo relativamente sencillo, pero hay casos en los que los servicios son más complicados y puede ser muy útil poder reemplazarlo por un doble de pruebas. En todo caso, tal y como se explica en el libro de `frontend-testing`, no conviene abusar de dobles de pruebas.

## Queries y mutaciones

Una de mis librerias favoritas en el mundo del frontend es [tanstack-query](https://tanstack.com/query/latest/). Esta librería nos permite definir queries y mutaciones, cachear los resultados de las queries y refrescarlos de forma automática cuando cambian los datos.

- Una query es: _una dependencia declarativa de un origen de datos asíncrono que está vinculada a una clave única_
- Una mutación es: Lo mismo pero con la diferencia de que las mutaciones pueden contener efectos secundarios.

El objetivo de este libro no es explicar en profundidad el funcionamiento de tanstack-query, pero por lo que recomiendo al lector que lea la documentación oficial de la librería y entienda sus ventajas y casos de uso.

## Controladores

Un controlador es la pieza que une la vista con el resto del código, concretamente las queries, mutaciones y servicios.

En React y en Vue, los controladores pueden implementarse mediante los conocidos como `hooks`. Personalmente por cada vista me gusta tener asociado un hook que expondrá todas las variables y funciones que esta necesite.

```ts
function ChangePasswordComponent() {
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
      {passWordError ? <span>{passwordError}</span> : null}
    </div>
  );
}
```

En este ejemplo vemos un componente de react que tiene un input para introducir la contraseña y un mensaje de error que se muestra cuando la contraseña es demasiado corta. En el componente vemos que la mayoría del código se centra en el la vista (HTML) y que el comportamiento `handleChange` y las variables `password` y `passwordError` nos vienen dadas por el hook `useChangePasswordComponent`.

```ts
import passwordService from "services/password.service";

function useChangePasswordComponent() {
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

Por su parte el hook (controlador), no sabe nada de lo que sucede en la vista y se limita a guardar una variable `password` y ofrecer una función `handleChange` que puede ser utilizada por una vista para actualizar el valor de la variable `password`.
Destacar también que passwordError no se guarda en un estado, si no que se calcula a partir del estado `password` utilizando el servicio de contraseñas. De cómo gestionar correctamente el estado se hablará en otra sección del este libro.

## Componentes con estado y componentes puros.

Uno de los objetivos fundamentales de la arquitectura del software es definir cómo se organiza la gestión de estado. Este tema se explicará de forma detallada en su sección correspondiente. Por ahora, basta con decir que podemos distinguir dos tipos de componentes: Componentes con estado y componentes "puros". A grandes rasgos podemos decir que los componentes puros son aquellos cuya UI resultante depende exclusivamente de sus propiedades.

```tsx
function Saludar(props: PropsWithChildren<{ name: string }>) {
  return <div>Hola {props.name}</div>;
}
```

Este componente tiene un comportamiento determinista que depende exclusivamente del valor de `nombre`:

```tsx
<Saludar nombre="iago" /> // => <div>Hola iago</div>
<Saludar nombre="juan" /> // => <div>Hola juan</div>
```

Por el contrario podríamos crear un componente `Counter` que tiene un estado interno que se incrementa cada vez que se hace click en un botón.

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

```tsx
// Al renderizar el Counter es imposible saber el valor que tendrá el contador
<Counter /> // => <div><button>Increment</button><span>???</span></div>
```

Este ejemplo puede parecer trivial, pero el problema aquí es que estamos creando una relación oculta entre el estado y la UI resultante. Imaginemos el kaos que esto puede suponer encontrar un error causado por un estado incorrecto en una aplicación con un árbol de más de 1000 componentes todos interactuando entre ellos.

Que los componentes tengan estado no es malo de por sí, pero es importante aplicar una serie de normas para hacer que las dependencias sean tan explícitas y claras como sea posible. La norma general dice:

**Manten el estado lo más cerca posible de la UI que lo utiliza. En caso de que dos componentes compartan el mismo estado, muévelo al primer componente padre e inyéctalo mediante atributos**

### Componentes puros

Cualquier componente con estado puede transformarse en un componente funcional de forma sencilla siguiendo los siguientes pasos:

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

Trabajar con componentes puros tiene una serie de ventajas. Para empezar un componente puro es muy fácil de probar unitariamente. Basta con renderizarlo con un conjunto de propiedades conocidas y comprobar que el resultado cumple con lo esperado. Para probar los callbacks bastaría con comprobar que se ejecutan cuando el usuario interactua con el componente de una forma determinada.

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

Es importante recordar que en muchas ocasiones no es complicado realizar los tests desde el componente contenedor y si se da el caso, es preferible hacerlo desde ahí porque los tests deben de parecerse tanto como sea posible al código de producción y esto implica evitar en la medida de lo posible el uso de test doubles.

En este caso particular el único reto es conocer el estado inicial, pero podemos inyectar un stub en el método `Math.random` para que siempre devuelva el mismo valor y así poder predecir el valor inicial del contador en el entorno del test. Sabiendo esto, podemos probar el componente contenedor de la siguiente forma:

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

De nuevo y como en casi todo cuando hablamos de ingeniería, no se debe aplicar ciegamente y transformar absolutamente todos nuestros componentes en compontentes puros con un container. Incluso [Dan Avramov reniega parcialmente](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0 de esta práctica] por considerar que la gente la aplica de forma dogmática y sin sentido.
