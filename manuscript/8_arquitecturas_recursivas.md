# Recursive Architectures

I have always been interested in good programming practices. From my university days to my most recent jobs, I have observed how some programmers use the lack of time and pressure as justification for developing software of questionable quality. Unfortunately, this low software quality often slows programmers down, causing even more delays and pressure. This creates a vicious cycle that is hard to break out of.

Of all the good practices, I have focused in recent years on automated testing and software architecture. I believe that, today, no good programmer questions the importance of having automated tests, and most, with greater or lesser success, write unit tests. However, after working at different companies and projects, I have noticed that software architecture is often relegated to the background, and clear guidelines on how to structure folders, manage dependencies, or handle state are rarely provided. Most attempts in this regard are, at best, timid efforts from "seniors" who blindly repeat *buzzwords* like Redux, Sagas, RXJS, or whatever technology is trendy, which ends up creating more complex problems than the ones they were trying to solve.

To make matters worse, the reality is that the documentation of the most popular frameworks today does not go deep into these aspects. Therefore, if you want to dive deeper into frontend architecture concepts or even testing, it is essential to make an extra effort and explore a variety of blogs and books on your own.

Over the past few years, I have researched frontend architectures extensively, seeking to answer different questions and find optimal solutions to the problems that arose. As a result of this effort, I have developed what I call "recursive frontend architectures." These architectures are not merely theoretical; they have proven their effectiveness in all the real projects where they have been implemented, also receiving positive feedback from those who were involved.

Thanks to this feedback, I began writing a document detailing the general characteristics of these architectures, making it easier for any developer joining the team to understand and apply them quickly. Over time, this document has evolved and has become the text you are reading right now.

Everything you have read in this book up to this point is a kind of "prologue" whose goal is to provide an introduction to the foundations and principles that led to the *recursive architectures* detailed in this chapter.

## Introduction and Principles

Recursive architectures are based on a single principle: **simplicity**.

Recursive architectures have this name because they organize projects in a way that repeats itself over and over recursively in each of the folders corresponding to the application's pages. This way, programmers only need to remember a set of simple rules. These rules enable low coupling, high cohesion, greater testability, and significantly ease the *onboarding* of developers.

Recursive architectures are based on clean architectures, and like them, dependencies are organized so that they always flow from the outermost layers to the innermost ones.

![Dependency flow](resources/img/8/dependencia_ar.png)

At the core of the architecture, we have the entities or domain objects. These objects represent the business concepts of our application and must not have any kind of external dependency. For example, if we are developing a hotel booking management application, we could have a `Booking` entity representing a reservation, or `Hotel` and `Customer` entities representing a hotel and a customer respectively.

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

Immediately after, we have the business logic represented through services. Services are groupings of pure functions, easy to test, that only depend on domain objects and business constants. For example, we could have a `cancelBooking` service that receives a booking and cancels it.

```ts
function cancelBooking(booking: Booking): Booking {
  return { ...booking, status: "cancelled" };
}
```

Next, we have the outermost layer, which we can call "frameworks & drivers," where the "details" are found. The web is a detail, persistence is a detail, the framework used on the frontend is a detail.

These details, in turn, are organized into internal sub-layers where the dependency also flows from the outermost layers to the innermost ones.

First, we have the `views`. Components written in whichever framework we choose that are solely responsible for rendering the UI. Views have no business logic whatsoever and obtain all the data they need through controllers.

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

Controllers are the layer responsible for providing the view with the data and functions it needs to operate. To manage asynchrony, controllers rely on queries and mutations.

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

Queries and mutations are functions responsible for performing asynchronous tasks, generally to interact with the server. They are based on the [command-query separation pattern](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation) according to which a function can be one of two types:

- A query function that returns a value and has no side effects.
- A command function that does not return a value and has side effects.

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

Next, we have the so-called `repositories`. Repositories are functions that allow us to perform CRUD operations on a data source. For example, we could have a `bookingsRepository` that allows us to create, read, update, and delete bookings.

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

## Recursive Component Structure

Sometimes, a view will be composed of other components. For example, we could have a `BookingList` component that renders a list of bookings.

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

In turn, the `BookingItem` component could be composed of the `BookerData`, `BookingDates`, and `BookingActions` components, each in turn made up of more components. Additionally, a component may have a controller and unit tests, so the `booking-list` folder would have the following file structure:

```
├── booking-list.controller.ts
├── booking-list.spec.tsx
├── booking-list.view.tsx
```

The golden rule of recursive architectures is that **components can only reference components that are inside their `components` folder or the application's global components.** In this case, since `BookingListView` has a `BookingItem` component, this component must be inside the `components` folder of `BookingListView`.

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

In turn, `BookingItem` has 3 child components `BookerData`, `BookingDates`, and `BookingActions`, so these components must be inside the `components` folder of `BookingItem`.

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

This rule is repeated recursively in each of the application's components, and although it may seem restrictive or verbose, it has a series of important advantages.

First, it provides a straightforward way to structure the application's components so that any developer can understand an entire application in minutes, regardless of its size.

Second, with such a clear folder structure, it is very easy to find the component we are looking for given a view.

Finally, and most importantly, dependencies always flow from parents to children but never between "sibling" components. This is achieved by prohibiting relative imports going upward `import foo from '../..'`.

Thanks to this, we know which components can be affected by which changes. In the previous example, changes to `BookingItem` can affect `BookingListView`. Similarly, changes inside `booker-data` could affect `booking-item` or `booking-list`, but under no circumstances can changes in `booking-item` affect `booking-dates` or `booking-actions` if this dependency management is followed correctly.

## Strict Import Rules

Throughout my experience working with different teams, I have witnessed how projects with seemingly well-organized folder structures ended up becoming a labyrinth of dependencies. The problem was not the structure itself, but the lack of clear rules about which components could import from where. Without these rules, developers ended up creating circular dependencies, importing components from "sibling" folders, or worse, navigating several levels upward with imports like `../../../components/something`.

Recursive architectures solve this problem through a set of strict and simple rules that, if followed correctly, guarantee a unidirectional and predictable dependency flow.

### Allowed and Prohibited Imports

Each component in our application can only import from three places:

| Import Type | Allowed | Reason |
|-------------|---------|--------|
| Own controller (`./component-name.controller.ts`) | Yes | The controller belongs to the component and contains its logic |
| Child components (`./components/child-component/`) | Yes | Dependencies flow from parents to children |
| Global components (`@/components`) | Yes | These are shared components designed for general use |
| Parent component (`../parent-component`) | No | Would create bidirectional dependencies |
| Sibling component (`../sibling-component`) | No | Siblings must be decoupled from each other |
| Any use of `../../` or higher | No | Navigating upward breaks encapsulation |

Let's see a concrete example of what we should **NOT** do:

```tsx
// INCORRECT
// In: booking-list/components/booking-item/booking-item.view.tsx

// Attempting to import a sibling component
import BookingCard from '../booking-card/booking-card.view';

// Attempting to import from the parent component
import { useBookingListController } from '../../booking-list.controller';

// Excessive upward navigation
import SomeUtil from '../../../../utils/some-util';
```

And this is how we **SHOULD** structure our imports:

```tsx
// CORRECT
// In: booking-list/components/booking-item/booking-item.view.tsx

// Import of own controller
import { useBookingItemController } from './booking-item.controller';

// Import of a child component
import BookerData from './components/booker-data/booker-data.view';

// Import of a global component
import Button from '@/components/button/button.view';
```

### Benefits of Isolation

This restriction may seem severe at first, especially for developers accustomed to freely importing from anywhere in the project. However, the benefits are significant:

**1. Predictable Impact Scope**

When you need to modify a component, you know exactly which other components can be affected: only its ancestors in the component tree. In our previous example:

```
booking-list/
├── booking-list.view.tsx           ← Can be affected
└── components/
    └── booking-item/
        ├── booking-item.view.tsx   ← The component we are modifying
        └── components/
            ├── booker-data/        ← Can be affected
            ├── booking-dates/      ← Will NOT be affected (sibling of booker-data)
            └── booking-actions/    ← Will NOT be affected (sibling of booker-data)
```

If we modify `booking-item`, we know it can affect `booking-list` (its parent) but never `booking-dates` or `booking-actions` (its children). Similarly, if we modify `booker-data`, it can affect `booking-item` and `booking-list`, but never its siblings `booking-dates` or `booking-actions`.

**2. Simpler Testing**

With unidirectional dependencies, testing a component is much more straightforward. You only need to mock its child components and its services; you will never encounter circular dependencies that complicate your tests.

**3. Prevention of Circular Dependencies**

Circular dependencies are one of the most common and hardest-to-debug problems in large applications. With these rules, it is impossible to create a circular dependency between components, since information always flows in a single direction.

**4. Safe Refactoring**

When you need to extract a component to a global folder or move it to another part of the tree, the clear import rules make the impact obvious and easy to trace.

### Automatic Enforcement with ESLint

Of course, relying solely on developers remembering these rules is not enough. We can configure ESLint to automatically validate compliance:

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
            message: 'Upward relative imports are prohibited. You can only import from: 1) Your own controller, 2) Child components in ./components/, 3) Global components with @/components'
          }
        ]
      }
    ]
  }
};
```

This ESLint configuration will detect any import that uses `../` and display an error with a clear message explaining the rules. If a developer attempts a prohibited import, their editor will immediately show the error, and the CI/CD pipeline will reject the commit.

In projects where I have implemented this configuration, the amount of time spent resolving circular dependency issues or understanding the impact of changes has decreased dramatically. The small initial cost of learning these rules is more than offset by the long-term clarity and maintainability.

### Global Components

A question that may arise at this point is: What happens if a component, for example a button, is used in multiple parts of the application? Should it be duplicated in each of the folders of the components that use it?

The answer is no. In these cases, global components are placed in a `components` folder at the root of the application where all global application components are stored. Typically, these components will be view components, with almost no business logic, stateless, and of course without server requests.

*Example: A "Tip" component that renders a blue text box with helpful tips for the user:*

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

## Folder Organization

In addition to the `components` folder, there are a series of top-level folders where the different types of files used in the application are stored, which will generally be the following:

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

- `client`: This folder stores the client used to communicate with the server. If a REST API is used, `axios` or `fetch` will be employed, and if graphQL is used, `apollo-client` or `relay` will be employed.
- `components`: This folder stores all global application components such as a `Button` or a `Text`
- `constants`: This folder stores all of the application's business constants. For example, if we are developing a hotel booking management application, we could have a constant `MIN_REQUIRED_PASSWORD_LENGTH` indicating the minimum length of a password.
- `queries`: This folder stores all queries and mutations used in the application.
- `repositories`: This folder stores all repositories used in the application.
- `services`: This folder stores all services used in the application.
- `types`: This folder stores all types used in the application.
- `pages`: This folder stores all pages of the application.

### Pages

There is a special type of component called `pages`. The peculiarity of these components is that **they are associated with a route in our application**. For example, if we navigate to www.example.com/bookings, the `BookingsPage` component should be rendered.

Let's remember that React was born as a UI library for generating components declaratively. React is not a framework, and as such, it does not have a standard way to define routes. In most SPA projects, [React router](https://reactrouter.com/) is used, and I believe [Tanstack router](https://tanstack.com/router) will have a lot to say in the future. Ultimately, the function of both libraries is to map a browser route (URL) to a special component that we will call a "page."

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router-dom";

/**
 * The router is responsible for associating a route (path) with a React component (element).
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

Personally, I like to refer to these components associated with a route as pages. These pages can in turn have child components associated with a URL that we will also call `pages`.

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

This rule, also recursive, allows us to keep the different domains of our application separate. The `bookings` folder will be completely decoupled from the `profile` folder, and it will be trivial for any developer to find the component they are looking for given a URL.

This system is gaining ground in web application development, and the two major application frameworks, Next.js and Remix, already base their structure on this approach.

In fact, [Remix.run](remix.run) promotes this feature on its landing page, and although it focuses on the advantages it offers from a performance and SEO perspective, it is also very interesting from a software development point of view.

![Route 1](resources/img/8/remix_0.png)
![Route 2](resources/img/8/remix_1.png)
![Route 3](resources/img/8/remix_2.png)
![Route 4](resources/img/8/remix_3.png)

Next.js, for its part, in version 13, suggests using what they call *the app directory* where each folder corresponds to a URL segment and these folders can in turn contain other folders representing other segments. This establishes an analogous system, with the difference that in Next.js the relationship between routes and components is implicit and inferred from a naming and folder structure convention, while in React Router this relationship is explicitly defined in the code.

Knowing this, and although it is not necessary, I believe it is highly recommended that SPAs written with different technologies follow a structure similar to the one established by Next.js, which can be summarized as follows:

1. Have a `pages` folder in the project's `src` directory.
2. Inside this folder, create a folder for each route of the application.
3. In the case of nested routes, create a pages folder for each nested route and repeat recursively.

---

## File Types in Detail

Below we detail the types of files used in recursive architectures and the different rules and recommendations that apply to each of them.

### Core

These files correspond to the inner core of clean architectures, where the entities, use cases, and business constants are found.

#### Entities: Interfaces and Types

As discussed throughout this text, JavaScript, and therefore TypeScript, are languages that support both object-oriented and functional programming. For many programmers, especially those with experience in languages like Java, objects are the natural way to represent domain entities. I myself followed this approach when programming in JavaScript, but thanks to types, I believe it makes more sense to use strongly typed POJOs to represent domain entities.

This has quite a few advantages. To begin with, we separate the data (entities) from the operations that can be performed on them. Additionally, we can benefit from functional features like immutability and the ease of writing automated tests. Last but not least, this approach eliminates much of the verbosity generated by using classes.

```ts
// Object-oriented approach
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
// "Functional" approach
export interface IUser {
  name: string;
  birthYear: number;
}

