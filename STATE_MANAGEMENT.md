# State Management in Micro Frontends

State management is one of the trickiest parts of a micro-frontend architecture. This guide explains the patterns, trade-offs, and why certain choices work better than others.

---

## 1) Current approach in this repo: Event-driven + SessionStorage

This project uses a **decentralized pattern**:

- cart data lives in `sessionStorage`
- communication happens via browser `CustomEvent`
- each remote has its own local state
- changes are broadcast via events

### How it works

File: `shared/src/index.ts`

```ts
export const CART_ADD_EVENT = "microshop:cart:add";
export const CART_STORAGE_KEY = "microshop-cart";

export function readCartItems(): CartItem[] {
  const raw = sessionStorage.getItem(CART_STORAGE_KEY);
  if (!raw) return [];
  return JSON.parse(raw) as CartItem[];
}

export function writeCartItems(items: CartItem[]) {
  sessionStorage.setItem(CART_STORAGE_KEY, JSON.stringify(items));
}

export function addProductToCart(product: CartAddDetail) {
  const items = readCartItems();
  const existing = items.find((item) => item.id === product.id);

  const next = existing
    ? items.map((item) =>
        item.id === product.id
          ? { ...item, quantity: item.quantity + 1 }
          : item,
      )
    : [...items, { ...product, quantity: 1 }];

  writeCartItems(next);

  window.dispatchEvent(new CustomEvent(CART_ADD_EVENT, { detail: product }));
}
```

### Pros

- **loose coupling** — remotes don't need to share a store
- **simple** — no Redux/Redux-thunk/saga boilerplate
- **independent deployability** — each remote works alone
- **no version conflicts** — no shared library version issues
- **small bundle** — no extra dependencies needed

### Cons

- **no time-travel debugging** — hard to trace what happened
- **no devtools** — Redux has great devtools
- **eventual consistency** — small delay between write and other apps seeing it
- **limited to serializable data** — functions, dates, etc., are tricky
- **session-only** — data is lost on page refresh (can add localStorage for persistence)

### Best for

- small to medium products
- independent remotes with occasional data sharing
- quick prototypes and learning

---

## 2) Why not Redux

Redux is powerful but overkill for micro-frontends for several reasons.

### The Redux problem in MFEs

Redux works great when you have one monolithic app with one store, reducers, and middleware.

But in micro-frontends:

```ts
// host app
import { store as hostStore } from "host/redux";
// products remote
import { store as productsStore } from "products/redux";
// cart remote
import { store as cartStore } from "cart/redux";
```

You end up with **multiple Redux stores** because each remote is a separate build.

### Issues with Redux in MFEs

1. **Version conflicts**
   - host uses Redux 4.2
   - products remote uses Redux 4.1
   - they can't share the same store

2. **Complex setup needed**
   - you'd need to add Redux to `shared` dependencies
   - version management becomes critical
   - must keep all remotes in sync with Redux updates

3. **Tight coupling**
   - remotes depend on a specific Redux structure
   - changing the store shape requires coordinating across all apps
   - breaks independent deployment

4. **Shared selectors and reducers**
   - you'd need a shared Redux package
   - this creates coupling at the reducer/action level
   - not true independence anymore

5. **Devtools complexity**
   - multiple Redux stores = multiple devtool instances
   - harder to debug cross-app state changes

### When Redux might still work

- if all remotes are built and deployed together as a unit
- if you have a very large unified team
- if independent deployment is not a requirement
- if you treat the whole MFE system as a monolith

**But this defeats the purpose of micro-frontends.**

---

## 3) Why Zustand is better for MFEs

Zustand is a lightweight state management library that is more MFE-friendly than Redux.

### Zustand basics

```ts
import { create } from "zustand";

const useAppStore = create((set) => ({
  user: null,
  cart: [],
  
  setUser: (user) => set({ user }),
  addToCart: (item) => set((state) => ({
    cart: [...state.cart, item],
  })),
}));
```

### Why Zustand works better for MFEs

1. **smaller library** — less dependency overhead
2. **no boilerplate** — no reducers, actions, dispatchers
3. **hooks-first** — works great with React
4. **flexible** — can be used standalone or as shared store
5. **tree-shakeable** — can split stores by domain

### Using Zustand in MFEs

**Option A: Shared store**

Add Zustand to your `shared` package:

```ts
// shared/src/store.ts
import { create } from "zustand";

export const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set((state) => ({
    items: [...state.items, item],
  })),
}));
```

Then each remote imports and uses it:

```tsx
// products remote
import { useCartStore } from "@microshop/cart-contract";

function ProductCard({ product }) {
  const addItem = useCartStore((state) => state.addItem);
  
  return (
    <button onClick={() => addItem(product)}>
      Add to Cart
    </button>
  );
}
```

**Pros:**
- remotes have access to shared state
- TypeScript support across boundaries
- no custom events needed

**Cons:**
- creates a dependency on Zustand
- all remotes must use same Zustand version
- still some coupling

**Option B: Local stores + bridge**

Each remote has its own Zustand store, but they communicate via events:

```ts
// shared/src/hooks.ts
import { useEffect, useState } from "react";
import { readCartItems, CART_ADD_EVENT } from "./index";

export function useCartItems() {
  const [items, setItems] = useState(() => readCartItems());

  useEffect(() => {
    const handleChange = () => setItems(readCartItems());
    window.addEventListener(CART_ADD_EVENT, handleChange);
    return () => window.removeEventListener(CART_ADD_EVENT, handleChange);
  }, []);

  return items;
}
```

**Pros:**
- remotes are still independent
- can use Zustand or any store
- no shared dependency on a specific library

