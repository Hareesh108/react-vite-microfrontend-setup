# API Service Setup in Micro Frontends

This guide covers how to structure API calls, share API clients, handle authentication, and manage API configuration across independently deployed remotes.

---

## 1) The challenge

In a monolithic app, you have one API service layer:

```tsx
// monolith/src/api/productApi.ts
export async function getProducts() {
  const res = await fetch("http://api.example.com/products");
  return res.json();
}
```

In a micro-frontend system, you have multiple remotes that need to talk to the same backend:

- products remote calls `/products`
- cart remote calls `/cart`
- auth remote calls `/auth`

The challenge is:

- how do you share the API configuration?
- where do you put the API service code?
- how do you handle authentication across remotes?
- how do you manage different environments (dev, staging, prod)?

---

## 2) Option A: Shared API services (recommended)

Put API services in your shared package so all remotes use the same code.

### Setup

Add a shared API service package:

```ts
// shared/src/api/client.ts
export const API_BASE_URL = import.meta.env.VITE_API_URL || "http://localhost:4000";

export const apiClient = {
  async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const url = `${API_BASE_URL}${endpoint}`;
    const token = localStorage.getItem("auth_token");

    const headers: HeadersInit = {
      "Content-Type": "application/json",
      ...options.headers,
    };

    if (token) {
      headers["Authorization"] = `Bearer ${token}`;
    }

    const response = await fetch(url, {
      ...options,
      headers,
    });

    if (!response.ok) {
      if (response.status === 401) {
        // Handle unauthorized
        localStorage.removeItem("auth_token");
        window.location.href = "/login";
      }
      throw new Error(`API error: ${response.status} ${response.statusText}`);
    }

    return response.json() as Promise<T>;
  },

  get<T>(endpoint: string) {
    return this.request<T>(endpoint, { method: "GET" });
  },

  post<T>(endpoint: string, data?: any) {
    return this.request<T>(endpoint, {
      method: "POST",
      body: JSON.stringify(data),
    });
  },

  put<T>(endpoint: string, data?: any) {
    return this.request<T>(endpoint, {
      method: "PUT",
      body: JSON.stringify(data),
    });
  },

  delete<T>(endpoint: string) {
    return this.request<T>(endpoint, { method: "DELETE" });
  },
};
```

### Create domain-specific API services

```ts
// shared/src/api/products.ts
import { apiClient } from "./client";

export interface Product {
  id: string;
  name: string;
  price: number;
  description: string;
}

export const productsApi = {
  async getAll(): Promise<Product[]> {
    return apiClient.get<Product[]>("/api/products");
  },

  async getById(id: string): Promise<Product> {
    return apiClient.get<Product>(`/api/products/${id}`);
  },

  async create(data: Omit<Product, "id">): Promise<Product> {
    return apiClient.post<Product>("/api/products", data);
  },

  async update(id: string, data: Partial<Product>): Promise<Product> {
    return apiClient.put<Product>(`/api/products/${id}`, data);
  },

  async delete(id: string): Promise<void> {
    return apiClient.delete<void>(`/api/products/${id}`);
  },
};
```

```ts
// shared/src/api/cart.ts
import { apiClient } from "./client";

export interface CartItem {
  id: string;
  productId: string;
  quantity: number;
  price: number;
}

export const cartApi = {
  async getCart(): Promise<CartItem[]> {
    return apiClient.get<CartItem[]>("/api/cart");
  },

  async addItem(productId: string, quantity: number): Promise<CartItem> {
    return apiClient.post<CartItem>("/api/cart/items", {
      productId,
      quantity,
    });
  },

  async updateItem(itemId: string, quantity: number): Promise<CartItem> {
    return apiClient.put<CartItem>(`/api/cart/items/${itemId}`, {
      quantity,
    });
  },

  async removeItem(itemId: string): Promise<void> {
    return apiClient.delete<void>(`/api/cart/items/${itemId}`);
  },

  async checkout(): Promise<{ orderId: string }> {
    return apiClient.post("/api/cart/checkout", {});
  },
};
```

### Export from shared package

