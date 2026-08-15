# 1.5-Minute Reel Script — Micro Frontends

Hi everyone, today I want to explain micro frontends in a simple way.

A micro frontend is not just splitting a React app into folders. It means we build and deploy a frontend as multiple independent applications, each owned by a different team or business domain, and then compose them together into one product experience at runtime.

Why do companies move to this model? Because when a frontend grows large, many teams may work on the same app at the same time. You may have 25 or more features, 3 teams, and one release cycle. That creates a huge blast radius. One small bug in one area can block everyone else. So teams need independent release cycles, clear domain ownership, and reduced dependency on each other.

A good split is by business capability, not by folder structure. For example, product listing belongs to the products team, cart belongs to the cart team, and checkout belongs to the checkout team. Each team owns its route, its UI, and its deployment boundary.

Now, how do these apps work together? The host or shell app loads remote apps at runtime. For example, the host app can load a products remote and a cart remote using their remote entry URLs. This is often done with Module Federation in React and Vite.

The host knows where each remote lives, and it loads the exposed module at runtime. Each remote exposes only the features it wants to share, such as ProductList or Cart. The host then composes them into one browser experience.

This brings a lot of benefits, like independent builds, independent deployments, and clearer ownership. But it also brings challenges. We need shared contracts, event-based communication, and resilience. If one remote fails, the host should degrade gracefully instead of crashing the whole app.

So the key idea is simple: micro frontends are about autonomy with controlled integration. We keep teams independent, keep releases smaller, and still give users one unified product experience.

That is the core of micro frontends.

---

## Shorter version for a sharper read

Micro frontends are independent frontend applications, owned by different teams or business domains, and composed into one product at runtime.

Why do teams adopt this? Because a large frontend can become hard to manage. If 25 features are controlled by 3 teams and all release together, one bug can block the whole product. Micro frontends solve that with independent release cycles and clear ownership.

The right split is by business domain, for example products, cart, checkout, and profile. Not by folder names or component folders.

The host app loads remote apps at runtime. In React, this is often done with Module Federation, where each remote exposes a module like ProductList or Cart, and the shell app imports it by URL.

This gives us independent builds, independent deployments, and smaller blast radius. But we also need clear contracts between remotes, shared APIs, events, and fallback states when something fails.

So the real idea is not fragmentation, but autonomy with controlled integration. Each team owns its domain, ships independently, and still delivers one seamless user experience.