**Cons:**
- more boilerplate for communication
- eventual consistency (small delay)

---

## 4) Why Context API doesn't work well for MFEs

React Context is great for one app, but not for micro-frontends.

### The problem

```tsx
// host app
<CartProvider>
  <App>
    <ProductListRemote /> {/* from products remote */}
    <CartRemote /> {/* from cart remote */}
  </App>
</CartProvider>
```

The `CartProvider` context is only available to components that are part of the host's React tree.

But:

- `ProductListRemote` is a lazy-loaded component
- it might load after the provider is mounted
- it might be in a different React root

React Context is designed for **component hierarchies**, not for **independently loaded modules**.

### When Context works in MFEs

- if the remote is a true child component (not dynamically loaded)
- if you control the React tree at the host level
- if you have a small number of remotes and tight coupling is acceptable

---

## 5) Comparison table

| Pattern | Bundle size | Learning curve | Coupling | Independent deploy | Type safety | Debugging | Best for |
|---|---|---|---|---|---|---|---|
| **SessionStorage + Events** | Smallest | Easy | Low | Yes | Good | Medium | small/medium MFEs, learning |
| **Zustand (shared)** | Small | Easy | Medium | With care | Excellent | Good | medium MFEs, light coupling |
| **Zustand (local + events)** | Small | Medium | Low | Yes | Excellent | Medium | large MFEs, maximum independence |
| **Redux** | Large | Hard | High | No | Excellent | Excellent | monoliths, not MFEs |
| **Context API** | None | Easy | High | No | Good | Easy | single app, not MFEs |
| **Backend-driven** | Varies | Medium | Low | Yes | Varies | Hard | large systems, cross-device |

---

## 6) Recommended pattern by project size

### Small product (1-2 teams)

Use **sessionStorage + events** (what you have now).

- simple
- no extra dependencies
- enough for learning

Example:

```ts
// shared
export const USER_LOGIN_EVENT = "app:user:login";

export function loginUser(user: User) {
  sessionStorage.setItem("user", JSON.stringify(user));
  window.dispatchEvent(new CustomEvent(USER_LOGIN_EVENT, { detail: user }));
}
```

### Medium product (3-5 teams)

Use **Zustand in shared package** or **local stores + events**.

If you add Zustand:

```ts
// shared/src/store.ts
import { create } from "zustand";

export const useUserStore = create((set) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null }),
}));
```

### Large product (5+ teams)

Consider **backend-driven state**.

- cart data lives on the server
- all remotes call the same API
- backend is the single source of truth

```tsx
function useCart() {
  const [items, setItems] = useState<CartItem[]>([]);

  useEffect(() => {
    fetch("/api/cart")
      .then(res => res.json())
      .then(setItems);
  }, []);

  return items;
}
```

---

## 7) Best practices for MFE state management

### 1. Keep state close to where it's used

- if only products remote needs a list of categories, don't put it in shared state
- use local component state or local Zustand store

### 2. Make shared state explicit

- define clear contracts for what is shared
- use TypeScript types in the shared package
- document which remotes can write to shared state

### 3. Avoid deeply nested updates

- keep shared state flat and simple
- complex nested updates are hard to sync across remotes

### 4. Use immutable updates

- always create new objects when updating state
- helps with React re-renders and debugging

### 5. Plan for failure

- what if a remote fails to load?
- what if state sync fails between remotes?
- design graceful degradation

### 6. Version your shared state

```ts
// shared/src/index.ts
export const STATE_VERSION = 1; // bump if schema changes

export function readCartItems(): CartItem[] {
  const raw = sessionStorage.getItem(CART_STORAGE_KEY);
  const data = raw ? JSON.parse(raw) : null;
  
  // migrate old schema to new one if needed
  if (data?.version !== STATE_VERSION) {
    return [];
  }
  
  return data.items;
}
```

### 7. Add logging for debugging

```ts
export function addProductToCart(product: CartAddDetail) {
  const items = readCartItems();
  const next = [...items, { ...product, quantity: 1 }];
  
  writeCartItems(next);
  
  console.log("[cart] product added:", product, "total items:", next.length);
  
  window.dispatchEvent(new CustomEvent(CART_ADD_EVENT, { detail: product }));
}
```

---

## 8) Interview answer

> In micro-frontends, state management is decentralized because remotes are independent builds. We typically avoid Redux because it creates tight coupling. Instead, we use either sessionStorage + browser events for simple cases, or Zustand in a shared package for more complex state. The key principle is: state should be as close as possible to where it's used, and shared state should be explicit and versioned.

---

## 9) Final recommendation

For this repo:

1. **Keep what you have** (sessionStorage + events) — it's great for learning
2. **Add a custom hook** to make state easier to use in components:

```ts
// shared/src/hooks.ts
import { useEffect, useState } from "react";
import { readCartItems, CART_ADD_EVENT, CartItem } from "./index";

export function useCart() {
  const [items, setItems] = useState<CartItem[]>(() => readCartItems());

  useEffect(() => {
    const handleChange = () => setItems(readCartItems());
    window.addEventListener(CART_ADD_EVENT, handleChange);
    return () => window.removeEventListener(CART_ADD_EVENT, handleChange);
  }, []);

  return items;
}
```

3. **If you want to try Zustand**, add it to shared and create a store for user authentication or global UI state
4. **For production**, consider backend-driven state for the cart (API call instead of sessionStorage)

---

## 10) Further reading

- Zustand docs: https://github.com/pmndrs/zustand
- Redux docs: https://redux.js.org/
- State management patterns: https://martinfowler.com/articles/patterns-of-distributed-systems/