```ts
// shared/src/index.ts
export * from "./api/client";
export * from "./api/products";
export * from "./api/cart";
export * from "./api/auth";
```

### Use in remotes

```tsx
// products/src/App.tsx
import { useEffect, useState } from "react";
import { productsApi, Product } from "@microshop/cart-contract";

export default function ProductList() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    productsApi
      .getAll()
      .then(setProducts)
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p className="error">{error}</p>;

  return (
    <div className="products">
      {products.map((product) => (
        <div key={product.id} className="product-card">
          <h3>{product.name}</h3>
          <p>${product.price}</p>
          <button>Add to Cart</button>
        </div>
      ))}
    </div>
  );
}
```

### Pros

- ✅ all remotes use the same API logic
- ✅ centralized authentication handling
- ✅ easy to update API calls in one place
- ✅ type-safe across boundaries
- ✅ consistent error handling

### Cons

- requires shared dependency management
- changes to API affect all remotes

---

## 3) Option B: Each remote has its own API service

Each remote defines its own API calls. Good for maximum independence.

```tsx
// products/src/api/products.ts
export async function getProducts() {
  const res = await fetch(
    `${import.meta.env.VITE_API_URL}/api/products`,
    {
      headers: {
        "Authorization": `Bearer ${localStorage.getItem("auth_token")}`,
      },
    }
  );

  if (!res.ok) throw new Error("Failed to fetch products");
  return res.json();
}
```

### Pros

- ✅ each remote is truly independent
- ✅ no shared API library dependency

### Cons

- ❌ duplicate API logic across remotes
- ❌ inconsistent error handling
- ❌ harder to maintain

**Recommendation: Use Option A (shared API services).**

---

## 4) Environment configuration

Support different API URLs for dev, staging, and production.

### Method 1: Environment variables

Create `.env` files:

```env
// host/.env.development
VITE_API_URL=http://localhost:4000

// host/.env.production
VITE_API_URL=https://api.example.com
```

Access in shared:

```ts
// shared/src/api/client.ts
export const API_BASE_URL =
  import.meta.env.VITE_API_URL || "http://localhost:4000";
```

Build with different env:

```bash
# Development
npm run dev

# Production
npm run build  # automatically uses .env.production
```

### Method 2: Runtime configuration

Load config from a file at runtime:

```ts
// shared/src/config.ts
let apiConfig = {
  apiUrl: "http://localhost:4000",
};

export async function initializeConfig() {
  const response = await fetch("/config.json");
  apiConfig = await response.json();
}

export function getApiUrl() {
  return apiConfig.apiUrl;
}
```

In host:

```tsx
// host/src/main.tsx
import { initializeConfig } from "@microshop/cart-contract";

initializeConfig().then(() => {
  createRoot(document.getElementById("root")!).render(<App />);
});
```

Public config file:

```json
// host/public/config.json
{
  "apiUrl": "https://api.example.com"
}
```

**Recommendation: Use environment variables for build time, runtime config for dynamic URLs.**

---

## 5) Authentication handling

Authentication is tricky in micro-frontends because:

- token must be accessible to all remotes
- token refresh affects all remotes
- logout must clear state everywhere

### Shared authentication service

