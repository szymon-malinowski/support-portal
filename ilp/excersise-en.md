# Individual Learning Phase: Routing Basics with TanStack Router in React 19

## Your Goal

You will build a small React 19 SPA with TanStack Router and set up functional, code-based routing. By the end, you will have:

- Integrated TanStack Router into a React project
- Created a Root Route with a layout
- Defined multiple simple routes
- Built a Route Tree
- Understood the difference between code-based and file-based routing in your project

## What You Need

- Node.js and npm
- A React 19 project, e.g., created with Vite
- An editor
- A browser
- Internet access for package installation and documentation
- Optional: Git for intermediate saves

## Time Schedule

- 0–15 Min.: Prepare project and install TanStack Router
- 15–35 Min.: Create Root Route and basic Router configuration
- 35–60 Min.: Create simple routes and test in browser
- 60–85 Min.: Extend Route Tree and improve layout with navigation
- 85–100 Min.: Outline file-based vs. code-based routing in your project
- 100–120 Min.: Extension tasks or cleanup, review, reflect

## Basic Tasks

### Task 1:

Project start and prepare routing package
**Goal:** You create a clean starting point for your routing example.

**Work Assignment:**
Create a new React 19 project or use an empty existing project. Install TanStack Router and start the application locally. Define a small example idea for your SPA, e.g., "Support Portal", "Course Overview", or "Mini-Dashboard".
Also, create a meaningful basic structure in the `src` folder so you can neatly organize routes and components.

**Expected Result / Target State:**
Your React project runs locally without errors, TanStack Router is installed, and you have a clear project structure for the next tasks.

### Task 2:

Set up Root Route and Router
**Goal:** You understand the role of `createRootRoute` and `createRouter` and integrate the Router correctly.

**Work Assignment:**
Create a Root Route with a common layout. This layout should at least contain:

- A heading for your SPA
- Simple navigation
- An area for page content

Then, set up the Router with `createRouter` and integrate it into the entry point of your React application. Make sure that your app no longer renders just a single component, but runs through the Router.

**Expected Result / Target State:**
Your application uses TanStack Router as the central routing system. You have a Root Route and the rendered content is displayed within a common layout.

### Task 3:

Define simple routes
**Goal:** You create multiple simple pages and connect them via the Router.

**Work Assignment:**
Create at least three simple routes, for example:

- `/` for Home
- `/about-us` or `/about`
- `/contact` or `/support`

Create a separate React component for each route. Add clearly recognizable content to each page so you can immediately see which route is active when navigating. Link the pages via your navigation.

**Expected Result / Target State:**
You can navigate between at least three pages without the application reloading. Each route displays its own content within the Root Layout.

### Task 4:

Build a Route Tree
**Goal:** You practically implement the basic idea of a Route Tree.

**Work Assignment:**
Extend your application with a small sub-area with a common structure, e.g., an "Account", "Help", or "Courses" section.
For this, create a parent route and at least two child routes, for example:

- `/help`
- `/help/faq`
- `/help/contact`

or

- `/account`
- `/account/profile`
- `/account/settings`

Make sure to properly map the parent-child relationship in your Router configuration. Present the area in such a way that you can clearly recognize the structure of the Route Tree in your code.

**Expected Result / Target State:**
Your routing contains not only individual pages but also a logically structured Route Tree with a parent route and at least two child routes.

### Task 5:

Make routing concept visible
**Goal:** You solidify your understanding of code-based and file-based routing using your own project.

**Work Assignment:**
Use your current, code-based routing as a starting point and additionally create a short sketch in a file like `README.md` or `routing-notes.md`:

- Which routes have you currently defined in the code?
- How would a possible file-based folder structure for the same routes look?
- Which parts of your current configuration belong to the Root Route?
- Where do you recognize the Route Tree in your project?

Keep your sketch concise but concretely linked to your current code.

**Expected Result / Target State:**
You have a comprehensible, project-specific overview of how your code-based routing is structured and how the same structure could look file-based.

## Extension Tasks

### Extension Task 1: Highlight active navigation

**Goal:** You make navigation more user-friendly.

**Work Assignment:**
Extend your navigation so that the currently active menu item is clearly recognizable. Use the features of TanStack Router or suitable logic in your navigation links.

**Expected Result / Target State:**
When switching between routes, it is always visible which page is currently active.

### Extension Task 2: Additional layout route for a sub-area

**Goal:** You deepen your understanding of common layouts within a Route Tree.

**Work Assignment:**
Build a separate sub-layout for your sub-area from Task 4, e.g., with an area heading, sub-navigation, or an info section. This layout should only appear within this area, not globally throughout the entire app.

**Expected Result / Target State:**
A part of your application has its own nested layout that is only used for its associated child routes.

### Extension Task 3: Catch faulty route

**Goal:** You improve user guidance for invalid URLs.

**Work Assignment:**
Add a simple "Not Found" page or a similar fallback solution for paths that do not exist in your project. Then, intentionally test an incorrect URL in the browser.

**Expected Result / Target State:**
For an invalid route, the application does not end up in an unclear state but displays a recognizable feedback.

## Important Notes

- In the basic tasks, consciously work with code-based routing.
- After each task, test directly in the browser whether navigation and display work as expected.
- Keep your route names and paths consistent.
- If you encounter errors, first check:
  - if the Router is correctly integrated
  - if parent-child relationships are set correctly
  - if your layout contains an area for subordinate content
- Use short intermediate saves, e.g., via Git commits or by copying functional files.
- If you finish faster, complete the extension tasks in the specified order.

## Reflection Questions

- Why do you need routing in a Single Page Application?
- What role does `createRootRoute` play in your project?
- What role does `createRouter` play?
- Where do you concretely see the Route Tree in your application?
- What was most important when building parent-child routes?
- When would code-based routing be useful for you?
- When might file-based routing be more practical for you?

---