const user1 = { name: "alice", birthYear: 1990 };
const user2 = { name: "bob", birthYear: 1995 };
```

#### Constants

This folder contains all business constants used in the application. It is important not to confuse these business constants with constant variables defined using the `const` keyword.

Constants are simply variables that do not change value, while business constants are specific values that have some kind of meaning in our app and are typically identified because they are written in uppercase and separated by underscores.

```ts
// Business constant.
import { MIN_REQUIRED_PASSWORD_LENGTH } from "constants/passwords";

function checkPasswordLength(value: string): boolean {
  // Regular constant.
  const length = value.length; 
  return length >= MIN_REQUIRED_PASSWORD_LENGTH;
}
```

#### Business Rules: Services

Services contain all of the application's business logic. Services are files that export pure functions that only depend on business objects, but never on the framework or the view (dependency rule).

If a function grows too large, it can be decomposed into smaller private functions within the same file or moved to a new service that groups related functionality. Furthermore, since they are pure functions, they will be very easy to test with unit tests.

Services should have a meaningful name that represents their domain, always trying to follow the principles of low coupling and high cohesion. For example, we could have a `passwordService` that handles everything related to passwords.

```ts
// password.service.ts

import { MIN_REQUIRED_PASSWORD_LENGTH } from "constants/passwords";

/**
 * Pure function, easy to test and understand
 */
function checkPasswordLength(value: string): boolean {
  const length = value.length;
  return length >= MIN_REQUIRED_PASSWORD_LENGTH;
}

// We export a single object with all public functions of the service
export default {
  checkPasswordLength,
};
```

> Note: Personally, I like services to export a default object with the service name and that this object contains a set of functions. Although this may have some disadvantages (tree shaking), I consider that the code improves its readability if functions are grouped within a namespace. This default export has two important advantages: On one hand, to use the functions you have to specify which service they belong to. Imagine we had two `checkLength` functions in two different services; if we don't specify which service each one belongs to, we won't know which one is being used.

```ts
// First, we would have a name collision that would need to be resolved
import { checkLength } from "password.service";
import { checkLength } from "user.service";

// ... imagine a relatively large file

// When reaching this line, it's harder to know which one is being used.
checkLength("123456");
```

This problem gets worse as the application grows and becomes more apparent with common function names like `get`, `check`, etc. Now let's compare it with the same file, where services are imported with a namespace:

```ts
import passwordService from "password.service";
import userService from "user.service";

// ... imagine a relatively large file

// When reaching this line, you know perfectly well that the checkLength function from passwordService is being used
passwordService.checkLength("123456");
```

The other great advantage of services is that they are pure functions, easy to test, understand, and decompose into smaller functions.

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

Lastly, the great advantage of having a default export is that **services are very easy to replace with test doubles**. For example, if we want to test a function that uses the password service, we can make it always return `true` and thus test the function without having to worry about the service's logic:

```ts
import passwordService from "password.service";

test("some test that uses passwordService", () => {
  // The function will always return true
  spyOn(passwordService, "checkPasswordLength")
    .mockReturnValue(true);

  // ... the rest of the test
});
```

This is a relatively simple example, but there are cases where services are more complex and it can be very useful to replace them with test doubles. In any case, as explained in the [frontend-testing](wwww.frontend-testing.org) book, test doubles should not be overused.

#### Services with Side Effects

Although we have talked extensively about pure functions and stateless services, the reality of frontend development forces us to be pragmatic. Real web applications need to interact with browser APIs like `localStorage`, `sessionStorage`, `cookies`, or even `IndexedDB`. These interactions involve side effects, and yet they are still business logic that must be organized and accessible from across the application.

A particularly common case is authentication management. We need to store the authentication token in some persistent location in the browser, verify whether a user is authenticated, and clear that information when they log out. All of these are operations with side effects, but they clearly belong to our business domain, not to the HTTP communication layer.

Let's see how we can implement an authentication service while maintaining clean architecture principles:

```typescript
// services/auth.service.ts

const TOKEN_STORAGE_KEY = 'auth_token';

/**
 * Gets the stored authentication token
 * @returns The token or null if it doesn't exist
 */
function getToken(): string | null {
  return localStorage.getItem(TOKEN_STORAGE_KEY);
}

/**
 * Stores the authentication token
 * @param token - The JWT token to store
 */
function setToken(token: string): void {
  localStorage.setItem(TOKEN_STORAGE_KEY, token);
}

/**
 * Removes the authentication token
 */
function clearToken(): void {
  localStorage.removeItem(TOKEN_STORAGE_KEY);
}

/**
 * Checks if an authentication token exists
 * @returns true if the user is authenticated
 */
function isAuthenticated(): boolean {
  return getToken() !== null;
}

