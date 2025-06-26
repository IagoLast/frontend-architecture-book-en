## SSC

> _Durante los años 2022 y 2023, la comunidad del desarrollo frontend ha experimentado el último gran cambio de paradigma con la llegada de los llamados [Server components](https://react.dev/reference/rsc/server-components) (componentes del lado del servidor).
> Los server side components (SSC) están siendo impulsados por Vercel, la empresa detrás de Next.js, y son objeto de controversia debido a que requieren de una infraestructura específica para operar y se corre el riesgo de sufrir un [vendor lock-in](https://es.wikipedia.org/wiki/Dependencia_del_proveedor).
> No estoy seguro de si los SSC representan el futuro o si finalmente prevalecerán en la industria, ya que no soy un experto en el tema y no me considero capacitado para tratarlos con profundidad. Quizás en una próxima edición de este texto deba modificar el contenido para centrarme exclusivamente en los SSC, o tal vez pasen a la historia como una tecnología más que no llegó a consolidarse._

Las líneas previas las escribí a finales de 2023, mientras redactaba este libro. Personalmente, no tenía demasiada experiencia con los SSC y creía que no tendría mucho sentido escribir un capítulo sobre una tecnología que desconocía.

Dos años más tarde, les he dado bastantes oportunidades a los SSC, he intentado escribir aplicaciones y mi conclusión es clara: **son demasiado complicados**. Muchas veces he dicho que una de las claves de una buena arquitectura es que sea sencilla de entender. Que cualquier programador pueda ser productivo lo antes posible porque el modelo mental apenas requiere esfuerzo. Con los server side components me pasa todo lo contrario. Añaden una serie de directivas, posibilidades, limitaciones y condiciones que me hacen ser muy escéptico al respecto.

No digo que no sean una buena tecnología, al contrario, me parece que la idea es muy buena. Pero construir aplicaciones es mucho más que tecnologías sueltas; de nada sirve tener server side components si no tenemos claro cómo podemos hacer test unitarios o cómo podemos realizar una gestión de estado (cosas que están resueltas de forma elegante para single page apps). De nuevo, no digo que no se pueda, simplemente digo que yo personalmente no he podido encontrar un camino sencillo en el que las ventajas compensen toda la inversión requerida. Quizá me he quedado anticuado...

Desde luego, para landing pages donde la lógica es casi inexistente y los tiempos de carga son relevantes, sin duda recomiendo echar un ojo a Next y a los SSC. Pero en cuanto la cosa se complica y tenemos una aplicación tipo dashboard que requiere autenticación y los tiempos de carga no son tan relevantes, creo que mi elección es un modelo mental más simple como el de las SPA.

### ¿Qué son exactamente los Server Side Components?

Antes de profundizar en mi escepticismo, creo que es justo explicar qué son realmente los Server Side Components y por qué han generado tanto ruido en la comunidad.

Los SSC proponen un enfoque híbrido entre las aplicaciones tradicionales de página múltiple (MPA) y las aplicaciones de página única (SPA). En una SPA tradicional, todo el código JavaScript se envía al cliente, quien se encarga de construir la interfaz de usuario. Los SSC plantean un modelo diferente: algunos componentes se ejecutan y renderizan en el servidor, mientras que otros mantienen la interactividad del lado del cliente.

En términos técnicos, los SSC permiten que ciertos componentes de React se ejecuten exclusivamente en el servidor, generando HTML que se envía al cliente ya listo, sin necesidad de incluir el código JavaScript de esos componentes en el bundle. Los componentes que sí necesitan interactividad se marcan con `"use client"` y se comportan como siempre hemos conocido en React.

Veamos un ejemplo sencillo. Tradicionalmente, para mostrar una lista de productos en una SPA, harías algo así:

```jsx
function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('/api/products')
      .then(response => response.json())
      .then(data => {
        setProducts(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <div>Cargando...</div>;

  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Con Server Components, podrías hacer esto:

```jsx
// Este componente se ejecuta en el servidor
async function ProductList() {
  const products = await db.getProducts(); // Consulta directa
  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

El usuario recibe directamente el HTML con la lista de productos, sin estados de carga ni peticiones adicionales. Suena sensato, ¿verdad? En papel, es una idea brillante.

### El problema de la complejidad cognitiva

Aquí es donde empiezan mis reservas. En la introducción de este libro hablé sobre cómo una buena arquitectura debe reducir la carga cognitiva de los desarrolladores. Los SSC hacen exactamente lo contrario.

Con una SPA tradicional, el modelo mental es sencillo: todo tu código se ejecuta en el cliente. Sabes que puedes usar `useState`, `useEffect`, manejar eventos, y todas las herramientas de React funcionan como esperas. Tienes un entorno de ejecución consistente y predecible.

Con los SSC, de repente tienes que mantener en tu cabeza dos contextos completamente diferentes. ¿Este componente se ejecuta en el servidor o en el cliente? ¿Puedo usar este hook aquí? ¿Cómo paso datos entre un componente de servidor y uno de cliente? Constantemente tienes que cambiar entre dos modelos mentales diferentes y recordar las limitaciones específicas de cada entorno.

He visto desarrolladores experimentados en React —personas que llevan años trabajando con la librería— quedarse bloqueados durante horas porque intentaban usar `useState` en un Server Component, o porque no entendían por qué cierta librería no funcionaba en el servidor.

Esta división artificial entre "server" y "client" components añade una barrera mental que no existía antes. En lugar de pensar en componentes como abstracciones que encapsulan lógica y presentación, ahora tienes que pensar en dónde se ejecutan, qué pueden y no pueden hacer, y cómo se comunican entre sí.

### Un ejemplo que me hizo reflexionar

Hace unos meses estaba trabajando en un proyecto donde intentamos usar SSC para una aplicación de gestión interna. Nada muy complejo: una lista de usuarios, formularios para editarlos, un dashboard con algunas métricas básicas.

En teoría, la lista de usuarios era perfecta para un Server Component: datos que vienen de la base de datos, se muestran en una tabla, no hay mucha interactividad. Pero cuando intentamos añadir funcionalidades aparentemente sencillas como filtros, ordenamiento, o paginación, todo se complicó exponencialmente.

¿Los filtros deberían ser un Client Component que comunique con el Server Component de la lista? ¿Cómo gestionamos el estado de los filtros? ¿Hacemos que toda la página sea un Client Component y perdemos las ventajas de los SSC? ¿Usamos URL parameters y Server Actions?

Problemas que en una SPA se resuelven en minutos con un `useState` y un `filter`, de repente requerían decisiones arquitectónicas complejas. Tareas simples se convertían en problemas de diseño que requerían repensar toda la estructura de la aplicación.

Al final, la mayoría de componentes terminaron siendo Client Components porque necesitaban algún tipo de interactividad. Y cuando la mayoría de tu aplicación son Client Components, ¿cuál es realmente el beneficio de toda esa complejidad adicional?

### El problema del testing y las herramientas

Otro aspecto que me frustró enormemente fue el testing. En una SPA, tengo herramientas maduras y patrones establecidos. Jest funciona perfectamente, React Testing Library es predecible, y puedo mockear APIs de manera sencilla.

Con SSC, de repente tienes que testear componentes que hacen llamadas directas a base de datos. ¿Cómo mockeas una llamada a `db.getProducts()`? ¿Cómo simulas errores de base de datos? ¿Cómo testeas la interacción entre Server y Client Components?

El ecosistema de herramientas no ha evolucionado al mismo ritmo que la tecnología. Muchas de las herramientas y prácticas que dábamos por sentado simplemente no funcionan, o requieren configuraciones complejas y específicas del framework.

### Cuando los SSC sí funcionan

No quiero ser completamente injusto. He visto casos donde los SSC brillan de verdad.

Las landing pages son el ejemplo perfecto. Tienes contenido mayormente estático: testimonios que vienen de tu base de datos, precios que se calculan en tiempo real, artículos de blog. La única interactividad real es quizás un formulario de contacto o un botón de suscripción. En este contexto, los SSC son la solución más eficiente para el problema específico.

También funcionan bien en sitios de e-commerce tradicionales. La página de un producto puede mostrar información, imágenes, reseñas, todo renderizado en el servidor. Solo necesitas Client Components para añadir al carrito o seleccionar variantes. El resultado es una página que carga rápido, tiene buen SEO, y convierte mejor.

Pero nota que estos casos tienen algo en común: son aplicaciones donde la mayoría del contenido es informativo y la interactividad es mínima y muy específica. Es decir, casos donde la división entre servidor y cliente tiene sentido naturalmente.

### El problema de las aplicaciones "reales"

Cuando intentas aplicar SSC a aplicaciones más complejas —dashboards, aplicaciones de gestión, herramientas internas— es donde la cosa se tuerce.

Piensa en un dashboard típico de una empresa: gráficos que se actualizan, formularios con validación dinámica, tablas con filtros, modales para editar información, notificaciones en tiempo real. En este contexto, prácticamente todo necesita ser un Client Component porque todo requiere interactividad.

¿Cuál es el sentido de tener Server Components si el 80% de tu aplicación va a ser Client Components? Adoptas toda la complejidad de un modelo híbrido sin obtener los beneficios principales.

Además, en aplicaciones complejas, la gestión de estado se vuelve crucial. Necesitas compartir información entre componentes, manejar caché de datos, sincronizar actualizaciones. Los patrones que conocemos y funcionan bien en SPAs (Context API, Redux, Zustand) no se trasladan fácilmente al mundo híbrido de los SSC.

He trabajado en dashboards SPA que, después de la carga inicial, se sienten instantáneos en su respuesta. Los usuarios prefieren esperar 3-4 segundos al inicio y luego tener una experiencia completamente fluida, que tener una carga inicial rápida seguida de delays constantes mientras navegan por la aplicación.

### La cuestión del vendor lock-in

Aquí hay algo que me preocupa especialmente. Los SSC no son algo que puedas añadir gradualmente a tu aplicación React existente. Necesitas Next.js 13+ y, en la práctica, probablemente desplegarás en Vercel para que todo funcione sin dolores de cabeza.

Esto crea una dependencia tecnológica considerable. Para implementar SSC, debes comprometerte con un stack específico y una infraestructura particular.

He visto equipos que empezaron con SSC y luego se dieron cuenta de que necesitaban funcionalidades que no estaban disponibles o eran muy complejas de implementar. Migrar hacia atrás no es sencillo: has estructurado toda tu aplicación pensando en la división servidor/cliente, has usado Server Actions, tu deployment está configurado para SSC. Es una inversión considerable que no se puede deshacer fácilmente.

### ¿Es solo resistencia al cambio?

Me he preguntado varias veces si mi escepticismo es simplemente resistencia al cambio. Como desarrolladores, a veces nos aferramos a lo conocido porque funciona y no queremos lidiar con la curva de aprendizaje de algo nuevo.

Pero después de reflexionar, creo que mi crítica va más allá. No se trata de que los SSC sean "diferentes", sino de que añaden complejidad sin resolver problemas fundamentales en muchos casos de uso.

Si comparo mi experiencia desarrollando con SSC versus desarrollando SPAs tradicionales, la productividad del equipo es claramente menor con SSC. Tardamos más en implementar features, tenemos más bugs inesperados, y el debugging es más complejo. Puede que esto mejore con el tiempo y la experiencia, pero por ahora, el costo/beneficio no me convence.

### Mi recomendación personal

Después de esta experiencia, mi recomendación es pragmática:

**Si estás construyendo una landing page, un blog, un sitio de documentación, o una aplicación principalmente informativa con poca interactividad**, los SSC pueden ser una excelente opción. Los beneficios en rendimiento, SEO y experiencia de usuario están claros.

**Si estás construyendo una aplicación compleja con mucha interactividad, gestión de estado, formularios dinámicos, y lógica de negocio compleja**, probablemente una SPA bien arquitecturada te dé mejor resultado a largo plazo. Será más fácil de mantener, el equipo será más productivo, y tendrás más flexibilidad tecnológica.

**Y si no estás seguro en qué categoría cae tu proyecto**, empieza con una SPA. Es más fácil migrar de SPA a SSC en el futuro que al revés, y tendrás la ventaja de un ecosistema de herramientas maduro y bien entendido.

### ¿Qué nos depara el futuro?

Los SSC son una tecnología joven. Es posible que en unos años veamos herramientas que abstraigan mejor la complejidad, librerías que faciliten la gestión de estado híbrido, y frameworks que hagan la transición entre servidor y cliente más transparente.

También es posible que descubramos nuevos patrones y mejores prácticas que hagan los SSC más atractivos para aplicaciones complejas. O quizás nos demos cuenta de que, como muchas otras tecnologías en nuestro campo, tienen un nicho específico pero no son la solución universal que algunos prometían.

Lo que sí tengo claro es que, como arquitectos de software, nuestra responsabilidad es elegir las herramientas adecuadas para cada problema específico, no dejarnos llevar por las modas tecnológicas del momento. Los SSC pueden ser una herramienta útil para casos específicos, pero no necesariamente la única ni la más importante.

Como siempre digo a mi equipo: la mejor arquitectura es la que resuelve tus problemas específicos con la menor complejidad posible. Y por ahora, para la mayoría de aplicaciones que he construido, las SPAs siguen ganando esa batalla.

