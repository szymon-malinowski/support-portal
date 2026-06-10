###### Themen

Routing-Grundlagen mit TanStack Router

- Einführung in Routing in Single Page Applications (SPAs)
- Was TanStack Router ist und wofür er verwendet wird
- Überblick über file-based und code-based Routing
- Einbindung und Grundkonfiguration von TanStack Router in ein React-Projekt

Routen-Definition

- Einfache Routen definieren
- Rolle von `createRootRoute` und `createRouter`
- Grundidee eines Route Trees


# 🧭 Routing-Grundlagen mit TanStack Router

Routing bedeutet in einer React-Anwendung, dass die URL mit dem sichtbaren Inhalt der App verbunden wird. Wenn also in der Adresszeile `/`, `/about` oder `/users/42` steht, entscheidet der Router, welche Komponenten angezeigt werden sollen. In einer modernen React-App ist das wichtig, weil Nutzerinnen und Nutzer erwarten, dass Links, Zurück-/Vorwärts-Buttons, Lesezeichen und direkt eingegebene URLs sauber funktionieren.

In einer **Single Page Application** — also einer SPA — wird beim Wechsel zwischen Ansichten normalerweise **nicht** jedes Mal eine komplett neue HTML-Seite vom Server geladen. Stattdessen bleibt die Anwendung im Browser aktiv, und nur der relevante Teil der Oberfläche wird neu gerendert. Die URL kann dabei trotzdem geändert werden, typischerweise über die History API des Browsers ([Working with the History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API/Working_with_the_History_API)).

Ein Router übernimmt dabei mehr als nur „Seite A oder Seite B anzeigen“. Er kümmert sich unter anderem darum,

- welche Route zu einer URL passt,
- welche Komponenten als Layouts und Unterseiten verschachtelt werden,
- wie Navigation innerhalb der App funktioniert,
- wie Daten an Routen gebunden werden können,
- und wie die URL typensicher mit Parametern und Suchparametern zusammenarbeitet.

TanStack Router ist genau für diese Aufgaben gebaut und legt dabei besonderen Wert auf **Typsicherheit**, **verschachtelte Routen**, **Layouts**, **Datenladen** und eine sehr klare Routenstruktur ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).



<br>
<br>
<br>
## 🌐 Einführung in Routing in Single Page Applications (SPAs)

Stell dir eine klassische Website vor: Du klickst auf einen Link, der Browser lädt eine neue HTML-Seite vom Server, und der ganze Bildschirm wird neu aufgebaut. Bei einer SPA ist das anders. Die App wird meist einmal geladen, und danach übernimmt JavaScript im Browser die Navigation.

Das hat mehrere Vorteile:

- Die App fühlt sich schneller und flüssiger an.
- Übergänge zwischen Ansichten wirken „app-artig“.
- UI-Zustände und Layouts lassen sich besser wiederverwenden.
- Navigation kann feiner gesteuert werden.

Damit das sauber funktioniert, muss die URL trotzdem sinnvoll bleiben. Warum? Weil die URL ein zentraler Teil der Benutzerführung ist:

- Sie macht Ansichten direkt aufrufbar.
- Sie erlaubt das Teilen von Links.
- Sie funktioniert mit Browser-Historie.
- Sie hilft Suchmaschinen und Analyse-Tools, je nach Architektur.

Ohne Routing hätte eine SPA oft nur „eine einzige Seite“ aus Sicht der URL. Dann wäre zum Beispiel nicht klar, ob die App gerade die Startseite, eine Profilansicht oder eine Detailseite anzeigen soll. Routing schafft hier die Verbindung zwischen **URL-Zustand** und **UI-Zustand**.

Ein Router beobachtet also im Kern zwei Dinge:

1. **Welche URL ist gerade aktiv?**
2. **Welche Komponenten gehören zu dieser URL?**

Wenn sich die URL ändert, sucht der Router die passende Route und rendert die zugehörige Komponente. In React geschieht das nicht durch manuelles DOM-Hantieren, sondern indem React einfach die passende Komponentenstruktur rendert.

Ein wichtiger Punkt: In einer SPA bedeutet Routing nicht nur „zwischen Seiten springen“. Es bedeutet auch:

- Layouts gemeinsam nutzen,
- Unteransichten ineinander verschachteln,
- dynamische URL-Teile wie `/users/42` verarbeiten,
- Suchparameter wie `?page=2&sort=name` auslesen,
- Fehler- und Ladezustände pro Route abbilden.

Genau hier wird ein moderner Router wie TanStack Router besonders wertvoll.



<br>
<br>
<br>
## 🧩 Was TanStack Router ist und wofür er verwendet wird

