# Arquitecturas recursivas.

Las buenas prácticas de programación siempre me han fascinado. Desde la universidad y en mis primeros trabajos he visto como diferentes programadores utilizan la falta de tiempo y la presión como excusa para escribir un software de muy dudosa calidad mientras que la mala calidad del software va a su vez ralentizando a los programadores creando un círculo vicioso del que es difícil escapar.

Con todo, creo que hoy en día ningún buen programador va a discutir la importancia de tener tests automáticos y con más o menos acierto la mayoría de ellos escriben tests unitarios.

Sin embargo, después de trabajar en diferentes empresas y proyectos me he fijado que de por lo general nadie da unas directivas buenas de donde tiene que ir cada cosa, cómo se organizan las carpetas, cómo debe fluir la dependencia, cómo debe fluir el estado.

La mayoría de intentos eran bastante tímidos, y por desgracia muchos de ellos eran "seniors" repitiendo como loros chorradas sobre Redux y Sagas o sobre usar RXJS que acaban creando problemas más grandes de los que intentaban solucionar.

La realidad es que ninguna de las documentaciones de los framworks más utilizados a día de hoy se meten en este tema en profundidad, por lo que si quieres ir más alla en arquitecturas de frontend tienes que hacer un trabajo bastante consciente y bucear entre diferentes blogs y libros.

En los últimos cinco años he hecho bastante investigación intentando contestar a diferentes preguntas y buscando la mejor alternativa para cada cosa y como resultado he llegado a lo que denomino `arquitecturas de frontend recursivas`.

Estas arquitecturas no son algo teórico y funcionan en producción en varios proyectos donde el feedback de mi equipo al respecto ha sido por lo general bastante bueno.

A raíz de este feedback, me decidí a intentar escribir un documento donde se especifiquen sus características generales que acabó por convertirse en el texto que estas leyendo ahora mismo.

## Introducción y principios

Las arquitecturas recursivas están basadas en un principio muy simple, la sencillez.

Las arquitecturas recursivas tienen este nombre porque organizan los proyectos de una forma que se repite una y otra vez de forma recursiva en cada una de las carpetas correspondientes a las páginas de la aplicación. De esta forma los programadores sólo tienen que recordar una serie de sencillas normas.

Estas normas permiten un bajo acoplamiento, una alta cohesión, una mayor testabilidad y facilitan notablemente el onboarding de los desarrolladores.

## Organización de carpetas

Uno de los primeros pasos a la hora de empezar un nuevo proyecto debería ser definir una estructura de carpetas y acordar qué clase de contenido irá en cada una de ellas.

Las aplicaciones recursivas tienen las siguientes carpetas y archivos

```
├── app.component.tsx
├── client
├── components
├── constants
├── context
├── dummies
├── global.d.ts
├── hooks
├── index.tsx
├── pages
├── polyfills
├── providers
├── queries
├── repositories
├── services
├── types
├── utils
```

### Modelo de dominio: Interfaces y tipos

Los tipos son los elementos básicos de nuestra aplicación. Como se ha comentado personalmente no me gusta trabajar con clases y prefiero utilizar objetos tipados para representar las entidades de dominio.

Por lo general tengo todos los tipos dentro de esta carpeta de forma plana, o en algunas ocasiones agrupados en subcarpetas.

```ts
export interface IUser {
  name: string;
  birthYear: number;
}
```

### Client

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

## Tipos de archivos (TODO: colocar esto bien)

- dummy
  - name.response.tsx
  - dummy_name.ts
- name.element.tsx
- name.pure.tsx
- name.component.tsx
- name.view.tsx
- name.page.tsx
- name.service.tsx
- name.repository.tsx
- name.hook.tsx
- name.router.tsx
- name.d.ts

Me resulta curioso y gratificante ver que otros proyectos de nombre como Next.js y Remix han llegado a conclusiones parecidas en cuanto a la organización de carpetas.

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

## Páginas

Some text here

## Gestión de estado

Some text here

### El estado es el enemigo

Some text here

### La URL como fuente de la verdad

Some text here

## _One way data flow_ + _Floating state_

Some text here

## Autenticación

Some text here

## _Auth0_

Some text here

## _Firebase_

Some text here

## _Oauth_

Some text here

## Enrutado

Some text here

## Formularios

Some text here

## _Modals_ y _tooltips_

Some text here

```

```

```

```
