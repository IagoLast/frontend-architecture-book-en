## SSC

> _During 2022 and 2023, the frontend development community has experienced the latest major paradigm shift with the arrival of so-called [Server components](https://react.dev/reference/rsc/server-components) (server-side components).
> Server side components (SSC) are being promoted by Vercel, the company behind Next.js, and are controversial because they require specific infrastructure to operate and run the risk of [vendor lock-in](https://en.wikipedia.org/wiki/Vendor_lock-in).
> I'm not sure if SSCs represent the future or if they will eventually prevail in the industry, as I'm not an expert on the subject and don't consider myself qualified to address them in depth. Perhaps in a future edition of this text I should modify the content to focus exclusively on SSCs, or maybe they'll become history as another technology that failed to consolidate._

I wrote the previous lines at the end of 2023, while writing this book. Personally, I didn't have much experience with SSCs and believed it wouldn't make much sense to write a chapter about a technology I didn't know.

Two years later, I've given SSCs plenty of opportunities, I've tried to write applications and my conclusion is clear: **they are too complicated**. I've often said that one of the keys to good architecture is that it's simple to understand. That any programmer can be productive as soon as possible because the mental model requires minimal effort. With server-side components, the opposite happens to me. They add a series of directives, possibilities, limitations, and conditions that make me very skeptical about them.

I'm not saying they're not good technology, on the contrary, I think the idea is very good. But building applications is much more than individual technologies; server-side components are useless if we're not clear about how we can do unit tests or how we can manage state (things that are elegantly solved for single page apps). Again, I'm not saying it can't be done, I'm simply saying that I personally haven't been able to find a simple path where the advantages compensate for all the required investment. Maybe I've become outdated...

Certainly, for landing pages where logic is almost non-existent and load times are relevant, I definitely recommend taking a look at Next and SSCs. But as soon as things get complicated and we have a dashboard-type application that requires authentication and load times aren't as relevant, I think my choice is a simpler mental model like that of SPAs.

### What exactly are Server Side Components?

Before diving into my skepticism, I think it's fair to explain what Server Side Components really are and why they've generated so much noise in the community.

SSCs propose a hybrid approach between traditional multi-page applications (MPA) and single-page applications (SPA). In a traditional SPA, all JavaScript code is sent to the client, who is responsible for building the user interface. SSCs propose a different model: some components are executed and rendered on the server, while others maintain client-side interactivity.

In technical terms, SSCs allow certain React components to run exclusively on the server, generating HTML that is sent to the client ready-made, without needing to include the JavaScript code of those components in the bundle. Components that do need interactivity are marked with `"use client"` and behave as we've always known in React.

Let's see a simple example. Traditionally, to show a list of products in a SPA, you would do something like this:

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

  if (loading) return <div>Loading...</div>;

  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

With Server Components, you could do this:

```jsx
// This component runs on the server
async function ProductList() {
  const products = await db.getProducts(); // Direct query
  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

The user directly receives the HTML with the product list, without loading states or additional requests. Sounds sensible, right? On paper, it's a brilliant idea.

### The problem of cognitive complexity

This is where my reservations begin. In the introduction to this book, I talked about how good architecture should reduce the cognitive load on developers. SSCs do exactly the opposite.

With a traditional SPA, the mental model is simple: all your code runs on the client. You know you can use `useState`, `useEffect`, handle events, and all React tools work as you expect. You have a consistent and predictable execution environment.

With SSCs, suddenly you have to keep two completely different contexts in your head. Does this component run on the server or client? Can I use this hook here? How do I pass data between a server component and a client component? You constantly have to switch between two different mental models and remember the specific limitations of each environment.

I've seen experienced React developers—people who have been working with the library for years—get stuck for hours because they tried to use `useState` in a Server Component, or because they didn't understand why a certain library didn't work on the server.

This artificial division between "server" and "client" components adds a mental barrier that didn't exist before. Instead of thinking about components as abstractions that encapsulate logic and presentation, now you have to think about where they execute, what they can and can't do, and how they communicate with each other.

### An example that made me reflect

A few months ago I was working on a project where we tried to use SSCs for an internal management application. Nothing very complex: a list of users, forms to edit them, a dashboard with some basic metrics.

In theory, the user list was perfect for a Server Component: data that comes from the database, displayed in a table, not much interactivity. But when we tried to add apparently simple functionalities like filters, sorting, or pagination, everything became exponentially complicated.

Should the filters be a Client Component that communicates with the list's Server Component? How do we manage the filter state? Do we make the entire page a Client Component and lose the advantages of SSCs? Do we use URL parameters and Server Actions?

Problems that in a SPA are solved in minutes with a `useState` and a `filter`, suddenly required complex architectural decisions. Simple tasks became design problems that required rethinking the entire application structure.

In the end, most components ended up being Client Components because they needed some type of interactivity. And when most of your application is Client Components, what's really the benefit of all that additional complexity?

### The testing and tooling problem

Another aspect that frustrated me enormously was testing. In a SPA, I have mature tools and established patterns. Jest works perfectly, React Testing Library is predictable, and I can mock APIs in a simple way.

With SSCs, suddenly you have to test components that make direct database calls. How do you mock a call to `db.getProducts()`? How do you simulate database errors? How do you test the interaction between Server and Client Components?

The tooling ecosystem hasn't evolved at the same pace as the technology. Many of the tools and practices we took for granted simply don't work, or require complex and framework-specific configurations.

### When SSCs do work

I don't want to be completely unfair. I've seen cases where SSCs really shine.

Landing pages are the perfect example. You have mostly static content: testimonials coming from your database, prices calculated in real time, blog articles. The only real interactivity is perhaps a contact form or a subscription button. In this context, SSCs are the most efficient solution for the specific problem.

They also work well on traditional e-commerce sites. A product page can show information, images, reviews, all rendered on the server. You only need Client Components to add to cart or select variants. The result is a page that loads fast, has good SEO, and converts better.

But notice that these cases have something in common: they are applications where most of the content is informational and interactivity is minimal and very specific. That is, cases where the division between server and client makes sense naturally.

### The problem with "real" applications

When you try to apply SSCs to more complex applications—dashboards, management applications, internal tools—that's where things go wrong.

Think about a typical company dashboard: updating charts, forms with dynamic validation, tables with filters, modals for editing information, real-time notifications. In this context, practically everything needs to be a Client Component because everything requires interactivity.

What's the point of having Server Components if 80% of your application is going to be Client Components? You adopt all the complexity of a hybrid model without getting the main benefits.

Additionally, in complex applications, state management becomes crucial. You need to share information between components, handle data caching, synchronize updates. The patterns we know and work well in SPAs (Context API, Redux, Zustand) don't easily translate to the hybrid world of SSCs.

I've worked on SPA dashboards that, after the initial load, feel instantaneous in their response. Users prefer to wait 3-4 seconds at the beginning and then have a completely smooth experience, rather than have a fast initial load followed by constant delays while navigating through the application.

### The vendor lock-in issue

Here's something that especially concerns me. SSCs aren't something you can gradually add to your existing React application. You need Next.js 13+ and, in practice, you'll probably deploy on Vercel for everything to work without headaches.

This creates considerable technological dependency. To implement SSCs, you must commit to a specific stack and particular infrastructure.

I've seen teams that started with SSCs and then realized they needed functionalities that weren't available or were very complex to implement. Migrating backward isn't simple: you've structured your entire application thinking about the server/client division, you've used Server Actions, your deployment is configured for SSCs. It's a considerable investment that can't be easily undone.

### Is it just resistance to change?

I've asked myself several times if my skepticism is simply resistance to change. As developers, sometimes we cling to the familiar because it works and we don't want to deal with the learning curve of something new.

But after reflecting, I think my criticism goes beyond that. It's not that SSCs are "different," but that they add complexity without solving fundamental problems in many use cases.

If I compare my experience developing with SSCs versus developing traditional SPAs, team productivity is clearly lower with SSCs. We take longer to implement features, we have more unexpected bugs, and debugging is more complex. This might improve with time and experience, but for now, the cost/benefit doesn't convince me.

### My personal recommendation

After this experience, my recommendation is pragmatic:

**If you're building a landing page, a blog, a documentation site, or a primarily informational application with little interactivity**, SSCs can be an excellent option. The benefits in performance, SEO, and user experience are clear.

**If you're building a complex application with lots of interactivity, state management, dynamic forms, and complex business logic**, probably a well-architected SPA will give you better long-term results. It will be easier to maintain, the team will be more productive, and you'll have more technological flexibility.

**And if you're not sure which category your project falls into**, start with a SPA. It's easier to migrate from SPA to SSCs in the future than the other way around, and you'll have the advantage of a mature and well-understood tooling ecosystem.

### What does the future hold?

SSCs are a young technology. It's possible that in a few years we'll see tools that better abstract complexity, libraries that facilitate hybrid state management, and frameworks that make the transition between server and client more transparent.

It's also possible that we'll discover new patterns and better practices that make SSCs more attractive for complex applications. Or maybe we'll realize that, like many other technologies in our field, they have a specific niche but aren't the universal solution some promised.

What I am clear about is that, as software architects, our responsibility is to choose the right tools for each specific problem, not get carried away by the technological trends of the moment. SSCs can be a useful tool for specific cases, but not necessarily the only or most important one.

As I always tell my team: the best architecture is the one that solves your specific problems with the least possible complexity. And for now, for most applications I've built, SPAs still win that battle.