/**
 * Decodes the JWT token to extract user information
 * (Pure function with no side effects)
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

Notice how this service mixes functions with side effects (`getToken`, `setToken`, `clearToken`) with pure functions (`decodeToken`, `isAuthenticated`). They are all still simple, testable, and well-defined functions.

**Separation of Responsibilities: Auth Service vs HTTP Client**

A common mistake I have seen in many projects is placing authentication logic inside the HTTP client. For example:

```typescript
// INCORRECT - Business logic in the HTTP client
import axios from 'axios';

export const client = axios.create({ baseURL: BASE_URL });

// These functions should NOT be here
export function login(token: string) {
  localStorage.setItem('token', token); // <- Business logic in the wrong layer
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

export function logout() {
  localStorage.removeItem('token'); // <- Business logic in the wrong layer
  delete client.defaults.headers.common["Authorization"];
}
```

The problem with this approach is that we are mixing two different responsibilities: token management (business logic) and HTTP header configuration (transport implementation detail). This violates the layer separation principle of clean architectures.

The correct way is to clearly separate these responsibilities:

```typescript
// client/index.ts
import axios from 'axios';
import { BASE_URL } from '@/constants/api';
import authService from '@/services/auth.service';

// Create the client
export const client = axios.create({ baseURL: BASE_URL });

/**
 * Configures the authorization header with the provided token
 */
