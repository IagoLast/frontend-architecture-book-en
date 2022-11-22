# Estado del arte

A lo largo de la historia de la informática se han propuesto inumerables principios y patrones para ayudarnos a ordenar las dependencias y en definitiva mejorar la arquitectura de un sistema. Por diferentes motivos la mayoría de esta literatura ha estado casi siempre orientada exclusivamente al backend, sin embargo muchos de esos conceptos pueden ser considerados "universales" y pueden utilizarse como punto de partida para proponer diferentes soluciones adaptadas al mundo del frontend.

Uno de los libros sin duda más influyentes ha sido [Clean Architecture de Robert C. Martin](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164), donde se describen entre otras muchas cosas los siempre presentes principios SOLID. Sobre estos principios se han planteado nuevas aproximaciones como las [arquitecturas hexagonales](<https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)>), sobre las que recomiendo leer el artículo del Javier Vélez titulado [Ni nueva arquitectura ni Hexagonal](https://javiervelezreyes.com/ni-nueva-ni-arquitectura-ni-hexagonal/) en el que a grandes rasgos defiende que las arquitecturas hexagonales no son más que una forma de aplicar los principios de arquitecturas limpias propuestos por Robert C Martin en su libro.

Por todo esto vamos a dedicar este capítulo a encontrar y estudiar estos conceptos "universales" que ya han demostrado su utilidad en el mundo del backend e intentar adaptarlos al mundo del frontend.

## Arquitecturas limpias

### Aspectos de una arquitectura

#### Desarrollo

#### Despliegue

#### Operación

#### Manteinimiento

#### Mantener abiertas opciones

#### Independencia de la plataforma

### Inversión de dependencias

- Explicar concepto
- ¿Tiene sentido aplicar inversión de dependencias en Typescript ?
  - Plantear alternativas. _¿Envolver objetos?_.

### La regla de la dependencia

El conpceto fundamental en torno al que gira una arquitectura limpia es la regla de la dependendica. Explicar.

### Entidades

- Explicar concepto de entidad.
- Explicar cómo se traduce en el mundo del frontend.
- Explicar que con Typescript se puede hacer con tipos.
- Debate sobre modelos anémicos.
  - https://blog.inf.ed.ac.uk/sapm/2014/02/04/the-anaemic-domain-model-is-no-anti-pattern-its-a-solid-design/
  - https://franiglesias.github.io/anemic-objects/

### Casos de uso

- Explicar concepto de entidad.
- Explicar cómo se traduce en el mundo del frontend.
- Explicar que con Typescript se puede hacer con tipos.
- ¿Logica en el frontend? ¿Qué es un caso de uso en el frontend?
  - Ejemplo: Renderizar mapas
  - Ejemplo: Lógica de presentación
  - Ejemplo: Validación de formularios
- El reto de conectar casos de uso a la vista.

### Principios SOLID

#### Single responsibility

#### Open Closed

#### LSP

#### ISP

#### DIP

### Principios aplicados a componentes

En el libro de clean architecture se habla de principios de componentes y menciona acoplamiento y cohesión.

#### Cohesion

#### Acoplamiento

## Patrones

### MVC

Some text here

### MVVM

Some text here

### MVVC

Some text here

### Patron observador

Some text here

## Paradigmas de programación

Typescript y javascript se pueden beneficiar de todas las aproximaciones. ¿Podemos elegir lo mejor de cada parte?

### Funcional

### Orientado a objetos

### Programación imperativa

## Arquitectura Hexagonal & ports and adapters

Revisar con Codely
