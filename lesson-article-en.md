###### Topics

Routing fundamentals with TanStack Router

- Introduction to routing in single page applications (SPAs)
- What TanStack Router is and what it is used for
- Overview of file-based and code-based routing
- Integration and basic configuration of TanStack Router in a React project

Route definition

- Defining simple routes
- Role of `createRootRoute` and `createRouter`
- Basic idea of a Route Tree


# 🧭 Routing fundamentals with TanStack Router

Routing in a React application means linking the URL to the visible content of the app. So when the address bar shows `/`, `/about`, or `/users/42`, the router decides which components should be displayed. In a modern React app, this is important because users expect links, back/forward buttons, bookmarks, and directly entered URLs to work smoothly.

In a **single page application** — or SPA — a completely new HTML page is **not** loaded from the server every time the view changes. Instead, the application stays active in the browser and only the relevant part of the UI is re-rendered. The URL can still change, typically via the browser’s History API ([Working with the History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API/Working_with_the_History_API)).

A router is responsible for more than just "showing page A or page B." Among other things, it takes care of:

- which route matches a URL,
- which components are nested as layouts and subpages,
- how navigation inside the app works,
- how data can be bound to routes,
- and how the URL works in a type-safe way with parameters and search params.

TanStack Router is built for exactly these tasks, with a strong focus on **type safety**, **nested routes**, **layouts**, **data loading**, and a very clear route structure ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).



<br>
<br>
<br>
## 🌐 Introduction to routing in single page applications (SPAs)

Imagine a classic website: You click a link, the browser loads a new HTML page from the server, and the entire screen is rebuilt. In a SPA, it’s different. The app is usually loaded once, and after that, JavaScript in the browser takes over navigation.

This has several advantages:

- The app feels faster and smoother.
- Transitions between views feel "app-like."
- UI states and layouts are easier to reuse.
- Navigation can be controlled more granularly.

To make this work cleanly, the URL still needs to make sense. Why? Because the URL is a central part of user guidance:

- It makes views directly accessible.
- It allows sharing of links.
- It works with browser history.
- It helps search engines and analytics tools, depending on the architecture.

Without routing, a SPA would often appear as "a single page" from a URL perspective. Then it wouldn’t be clear, for example, whether the app is currently showing the home page, a profile view, or a detail page. Routing creates the connection between **URL state** and **UI state**.

A router essentially observes two things:

1. **Which URL is currently active?**
2. **Which components belong to this URL?**

When the URL changes, the router finds the matching route and renders the corresponding component. In React, this doesn't happen with manual DOM manipulation but simply by React rendering the appropriate component structure.

One important point: In a SPA, routing doesn't just mean "jumping between pages." It also means:

- Reusing layouts,
- Nesting subviews,
- Handling dynamic URL parts like `/users/42`,
- Reading search params like `?page=2&sort=name`,
- Mapping error and loading states per route.

This is exactly where a modern router like TanStack Router becomes especially valuable.



<br>
<br>
<br>
## 🧩 What TanStack Router is and what it is used for

**TanStack Router** is a routing library for React, designed for modern, type-safe applications. It comes from the same ecosystem as TanStack Query and other TanStack tools. The router is designed so that routes, parameters, navigation, search params, and data flow fit together tightly and as many errors as possible are caught at development time ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

What's special about TanStack Router is not just **that** it can represent routes, but **how** it does this:

- It works with a clear **Route Tree**, a tree structure of parent and child routes.
- It supports **nested layouts** very naturally.
- It can handle URLs and parameters **type-safely**.
- It is suitable for more complex React applications where routing is more than just page switching.

A simple mental model:

- The URL is the address.
- The router is the translator.
- The Route Tree is the plan that says which parts of the UI belong to which address.

TanStack Router is typically used in React applications to:

- Define pages and subpages,
- Build layouts,
- Provide navigation logic,
- Handle dynamic segments like IDs,
- Structurally read out search params,
- And organize the entire navigation flow cleanly.

This is especially pleasant in React 19, because you plug the router in like any other central provider at the root of your application. The actual UI remains plain React — so you’re not mixing in a foreign architecture, just extending React with structured, URL-driven navigation.



<br>
<br>
<br>
## ⚖️ Overview of file-based and code-based routing