function setAuthHeader(token: string): void {
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

/**
 * Removes the authorization header
 */
function clearAuthHeader(): void {
  delete client.defaults.headers.common["Authorization"];
}

/**
 * Initializes the client with the stored token if it exists
 * This function is executed when the application loads
 */
function initializeAuth(): void {
  const token = authService.getToken();
  if (token) {
    setAuthHeader(token);
  }
}

// Initialize authentication when the module loads
initializeAuth();

/**
 * Utility function that combines saving the token and configuring the header
 * This is the function typically used after a successful login
 */
export function setAuthToken(token: string): void {
  authService.setToken(token);  // <- Saves to localStorage (business logic)
  setAuthHeader(token);           // <- Configures HTTP client (transport detail)
}

/**
 * Utility function that combines clearing the token and the header
 * This is the function typically used when logging out
 */
export function clearAuthToken(): void {
  authService.clearToken();  // <- Removes from localStorage (business logic)
  clearAuthHeader();          // <- Clears HTTP client (transport detail)
}
```

With this structure, the business logic (token management) remains in the authentication service, and the HTTP client only handles configuring the necessary headers for requests. If tomorrow we decide to change from `localStorage` to `sessionStorage`, or from `axios` to `fetch`, the change is perfectly isolated.

From a component or controller, we would use these functions like this:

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
      // Save the token and configure the client
      setAuthToken(response.token);
      // Now we can navigate to the dashboard
      navigate('/dashboard');
    } catch (error) {
      // Handle error
    }
  }

  function handleLogout() {
    clearAuthToken();
    navigate('/login');
  }

  // Check if the user is authenticated
  const isAuthenticated = authService.isAuthenticated();

  return {
    handleLogin,
    handleLogout,
    isAuthenticated,
  };
}
```

**Testing Services with Side Effects**

An advantage of encapsulating side effects in well-defined services is that they become very easy to test. We can use `localStorage` mocks or verify that functions are called correctly:

```typescript
// auth.service.spec.ts
import authService from './auth.service';

describe('authService', () => {
  beforeEach(() => {
    // Clear localStorage before each test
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

Services with side effects are a practical necessity in frontend development. The important thing is to keep them well organized, clearly documented, and separated from other implementation details. This way, even though they are not pure functions in the strict sense, they follow the principles of clean architectures and are easy to maintain and test.

### Application

In these files, we find all the *implementation details* necessary for the correct functioning of the application, such as persistence, server communication, and the user interface.

The dependency rule also applies in this section, so that the views and the framework are in the outermost layer, and data access layers, like repositories, are in the innermost layer, completely agnostic of the framework and view implementation details, thanks to controllers acting as an intermediate layer.

#### Client

The client is the object responsible for communicating with the server. Since we will frequently need to perform some type of authentication, such as adding headers to requests, the client will be one of the few objects that will have state in our application.

Tools like `axios` allow creating a single instance of a client object and allow adding interceptors that execute before each request to, for example, add authentication headers.

```ts
import axios from "axios";
import { BASE_URL } from "constants/api";

// We export the "client" singleton so it can be used from the rest of the application.

export const client = axios.create({ baseURL: BASE_URL });

// We export two functions so the client state can be managed

export function login(token: string) {
  client.defaults.headers.common["Authorization"] = `Bearer ${token}`;
}

export function logout(token: string) {
  client.defaults.headers.common["Authorization"] = undefined;
}
```

Sometimes we may have a client that uses technologies like `graphQL`.

```ts
import { ApolloClient, InMemoryCache } from "@apollo/client";

// We export a single client object that can be used from the rest of the application
export const client = new ApolloClient({
  // Exaple url
  uri: "www.example.com/graphql",
  cache: new InMemoryCache(),
});
```

In both cases, the client acts as a layer that allows us to abstract away the concrete implementation of server communication.

#### Repositories

Repositories are a set of services responsible for performing operations on a data source. For example, we could have a `bookingsRepository` that allows us to create, read, update, and delete bookings.

Repositories only know about the client within the application layer and about business objects and services within the core. Repositories are abstractions that allow us to decouple the rest of the application from persistence implementation details. They can also act as adapters, transforming the external objects returned by the server into business objects known by the application.

```ts
// bookings.repository.ts
import client from "client";
import { EP_BOOKINGS } from "constants/endpoints";
import IBooking from "types/IBooking";

/**
 * Function that retrieves a list of bookings.
 * Returns a promise that resolves with an array of bookings.
 * It also transforms the object returned by the server (raw) into a business object (IBooking).
 * Note that init becomes start and finish_date becomes end.
 */
async function list(): Promise<Array<IBooking>> {
  return client.get(EP_BOOKINGS)
    .then(res => res.data)
    .then(raw => raw.bookings.map(booking => ({...boking, start: new Date(booking.init), end: new Date(booking.finish_date)});
}

/**
 * The repository also allows performing operations such as cancelling a booking.
 */
async function cancelBooking(id: string): Promise<IBooking> {
  return client
    .post(`${EP_BOOKINGS}/${id}/cancellation`)
    .then((res) => res.data);
}
```

#### Queries and Mutations

As we have seen previously, many of the functionalities exposed in repositories are asynchronous. For example, when we want to get a list of bookings, we have to make a request to the server and wait for it to return the data. Many programmers ignore this asynchrony, and their applications do not work correctly when the internet connection is slow or when the server takes time to respond.

These asynchronous operations can be classified into two main groups: operations that request data from the server and operations that cause modifications to server data. Furthermore, these operations can be in three different states:

- **Loading**: The operation is in progress and has not yet resolved.
- **Success**: The operation has resolved successfully.
- **Error**: The operation has failed.

Correctly handling all these states can require a great deal of effort and it is very easy to make mistakes. Fortunately, libraries like [tanstack-query](https://tanstack.com/query/latest/) allow us to easily manage asynchrony and the different states of operations. The purpose of this book is not to explain in depth how tanstack-query works, so I recommend the reader to read the library's official documentation and understand its advantages and use cases.

For our purposes, it suffices to say that queries and mutations are functions that allow performing asynchronous tasks easily, automatically handling the different states of the operation. Additionally, tanstack-query allows us to define a caching system that lets us reload or invalidate data as needed.

For example, if we have a query to list bookings `useListBookings` and a mutation to create a booking `useCreateBooking`, it may be interesting that each time a new booking is created, the list of bookings we already had is invalidated and refreshed.

```tsx
// booking.queries.ts
import { useQuery, useMutation } from "@tanstack/react-query";
import bookingsRepository from "@/repositories/bookings.repository";

/**
 * Query that retrieves a list of bookings
 */
export function useListBookings() {
  return useQuery({
    queryKey: ["bookings", 'list']
    queryFn: bookingsRepository.list,
  });
}

/**
 * Mutation to create a booking.
 * When it executes successfully, the booking list is invalidated
 * so it will always be up to date.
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

#### Controllers

A controller is the piece that connects the view with the rest of the code, specifically the queries, mutations, and services. In both React and Vue, controllers can be implemented through what are known as `hooks`. Personally, I like to associate a `hook` with each view that exposes all the variables and functions it requires.

Controllers will have private helper functions intended to perform tasks such as data validation or error handling. Additionally, they rely on queries and mutations to carry out the asynchronous tasks mentioned earlier.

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

In this example, we observe a React component that presents an `input` for entering the password and an error message that is displayed when the password is too short. In the component, we notice that a large part of the code focuses on the view (HTML). The behavior defined by `handleChange`, as well as the variables `password` and `passwordError`, are provided by the `useChangePasswordComponent` hook.

This way of structuring the code allows decoupling the view from any kind of logic, achieving a clean architecture that has the view in the outermost layer and connects to the rest of the application through controllers. The controller, for its part, would look like this:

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

We see that the controller has no knowledge of what happens in the view and simply maintains a reactive variable `password` and provides a `handleChange` function that the view can use to update the value of `password`. It is important to mention that `passwordError` is not stored in state but is dynamically derived from the state of `password` using the password service.

#### Views and Components

Finally, in the outermost layer of the architecture, we find the views. Views are components whose main function is to render the UI. In the case of React, views are functional components that receive the data and functions they need through their properties.

Ideally, the view should not have any kind of logic, and this should be encapsulated in the controllers. However, in practice, views will have what is known as `view logic`, which will generally be limited to showing or hiding elements based on certain data or iterating over a list of elements to render them.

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

In this example, we see a `CalendarEvents` component that uses the controller to obtain a list of events `events` and a variable `isLoading` that determines whether data is being loaded.

In this case, the view has very simple logic that consists of showing a loader while data is being loaded and a list of events when the data has loaded. When dealing with more complex logic, it is recommended to extract the view logic to keep it as simple as possible.

##### Stateful Components

One of the fundamental goals of software architecture is to define how state management is organized. This topic will be explained in detail in its corresponding section. For now, it suffices to say that we can distinguish two types of components: stateful components and "pure" components. Broadly speaking, we can say that pure components are those whose resulting UI depends exclusively on their properties.

```tsx
function Greet(props: PropsWithChildren<{ name: string }>) {
  return <div>Hello {props.name}</div>;
}
```

This component has deterministic behavior that depends exclusively on the value of `name`:

```tsx
<Greet nombre="alice" /> // => <div>Hello alice</div>
<Greet nombre="bob" /> // => <div>Hello bob</div>
```

On the other hand, we could create a `Counter` component that has internal state that increments each time a button is clicked:

```tsx
function Counter() {
  // To make it more complex, it initializes with a random value between 0 and 100
  const [count, setCount] = useState(Math.floor(Math.random() * 100));

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <span>{count}</span>
    </div>
  );
}
```

When rendering the Counter, it is impossible to know the value the counter will have:

```tsx
<Counter /> // => <div><button>Increment</button><span>???</span></div>
```

This example may seem trivial, but the problem is that we are establishing a hidden relationship between the state and the resulting UI. Imagine the chaos that could result from finding an error caused by incorrect state in an application with a tree of more than 1000 components, all interacting with each other.

It is not inherently bad for components to have state, but it is essential to follow certain rules so that dependencies are as explicit and clear as possible. The general rule suggests:

**Keep state as close as possible to the UI that uses it. If two components share the same state, move it to the first common parent component and inject it through attributes.**

##### Pure Components

Any stateful component can be transformed into a functional (pure) component easily by following these steps:

1. Identify the state used in the component.
2. Identify the methods that modify the state.
3. Create a pure component that receives the state and methods as attributes.
4. Create a container component that handles state management and communicates it to the pure component.

```tsx
/**
 * Container component whose function is to manage state.
 */
function CounterContainer() {
  const [count, setCount] = useState(Math.floor(Math.random() * 100));
  return (
    <Counter count={count} increment={() => setCount(count + 1)} />
  );
}

/**
 * Pure component that receives state and methods as attributes.
 * It has no internal state and its result depends exclusively on its properties.
 * It emits events that the container component can use to modify the state.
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

Working with pure components offers several advantages. To begin with, a pure component is very easy to unit test. Simply render it with a known set of properties and verify that the result is as expected. To test _callbacks_, just make sure they execute when the user interacts with the component in a specific way.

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

It is important to remember that, in many cases, it is not difficult to run the tests from the container component. If that is the case, it is preferable to do it from there. This is because tests should resemble production code as closely as possible, which means minimizing the use of test doubles.

In this specific scenario, the main challenge lies in knowing the initial state. However, we can inject a _stub_ into the `Math.random` method so that it always returns the same value. This way, we can predict the counter's initial value within the test environment. Knowing this, we can test the container component as follows:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test('Counter should render "123" when count is 123', async () => {
  // We inject a stub into Math.random so it always returns the same value 0.123
  jest.spyOn(Math, "random").mockReturnValue(0.123);
  render(<CounterContainer />);
  // We verify that the counter has been initialized correctly
  expect(screen.getByText("123")).toBeVisible();
  // We increment the counter
  await userEvent.click(screen.getByText("Increment"));
  // We verify that the counter has been incremented correctly
  expect(screen.getByText("124")).toBeVisible();
});
```

Again, and as happens in many aspects of engineering, one should not apply a rule blindly and convert all our components into pure components with a container. Even [Dan Abramov partially renounces this practice](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) because he considers that people apply it dogmatically and without purpose.

## Routing and Navigation

One of the aspects that most confuses developers joining a project is how routes are organized. In small applications, this may not be a problem, but in projects with dozens or even hundreds of pages, the lack of a clear structure for managing routing can become a nightmare.

I have worked on projects where all routes were defined in a single giant file of 500+ lines, mixing public, private, nested routes, and redirects without any kind of organization. Finding which component rendered for a specific URL required a detective search that could take several minutes.

Recursive architectures solve this by applying the same recursive organization principles we have seen with components. Each page knows its own routes and those of its children, but not those of its siblings or parents.

### Route and File Structure

As we mentioned in the pages section, each route of our application corresponds to a page, and each page lives in its own folder following the recursive structure. To make this even clearer and more maintainable, we adopt a convention: **each page has its own route file** with the `.route.tsx` suffix.

```
pages/
├── login-page/
│   ├── login-page.route.tsx    # Route configuration
│   ├── login-page.view.tsx     # Page component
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

Each `.route.tsx` file exports a `RouteObject` (from React Router) that contains all the necessary configuration for that route: the path, the component to render, loaders for data fetching, and child routes if any.

Let's see a complete example of a login route:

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
    // Pre-load the translations for this page
    return i18next.loadNamespaces([NS_LOGIN]).then(() => null);
  },
};
```

This approach has several advantages:

1. **Colocation**: The route configuration is next to the component it renders
2. **Encapsulation**: Each page manages its own routing configuration
3. **Easy navigation**: If you are looking at a URL and want to find its code, simply search for the corresponding page
4. **Testing**: Each route can be tested independently

### Route Constants

To avoid typos and facilitate refactoring, all routes are defined as constants in a centralized file `constants/routes.ts`. These constants are built hierarchically:

```typescript
// constants/routes.ts

// Base routes
export const ROUTE_ROOT = "/";
export const ROUTE_LOGIN = "/login";
export const ROUTE_REGISTER = "/register";
export const ROUTE_DASHBOARD = "/d";

// Nested routes under dashboard, built from the base
export const ROUTE_DASHBOARD_CUSTOMERS = `${ROUTE_DASHBOARD}/customers`;
export const ROUTE_DASHBOARD_CUSTOMER_DETAILS = `${ROUTE_DASHBOARD}/customers/:id`;

// Routes with multiple levels of nesting
export const ROUTE_DASHBOARD_CUSTOMER_PHOTOS = `${ROUTE_DASHBOARD}/customers/:id/photos`;
export const ROUTE_DASHBOARD_CUSTOMER_METRICS = `${ROUTE_DASHBOARD}/customers/:id/metrics`;
```

This hierarchical structure has several benefits:

- **DRY (Don't Repeat Yourself)**: If you decide to change `/d` to `/dashboard`, you only modify `ROUTE_DASHBOARD` and all child routes update automatically
- **Autocompletion**: Your editor can suggest available routes
- **Type safety**: If a route doesn't exist, TypeScript will let you know
- **Safe refactoring**: You can rename routes with confidence using your IDE's refactoring tools

### Main Router Configuration

The main router (`router.tsx`) imports and assembles all routes exported by the pages:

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
    element: <Outlet />, // Allows rendering child routes
    children: [
      loginRoute,
      registerRoute,
      dashboardRoute,
      // ... other routes
    ],
    loader(args) {
      // Root route logic: redirect if we are at "/"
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

Notice how the main router file is extremely simple: it only imports and assembles. All the specific logic for each route is in its corresponding file.

### Protected Routes with Loaders

One of the most powerful patterns of React Router v6 are loaders. Loaders are functions that execute before rendering a route, and they can:

1. Load data needed for the page
2. Verify authentication
3. Pre-load resources (such as translations)
4. Redirect to another page if necessary

Let's see an example of a protected route that requires authentication:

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
    // ... other nested routes
  ],
  async loader() {
    // 1. Pre-load necessary translations
    await i18next.loadNamespaces([NS_DASHBOARD]);

    // 2. Verify authentication
    if (!authService.isAuthenticated()) {
      // If not authenticated, redirect to login
      return redirect(ROUTE_LOGIN);
    }

    // 3. All OK, allow access
    return null;
  },
};
```

This pattern is extremely powerful because:

- **Authentication is declarative**: You look at the route and immediately know it requires authentication
- **No flickering**: The component is never rendered if the user is not authenticated
- **Separates responsibilities**: Authentication logic does not contaminate the component

### Nested Routes

Nested routes are one of the most powerful features of recursive architectures applied to routing. They allow pages to have sub-pages, and these in turn have their own sub-pages, all recursively.

Imagine we have a customer detail page with several sub-pages: photos, metrics, and training plans. The structure would be:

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

And the route configuration would be:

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
    // Common loader for all sub-pages
    return i18next.loadNamespaces([NS_CUSTOMER_DETAILS]).then(() => null);
  },
};
```

The parent component (`CustomerDetailsPage`) must render an `<Outlet />` to display child routes:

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

      {/* Child routes will be rendered here */}
      <Outlet />
    </div>
  );
}
```

This recursive route structure maintains the same philosophy we have applied to components: each level is self-contained, dependencies flow from parents to children, and the code structure reflects the URL structure.

### Integration with Internationalization

As you may have noticed in the previous examples, we use route loaders to pre-load the translation namespaces needed for each page. This ensures that when a component is rendered, all its translations are already available, avoiding the common problem of seeing translation keys flickering on screen.

```typescript
loader() {
  return i18next.loadNamespaces([NS_LOGIN, NS_COMMON]).then(() => null);
}
```

This pattern creates a clear relationship between routes and translations: each route knows which translations it needs. If tomorrow you decide to split a large page into several smaller ones, you only need to update which namespaces each loader loads.

The routing system in recursive architectures is not just a way to map URLs to components; it is a natural extension of all the principles we have discussed: recursive structure, unidirectional dependencies, separation of responsibilities, and ease of maintenance. When a new developer joins the team and asks "where is the code for page X?", the answer is always predictable and straightforward.

## Internationalization (i18n)

Internationalization is often treated as an afterthought in many projects, something that gets added at the end when someone mentions "oh, by the way, this also needs to work in French." I have seen entire teams having to refactor complete applications because translations were implemented as patches upon patches, without a clear strategy.

What is frustrating about many i18n systems is not the technology itself (libraries like i18next are excellent), but the architectural decisions around how translations are organized, how they are loaded, and how they integrate with the rest of the application. Recursive architectures offer a clear and scalable solution to these problems.

### Translation Philosophy: Keys Are the English Text

One of the most important, and often most debated, decisions is how to name translation keys. Traditionally, many projects use abstract keys:

```json
{
  "user.profile.welcome.title": "Welcome back",
  "user.profile.welcome.subtitle": "Here's what happened today",
  "actions.save": "Save",
  "actions.cancel": "Cancel"
}
```

This approach has several problems:

1. **Constant mental mapping**: You have to look at the translation file to know what it actually says
2. **Orphaned keys**: It is difficult to know whether a key is being used or not
3. **Complicated fallback**: If a translation is missing, you see the abstract key on screen
4. **Not self-documenting**: The code does not explain itself

After trying various approaches, in recursive architectures we adopt a different convention: **translation keys are the English text**. Yes, exactly what you read:

```json
{
  "Welcome back": "Bienvenido de nuevo",
  "Here's what happened today": "Esto es lo que paso hoy",
  "Save": "Guardar",
  "Cancel": "Cancelar"
}
```

At first this may seem strange, but it has enormous advantages:

1. **Self-documenting**: The code reads naturally in English
2. **Automatic fallback**: If a translation is missing, English is shown (better than `user.profile.welcome.title`)
3. **No mental mapping**: You know exactly what it says without consulting files
4. **Fewer errors**: It is impossible to have a misspelled key without noticing

Let's see how it looks in the code:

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

Compare this with the alternative:

```typescript
// Less readable
<h1>{t("user.profile.welcome.title", { ns })}</h1>
<p>{t("user.profile.welcome.subtitle", { ns })}</p>
```

The code with English text as keys reads naturally, even if you don't look at the translation file. For someone who doesn't know Spanish, the first example is still completely understandable.

### Namespaces per Feature

With a large application, we don't want to load all translations from all pages at startup. That would be slow and inefficient. Instead, we organize translations into **namespaces** that correspond to the application's features or pages.

The translation folder structure would look like this:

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

Each namespace contains the translations specific to that feature:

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

To avoid typos and facilitate refactoring, all namespaces are defined as constants in a centralized file:

```typescript
// constants/namespaces.ts
export const NS_LOGIN = "ns-login";
export const NS_DASHBOARD = "ns-dashboard";
export const NS_CUSTOMER_DETAILS = "ns-customer-details";
export const NS_PROFILE = "ns-profile";
export const NS_COMMON = "ns-common";
```

Then, anywhere in the application, we import and use these constants:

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

### Integration with Routing: Loading Translations in Loaders

As we saw in the routing section, loaders are functions that execute before rendering a page. This is the perfect place to load the translations needed for that page, ensuring that when the component mounts, all its translations are already available.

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
    // Load the namespaces needed for this page
    await i18next.loadNamespaces([NS_CUSTOMER_DETAILS, NS_COMMON]);
    return null;
  },
};
```

