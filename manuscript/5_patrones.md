---
Revisar este capítulo entero.
¿Es necesario todo esto?
Quiza sea suficiente con flux, MVC, Observador y poco más y mencionar los otros.
---

# Patrones

Los patrones de diseño en _software_ son soluciones típicas a problemas comunes que se presentan en el diseño de aplicaciones y sistemas de _software_. Estos patrones proporcionan una forma estructurada y probada de abordar y resolver estos problemas de manera eficiente, son ampliamente utilizados por los desarrolladores de _software_ para mejorar la calidad y la fiabilidad de sus sistemas.

Hay varios tipos diferentes de patrones de diseño, como los patrones de creación, que se utilizan para controlar la forma en la que se crean y se utilizan los objetos en una aplicación; los patrones de comportamiento, que se enfocan en la interacción entre los objetos en un sistema; y los patrones de estructura, que se centran en cómo se organizan y se relacionan los diferentes elementos de un sistema.

Los patrones de diseño son una herramienta valiosa para los desarrolladores de _software_, ya que les permiten aplicar soluciones probadas a problemas comunes en lugar de tener que inventar soluciones desde cero, lo que puede ahorrar tiempo y esfuerzo y ayudar a garantizar la calidad y la estabilidad del sistema resultante. Además, los patrones de diseño también pueden facilitar la comunicación y la colaboración entre desarrolladores, ya que proporcionan un lenguaje común para hablar sobre el diseño de _software_.

## Patrones clásicos (_Gang of Four_)

- Explicar en qué contexto se definieron estos patrones.
- Estos patrones están muy orientados a programación orientada a objetos y la mayoría de la literatura es _java-oriented_.
- Eso hace que no tenga sentido aplicar muchos de ellos a _typescript_ directamente. Sin embargo, merece la pena repasar las ideas detrás de ellos para extraer su esencia.

### Patrones creacionales

