# Introducción

Hay una ley no escrita que dice que todo libro de programación que hable sobre arquitectura debe dar su propia definición de arquitectura. Como no quiero ser una excepción mi definición será  etimológica.

La palabra arquitectura proviende añadir el ﬁsubfijo _"-ura"_ que indica "una actividad" a la palabra griega _ἀρχιτέκτων_ compuesta a su vez porﬁ dos partes: ἀρχι _"quien que guía"_ _"quien manda"_ y τέκτων _"quien construye"_ o en este caso _"quién programa"_.

Por ello me gusta definir la arquitectura de software de la siguiente manera.

> _"La arquitectura de software es la actividad que se encarga de de guiar la construcción de del software."_

Esta definición es intencionadamente ambigua pero tal y como dice Richard Feynman los nombres de las cosas no importan demasiado siempre que entendamos sus propiedades y cualidades. 

En el caso de la arquitectura de software creo que lo fundamental es que entendamos su utilidad y su sentido. Quizá una mejor introducción para este libro sea "Para qué es necesaria una arquitectura".

## ¿Para qué es necesaria una arquitectura?

En mi opinión la gran ventaja de tener una buena arquitectura se reduce a una cosa: ser más productivos y por lo tanto, ahorrar nuestro tiempo y el dinero de la empresa.

Un software con una buena arquitectura es más fácil de mantener, el onboarding de nuevos programadores se reduce considerablemente, sus dependencias se actualizan sin demasiados problemas, nuevas funcionalidades y bugfixes pueden ser añadidos en menos tiempo y por lo general escribir test será muchísimo más sencillo.

Uno de los mejores ejemplos que ayudan a visualizar la importancia de la arquitectura y de tener un código bien organizado está sacado de [un post de ](https://pusher.com/tutorials/clean-architecture-introduction/)

En este post presenta la siguiente imagen junto al texto:

> "En la imagen de abajo, si quieres reemplazar las tijeras por un cuchillo, ¿qué tienes que hacer? Tienes que desatar los hilos que van al bolígrafo, al tintero, a la cinta y al compás. Luego tienes que volver a atar esos artículos a un cuchillo. Tal vez eso funcione para el cuchillo, pero ¿qué pasa si el bolígrafo y la cinta dicen: "Espera, necesitábamos tijeras". Así que ahora el bolígrafo y la cinta no funcionan y hay que cambiarlos, lo que a su vez afecta a los objetos atados a ellos. Es un desastre..."

![](./resources/img/1/0.jpeg)

Y lo compara con esta otra imagen, que simboliza una arquitectura "limpia"

> "Ahora, ¿cómo reemplazamos las tijeras? Solo tenemos que sacar el hilo de las tijeras de debajo de los Post-it y añadir un nuevo hilo que se ata a un cuchillo. Mucho más fácil. A las notas Post-it no les importa porque la cuerda ni siquiera estaba atada."

![](./resources/img/1/1.jpeg)

### Dependencias


A traves de esta sencilla metáfora nos podemos hacer una idea intuitiva del concepto de **dependencia** que trataremos en detalle en el capítulo siguiente. Por el momento basta con decir que existe una dependencia entre una pieza de software "A" y una pieza "B" cuando la pieza "A" necesita conocer de alguna forma a la pieza "B" para realizar su función.

En nuestra metáfora, la dependencia son esos pequeños hilos que conectan cada una de los objetos de oficina. Exáctamente igual que para cambiar las tijeras de la imagen necesitamos desatar nudos en el bolígrafo y a su vez en la grapadora. Si queremos realizar cambios en la pieza "B" de un software es posible que estos se propaguen a la pieza "A" y a sus dependencias creando una terrible cascada de cambios. 


### Abstracciones detalles e interfaces

- Reescribir [https://dev.to/iagolast/arquitecturas-de-frontend-416j](https://dev.to/iagolast/arquitecturas-de-frontend-416j)
- Explicar que la dependencia esta limitada por la interfaz 
- Una buena interfaz muestra los detalles correspondientes a nuestro nivel de abstracción



## Objetivos de una buena arquitectura

- El principal objetivo de una arquitectura es reducir las dependencias y generar las abstracciones adecuadas entre los diferentes componentes.
	- De esta forma se contienen las propagaciones de cambios.
	- El modelo mental necesario para trabajar en una pieza de software concreta se reduce.
	- Ejemplo automoción: Cuando aprendes a conducir tu abstracción son los pedales, no tienes en cuenta el motor. Cuanto eres un mecánico tu abstracción es el motor, no tienes en cuenta los fabricantes de las piezas. Cuando eres un ingeniero diseñando un motor conoces las piezas pero desconoces el origen de los metales...etc
- Una arquitectura crea barreras definiento interfaces y limitando el acoplamiento que tienen las diferentes piezas del software entre si.
- Arquitectura también puede ser elegir tecnologías, convenciones de nombres, estructura de carpetas, estrategia de testing o cualquier cosa que simplifique la vida del equipo a medio y largo plazo.
- Una arquitectura busca que el código sea predecible. Las cosas siempre en los mismos lugares.
- Debe reducir la barrera de entrada. Jugar con conceptos comunes
	- Rojo --> Agua caliente
	- Azul --> Agua fria
	- No usar tecnologías infrecuentes por "el hype" 
