# Error Handling & Resilience in Micro Frontends

This guide covers how to handle failures gracefully when one or more remotes fail to load or crash.

---

## 1) The failure scenario

In a micro-frontend system, failures can happen:

- a remote app fails to build and doesn't deploy
- a remote server is down
- the remote entry file is missing or corrupted
- a remote module has a runtime error
- network timeout when loading a remote

**Without proper error handling**, any of these can crash your entire application.

---

## 2) Common failure points

### 2.1 Remote entry fails to load

```ts
// host/vite.config.ts
remotes: {
  products: {
    entry: "http://localhost:3001/remoteEntry.js",
    // ❌ What if this URL returns 404?
    // ❌ What if the server is down?
  },
}
```

### 2.2 Remote module doesn't exist

```tsx
// host/src/App.tsx
const ProductList = lazy(() => import("products/ProductList"));
// ❌ What if the products remote doesn't expose ProductList?
```

### 2.3 Remote has a runtime error

```tsx
// products remote
export default function App() {
  throw new Error("Products service is unavailable");
  // ❌ This error crashes the component
}
```

### 2.4 Module Federation runtime errors

The Module Federation plugin can fail to:
- resolve shared dependencies
- load a remote from the wrong URL
- handle version mismatches

---

## 3) Solution: Error boundaries + fallback UI

React Error Boundaries catch rendering errors in remotes.

### Basic error boundary

```tsx
// host/src/components/RemoteErrorBoundary.tsx
import { Component, ReactNode } from "react";

interface Props {
  children: ReactNode;
  remoteName: string;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class RemoteErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error(`[${this.props.remoteName}] Error:`, error, errorInfo);
    // Send to error tracking service (Sentry, etc.)
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-fallback">
          <h2>⚠️ {this.props.remoteName} is unavailable</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => window.location.reload()}>
            Reload page
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

### Use it in the host

```tsx
// host/src/App.tsx
import { lazy, Suspense } from "react";
import { RemoteErrorBoundary } from "./components/RemoteErrorBoundary";

const ProductList = lazy(() => import("products/ProductList"));

export default function App() {
  return (
    <RemoteErrorBoundary remoteName="Products">
      <Suspense fallback={<p>Loading products...</p>}>
        <ProductList />
      </Suspense>
    </RemoteErrorBoundary>
  );
}
```

---

## 4) Handling remote loading timeouts

Sometimes a remote takes too long to load. Use a timeout wrapper:

```ts
// host/src/utils/remoteLoader.ts
interface RemoteLoadOptions {
  timeout?: number;
  fallback?: () => any;
}

export function loadRemote(
  importFn: () => Promise<any>,
  options: RemoteLoadOptions = {}
) {
  const { timeout = 10000, fallback } = options;

  return new Promise((resolve, reject) => {
    let resolved = false;

    const timer = setTimeout(() => {
      if (!resolved) {
        resolved = true;
        if (fallback) {
          resolve(fallback());
        } else {
          reject(new Error(`Remote load timeout after ${timeout}ms`));
        }
      }
    }, timeout);

    importFn()
      .then((module) => {
        if (!resolved) {
          resolved = true;
          clearTimeout(timer);
          resolve(module);
        }
      })
      .catch((error) => {
        if (!resolved) {
          resolved = true;
          clearTimeout(timer);
          reject(error);
        }
      });
  });
}
```

Usage:

```tsx
const ProductList = lazy(() =>
  loadRemote(
    () => import("products/ProductList"),
    {
      timeout: 5000,
      fallback: () => ({
        default: () => <div>Products unavailable</div>,
      }),
    }
  )
);
```

---

## 5) Detecting missing remotes at startup

Check if remotes are available before rendering the app:

```tsx
// host/src/utils/remoteHealthCheck.ts
export async function checkRemoteHealth(
  remoteUrl: string,
  timeout = 3000
): Promise<boolean> {
  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), timeout);

    const response = await fetch(remoteUrl, {
      signal: controller.signal,
      mode: "no-cors", // for CORS issues
    });

    clearTimeout(timeoutId);
    return response.status === 200 || response.status === 0; // 0 for no-cors
  } catch {
    return false;
  }
}