TanStack Router fundamentally supports two ways to define routes:

- **File-based routing**
- **Code-based routing**

Both variants are officially supported ([File-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing)) ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

The main difference is **where** you describe your routes.

| Approach | Basic idea | Advantage | Typical usage |
|---|---|---|---|
| File-based routing | Files and folders mirror the route structure | Very clear, good conventions, large projects remain better organized | When you want a clear folder structure |
| Code-based routing | Routes are created directly with functions in code | Maximum explicitness and flexibility | When you prefer full control in code |

### 🗂️ Understanding file-based routing

With file-based routing, you define routes via files in a specific folder, typically `src/routes`. The filenames and folder structure then determine which URL paths are created. TanStack Router can automatically generate a Route Tree from this ([File-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing)).

A very simple example for such a structure might look like this:

```text
src/
  routes/
    __root.tsx
    index.tsx
    about.tsx
    users/
      index.tsx
      $userId.tsx
```

The idea behind this is:

- `__root.tsx` is the root route of the app.
- `index.tsx` is often the index or home view.
- `about.tsx` stands for a route like `/about`.
- `$userId.tsx` stands for a dynamic route like `/users/42`.

It’s convenient because the project structure directly shows how navigation is set up. Teams often find this easier to read.

### 💻 Understanding code-based routing

With code-based routing, you write all routes directly in TypeScript or JavaScript. You use functions like `createRootRoute`, `createRoute`, and `createRouter`. The route structure then arises from your code, not from the file system ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

This is especially useful if you want to define the relationships between routes very consciously and explicitly. In one file (or a few router files), you clearly see:

- which route is the parent route,
- which paths exist,
- which components are rendered,
- and how the Route Tree is composed.

### 🔍 When each approach makes sense

File-based routing usually feels more natural if your app has many pages and a clear folder structure. Code-based routing often feels better if you want tighter control over the router logic in code or want to really understand the basics first.

For **understanding the basics**, code-based routing is often ideal because you can see every relationship directly in the code. That’s why it’s especially suited to learning the roles of `createRootRoute`, `createRouter`, and the Route Tree clearly.



<br>
<br>
<br>
## 🛠️ Integration and basic configuration of TanStack Router in a React project

The basic idea of integration is simple:

1. You install the router.
2. You define routes.
3. You generate a router from them.
4. You insert the router via `RouterProvider` into your React app.

TanStack Router provides React-specific APIs via the package `@tanstack/react-router` ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

### 📦 Installation

For a React project, you first install the router package:

```bash
npm install @tanstack/react-router
```

If you want to use **file-based routing** later, you’ll also need the official router plugin for your build process so that the Route Tree can be generated from your files ([File-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing)).

### 🧱 Minimal project structure for getting started

For starting out with **code-based routing**, this structure is sufficient, for example:

```text
src/
  main.tsx
  router.tsx
```

In `router.tsx` you define routes and the router. In `main.tsx` you plug it into React.

### ⚙️ Example of a basic configuration

```tsx
// src/router.tsx
import {
  Outlet,
  createRootRoute,
  createRoute,
  createRouter,
} from '@tanstack/react-router'

function RootLayout() {
  return (
    <div>
      <h1>My React App</h1>
      <Outlet />
    </div>
  )
}

function HomePage() {
  return <h2>Home Page</h2>
}

function AboutPage() {
  return <h2>About This App</h2>
}

const rootRoute = createRootRoute({
  component: RootLayout,
})

const homeRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
  component: HomePage,
})

const aboutRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'about',
  component: AboutPage,
})

const routeTree = rootRoute.addChildren([homeRoute, aboutRoute])

export const router = createRouter({
  routeTree,
})

declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router
  }
}
```

This already contains the most important building blocks:

- `createRootRoute(...)` creates the root of your route structure.
- `createRoute(...)` creates individual specific routes.
- `getParentRoute` links a route to its parent route.
- `rootRoute.addChildren(...)` builds a Route Tree from this.
- `createRouter(...)` creates the actual router instance.
- The `declare module` extension registers the router for type safety in the TanStack Router system, so that links, parameters, and other router functions can be correctly typed ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

`Outlet` is also important. `Outlet` is the place in the layout where the currently matching child route is rendered. Without `Outlet`, you’d see the layout but not the underlying route ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