This pattern has several advantages:

1. **No flickering**: The user never sees untranslated translation keys
2. **Optimized loading**: Only the translations for the current page are loaded
3. **Declarative**: Looking at the loader, you know which translations the page uses
4. **Facilitates testing**: You can pre-load namespaces in tests easily

If a page needs multiple namespaces (for example, it uses common translations in addition to specific ones), we simply list them all:

```typescript
loader() {
  return i18next.loadNamespaces([
    NS_DASHBOARD,
    NS_PROFILE,
    NS_COMMON,
  ]).then(() => null);
}
```

### Using the t Hook in Components

To use translations in components, we import the `t` function directly from i18next:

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

**Why use `t` directly instead of the `useTranslation` hook?**

Although i18next offers the `useTranslation` hook, we prefer using the `t` function directly for several reasons:

1. **Works in any context**: Not just in React components, but also in services, utils, etc.
2. **Simpler**: One less import and less verbosity
3. **Consistency**: The same pattern throughout the application
4. **Smaller bundle size**: Although minimal, it is one more optimization

The only "cost" is that we must specify the namespace in each call to `t`, but this is actually an advantage: it makes explicit where the translations come from.

### Translations with Variables

For translations that require variable interpolation, we use the following pattern:

```json
{
  "Welcome, {{name}}!": "¡Bienvenido, {{name}}!",
  "You have {{count}} unread messages": "Tienes {{count}} mensajes sin leer"
}
```

