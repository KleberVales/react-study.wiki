# 1. fetch and Axios

# 2. Loading and Error States

# 3. TanStack Query (React Query): caching, revalidation, mutations

---

.\
.\
.\
.\
.

---

# 1. fetch and Axios
In React, fetching data from an API is traditionally handled using either the browser's native **`fetch` API** or the third-party HTTP client **Axios**. Both send asynchronous requests over HTTP, but they differ significantly in developer ergonomics, error handling, and built-in features.

---

## 1. Native `fetch` API

`fetch` is built directly into modern web browsers, requiring zero external dependencies.

### Key Characteristics

* **Built-in:** Available natively in JavaScript runtime environments.
* **Two-Step Resolution:** Returns a `Response` stream, requiring an explicit `.json()` call to parse JSON data.
* **Manual Error Handling:** `fetch` **does not reject** the Promise on HTTP error status codes like `404` or `500`. It only rejects on network failures or blocked requests. You must manually check `response.ok`.

### Basic Example

```jsx
import { useState, useEffect } from 'react';

function FetchExample() {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function getUser() {
      try {
        const response = await fetch('https://api.example.com/user/1');
        
        // Manual HTTP error check required
        if (!response.ok) {
          throw new Error(`HTTP error! Status: ${response.status}`);
        }

        // Manual JSON parsing required
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      }
    }

    getUser();
  }, []);

  if (error) return <div>Error: {error}</div>;
  if (!data) return <div>Loading...</div>;

  return <div>Hello, {data.name}</div>;
}

```

---

## 2. Axios

Axios is a popular promise-based HTTP client library installed via npm (`npm install axios`).

### Key Characteristics

* **Automatic JSON Transformation:** Automatically parses JSON responses directly into `response.data`.
* **Automatic Error Rejection:** Rejects the promise automatically when HTTP responses return a status outside the 2xx range (e.g., `400`, `404`, `500`).
* **Built-in Features:** Supports request/response interceptors, request cancellation (via `AbortController`), global configuration defaults, and automatic XSRF protection.

### Basic Example

```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function AxiosExample() {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function getUser() {
      try {
        // Automatically parses JSON to response.data
        const response = await axios.get('https://api.example.com/user/1');
        setData(response.data);
      } catch (err) {
        // Automatically catches HTTP error codes (4xx, 5xx)
        setError(err.response?.data?.message || err.message);
      }
    }

    getUser();
  }, []);

  if (error) return <div>Error: {error}</div>;
  if (!data) return <div>Loading...</div>;

  return <div>Hello, {data.name}</div>;
}

```

---

## 3. Core Comparison

| Feature | `fetch` | Axios |
| --- | --- | --- |
| **Installation** | Built-in (No setup needed) | Third-party (`npm install axios`) |
| **JSON Parsing** | Manual (`await res.json()`) | Automatic (`res.data`) |
| **HTTP Error Handling** | Must check `res.ok` manually | Rejects automatically on status $\ge$ 400 |
| **Request Interceptors** | No native support (requires wrapper) | Built-in (`axios.interceptors`) |
| **Request Cancellation** | Supported via `AbortController` | Supported via `AbortController` |
| **Global Defaults** | No native configuration | Supported (`axios.create({ baseURL })`) |
| **Progress Monitoring** | Native streams (more complex) | Built-in upload/download progress |

---

## 4. Advanced Axios Features

Two common reasons developers choose Axios over raw `fetch` are **global instances** and **interceptors**:

### Custom Instance with Base URL

```javascript
// api.js
import axios from 'axios';

export const apiClient = axios.create({
  baseURL: 'https://api.example.com',
  headers: {
    'Content-Type': 'application/json',
  },
});

```

### Request & Response Interceptors

Interceptors allow you to run code or transform requests/responses before they are handled by `.then()` or `.catch()` (e.g., automatically attaching auth tokens or handling global $401$ Unauthorized errors).

```javascript
// Automatically attach Bearer token to every request
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('authToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle global response errors (e.g., token expiration)
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Redirect to login page or refresh token
    }
    return Promise.reject(error);
  }
);

```
# 2. Loading and Error States

Managing loading and error states effectively ensures a smooth user experience when dealing with asynchronous API requests. In modern React, handling these states can be done either manually via standard state hooks or declaratively using modern libraries like TanStack Query (React Query) and React's built-in `Suspense` and `ErrorBoundary`.

