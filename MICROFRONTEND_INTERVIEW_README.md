# Micro Frontend Interview Notes

## 1) Core definition

A micro frontend is an independently owned frontend application that:

- has its own build pipeline
- has its own deploy lifecycle
- is split by business or domain boundary
- is composed into one product at runtime

Important: a React component folder inside a single SPA is not a micro frontend. It is just modular architecture.

A true micro frontend is a boundary at the application level, not just a folder structure.

---

## 2) Why teams move to micro frontends

### Classic pain point

A large product may have:

- 25+ frontend modules
- 3 teams owning different features
- one single frontend release cycle
- frequent deployment
- team A ships feature 1
- team B ships feature 2
- same release window, same build pipeline, same risk

This creates a huge blast radius.

### Result

- release coordination becomes painful
- one small bug can block the whole frontend
- teams are tightly coupled
- deployment risks are shared across all teams

### Business need

We need:

- independent release cycles
- clear domain ownership
- decoupled delivery
- lower blast radius

This is the reason micro frontends exist.

---

## 3) What is a good boundary for splitting UI ownership

A micro frontend should be split by domain or business capability, not by technical layer alone.

Examples:

- products
- cart
- checkout
- user profile
- admin dashboard
- billing

Not good boundaries:

- components folder
- shared utilities
- common styling layer
- backend service ownership mapped directly to frontend

The rule is:

- one team owns one business domain
- that team owns the route, UI, data contracts, and deployment for that domain

---

## 4) How do you split UI ownership

Common approach:

- each team owns a dedicated frontend app or remote
- each app exposes only the features it owns
- host/shell app composes them at runtime
- routes are mapped to domains, not to technical pages only

Example:

- Product team owns `/products`
- Cart team owns `/cart`
- Checkout team owns `/checkout`
- Host app acts like a shell

This creates clear ownership and reduces cross-team dependency.

---

## 5) Is backend microservices equal to micro frontends?

No.

This is a very common misconception.

Backend microservices:

- separate services
- separate APIs
- separate deployment units
- service-level architecture

Micro frontends:

- separate frontend apps or modules
- separate frontend delivery units
- composed into a single user experience

A backend microservice architecture does not automatically mean a frontend should be split into micro frontends.

Micro frontends are only useful when the frontend itself becomes large, cross-team, and difficult to release together.

---

## 6) When micro frontends are not a good idea

Micro frontends are usually not a fit for:

- small team
- internal dashboard with a single owner
- small product with 2–5 screens
- low release frequency
- low complexity

In these cases, a single React app or monolith is simpler and cheaper.

A good rule:

- if the app is small and stable, keep it as one app
- if the app is big and several teams own different domains, split it

---

## 7) How do MFEs communicate with each other

Micro frontends usually communicate through a few standard patterns.

### A. Shared contracts

Shared package or shared library with:

- event names
- types
- storage keys
- API contracts
- constants

Example:

- `CART_ADD_EVENT`
- `CART_STORAGE_KEY`
- `CartItem` type

This keeps communication stable across domains.

### B. Browser events / custom events

Example:

- product remote emits a `cart:add` event
- host or other remote listens to that event

This is great for loosely coupled UI communication.

### C. Shared state or external store

Sometimes a shared browser store or a shared runtime state is used for cross-app communication.

### D. API calls

MFEs can call the same backend APIs or backend events and keep their domain data separate.

### E. URL and route-based integration

The host shell can navigate to a specific remote route, and each remote owns its page or section.

Important:

- communication should be explicit
- avoid hidden coupling between apps
- prefer contracts and events over direct DOM tricks

---

## 8) What happens if one remote fails to load

This is one of the most important architecture questions.

A good design should handle partial failure gracefully.

### Recommended approach

- host should detect remote loading failure
- show a fallback UI or placeholder
- keep the rest of the app working
- ideally log the failure and alert the team

Examples:

- remote product list fails to load => show "Products unavailable"
- cart remote fails => show empty cart or disabled checkout flow
- host still loads the rest of the app

### Design principle

Micro frontends reduce blast radius, but they do not remove failure risk.

The shell must be resilient.

A remote failing should not crash the whole application.

---

## 9) How do you deploy independently

Each remote should be deployable independently.

### Pattern

- each remote has its own build
- each remote has its own deploy pipeline
- each remote publishes its own assets or bundle
- host consumes remote entry URLs

Example:

- products remote at `http://localhost:3001/remoteEntry.js`
- cart remote at `http://localhost:3002/remoteEntry.js`
- host loads them by URL at runtime

The host is not bundling all feature code together.

This gives:

- independent release cadence
- domain ownership
- lower risk of a single deployment blocking everything

---

## 10) How does the shell/host load remotes by URL

This is the runtime composition model.

### Flow

1. Host app knows the remote URL.
2. Host has a remote registry entry like:
   - products remote
   - cart remote
3. Host loads the remote entry script by URL.
4. Runtime exposes the module to the shell.
5. Host renders the remote component dynamically.

Example logic:

- `products: { entry: "http://localhost:3001/remoteEntry.js" }`
- `cart: { entry: "http://localhost:3002/remoteEntry.js" }`