And in the code:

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

### Pluralization

i18next has built-in support for pluralization. The convention is to add `_one`, `_other` suffixes to the keys:

```json
{
  "You have one message": "Tienes un mensaje",
  "You have {{count}} messages": "Tienes {{count}} mensajes"
}
```

And i18next will automatically choose the correct version based on the count:

```typescript
// If count is 1, uses "You have one message"
// If count is different, uses "You have {{count}} messages"
t("You have {{count}} messages", { ns: NS_DASHBOARD, count: messageCount });
```

### Common Namespace for Shared Translations

Some translations are used across multiple pages (buttons like "Save", "Cancel", "Delete", etc.). To avoid duplication, we create a `ns-common` namespace that contains these shared translations:

```json
// public/locales/es/ns-common.json
{
  "Save": "Guardar",
  "Cancel": "Cancelar",
  "Delete": "Eliminar",
  "Edit": "Editar",
  "Close": "Cerrar",
  "Confirm": "Confirmar",
  "Yes": "Si",
  "No": "No",
  "Loading...": "Cargando...",
  "Error": "Error",
  "Success": "Exito"
}
```

This namespace is generally loaded in the root route loader so it is available throughout the application:

```typescript
// router.tsx
{
  path: ROUTE_ROOT,
  element: <Outlet />,
  loader() {
    // Load common translations for the entire app
    return i18next.loadNamespaces([NS_COMMON]).then(() => null);
  },
  children: [
    // ... routes
  ],
}
```

### Advantages of the i18n System in Recursive Architectures

This internationalization system integrates perfectly with the principles of recursive architectures:

1. **Recursive**: Each page knows its own translations and those of its children
2. **Declarative**: Loaders make explicit which translations each route uses
3. **Scalable**: Adding a new language is simply copying the folder structure
4. **Maintainable**: Readable keys make it obvious which translation is missing
5. **Type-safe**: Namespace constants prevent typos
6. **Performant**: We only load the translations we need
7. **Testable**: It is trivial to pre-load namespaces in tests

Internationalization is no longer a secondary concern that we add at the end, but an integral part of the architecture from the beginning.

## Form Handling

Forms are probably the most common element in web applications and, paradoxically, one of the most problematic. I have seen senior developers struggle with complex forms, creating a sea of `useState`, manual validations scattered across the component, and submit logic mixed with presentation logic. The result is usually code that is hard to test, impossible to maintain, and full of subtle bugs.

The problem is not that forms are inherently difficult, but that without a clear strategy and adequate tools, complexity quickly gets out of hand. Recursive architectures, combined with modern libraries like `react-hook-form`, offer an elegant and scalable solution.

### The Problem with the Traditional Approach

Before seeing the solution, let's understand why the traditional approach is problematic. A typical form with manual state would look like this:

```typescript
// Traditional approach - hard to maintain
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
      // handle error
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

This code has multiple problems:

1. **Logic mixed with presentation**: Validation, state, and UI in the same place
2. **Hard to test**: You would have to render the complete component to test validation
3. **Not scalable**: Adding a new field requires duplicating a lot of code
4. **Manual validation**: Bugs can easily be introduced
5. **No real type-safety**: Types don't guarantee that the data is valid

### The Solution: Controller + View with react-hook-form

Recursive architectures apply the same separation principle we have used in all components: **Controller + View**. The controller manages all the form logic (state, validation, submit), and the view only handles rendering.

For form management, we use `react-hook-form`, a lightweight and powerful library that handles form state efficiently. For validation, we use typed schema libraries like `arktype` or `zod`.

Let's see the same login form implemented correctly:

```typescript
// login-page.controller.ts
import { useForm } from "react-hook-form";
import { arktypeResolver } from "@hookform/resolvers/arktype";
import { type } from "arktype";
import { useLoginMutation } from "@/queries/auth.queries";
import { setAuthToken } from "@/client";
import { useNavigate } from "react-router-dom";
import { ROUTE_DASHBOARD } from "@/constants/routes";

// Define the validation schema using arktype
const LoginForm = type({
  email: "string.email",
  password: "string>=8",
});

// Infer the TypeScript type from the schema
type LoginFormData = typeof LoginForm.infer;

export function useLoginPageController() {
  const navigate = useNavigate();
  const loginMutation = useLoginMutation();

  // Configure react-hook-form with the arktype resolver
  const form = useForm<LoginFormData>({
    resolver: arktypeResolver(LoginForm),
    defaultValues: {
      email: "",
      password: "",
    },
  });

  // Submit function that receives already validated data
  async function onSubmit(data: LoginFormData) {
    try {
      const response = await loginMutation.mutateAsync(data);
      setAuthToken(response.token);
      navigate(ROUTE_DASHBOARD);
    } catch (error) {
      // react-hook-form can handle server errors too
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

Notice the fundamental differences:

1. **Clear separation**: Controller has all the logic, view only renders
2. **Typed validation**: The arktype schema defines both validation and types
3. **Real type safety**: TypeScript knows that `data` in `onSubmit` is valid
4. **Less code**: react-hook-form handles state, validation, and submit automatically
5. **Easy to test**: You can test the controller without rendering anything

### Validation Schemas with arktype

Arktype (or alternatively zod) allows us to define validation schemas that are simultaneously runtime validators and compile-time type generators:

```typescript
import { type } from "arktype";

// Simple schema
const UserForm = type({
  name: "string",
  age: "number>0",
  email: "string.email",
});

// Schema with complex validations
const RegistrationForm = type({
  username: "string>=3<=20",
  email: "string.email",
  password: "string>=8",
  confirmPassword: "string",
  acceptTerms: "boolean",
  age: "number>=18",
  country: "'US' | 'UK' | 'ES'", // Literal union
});

// Schema with optional fields
const ProfileUpdateForm = type({
  name: "string",
  bio: "string?", // optional
  website: "string.url?", // optional and must be a URL
  phone: "(string | number)?", // optional, string or number
});

// We can create custom validators too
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

The benefits of using schemas are enormous:

- **Single source of truth**: Validation and types come from the same place
- **Consistent validation**: Same rules on client and server
- **Clear error messages**: arktype generates descriptive messages automatically
- **Reusable**: You can compose schemas to create complex validations

### Important Rule: Do Not Destructure

An important detail when using react-hook-form is to **not destructure the `form` object**. Always use `form.register` and `form.formState.errors` directly:

```typescript
// CORRECT
<Input {...form.register("email")} />
{form.formState.errors.email && <Text>{form.formState.errors.email.message}</Text>}

// INCORRECT - do not destructure
const { register, formState } = form;
<Input {...register("email")} />
```

The reason is that react-hook-form uses Proxies to detect which fields are being used and optimize re-renders. Destructuring breaks this optimization and can cause subtle performance issues.

### Complete Form with Multiple Fields

Let's see a more complex example - a user registration form with multiple validations:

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
    // Validate on change (onBlur by default)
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
      // Redirect or show success
    } catch (error: any) {
      // Handle server errors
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

### Advantages of the Controller + View Approach in Forms

This pattern integrates perfectly with recursive architectures:

1. **Testable**: The controller can be tested without rendering UI
2. **Reusable**: The form logic can be reused in different views
3. **Type-safe**: Validation and types go hand in hand
4. **Performant**: react-hook-form minimizes re-renders
5. **Scalable**: Adding fields means adding lines to the schema and template
6. **Maintainable**: Logic is centralized and organized
7. **Consistent**: Same pattern as all our other components

Forms are no longer the headache they used to be. With the Controller + View pattern and modern tools like react-hook-form and arktype, they become just another part of our architecture, following the same principles of separation, type-safety, and maintainability that we apply throughout the rest of the application.

---

With this, we complete our exploration of recursive architectures. We have seen how a simple set of principles - recursion, separation of responsibilities, unidirectional dependencies, and type-safety - are consistently applied at all levels of a modern frontend application, from the folder structure to complex form handling. This consistency is what makes these architectures so powerful and easy to adopt by teams of any size.