---

## 1. Manual Approach (`useState` + `useEffect`)

When fetching data with standard `fetch` or `Axios`, you manually manage three distinct pieces of state: **data**, **loading status**, and **error status**.

### Standard Implementation Pattern

```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function UserProfile({ userId }) {
  const [data, setData] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Controller to cancel request if component unmounts
    const controller = new AbortController();

    async function fetchUser() {
      setIsLoading(true);
      setError(null);

      try {
        const response = await axios.get(`/api/users/${userId}`, {
          signal: controller.signal,
        });
        setData(response.data);
      } catch (err) {
        // Ignore errors caused by unmounting/cancellation
        if (axios.isCancel(err)) return;
        
        setError(err.response?.data?.message || err.message || 'An error occurred');
      } finally {
        setIsLoading(false);
      }
    }

    fetchUser();

    return () => controller.abort(); // Cleanup
  }, [userId]);

  // Render Logic Based on State
  if (isLoading) return <div className="spinner">Loading user data...</div>;
  if (error) return <div className="error-banner">Error: {error}</div>;
  if (!data) return null;

  return <div>Welcome back, {data.name}!</div>;
}

```

---

## 2. Managing States in TanStack Query (React Query)

TanStack Query automates asynchronous state management by turning loading, error, and refetching states into declarative properties provided directly by the `useQuery` hook.

### `useQuery` State Flags

* **`isLoading` / `isPending**`: True when the query is running for the first time and has no cached data yet.
* **`isFetching`**: True whenever a request is actively in-flight (including background revalidations while cached data is already visible).
* **`isError`**: True if the query failed.
* **`error`**: Holds the error object caught during execution.

```tsx
import { useQuery } from '@tanstack/react-query';
import axios from 'axios';

function UserProfile({ userId }) {
  const { data, isLoading, isError, error, refetch } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => axios.get(`/api/users/${userId}`).then((res) => res.data),
  });

  if (isLoading) return <p>Loading user profile...</p>;

  if (isError) {
    return (
      <div className="error-box">
        <p>Failed to load profile: {error.message}</p>
        <button onClick={() => refetch()}>Try Again</button>
      </div>
    );
  }

  return <div>Welcome, {data.name}!</div>;
}

```

---

## 3. Declarative Handling: React `Suspense` & `ErrorBoundary`

React provides declarative boundaries to offload loading and error rendering outside of individual components.

* **`<Suspense>`**: Handles the fallback UI while child components are fetching/loading data.
* **`<ErrorBoundary>`**: Catches JavaScript and API errors anywhere in the child component tree and displays a fallback UI instead of crashing the app.

```jsx
import { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Something went wrong:</p>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

export function App() {
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <Suspense fallback={<div>Loading component via Suspense...</div>}>
        <UserProfile userId="123" />
      </Suspense>
    </ErrorBoundary>
  );
}

```

---

## 4. Best Practices for UI/UX

1. **Skeleton Loaders over Generic Spinners:** Use layout-matching placeholder skeletons (`Shimmer` components) instead of central spinning wheels to reduce perceived loading time.
2. **Prevent Stale UI Flash (`isFetching`):** When refetching data, keep displaying the existing cached data while updating in the background instead of popping back to a full loading screen.
3. **Graceful Fallbacks & Retry Actions:** Always give users actionable steps when an error occurs, such as a manual **"Retry"** button or option to refresh the request.
4. **Race Condition Protection:** Always cancel or ignore out-of-order API responses when component dependencies change quickly (e.g., typing in a search bar).

# 3. TanStack Query (React Query): caching, revalidation, mutations

**TanStack Query** (formerly React Query) is an asynchronous state management library designed to handle server state in React applications. Unlike global state managers (like Redux or Zustand), TanStack Query treats server state as **cached data owned by the server**, providing out-of-the-box caching, background revalidation, and mutation management.

---

## 1. Core Architecture & `QueryClient`

TanStack Query operates around a central cache governed by a `QueryClient`.

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 minutes
      gcTime: 1000 * 60 * 10,    // 10 minutes (formerly cacheTime in v4)
    },
  },
});

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <YourAppComponents />
    </QueryClientProvider>
  );
}