At runtime, the shell pulls those files and composes them into one page.

This is different from a single monolithic bundle.

---

## 11) Important interview answer: what is the real purpose

The real purpose of micro frontends is not “splitting code into many apps for fun.”

It is to reduce release coupling and improve product ownership.

We use micro frontends when:

- many teams work on one product
- each team owns a different business domain
- release cycles are becoming tightly coupled
- a single frontend monolith is too heavy to manage

---

## 12) Best short interview answer

> Micro frontend is an architectural approach where different parts of a frontend product are owned, built, and deployed independently, then composed together at runtime. It helps reduce release coupling, improve team ownership, and let domain teams move independently. The key is not to split by component folder, but by business capability and deployment boundary.

---

## 13) Best answer for the failure question

> If one remote fails to load, the host should degrade gracefully. It should show a fallback state, keep the rest of the page alive, and let the user continue using the healthy parts of the app. We design for partial failure, not all-or-nothing frontend outages.

---

## 14) Best answer for domain ownership

> We decide ownership by business domain. For example, product listing is owned by the products team, cart by the cart team, checkout by checkout team. Each domain owns its app lifecycle, route responsibility, and contract boundary. The shell only composes the experience.

---

## 15) Best answer for communication

> MFEs communicate through shared contracts, browser events, and stable APIs rather than direct DOM coupling. We prefer explicit event contracts and TypeScript/shared constants so that each remote remains independent but can still exchange data safely.

---

## 16) Best answer for deployment model

> Each remote is independently built and deployed. The shell loads the remote entry URLs at runtime. This allows team A and team B to release at different times without forcing a single global frontend release.

---

## 17) How does Module Federation relate to micro frontends?

### Question

How does Module Federation help in a micro frontend architecture?

### Answer

Module Federation and micro frontends are complementary. Micro frontends define the architecture and ownership model, while Module Federation is the technical mechanism that lets multiple independently built apps share runtime behavior.

In a micro frontend setup:

- each app owns a business domain
- each app builds its own bundle
- each app exposes selected modules
- the host loads those remote bundles dynamically
- shared dependencies such as React are kept consistent

So the micro frontend is the strategy, and Module Federation is the runtime plumbing that makes it work.

This is why this repo uses Vite + Module Federation:

- `products` exposes `./ProductList`
- `cart` exposes `./Cart`
- host loads both at runtime
- they appear as part of one unified application

The host does not merge all code into a single bundle. It loads them as separate runtime units and composes them together.

---

## 18) How does Module Federation work under the hood?

### Question

How does Module Federation work under the hood?

### Answer

Under the hood, Module Federation does three important things:

1. It creates a remote entry file.
   - A remote app exposes selected modules using `exposes`
   - for example, `./ProductList` or `./Cart`
   - the build generates a `remoteEntry.js` file

2. It lets a host app consume that remote entry at runtime.
   - the host declares remotes in its config
   - it points to the remote URL such as `http://localhost:3001/remoteEntry.js`
   - the browser loads that entry as a module

3. It manages shared dependencies.
   - React, React DOM, and other libraries can be shared via the `shared` block
   - singleton mode ensures a single version is used across the whole app
   - this avoids duplicate React instances and hook mismatch issues

The runtime flow is roughly:

- remote app builds a federated bundle
- remote exposes modules through a manifest/entry file
- host requests the remote entry by URL
- host resolves the exposed module
- remote module is executed in the browser through the shared runtime
- shared dependencies are resolved from the common scope if they are already available

This is why we set:

- `singleton: true`
- `requiredVersion`
- `shareScope: "default"`

These settings help the runtime keep dependency versions consistent across all apps.

In simple terms, Module Federation turns multiple builds into one runtime composition layer.

---

## 19) Useful references and articles

These are the best references to understand Module Federation and micro frontends deeper:

- Module Federation official docs: https://module-federation.io/
- Webpack Module Federation docs: https://webpack.js.org/concepts/module-federation/
- LogRocket article on micro frontends + Module Federation: https://blog.logrocket.com/building-micro-frontends-webpack-module-federation/
- Vite + Module Federation plugin README: https://github.com/module-federation/vite/blob/main/README.md
- Vite integration docs: https://module-federation.io/integrations/build-tool/vite

### Short takeaway from these articles

They all explain the same core idea:

- separate builds
- shared runtime dependencies
- runtime loading of remote modules
- independent deployment with one composed application experience

---

## 20) Final summary

Micro frontends are useful when:

- multiple teams own different product domains
- deployment needs to be independent
- the frontend has grown too large for one release cycle
- the blast radius of a bug is too large

Micro frontends are not useful when:

- the app is small
- the team is small
- the product is simple and stable
- there is no real need for separate ownership or independent deployment

The real goal is not fragmentation. The real goal is autonomy with controlled integration.

---

## 21) Example from this repo

This project demonstrates a modern React micro frontend model using Vite + Module Federation:

- Host app loads remote modules at runtime
- Product app exposes its UI as a remote
- Cart app exposes its UI as a remote
- Shared package defines common contracts and events
- React is shared as a singleton to avoid duplicate instances

This is a strong example of a runtime-composed micro frontend system.