```ts
// shared/src/api/auth.ts
export interface AuthToken {
  accessToken: string;
  refreshToken?: string;
  expiresIn: number;
}

export const AUTH_TOKEN_KEY = "auth_token";
export const REFRESH_TOKEN_KEY = "refresh_token";
export const AUTH_CHANGED_EVENT = "auth:changed";

export const authApi = {
  async login(email: string, password: string): Promise<AuthToken> {
    const res = await fetch(`${API_BASE_URL}/api/auth/login`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });

    if (!res.ok) throw new Error("Login failed");

    const token = await res.json();
    authApi.setToken(token);
    return token;
  },

  async logout(): Promise<void> {
    localStorage.removeItem(AUTH_TOKEN_KEY);
    localStorage.removeItem(REFRESH_TOKEN_KEY);
    window.dispatchEvent(new CustomEvent(AUTH_CHANGED_EVENT, { detail: null }));
  },

  setToken(token: AuthToken) {
    localStorage.setItem(AUTH_TOKEN_KEY, token.accessToken);
    if (token.refreshToken) {
      localStorage.setItem(REFRESH_TOKEN_KEY, token.refreshToken);
    }
    window.dispatchEvent(new CustomEvent(AUTH_CHANGED_EVENT, { detail: token }));
  },

  getToken(): string | null {
    return localStorage.getItem(AUTH_TOKEN_KEY);
  },

  isAuthenticated(): boolean {
    return !!this.getToken();
  },

  async refreshToken(): Promise<AuthToken> {
    const refreshToken = localStorage.getItem(REFRESH_TOKEN_KEY);
    if (!refreshToken) throw new Error("No refresh token");

    const res = await fetch(`${API_BASE_URL}/api/auth/refresh`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ refreshToken }),
    });

    if (!res.ok) {
      authApi.logout();
      throw new Error("Token refresh failed");
    }

    const token = await res.json();
    authApi.setToken(token);
    return token;
  },
};
```

### Use in remotes

```tsx
// products/src/App.tsx
import { useEffect, useState } from "react";
import { authApi, AUTH_CHANGED_EVENT } from "@microshop/cart-contract";

export default function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(authApi.isAuthenticated());

  useEffect(() => {
    const handleAuthChange = () => {
      setIsLoggedIn(authApi.isAuthenticated());
    };

    window.addEventListener(AUTH_CHANGED_EVENT, handleAuthChange);
    return () => window.removeEventListener(AUTH_CHANGED_EVENT, handleAuthChange);
  }, []);

  if (!isLoggedIn) return <p>Please log in first</p>;

  return <ProductList />;
}
```

---

## 6) Error handling in API calls

Wrap API calls with error handling:

```ts
// shared/src/api/errorHandler.ts
export class ApiError extends Error {
  constructor(
    public status: number,
    public message: string,
    public data?: any
  ) {
    super(message);
    this.name = "ApiError";
  }
}

export async function handleApiError(response: Response) {
  let data;
  try {
    data = await response.json();
  } catch {
    data = null;
  }

  const error = new ApiError(
    response.status,
    data?.message || response.statusText,
    data
  );

  // Special handling for specific errors
  if (response.status === 401) {
    // Unauthorized: token expired or invalid
    localStorage.removeItem("auth_token");
    window.dispatchEvent(new CustomEvent("auth:expired"));
  } else if (response.status === 403) {
    // Forbidden: user doesn't have permission
    window.dispatchEvent(new CustomEvent("auth:forbidden"));
  } else if (response.status === 429) {
    // Rate limited
    window.dispatchEvent(new CustomEvent("api:rate-limited"));
  } else if (response.status >= 500) {
    // Server error
    window.dispatchEvent(new CustomEvent("api:server-error"));
  }

  throw error;
}
```

Update API client:

```ts
// shared/src/api/client.ts
export const apiClient = {
  async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const url = `${API_BASE_URL}${endpoint}`;

    try {
      const response = await fetch(url, {
        ...options,
        headers: getHeaders(options.headers),
      });

      if (!response.ok) {
        await handleApiError(response);
      }

      return response.json() as Promise<T>;
    } catch (error) {
      if (error instanceof ApiError) {
        throw error;
      }
      throw new ApiError(0, "Network error", error);
    }
  },
};
```

Use in components:

```tsx
function ProductList() {
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    productsApi
      .getAll()
      .catch((err) => {
        if (err instanceof ApiError) {
          if (err.status === 401) {
            setError("Please log in again");
          } else if (err.status === 500) {
            setError("Server error. Please try again later.");
          } else {
            setError(err.message);
          }
        }
      });
  }, []);

  if (error) return <div className="error">{error}</div>;
  // ...
}
```

---

## 7) Loading states with React hooks

Create a reusable hook for API calls:

```ts
// shared/src/hooks/useApi.ts
import { useEffect, useState } from "react";

interface UseApiState<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
}

export function useApi<T>(
  apiFn: () => Promise<T>,
  dependencies: any[] = []
): UseApiState<T> {
  const [state, setState] = useState<UseApiState<T>>({
    data: null,
    loading: true,
    error: null,
  });

  useEffect(() => {
    let isMounted = true;

    apiFn()
      .then((data) => {
        if (isMounted) {
          setState({ data, loading: false, error: null });
        }
      })
      .catch((error) => {
        if (isMounted) {
          setState({ data: null, loading: false, error });
        }
      });

    return () => {
      isMounted = false;
    };
  }, dependencies);

  return state;
}
```

Use it:

```tsx
function ProductList() {
  const { data: products, loading, error } = useApi(() => productsApi.getAll());

  if (loading) return <p>Loading...</p>;
  if (error) return <p className="error">{error.message}</p>;

  return (
    <div>
      {products?.map((p) => (
        <div key={p.id}>{p.name}</div>
      ))}
    </div>
  );
}
```

---

## 8) Caching API responses

Cache results to avoid repeated calls:

```ts
// shared/src/api/cache.ts
interface CacheEntry<T> {
  data: T;
  timestamp: number;
}

class ApiCache {
  private cache = new Map<string, CacheEntry<any>>();
  private ttl = 5 * 60 * 1000; // 5 minutes

  set<T>(key: string, data: T): void {
    this.cache.set(key, {
      data,
      timestamp: Date.now(),
    });
  }

  get<T>(key: string): T | null {
    const entry = this.cache.get(key);

    if (!entry) return null;

    if (Date.now() - entry.timestamp > this.ttl) {
      this.cache.delete(key);
      return null;
    }

    return entry.data as T;
  }

  clear(): void {
    this.cache.clear();
  }
}

export const apiCache = new ApiCache();
```

Use in API service:

```ts
export const productsApi = {
  async getAll(): Promise<Product[]> {
    const cached = apiCache.get<Product[]>("products:all");
    if (cached) return cached;

    const products = await apiClient.get<Product[]>("/api/products");
    apiCache.set("products:all", products);
    return products;
  },
};
```

---

## 9) Complete example setup

Here's a production-ready structure:

```
shared/src/
├── api/
│   ├── client.ts          # HTTP client
│   ├── products.ts        # Products API
│   ├── cart.ts            # Cart API
│   ├── auth.ts            # Auth API
│   ├── errorHandler.ts    # Error handling
│   └── cache.ts           # Response caching
├── hooks/
│   ├── useApi.ts          # Generic API hook
│   ├── useProducts.ts     # Products-specific hook
│   └── useAuth.ts         # Auth-specific hook
├── config.ts              # Configuration
└── index.ts               # Exports
```

---

## 10) Interview answer

> In micro-frontends, we centralize API services in the shared package so all remotes use the same HTTP client, authentication, and error handling. This keeps configuration consistent, handles authentication across remotes via events and localStorage, and makes it easy to switch API URLs for different environments. Each remote imports domain-specific API services from shared and uses them via custom hooks for loading states and caching.

---

## 11) Best practices

### 1. Centralize API services in shared

- One source of truth for API logic
- Consistent error handling
- Easier authentication management

### 2. Use environment variables for configuration

- Different APIs for dev/staging/prod
- No hard-coded URLs

### 3. Handle authentication globally

- Token stored in localStorage
- All remotes check the same token
- Use events for auth changes

### 4. Implement error boundaries for API errors

```tsx
try {
  const data = await apiClient.get("/products");
} catch (error) {
  if (error instanceof ApiError && error.status === 401) {
    // Handle unauthorized
  }
}
```

### 5. Use hooks for data fetching

- cleaner component code
- reusable across remotes
- built-in loading and error states

### 6. Cache responses strategically

- avoid repeated calls
- but respect cache TTL
- allow manual invalidation

### 7. Log API calls in development

```ts
if (import.meta.env.DEV) {
  console.log(`[API] ${method} ${url}`);
}
```

---

## 12) Further reading

- Fetch API: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- REST API design: https://restfulapi.net/
- GraphQL vs REST: https://www.apollographql.com/docs/apollo-server/