```

---

## 2. Caching & Lifecycle States

TanStack Query manages data using unique **Query Keys** (arrays describing the data source) and categorizes cached data into two primary states: **Stale** and **Fresh**.

```
    [ Fetch Request ]
           │
           ▼
        [ FRESH ] ── (staleTime passes) ──► [ STALE ]
           │                                   │
           │                                   ├─► Trigger Revalidation (Focus, Mount, Network)
           │                                   │
           ▼                                   ▼
    [ Component Unmounts ]               [ Inactive in Cache ]
                                               │
                                               ├─► (gcTime passes) ──► [ Garbage Collected ]

```

### Key Concepts & Lifetimes

* **Query Keys (`queryKey`):** Uniquely identify queries in the cache (e.g., `['users', userId]`). Changing a key automatically triggers a re-fetch.
* **`staleTime`:** The duration (in milliseconds) data remains "fresh." As long as data is fresh, TanStack Query serves it directly from memory **without making a network request**. (Default: `0`).
* **`gcTime` (Garbage Collection Time):** The duration inactive query data remains in memory after all components using it unmount. Once expired, it is purged from cache. (Default: 5 minutes).

---

## 3. Revalidation (Stale-While-Revalidate)

When data becomes **stale**, TanStack Query relies on the *Stale-While-Revalidate* strategy: it serves the stale cached data instantly while making a background network request to fetch updated data.

### Default Automatic Revalidation Triggers

1. **`refetchOnMount`:** Refetches stale queries whenever a component mounts.
2. **`refetchOnWindowFocus`:** Refetches stale queries when the browser tab/window regains focus.
3. **`refetchOnReconnect`:** Refetches stale queries when network connectivity is restored.

```tsx
// Example Query using useQuery
import { useQuery } from '@tanstack/react-query';

function UserProfile({ userId }: { userId: string }) {
  const { data, isLoading, isFetching, isError } = useQuery({
    queryKey: ['user', userId],
    queryFn: async () => {
      const res = await fetch(`/api/users/${userId}`);
      if (!res.ok) throw new Error('Failed to fetch');
      return res.json();
    },
    staleTime: 1000 * 30, // Fresh for 30 seconds
  });

  // isLoading: True during initial fetch when no cached data exists
  // isFetching: True during ANY network request (including background revalidation)
  if (isLoading) return <div>Loading initial data...</div>;

  return (
    <div>
      {isFetching && <p className="badge">Updating in background...</p>}
      <h3>{data.name}</h3>
    </div>
  );
}

```

---

## 4. Mutations & Cache Invalidation (`useMutation`)

While queries fetch data (`GET`), **Mutations** modify data (`POST`, `PUT`, `DELETE`, `PATCH`). After a mutation succeeds, related queries in the cache must be updated or invalidated.

### Standard Mutation Flow with Invalidation

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

function AddTodoForm() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (newTodo: { title: string }) => {
      const res = await fetch('/api/todos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(newTodo),
      });
      return res.json();
    },
    // Invalidate and refetch queries matching ['todos'] upon success
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    mutation.mutate({ title: 'New Task' });
  };

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Adding...' : 'Add Todo'}
      </button>
      {mutation.isError && <p>Error: {mutation.error.message}</p>}
    </form>
  );
}

```

---

## 5. Optimistic Updates

Optimistic updates immediately update the local UI/cache *before* the server responds, reverting back seamlessly if the network request fails.

```tsx
const mutation = useMutation({
  mutationFn: updateTodoOnServer,

  // 1. Triggered right before the mutation request is sent
  onMutate: async (updatedTodo) => {
    // Cancel ongoing refetches so they don't overwrite optimistic updates
    await queryClient.cancelQueries({ queryKey: ['todos', updatedTodo.id] });

    // Snapshot the previous value for rollback
    const previousTodo = queryClient.getQueryData(['todos', updatedTodo.id]);

    // Optimistically update the cache immediately
    queryClient.setQueryData(['todos', updatedTodo.id], updatedTodo);

    // Context returned to onError if rollback is needed
    return { previousTodo };
  },

  // 2. If the mutation fails, rollback using context
  onError: (err, newTodo, context) => {
    if (context?.previousTodo) {
      queryClient.setQueryData(['todos', newTodo.id], context.previousTodo);
    }
  },

  // 3. Always refetch after error or success to sync with real server state
  onSettled: (data, error, variables) => {
    queryClient.invalidateQueries({ queryKey: ['todos', variables.id] });
  },
});

```