export async function checkAllRemotes() {
  const remotes = {
    products: "http://localhost:3001/remoteEntry.js",
    cart: "http://localhost:3002/remoteEntry.js",
  };

  const results = await Promise.all(
    Object.entries(remotes).map(async ([name, url]) => ({
      name,
      healthy: await checkRemoteHealth(url),
    }))
  );

  return results;
}
```

Usage in App:

```tsx
// host/src/App.tsx
import { useEffect, useState } from "react";
import { checkAllRemotes } from "./utils/remoteHealthCheck";

export default function App() {
  const [remoteStatus, setRemoteStatus] = useState<Record<string, boolean>>({});

  useEffect(() => {
    checkAllRemotes().then((results) => {
      const status = Object.fromEntries(
        results.map((r) => [r.name, r.healthy])
      );
      setRemoteStatus(status);
    });
  }, []);

  return (
    <div>
      {!remoteStatus.products && <p>⚠️ Products service is down</p>}
      {!remoteStatus.cart && <p>⚠️ Cart service is down</p>}
      {/* rest of app */}
    </div>
  );
}
```

---

## 6) Graceful degradation per remote

Disable specific features if a remote is unavailable:

```tsx
// host/src/App.tsx
import { useRemoteStatus } from "./hooks/useRemoteStatus";

export default function App() {
  const { products: isProductsHealthy, cart: isCartHealthy } = useRemoteStatus();

  return (
    <header>
      <nav>
        <a href="/">Home</a>
        {isProductsHealthy && <a href="/products">Products</a>}
        {isCartHealthy && <a href="/cart">Cart</a>}
        {!isProductsHealthy && <span className="disabled">Products (unavailable)</span>}
      </nav>
    </header>
  );
}
```

---

## 7) Error tracking and monitoring

Send errors to a service like Sentry:

```tsx
// host/src/components/RemoteErrorBoundary.tsx
import * as Sentry from "@sentry/react";