[https://refactoring.guru/es/design-patterns/creational-patterns](https://refactoring.guru/es/design-patterns/creational-patterns)

#### Factoría

#### Factoría asbtracta

#### _Builder_

#### _Prototype_

#### _Singleton_

### Patrones estructurales

#### Adaptador

#### _Bridge_

#### _Composite_

#### _Decorator_

#### _Facade_

#### _Flyweight_

#### _Proxy_

### Patrones de comportamiento

#### _Chain of Responsibility_

#### _Command_

#### _Iterator_

#### _Mediator_

#### _Memento_

#### _Observer_

#### _State_

#### _Strategy_

#### _Template Method_

#### _Visitor_

## MVC

El patrón de diseño de _software_ modelo-vista-controlador es uno de los patrones de diseño más populares y ampliamente utilizados en el desarrollo de aplicaciones de _software_. Este patrón se basa en la separación de responsabilidades en tres componentes principales: la vista, el controlador y el modelo.

La vista es la parte de la aplicación que se encarga de presentar la interfaz de usuario al usuario final. Esta parte de la aplicación se encarga de recoger la entrada del usuario, procesarla y mostrarla en la interfaz de usuario.

El controlador es la parte de la aplicación que se encarga de gestionar las interacciones entre la vista y el modelo. El controlador recibe la entrada del usuario desde la vista, la procesa y la envía al modelo para que realice la acción correspondiente.

El modelo es la parte de la aplicación que se encarga de almacenar y gestionar la información de la aplicación. El modelo es el encargado de llevar a cabo las operaciones necesarias sobre la información y devolver el resultado al controlador para que sea presentado al usuario a través de la vista.

El patrón vista-controlador permite separar las responsabilidades de cada componente de la aplicación, lo que facilita el mantenimiento y extensión del código. Además, permite reutilizar fácilmente componentes individuales en diferentes aplicaciones.

Uno de los principales beneficios del patrón vista-controlador es que permite a los desarrolladores cambiar la interfaz de usuario de la aplicación sin tener que modificar el resto del código. Esto es especialmente útil en aplicaciones que requieren ser adaptadas a diferentes dispositivos o plataformas.

En resumen, el patrón vista-controlador es un patrón de diseño de _software_ muy útil para desarrollar aplicaciones que requieren una interfaz de usuario y una gestión eficiente de la información. Gracias a la separación de responsabilidades en los componentes vista, controlador y modelo, el patrón vista-controlador facilita el mantenimiento y extensión del código y permite una fácil reutilización de componentes individuales.

## MVVM

El patrón de diseño de _software_ Modelo-Vista-VistaModelo (MVVM en inglés) es una variante del patrón vista-controlador que se ha vuelto muy popular en el desarrollo de aplicaciones de interfaz de usuario.

Al igual que el patrón vista-controlador, MVVM separa la aplicación en tres componentes principales: la vista, el modelo y el vista modelo. La vista se encarga de presentar la interfaz de usuario al usuario final y recoger su entrada. El modelo almacena y gestiona la información de la aplicación.

La principal diferencia entre MVVM y vista-controlador es el componente vista modelo, que se encarga de gestionar las interacciones entre la vista y el modelo. En lugar de enviar directamente la entrada del usuario al modelo como en el patrón vista-controlador, en MVVM el vista modelo recibe la entrada de la vista y la procesa antes de enviarla al modelo.

Esta arquitectura permite una mayor separación de responsabilidades entre los componentes de la aplicación, lo que facilita el mantenimiento y extensión del código. Además, al tener un componente dedicado a gestionar las interacciones entre la vista y el modelo, MVVM permite una mayor flexibilidad en la interfaz de usuario y una mejor reutilización de componentes individuales.

En resumen, el patrón MVVM es una variante del patrón vista-controlador que se ha vuelto muy popular en el desarrollo de aplicaciones de interfaz de usuario. MVVM permite una mayor separación de responsabilidades entre los componentes de la aplicación, lo que facilita el mantenimiento y extensión del código, y permite una mayor flexibilidad y reutilización de componentes individuales.

## MVVC

El patrón de diseño de _software_ Modelo-Vista-Controlador-Vista (MVVC en inglés) es una variante del patrón vista-controlador que se ha vuelto popular en el desarrollo de aplicaciones web.

Al igual que en el patrón vista-controlador, en MVVC la aplicación se divide en tres componentes principales: la vista, el modelo y el controlador. La vista se encarga de presentar la interfaz de usuario al usuario final y recoger su entrada; el modelo almacena y gestiona la información de la aplicación; y el controlador gestiona las interacciones entre la vista y el modelo.

La principal diferencia entre MVVC y vista-controlador es la inclusión de un cuarto componente llamado vista controlador. Este componente se encarga de gestionar las interacciones entre la vista y el controlador, permitiendo una mayor separación de responsabilidades y facilitando el mantenimiento y extensión del código.

En resumen, el patrón MVVC es una variante del patrón vista-controlador que se ha vuelto popular en el desarrollo de aplicaciones web. MVVC incluye un cuarto componente, la vista controlador, que permite una mayor separación de responsabilidades y facilita el mantenimiento y extensión del código.

## Patrón observador

El patrón observador es un patrón de diseño muy útil en el desarrollo de aplicaciones _frontend_, ya que permite que diferentes partes de una interfaz de usuario se comuniquen y actualicen de manera dinámica. Por ejemplo, si tenemos un formulario que permite al usuario ingresar una dirección de correo electrónico y un botón de envío, el patrón observador nos permitiría verificar la validez del correo electrónico en tiempo real y habilitar o deshabilitar el botón de envío en función de si el correo es válido o no.

Otro ejemplo podría ser una aplicación que muestra una lista de elementos y una barra de búsqueda. Cuando el usuario escribe en la barra de búsqueda, el patrón observador nos permitiría actualizar la lista de elementos en tiempo real para mostrar solo aquellos que coinciden con la búsqueda.

En general diremos que el patrón observador es un patrón de diseño de _software_ que permite que un objeto reciba notificaciones de cambios en otro objeto. Esto se logra mediante la definición de una interfaz común para los objetos que deseen recibir notificaciones (observadores) y una forma para que los objetos que realizan cambios (sujetos) notifiquen a los observadores cuando ocurren cambios.

La idea detrás del patrón observador es permitir que diferentes objetos en una aplicación se comuniquen entre sí **sin necesidad de conocerse directamente**. Esto facilita la adición, eliminación y actualización de objetos en una aplicación de manera dinámica, ya que los objetos solo necesitan implementar la interfaz de observador y registrarse para recibir notificaciones de cambios en el sujeto.

[https://refactoring.guru/design-patterns/observer/typescript/example](https://refactoring.guru/design-patterns/observer/typescript/example)