**TanStack Router** ist eine Routing-Bibliothek für React, die für moderne, typensichere Anwendungen entwickelt wurde. Sie stammt aus demselben Ökosystem wie TanStack Query und andere TanStack-Werkzeuge. Der Router ist darauf ausgelegt, dass Routen, Parameter, Navigation, Suchparameter und Datenfluss eng zusammenpassen und möglichst viele Fehler schon zur Entwicklungszeit auffallen ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

Das Besondere an TanStack Router ist nicht nur, **dass** er Routen darstellen kann, sondern **wie** er das tut:

- Er arbeitet mit einem klaren **Route Tree**, also einer Baumstruktur von Eltern- und Kindrouten.
- Er unterstützt **verschachtelte Layouts** sehr natürlich.
- Er kann URLs und Parameter **typensicher** behandeln.
- Er passt gut zu komplexeren React-Anwendungen, in denen Routing mehr ist als nur Seitenwechsel.

Ein einfaches mentales Modell ist:

- Die URL ist die Adresse.
- Der Router ist der Übersetzer.
- Der Route Tree ist der Plan, der sagt, welche Teile der Oberfläche zu welcher Adresse gehören.

TanStack Router wird typischerweise verwendet, um in React-Anwendungen:

- Seiten und Unterseiten zu definieren,
- Layouts aufzubauen,
- Navigationslogik bereitzustellen,
- dynamische Segmente wie IDs zu verarbeiten,
- Suchparameter strukturiert auszulesen,
- und den gesamten Navigationsfluss sauber zu organisieren.

Gerade in React 19 ist das angenehm, weil du den Router wie jeden anderen zentralen Provider am Wurzelpunkt deiner Anwendung einhängst. Die eigentliche UI bleibt weiterhin ganz normales React — du kombinierst also keine fremde Architektur mit React, sondern erweiterst React um eine strukturierte URL-gesteuerte Navigation.



<br>
<br>
<br>
## ⚖️ Überblick über dateibasiertes und codebasiertes Routing

TanStack Router unterstützt grundsätzlich zwei Wege, Routen zu definieren:

- **dateibasiertes Routing** (*file-based routing*)
- **codebasiertes Routing** (*code-based routing*)

Beide Varianten sind offiziell vorgesehen ([File-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing)) ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

Der Unterschied liegt vor allem darin, **wo** du deine Routen beschreibst.

| Ansatz | Grundidee | Vorteil | Typischer Einsatz |
|---|---|---|---|
| Dateibasiertes Routing | Dateien und Ordner spiegeln die Routenstruktur wider | Sehr übersichtlich, gute Konventionen, große Projekte bleiben besser organisiert | Wenn du eine klare Ordnerstruktur möchtest |
| Codebasiertes Routing | Routen werden direkt mit Funktionen im Code erstellt | Maximal explizit und flexibel | Wenn du volle Kontrolle im Code bevorzugst |

### 🗂️ Dateibasiertes Routing verstehen

Beim dateibasierten Routing definierst du die Routen über Dateien in einem bestimmten Ordner, typischerweise `src/routes`. Die Dateinamen und Ordnerstruktur bestimmen dann, welche URL-Pfade entstehen. TanStack Router kann daraus automatisch einen Route Tree erzeugen ([File-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing)).

Ein sehr einfaches Beispiel für so eine Struktur könnte so aussehen:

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

Die Idee dahinter ist:

- `__root.tsx` ist die Wurzelroute der App.
- `index.tsx` ist oft die Index- oder Startansicht.
- `about.tsx` steht für eine Route wie `/about`.
- `$userId.tsx` steht für eine dynamische Route wie `/users/42`.

Das ist bequem, weil die Projektstruktur direkt zeigt, wie die Navigation aufgebaut ist. Gerade Teams finden das oft leichter lesbar.

### 💻 Codebasiertes Routing verstehen

Beim codebasierten Routing schreibst du alle Routen direkt in TypeScript oder JavaScript. Du benutzt dafür Funktionen wie `createRootRoute`, `createRoute` und `createRouter`. Die Route-Struktur entsteht also nicht aus dem Dateisystem, sondern aus deinem Code ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

Das ist besonders nützlich, wenn du die Beziehungen zwischen Routen sehr bewusst und explizit definieren möchtest. Du siehst dann in einer Datei oder in wenigen Router-Dateien sehr klar:

- welche Route die Elternroute ist,
- welche Pfade es gibt,
- welche Komponenten gerendert werden,
- und wie der Route Tree zusammengesetzt wird.

### 🔍 Wann welcher Ansatz sinnvoll ist