### ⚛️ Plugging the router into React 19

```tsx
// src/main.tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { RouterProvider } from '@tanstack/react-router'
import { router } from './router'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>,
)
```

`createRoot` is the normal entry point for rendering a React application in the browser ([createRoot](https://react.dev/reference/react-dom/client/createRoot)). `RouterProvider` ensures that all components within your app have access to the router and the current route ([RouterProvider component](https://tanstack.com/router/latest/docs/framework/react/api/router/RouterProviderComponent)).

### 🔄 How this basic configuration works

Once your app starts, conceptually this happens:

```mermaid
flowchart LR
  A[Browser loads app] --> B[React renders RouterProvider]
  B --> C[Router reads current URL]
  C --> D[Matching route is found in the Route Tree]
  D --> E[RootLayout is rendered]
  E --> F[Outlet renders the matching child route]
```

If the URL is `/`, `HomePage` is shown in the `Outlet`. If the URL is `/about`, `AboutPage` is shown in the `Outlet`. The `RootLayout` stays present. This principle is the basis for nested routes and reusable layouts.



<br>
<br>
<br>
# 🗺️ Route definition

Route definition in TanStack Router does not simply mean “a URL gets a component.” The router thinks in a **hierarchical structure**. So you define not only individual paths but also their relationships to each other.

This is important because real applications rarely consist of completely independent pages. Usually, there are:

- a common app layout,
- navigation bars,
- page sections,
- subviews,
- detail pages beneath an overview.

That is exactly what TanStack Router’s route structure is built for.



<br>
<br>
<br>
## 🛣️ Defining simple routes

A simple route basically consists of three things:

- a **path**,
- a **parent route**,
- and a **component** to be rendered.

With TanStack Router, you typically define such routes with `createRoute`.

### 📄 Simple example with two routes

```tsx
import {
  Outlet,
  Link,
  createRootRoute,
  createRoute,
  createRouter,
} from '@tanstack/react-router'

function RootLayout() {
  return (
    <div>
      <nav style={{ display: 'flex', gap: '1rem' }}>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>

      <hr />

      <Outlet />
    </div>
  )
}

function HomePage() {
  return <p>This is the home page.</p>
}

function AboutPage() {
  return <p>This is the about page.</p>
}

const rootRoute = createRootRoute({
  component: RootLayout,
})

const homeRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
  component: HomePage,
})

const aboutRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: 'about',
  component: AboutPage,
})

const routeTree = rootRoute.addChildren([homeRoute, aboutRoute])

export const router = createRouter({
  routeTree,
})
```

### 🔍 What’s important in this example

`homeRoute` and `aboutRoute` are **child routes** of the `rootRoute`. This means both are displayed within the layout of the root route. Therefore, in the example, the navigation remains visible whether you're on the home page or the about page.

The paths work like this:

- `path: '/'` is for the home page.
- `path: 'about'` appends to the root route as `/about`.

Navigation with `Link` is important because in a SPA you don’t want to use raw `<a>` tags if the router should control navigation. Router links integrate cleanly with the routing system and avoid unnecessary full reloads of the page ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

### 🧠 The underlying principle of a simple route

Every route basically answers this question:

> When the URL matches my path pattern, **which component** should be displayed, and **under which layout** should it appear?

That’s why TanStack Router always takes parent-child relationships seriously, not just paths. A route doesn’t live in isolation but almost always in a structure.



<br>
<br>
<br>
## 🧱 Role of `createRootRoute` and `createRouter`

These two functions are absolute core pieces of TanStack Router.

### 🏠 `createRootRoute`: the root of the entire route structure

`createRootRoute` defines the **topmost route** of your application. It’s not just "the route for `/`", but the structural root under which all other routes hang ([createRootRoute function](https://tanstack.com/router/latest/docs/framework/react/api/router/createRootRouteFunction)).

This is a very important difference:

- The **root route** is the tree root.
- The **home page route** with `/` is just one possible child route underneath.

The root route is ideal for things that should be present everywhere in your app, for example:

- a global layout,
- header and navigation,
- footer,
- shared error boundaries,
- shared contexts or layout containers.

The root route usually contains an `Outlet`. This `Outlet` is the placeholder for the currently active child route.

A typical mental image:

```mermaid
graph TD
  A[Root Route<br/>global shell] --> B[Index Route /]
  A --> C[About Route /about]
  A --> D[Users Route /users]
```

So the root route is the shell, not the actual “content page”.

### ⚙️ `createRouter`: the executable router instance

With `createRouter`, you generate the actual router instance from your Route Tree ([createRouter function](https://tanstack.com/router/latest/docs/framework/react/api/router/createRouterFunction)).

It’s only from this moment that your route specification becomes an object that can actually work with the app. This object knows, for instance:

- which routes exist,
- how they relate to each other,
- how URLs are matched,
- how navigation is processed.

Without `createRouter`, you only have a description of the routes. With `createRouter`, you have a real router that you can pass to `RouterProvider`.

### 🔗 How these two functions work together

You can think of it like this:

- `createRootRoute` lays the foundation.
- further `createRoute` calls build rooms and hallways.
- `addChildren` connects everything into a house plan.
- `createRouter` turns this plan into the actual navigation system you use.

In code, this interplay usually looks like this:

```tsx
const rootRoute = createRootRoute({
  component: RootLayout,
})

const homeRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: '/',
  component: HomePage,
})

const routeTree = rootRoute.addChildren([homeRoute])

const router = createRouter({
  routeTree,
})
```

Without `rootRoute`, you would have no clear, common root. Without `createRouter`, your React app couldn’t use the Route Tree.



<br>
<br>
<br>
## 🌳 Basic idea of a Route Tree

The **Route Tree** is a tree structure where every route hangs in its correct place in a hierarchy. TanStack Router deliberately builds its logic on this model, because routing in real-world apps is almost always hierarchical ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

A tree means:

- There is a root.
- There are parent routes.
- There are child routes.
- Children are rendered inside their parents.

This is exactly what you need in an app with layouts and subpages.

### 🌱 Why a tree makes sense

Suppose you have an app with:

- a global navigation,
- a user overview under `/users`,
- and individual user detail pages under `/users/42`.

Typically, you want to:

- see the global navigation on all pages,
- have a dedicated section structure in the `/users` area,
- and render details within this area.

A Route Tree lets you express this very clearly.

### 🗺️ Example of a Route Tree

```mermaid
graph TD
  A["rootRoute"] --> B["indexRoute: /"]
  A --> C["aboutRoute: /about"]
  A --> D["usersRoute: /users"]
  D --> E["usersIndexRoute: /users/"]
  D --> F["userRoute: /users/$userId"]
```

Here you see:

- `rootRoute` is the root.
- `aboutRoute` and `usersRoute` are direct children.
- `userRoute` is a child of `usersRoute`.

This is more than just optics. This structure directly affects:

- which layouts remain present,
- where `Outlet` is rendered,
- how paths are put together,
- and which route is "inside" which other route.

### 🧩 How the Route Tree is built in code

In code-based routing, you typically build the Route Tree using `addChildren(...)`:

```tsx
const routeTree = rootRoute.addChildren([
  homeRoute,
  aboutRoute,
  usersRoute.addChildren([
    usersIndexRoute,
    userRoute,
  ]),
])
```

This tells the router:

- `homeRoute` and `aboutRoute` hang directly off the root,
- `usersIndexRoute` and `userRoute` hang inside `usersRoute`.

This structure is crucial because the router doesn’t just match a path, but also understands the associated **nesting** of the UI.

### 🪜 How this results in nested rendering

When you navigate to a URL like `/users/42`, the router doesn’t just think: “Oh, that’s the user detail page.” Rather, it thinks:

1. Root Route matches as the topmost shell.
2. Users Route matches as a section.
3. User Route matches as a specific subpage.

React then renders this structure in order at each respective `Outlet`. This creates a nested UI that matches the nested URL.

### 🧠 The most important idea about the Route Tree

The Route Tree is the heart of TanStack Router because it expresses two things at once:

- the **URL structure**
- and the **UI structure**

That’s what makes TanStack Router so powerful. In simple routers, you often only think about individual paths. TanStack Router consistently thinks in **relationships** between routes. And these relationships are extremely valuable in React, because components, layouts, and subviews also stand in relations to each other.