export class RemoteErrorBoundary extends Component<Props, State> {
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    // Send to Sentry
    Sentry.captureException(error, {
      tags: {
        remote: this.props.remoteName,
      },
      contexts: {
        react: {
          componentStack: errorInfo.componentStack,
        },
      },
    });
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-fallback">
          <h2>⚠️ {this.props.remoteName} encountered an error</h2>
          <p>Our team has been notified. Please try again later.</p>
          <button onClick={() => window.location.reload()}>Reload</button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

---

## 8) Retry logic for failed remotes

Automatically retry loading a remote:

```ts
// host/src/utils/remoteRetry.ts
export function loadRemoteWithRetry(
  importFn: () => Promise<any>,
  options = { maxRetries: 3, delayMs: 1000 }
) {
  let attempt = 0;

  const tryLoad = async (): Promise<any> => {
    try {
      return await importFn();
    } catch (error) {
      attempt++;

      if (attempt < options.maxRetries) {
        console.log(
          `[retry] Attempt ${attempt}/${options.maxRetries} failed, retrying in ${options.delayMs}ms`
        );

        await new Promise((resolve) => setTimeout(resolve, options.delayMs));
        return tryLoad();
      }

      throw error;
    }
  };

  return tryLoad();
}
```

Usage:

```tsx
const ProductList = lazy(() =>
  loadRemoteWithRetry(
    () => import("products/ProductList"),
    { maxRetries: 3, delayMs: 1000 }
  )
);
```

---

## 9) Circuit breaker pattern

Stop retrying if a remote is consistently failing:

```ts
// host/src/utils/circuitBreaker.ts
class CircuitBreaker {
  private failures = 0;
  private lastFailTime = 0;
  private state: "closed" | "open" | "half-open" = "closed";

  private readonly failureThreshold = 3;
  private readonly resetTimeMs = 30000; // 30 seconds

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === "open") {
      if (Date.now() - this.lastFailTime > this.resetTimeMs) {
        this.state = "half-open";
      } else {
        throw new Error("Circuit breaker is open");
      }
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private onSuccess() {
    this.failures = 0;
    this.state = "closed";
  }

  private onFailure() {
    this.failures++;
    this.lastFailTime = Date.now();

    if (this.failures >= this.failureThreshold) {
      this.state = "open";
    }
  }
}

export const productRemoteBreaker = new CircuitBreaker();
```

Usage:

```tsx
const ProductList = lazy(() =>
  productRemoteBreaker.execute(() => import("products/ProductList"))
);
```

---

## 10) Best practices

### 1. Always wrap remotes in error boundaries

```tsx
<ErrorBoundary remoteName="Products">
  <Suspense fallback={<Skeleton />}>
    <ProductList />
  </Suspense>
</ErrorBoundary>
```

### 2. Provide meaningful fallback UI

Don't just show "Error". Tell users what happened and what to do.

```tsx
<div className="error-state">
  <Icon name="warning" />
  <h3>Products service is currently unavailable</h3>
  <p>We're working to restore it. Please check back soon.</p>
  <button onClick={() => retry()}>Try again</button>
</div>
```

### 3. Log all remote errors

Send detailed error logs to your monitoring service.

```ts
console.error(`[${remoteName}] Failed to load:`, {
  url,
  error: error.message,
  stack: error.stack,
  timestamp: new Date().toISOString(),
});
```

### 4. Plan for partial failures

Design your app so one failing remote doesn't take everything down.

```tsx
// ✅ Good: other parts still work
<Dashboard>
  <Header /> {/* always works */}
  <ProductsSection /> {/* might fail, wrapped in error boundary */}
  <CartSection /> {/* might fail, wrapped in error boundary */}
</Dashboard>

// ❌ Bad: one failure crashes everything
<Dashboard>
  <ProductsSection />
</Dashboard>
```

### 5. Use health checks at startup

Don't wait until a user tries to access a feature to find out it's broken.

### 6. Set realistic timeouts

- 3-5 seconds for production
- 10+ seconds for slow networks

### 7. Version your remotes

If a remote is broken, you can:

- rollback to the previous version
- start serving an old stable version
- show a "maintenance" page

---

## 11) Complete example

Here's a production-ready pattern:

```tsx
// host/src/App.tsx
import { lazy, Suspense } from "react";
import { RemoteErrorBoundary } from "./components/RemoteErrorBoundary";
import { loadRemoteWithRetry } from "./utils/remoteRetry";

const ProductList = lazy(() =>
  loadRemoteWithRetry(() => import("products/ProductList"), {
    maxRetries: 3,
    delayMs: 1000,
  })
);

const Cart = lazy(() =>
  loadRemoteWithRetry(() => import("cart/Cart"), {
    maxRetries: 3,
    delayMs: 1000,
  })
);

function LoadingFallback({ remoteName }: { remoteName: string }) {
  return (
    <div className="loading">
      <p>Loading {remoteName}...</p>
    </div>
  );
}

export default function App() {
  return (
    <div className="app">
      <RemoteErrorBoundary remoteName="Products">
        <Suspense fallback={<LoadingFallback remoteName="Products" />}>
          <ProductList />
        </Suspense>
      </RemoteErrorBoundary>

      <RemoteErrorBoundary remoteName="Cart">
        <Suspense fallback={<LoadingFallback remoteName="Cart" />}>
          <Cart />
        </Suspense>
      </RemoteErrorBoundary>
    </div>
  );
}
```

---

## 12) Interview answer

> In micro-frontends, we assume remotes can fail. We handle this with error boundaries for rendering errors, timeouts for slow remotes, health checks at startup, and graceful fallback UI. We also add retry logic with circuit breaker patterns so we don't hammer a broken remote. The key is designing for partial failure—one broken remote should not crash the entire app.

---

## 13) Further reading

- React Error Boundaries: https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary
- Circuit Breaker pattern: https://martinfowler.com/bliki/CircuitBreaker.html
- Resilience patterns: https://aws.amazon.com/builders/resilience/