Dateibasiertes Routing fühlt sich oft natürlicher an, wenn deine Anwendung viele Seiten und eine klare Ordnerstruktur hat. Codebasiertes Routing fühlt sich oft besser an, wenn du die Router-Logik stärker im Code kontrollieren möchtest oder zunächst die Grundlagen wirklich verstehen willst.

Für das **Verstehen der Basics** ist codebasiertes Routing oft ideal, weil man jede Beziehung im Code direkt sieht. Deshalb eignet es sich sehr gut, um die Rollen von `createRootRoute`, `createRouter` und dem Route Tree sauber zu lernen.



<br>
<br>
<br>
## 🛠️ Einbindung und Grundkonfiguration von TanStack Router in ein React-Projekt

Die Grundidee der Einbindung ist einfach:

1. Du installierst den Router.
2. Du definierst Routen.
3. Du erzeugst daraus einen Router.
4. Du hängst den Router über `RouterProvider` in deine React-App ein.

TanStack Router stellt dafür die React-spezifischen APIs über das Paket `@tanstack/react-router` bereit ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

### 📦 Installation

Für ein React-Projekt installierst du zunächst das Router-Paket:

```bash
npm install @tanstack/react-router
```

Wenn du später **dateibasiertes Routing** verwenden willst, kommt zusätzlich das offizielle Router-Plugin für deinen Build-Prozess dazu, damit der Route Tree aus deinen Dateien generiert werden kann ([File-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/file-based-routing)).

### 🧱 Minimale Projektstruktur für den Start

Für den Einstieg mit **codebasiertem Routing** reicht zum Beispiel diese Struktur:

```text
src/
  main.tsx
  router.tsx
```

In `router.tsx` definierst du Routen und den Router. In `main.tsx` bindest du ihn in React ein.

### ⚙️ Beispiel für eine Grundkonfiguration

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
      <h1>Meine React-App</h1>
      <Outlet />
    </div>
  )
}

function HomePage() {
  return <h2>Startseite</h2>
}

function AboutPage() {
  return <h2>Über diese App</h2>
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

Hier stecken schon die wichtigsten Bausteine drin:

- `createRootRoute(...)` erstellt die Wurzel deiner Routenstruktur.
- `createRoute(...)` erstellt einzelne konkrete Routen.
- `getParentRoute` verbindet eine Route mit ihrer Elternroute.
- `rootRoute.addChildren(...)` baut daraus einen Route Tree.
- `createRouter(...)` erzeugt die eigentliche Router-Instanz.
- Die `declare module`-Erweiterung registriert den Router für die Typsicherheit im TanStack-Router-System, damit Links, Parameter und weitere Router-Funktionen korrekt typisiert werden können ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

Wichtig ist auch `Outlet`. `Outlet` ist die Stelle im Layout, an der die aktuell passende Kindroute gerendert wird. Ohne `Outlet` würdest du zwar das Layout sehen, aber nicht die darunterliegende Route ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

### ⚛️ Den Router in React 19 einhängen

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

`createRoot` ist der normale Einstiegspunkt zum Rendern einer React-Anwendung im Browser ([createRoot](https://react.dev/reference/react-dom/client/createRoot)). `RouterProvider` sorgt dafür, dass alle Komponenten innerhalb deiner App Zugriff auf den Router und die aktuelle Route haben ([RouterProvider component](https://tanstack.com/router/latest/docs/framework/react/api/router/RouterProviderComponent)).

### 🔄 Wie diese Grundkonfiguration arbeitet

Sobald deine App startet, passiert gedanklich Folgendes:

```mermaid
flowchart LR
  A[Browser lädt App] --> B[React rendert RouterProvider]
  B --> C[Router liest aktuelle URL]
  C --> D[Passende Route wird im Route Tree gefunden]
  D --> E[RootLayout wird gerendert]
  E --> F[Outlet rendert die passende Kindroute]
```

Wenn die URL `/` ist, wird `HomePage` im `Outlet` angezeigt. Wenn die URL `/about` ist, wird `AboutPage` im `Outlet` angezeigt. Das Layout `RootLayout` bleibt dabei erhalten. Genau dieses Prinzip ist die Grundlage für verschachtelte Routen und wiederverwendbare Layouts.



<br>
<br>
<br>
# 🗺️ Routen-Definition

Routen-Definition bedeutet bei TanStack Router nicht einfach nur „eine URL bekommt eine Komponente“. Der Router denkt in einer **hierarchischen Struktur**. Deshalb definiert man nicht nur einzelne Pfade, sondern auch ihre Beziehungen zueinander.

Das ist wichtig, weil echte Anwendungen selten aus komplett unabhängigen Seiten bestehen. Meist gibt es:

- ein gemeinsames App-Layout,
- Navigationsleisten,
- Seitenbereiche,
- Unteransichten,
- Detailseiten unterhalb einer Übersicht.

Genau dafür ist die Routenstruktur von TanStack Router gemacht.



<br>
<br>
<br>
## 🛣️ Einfache Routen definieren

Eine einfache Route besteht im Kern aus drei Dingen:

- einem **Pfad**,
- einer **Elternroute**,
- und einer **Komponente**, die gerendert werden soll.

Mit TanStack Router definierst du solche Routen typischerweise mit `createRoute`.

### 📄 Einfaches Beispiel mit zwei Routen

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
        <Link to="/">Start</Link>
        <Link to="/about">About</Link>
      </nav>

      <hr />

      <Outlet />
    </div>
  )
}

function HomePage() {
  return <p>Das ist die Startseite.</p>
}

function AboutPage() {
  return <p>Das ist die About-Seite.</p>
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

### 🔍 Was an diesem Beispiel wichtig ist

`homeRoute` und `aboutRoute` sind **Kindrouten** der `rootRoute`. Das bedeutet: Beide werden innerhalb des Layouts der Root Route dargestellt. Deshalb bleibt die Navigation im Beispiel sichtbar, egal ob du auf der Startseite oder der About-Seite bist.

Die Pfade funktionieren dabei so:

- `path: '/'` steht hier für die Startseite.
- `path: 'about'` ergänzt sich unter der Root Route zu `/about`.

Die Navigation mit `Link` ist wichtig, weil du in einer SPA nicht einfach rohe `<a>`-Tags verwenden willst, wenn der Router die Navigation kontrollieren soll. Router-Links können sauber mit dem Routing-System zusammenarbeiten und vermeiden unnötige Voll-Reloads der Seite ([TanStack Router Overview](https://tanstack.com/router/latest/docs/framework/react/overview)).

### 🧠 Das eigentliche Prinzip hinter einer einfachen Route

Jede Route beantwortet im Kern diese Frage:

> Wenn die URL zu meinem Pfadmuster passt, **welche Komponente** soll angezeigt werden, und **unter welchem Layout** soll sie erscheinen?

Das ist der Grund, warum TanStack Router nicht nur Pfade, sondern immer auch Eltern-Kind-Beziehungen ernst nimmt. Eine Route lebt nicht isoliert, sondern fast immer in einer Struktur.



<br>
<br>
<br>
## 🧱 Rolle von `createRootRoute` und `createRouter`

Diese beiden Funktionen sind absolute Kernstücke von TanStack Router.

### 🏠 `createRootRoute`: die Wurzel der gesamten Routenstruktur

`createRootRoute` definiert die **oberste Route** deiner Anwendung. Sie ist nicht einfach nur „die Route für `/`“, sondern die strukturelle Wurzel, unter der alle anderen Routen hängen ([createRootRoute function](https://tanstack.com/router/latest/docs/framework/react/api/router/createRootRouteFunction)).

Das ist ein sehr wichtiger Unterschied:

- Die **Root Route** ist die Wurzel des Baums.
- Die **Startseiten-Route** mit `/` ist nur eine mögliche Kindroute darunter.

Die Root Route eignet sich ideal für Dinge, die überall in deiner App vorhanden sein sollen, zum Beispiel:

- ein globales Layout,
- Header und Navigation,
- Footer,
- gemeinsame Fehlergrenzen,
- gemeinsame Kontexte oder Layout-Container.

Oft enthält die Root Route deshalb ein `Outlet`. Dieses `Outlet` ist der Platzhalter für die aktuell aktive Kindroute.

Ein typisches mentales Bild ist:

```mermaid
graph TD
  A[Root Route<br/>globale Hülle] --> B[Index Route /]
  A --> C[About Route /about]
  A --> D[Users Route /users]
```

Die Root Route ist also die Hülle, nicht die eigentliche „Inhaltsseite“.

### ⚙️ `createRouter`: die ausführbare Router-Instanz

Mit `createRouter` erzeugst du aus deinem Route Tree die eigentliche Router-Instanz ([createRouter function](https://tanstack.com/router/latest/docs/framework/react/api/router/createRouterFunction)).

Erst ab diesem Moment wird aus deiner Routenbeschreibung ein Objekt, das tatsächlich mit der App arbeiten kann. Dieses Objekt weiß dann zum Beispiel:

- welche Routen es gibt,
- wie sie zusammenhängen,
- wie URLs gematcht werden,
- wie Navigation verarbeitet wird.

Ohne `createRouter` hast du also nur eine Beschreibung der Routen. Mit `createRouter` hast du einen echten Router, den du an `RouterProvider` übergeben kannst.

### 🔗 Zusammenspiel der beiden Funktionen

Man kann sich das so vorstellen:

- `createRootRoute` legt das Fundament.
- weitere `createRoute`-Aufrufe bauen Zimmer und Flure.
- `addChildren` verbindet alles zu einem Hausplan.
- `createRouter` macht aus diesem Plan das tatsächlich benutzbare Navigationssystem.

In Code sieht dieses Zusammenspiel meistens so aus:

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

Ohne `rootRoute` hättest du keine klare gemeinsame Wurzel. Ohne `createRouter` könnte deine React-App den Route Tree nicht verwenden.



<br>
<br>
<br>
## 🌳 Grundidee eines Route Trees

Der **Route Tree** ist eine Baumstruktur, in der jede Route an ihrer passenden Stelle in einer Hierarchie hängt. TanStack Router baut seine Logik ganz bewusst auf diesem Modell auf, weil Routing in echten Anwendungen fast immer hierarchisch ist ([Code-Based Routing](https://tanstack.com/router/latest/docs/framework/react/routing/code-based-routing)).

Ein Baum bedeutet:

- Es gibt eine Wurzel.
- Es gibt Elternrouten.
- Es gibt Kindrouten.
- Kinder werden innerhalb ihrer Eltern gerendert.

Das ist exakt das, was du in einer App mit Layouts und Unterseiten brauchst.

### 🌱 Warum ein Baum sinnvoll ist

Nehmen wir an, du hast eine App mit:

- einer globalen Navigation,
- einer Benutzerübersicht unter `/users`,
- und einzelnen Benutzerdetailseiten unter `/users/42`.

Dann möchtest du typischerweise:

- auf allen Seiten die globale Navigation sehen,
- im Bereich `/users` vielleicht eine eigene Bereichsstruktur haben,
- und innerhalb dieses Bereichs die Details rendern.

Das lässt sich mit einem Route Tree sehr sauber ausdrücken.

### 🗺️ Beispiel für einen Route Tree

```mermaid
graph TD
  A["rootRoute"] --> B["indexRoute: /"]
  A --> C["aboutRoute: /about"]
  A --> D["usersRoute: /users"]
  D --> E["usersIndexRoute: /users/"]
  D --> F["userRoute: /users/$userId"]
```

Hier sieht man:

- `rootRoute` ist die Wurzel.
- `aboutRoute` und `usersRoute` sind direkte Kinder.
- `userRoute` ist ein Kind von `usersRoute`.

Das ist mehr als reine Optik. Diese Struktur beeinflusst direkt:

- welche Layouts bestehen bleiben,
- wo `Outlet` gerendert wird,
- wie Pfade zusammengesetzt werden,
- und welche Route „innerhalb“ welcher anderen Route liegt.

### 🧩 Wie der Route Tree im Code entsteht

Im codebasierten Routing erzeugst du den Route Tree typischerweise mit `addChildren(...)`:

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

Damit sagst du dem Router:

- `homeRoute` und `aboutRoute` hängen direkt an der Wurzel,
- `usersIndexRoute` und `userRoute` hängen innerhalb von `usersRoute`.

Diese Struktur ist entscheidend, weil der Router nicht nur einen Pfad matcht, sondern auch die dazugehörige **Verschachtelung** der UI versteht.

### 🪜 Wie daraus verschachtelte Darstellung entsteht

Wenn du eine URL wie `/users/42` aufrufst, denkt der Router nicht nur: „Ah, das ist die Benutzerdetailseite.“ Er denkt eher so:

1. Root Route passt als oberste Hülle.
2. Users Route passt als Bereich.
3. User Route passt als konkrete Unterseite.

Dann rendert React diese Struktur nacheinander über die jeweiligen `Outlet`-Stellen. So entsteht eine verschachtelte UI, die zur verschachtelten URL passt.

### 🧠 Der wichtigste Gedanke zum Route Tree

Der Route Tree ist das Herzstück von TanStack Router, weil er zwei Dinge gleichzeitig beschreibt:

- die **URL-Struktur**
- und die **UI-Struktur**

Genau das macht TanStack Router so stark. In einfachen Routern denkt man oft nur in einzelnen Pfaden. TanStack Router denkt konsequent in **Beziehungen** zwischen Routen. Und diese Beziehungen sind in React extrem wertvoll, weil Komponenten, Layouts und Unteransichten ebenfalls in Beziehungen zueinander stehen.