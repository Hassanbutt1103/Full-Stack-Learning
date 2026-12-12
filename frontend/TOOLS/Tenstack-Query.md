# TanStack Query (React Query)

## 1. TanStack Query Kya Hai?

**TanStack Query** React applications mein server se data fetch, cache, synchronize aur update karne ke liye ek powerful library hai.

Iska purana naam **React Query** tha. Ab ye TanStack ecosystem ka hissa hai.

Jab hum React application mein API call karte hain, to humein aksar khud ye cheezein manage karni parti hain:

- API se data fetch karna.
- Loading state manage karna.
- Errors handle karna.
- Data ko cache karna.
- Data dobara fetch karna.
- Background mein data update karna.
- Pagination aur infinite scrolling manage karna.
- API se data update hone ke baad UI refresh karna.

TanStack Query ye kaam automatically aur efficiently manage karne mein help karta hai.

### Simple Example

Suppose hum products ki API call kar rahe hain:

```http
GET /api/products
```

Without TanStack Query:

```tsx
const [products, setProducts] = useState([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);

useEffect(() => {
  fetch("/api/products")
    .then((res) => res.json())
    .then((data) => setProducts(data))
    .catch((err) => setError(err))
    .finally(() => setLoading(false));
}, []);
```

TanStack Query ke saath:

```tsx
const { data, isLoading, error } = useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
});
```

Ab caching, refetching aur server-state synchronization jaise kaam TanStack Query handle kar sakta hai.

---

## 2. TanStack Query Kyun Use Karte Hain?

Iske important benefits:

| Feature | Description |
|---|---|
| Data Fetching | API se data fetch karta hai |
| Caching | Previously fetched data save karta hai |
| Background Refetching | Background mein fresh data fetch karta hai |
| Mutations | Server par data create, update aur delete karta hai |
| Query Invalidation | Outdated cache ko stale mark karta hai |
| Pagination | Page-based data fetching |
| Infinite Queries | Load more functionality |
| Retry | Failed requests dobara attempt kar sakta hai |
| Optimistic Updates | Server response se pehle UI update kar sakta hai |
| DevTools | Queries aur cache inspect karne mein help karta hai |

### TanStack Query vs useEffect

| useEffect + useState | TanStack Query |
|---|---|
| Manual API handling | Structured API handling |
| Manual loading state | Built-in loading states |
| Manual caching | Automatic caching |
| Manual refetching | Built-in refetching |
| Manual synchronization | Server-state synchronization |
| More boilerplate | Less boilerplate |

---

## 3. Client State vs Server State

TanStack Query samajhne se pehle state ki do important types samajhna zaroori hain.

### Client State

Client state wo data hai jo application ke frontend mein manage hota hai.

Examples:

- Modal open ya close.
- Sidebar toggle.
- Theme: dark ya light.
- Form input values.
- Selected tab.
- Temporary UI filters.

Iske liye useState, Context API, Zustand ya Redux Toolkit use kar sakte hain.

### Server State

Server state wo data hai jo backend ya database se aata hai.

Examples:

- Users.
- Products.
- Orders.
- Blog posts.
- Dashboard statistics.
- Customer information.

Is data ko fetch, cache aur synchronize karne ke liye TanStack Query useful hai.

### Important Difference

```text
Client State:
React Application
       |
       v
useState / Zustand / Redux


Server State:
React Application
       |
       v
TanStack Query
       |
       v
Backend API
       |
       v
Database
```

**Important:** TanStack Query aur Redux Toolkit ek doosre ke alternatives nahi hain. Dono ek application mein saath use ho sakte hain.

---

## 4. Installation

### React + TypeScript

```bash
npm install @tanstack/react-query
```

React Query DevTools:

```bash
npm install @tanstack/react-query-devtools
```

### React + JavaScript

```bash
npm install @tanstack/react-query
```

### React Native / Expo

```bash
npm install @tanstack/react-query
```

---

## 5. Project Structure

Recommended feature-based structure:

```text
src/
│
├── app/
│   ├── App.tsx
│   └── providers.tsx
│
├── lib/
│   └── queryClient.ts
│
├── services/
│   └── api.ts
│
├── features/
│   │
│   ├── products/
│   │   ├── api/
│   │   │   └── productsApi.ts
│   │   │
│   │   ├── hooks/
│   │   │   └── useProducts.ts
│   │   │
│   │   ├── components/
│   │   │   └── ProductList.tsx
│   │   │
│   │   └── types/
│   │       └── product.types.ts
│   │
│   ├── users/
│   │   ├── api/
│   │   ├── hooks/
│   │   ├── components/
│   │   └── types/
│   │
│   └── orders/
│       ├── api/
│       ├── hooks/
│       ├── components/
│       └── types/
│
└── main.tsx
```

Har feature ka apna API logic, hooks, components aur types rakhna code ko organized banata hai.

---

# 6. QueryClient Kya Hai?

`QueryClient` TanStack Query ka central manager hai.

Ye application ki queries, mutations aur cache ko manage karta hai.

### queryClient.ts

```tsx
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,
      gcTime: 1000 * 60 * 10,
      retry: 1,
      refetchOnWindowFocus: true,
    },
  },
});
```

### Important Options

| Option | Description |
|---|---|
| staleTime | Kitni dair tak data fresh samjha jayega |
| gcTime | Inactive cache kitni dair memory mein rahega |
| retry | Failed request kitni baar retry hogi |
| enabled | Query execute karni hai ya nahi |
| refetchOnWindowFocus | Window focus hone par refetch |
| refetchOnReconnect | Internet reconnect hone par refetch |
| refetchInterval | Fixed interval par refetch |

**Note:** TanStack Query v5 mein `cacheTime` ka naam change hokar `gcTime` ho gaya hai.

---

## 7. QueryClientProvider

Application ko `QueryClientProvider` ke andar wrap karna zaroori hai.

### main.tsx

```tsx
import React from "react";
import ReactDOM from "react-dom/client";

import { QueryClientProvider } from "@tanstack/react-query";

import { queryClient } from "./lib/queryClient";
import App from "./App";

ReactDOM.createRoot(
  document.getElementById("root")!
).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </React.StrictMode>
);
```

Ab application ke components mein TanStack Query hooks use kar sakte hain.

---

# 8. useQuery() Kya Hai?

`useQuery()` server se data fetch karne ke liye use hota hai.

Example:

```tsx
import { useQuery } from "@tanstack/react-query";

function Products() {
  const { data, isLoading, isError, error } = useQuery({
    queryKey: ["products"],

    queryFn: async () => {
      const response = await fetch("/api/products");

      if (!response.ok) {
        throw new Error("Products fetch failed");
      }

      return response.json();
    },
  });

  if (isLoading) {
    return <p>Loading...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <div>
      {data.map((product: any) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}

export default Products;
```

### useQuery() Ke Important Properties

```tsx
const {
  data,
  error,
  isLoading,
  isFetching,
  isError,
  isSuccess,
  isPending,
  refetch,
  status,
  fetchStatus,
} = useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
});
```

| Property | Meaning |
|---|---|
| data | API response |
| error | Error information |
| isLoading | Initial loading state |
| isFetching | Request currently execute ho rahi hai |
| isError | Query fail hui hai |
| isSuccess | Query successful hui hai |
| isPending | Query abhi successful ya failed nahi hui |
| refetch | Manually query dobara execute karna |
| status | Query ki state |
| fetchStatus | Fetching process ki state |

**isLoading aur isFetching mein difference:**

- `isLoading`: Initial data fetch ho raha ho.
- `isFetching`: Koi bhi fetch request chal rahi ho, including background refetch.

---

# 9. Query Keys

Query Key TanStack Query ka bohat important concept hai.

Har query ki unique identity hoti hai, jise Query Key kehte hain.

Example:

```tsx
useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
});
```

Different queries:

```tsx
["products"]

["users"]

["orders"]

["products", 10]

["products", { category: "mobile" }]
```

TanStack Query Query Keys ki madad se cache identify karta hai.

### Dynamic Query Keys

Suppose humein specific product fetch karna hai:

```tsx
const productId = 10;

const { data } = useQuery({
  queryKey: ["products", productId],

  queryFn: () => fetchProductById(productId),
});
```

Agar product ID change hogi, to query key bhi change hogi aur us ID ke liye separate cache use hoga.

### Query Key Best Practice

```tsx
const queryKeys = {
  all: ["products"] as const,

  lists: () => [...queryKeys.all, "list"] as const,

  list: (filters: object) =>
    [...queryKeys.lists(), filters] as const,

  details: () => [...queryKeys.all, "detail"] as const,

  detail: (id: number) =>
    [...queryKeys.details(), id] as const,
};
```

Usage:

```tsx
useQuery({
  queryKey: queryKeys.detail(10),
  queryFn: () => fetchProductById(10),
});
```

**Rule:** Query function mein jo changing variables use ho rahe hon, unhein query key mein bhi include karein.

---

# 10. API Functions Separate Karna

Har component mein API logic likhne ke bajaye separate service functions banayein.

### productsApi.ts

```tsx
export interface Product {
  id: number;
  title: string;
  price: number;
  description: string;
}

const API_URL = "https://fakestoreapi.com";

export const fetchProducts = async (): Promise<Product[]> => {
  const response = await fetch(`${API_URL}/products`);

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
};

export const fetchProductById = async (
  id: number
): Promise<Product> => {
  const response = await fetch(`${API_URL}/products/${id}`);

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  return response.json();
};
```

### useProducts.ts

```tsx
import { useQuery } from "@tanstack/react-query";

import {
  fetchProducts,
  fetchProductById,
} from "../api/productsApi";

export const useProducts = () => {
  return useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });
};

export const useProduct = (id: number) => {
  return useQuery({
    queryKey: ["products", id],
    queryFn: () => fetchProductById(id),
  });
};
```

Ab components clean rahenge.

---

# 11. staleTime vs gcTime

Ye dono concepts samajhna bohat zaroori hain.

### staleTime

`staleTime` batata hai ke fetched data kitni dair tak fresh rahega.

Example:

```tsx
useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,

  staleTime: 1000 * 60 * 5,
});
```

Iska matlab data 5 minutes tak fresh rahega.

### gcTime

`gcTime` batata hai ke inactive query ka cached data kitni dair tak memory mein rakha jayega.

```tsx
useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,

  gcTime: 1000 * 60 * 10,
});
```

Iska matlab inactive query ka cache 10 minutes tak retain kiya ja sakta hai.

### Difference

| staleTime | gcTime |
|---|---|
| Data freshness control karta hai | Inactive cache lifetime control karta hai |
| Fresh ya stale decide karta hai | Cache garbage collection control karta hai |
| Query refetch behavior affect karta hai | Cache cleanup affect karta hai |

Example:

```tsx
useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers,

  staleTime: 60_000,
  gcTime: 300_000,
});
```

---

# 12. useMutation() Kya Hai?

`useMutation()` server par data modify karne ke liye use hota hai.

Examples:

- POST: New record create karna.
- PUT: Complete record update karna.
- PATCH: Partial record update karna.
- DELETE: Record delete karna.

### Example: Create Product

```tsx
import { useMutation } from "@tanstack/react-query";

interface ProductInput {
  title: string;
  price: number;
}

async function createProduct(product: ProductInput) {
  const response = await fetch("/api/products", {
    method: "POST",

    headers: {
      "Content-Type": "application/json",
    },

    body: JSON.stringify(product),
  });

  if (!response.ok) {
    throw new Error("Product creation failed");
  }

  return response.json();
}

function CreateProduct() {
  const mutation = useMutation({
    mutationFn: createProduct,

    onSuccess: (data) => {
      console.log("Product created:", data);
    },

    onError: (error) => {
      console.log("Error:", error.message);
    },
  });

  const handleSubmit = () => {
    mutation.mutate({
      title: "Laptop",
      price: 1200,
    });
  };

  return (
    <div>
      <button
        onClick={handleSubmit}
        disabled={mutation.isPending}
      >
        {mutation.isPending ? "Creating..." : "Create Product"}
      </button>

      {mutation.isSuccess && <p>Product created!</p>}

      {mutation.isError && <p>{mutation.error.message}</p>}
    </div>
  );
}
```

### Mutation Properties

| Property | Description |
|---|---|
| mutate | Mutation execute karta hai |
| mutateAsync | Promise return karta hai |
| isPending | Mutation execute ho rahi hai |
| isSuccess | Mutation successful |
| isError | Mutation failed |
| data | Mutation response |
| error | Error information |
| reset | Mutation state reset karta hai |

---

# 13. Query Invalidation

Suppose hum products fetch karte hain aur phir new product create kar dete hain.

Ab products ki purani cached list outdated ho sakti hai.

Is situation mein `invalidateQueries()` use hota hai.

```tsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function CreateProduct() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: createProduct,

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ["products"],
      });
    },
  });

  return (
    <button
      onClick={() =>
        mutation.mutate({
          title: "Mobile",
          price: 500,
        })
      }
    >
      Add Product
    </button>
  );
}
```

### invalidateQueries() Kya Karta Hai?

1. Matching query ko stale mark karta hai.
2. Active matching queries ko background mein refetch kar sakta hai.
3. Fresh server data UI mein update ho jata hai.

Example:

```tsx
queryClient.invalidateQueries({
  queryKey: ["products"],
});
```

Specific product:

```tsx
queryClient.invalidateQueries({
  queryKey: ["products", 10],
});
```

---

# 14. QueryClient Methods

`useQueryClient()` se QueryClient access kar sakte hain.

```tsx
const queryClient = useQueryClient();
```

Important methods:

### invalidateQueries()

Cached data stale mark karta hai.

```tsx
queryClient.invalidateQueries({
  queryKey: ["products"],
});
```

### refetchQueries()

Matching queries ko manually refetch karta hai.

```tsx
queryClient.refetchQueries({
  queryKey: ["products"],
});
```

### getQueryData()

Existing cached data read karta hai.

```tsx
const products = queryClient.getQueryData([
  "products",
]);
```

### setQueryData()

Cache manually update karta hai.

```tsx
queryClient.setQueryData(
  ["products"],
  (oldData: Product[] | undefined) => {
    return oldData ? [...oldData, newProduct] : [newProduct];
  }
);
```

### removeQueries()

Matching queries cache se remove karta hai.

```tsx
queryClient.removeQueries({
  queryKey: ["products"],
});
```

### clear()

Query aur mutation caches clear karta hai.

```tsx
queryClient.clear();
```

---

# 15. Dependent Queries

Kabhi ek API ka response doosri API ke liye required hota hai.

Example:

1. Pehle user fetch karo.
2. User ID milne ke baad uske orders fetch karo.

```tsx
const { data: user } = useQuery({
  queryKey: ["user"],
  queryFn: fetchUser,
});

const userId = user?.id;

const { data: orders } = useQuery({
  queryKey: ["orders", userId],

  queryFn: () => fetchUserOrders(userId!),

  enabled: !!userId,
});
```

`enabled` ki wajah se orders query tab tak execute nahi hogi jab tak user ID available nahi hoti.

---

# 16. Pagination

Pagination mein data pages ki form mein fetch hota hai.

Example:

```tsx
import { useQuery } from "@tanstack/react-query";

function Products() {
  const [page, setPage] = React.useState(1);

  const { data, isPending, isPlaceholderData } = useQuery({
    queryKey: ["products", page],

    queryFn: () => fetchProductsByPage(page),

    placeholderData: (previousData) => previousData,
  });

  if (isPending) {
    return <p>Loading...</p>;
  }

  return (
    <div>
      {data.products.map((product: Product) => (
        <p key={product.id}>{product.title}</p>
      ))}

      <button
        disabled={page === 1}
        onClick={() => setPage((old) => old - 1)}
      >
        Previous
      </button>

      <span>{page}</span>

      <button
        disabled={isPlaceholderData || !data.hasMore}
        onClick={() => setPage((old) => old + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

`placeholderData` previous page ka data temporarily show karne mein help karta hai jab next page fetch ho raha ho.

---

# 17. Infinite Queries

Infinite scrolling mein user scroll karta hai aur next data automatically load hota hai.

Iske liye `useInfiniteQuery()` use hota hai.

```tsx
import { useInfiniteQuery } from "@tanstack/react-query";

function Products() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    status,
  } = useInfiniteQuery({
    queryKey: ["products"],

    queryFn: ({ pageParam }) =>
      fetchProductsByPage(pageParam),

    initialPageParam: 1,

    getNextPageParam: (lastPage) => {
      return lastPage.hasMore
        ? lastPage.nextPage
        : undefined;
    },
  });

  if (status === "pending") {
    return <p>Loading...</p>;
  }

  return (
    <div>
      {data.pages.map((page) =>
        page.products.map((product: Product) => (
          <p key={product.id}>{product.title}</p>
        ))
      )}

      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage ? "Loading..." : "Load More"}
      </button>
    </div>
  );
}
```

**Note:** `fetchProductsByPage()` yahan example API function hai. Isay apne backend pagination response ke mutabiq implement karein.

---

# 18. Optimistic Updates

Optimistic Updates ka matlab hai server response aane se pehle UI update kar dena.

Example:

User todo complete karta hai. UI immediately completed show kar deti hai.

Agar server request fail ho jaye to previous state restore kar di jati hai.

```tsx
const queryClient = useQueryClient();

const mutation = useMutation({
  mutationFn: updateTodo,

  onMutate: async (updatedTodo) => {
    await queryClient.cancelQueries({
      queryKey: ["todos"],
    });

    const previousTodos = queryClient.getQueryData([
      "todos",
    ]);

    queryClient.setQueryData(
      ["todos"],
      (old: Todo[] | undefined) =>
        old?.map((todo) =>
          todo.id === updatedTodo.id
            ? { ...todo, ...updatedTodo }
            : todo
        )
    );

    return { previousTodos };
  },

  onError: (_error, _updatedTodo, context) => {
    queryClient.setQueryData(
      ["todos"],
      context?.previousTodos
    );
  },

  onSettled: () => {
    queryClient.invalidateQueries({
      queryKey: ["todos"],
    });
  },
});
```

### Optimistic Update Flow

```text
User Action
    |
    v
Previous Cache Save
    |
    v
UI Immediately Update
    |
    v
API Request
    |
    ├── Success
    |      |
    |      v
    |   Fresh Data
    |
    └── Error
           |
           v
      Previous Cache Restore
```

---

# 19. Error Handling

API errors ko properly handle karna zaroori hai.

```tsx
const { data, isError, error } = useQuery({
  queryKey: ["users"],

  queryFn: async () => {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Unable to fetch users");
    }

    return response.json();
  },
});

if (isError) {
  return <p>{error.message}</p>;
}
```

### Retry Configuration

```tsx
useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers,

  retry: 3,
  retryDelay: 1000,
});
```

Is example mein failed request ko maximum 3 retries milengi.

---

# 20. Mutations with mutateAsync()

`mutateAsync()` Promise return karta hai.

Jab aapko async/await ke saath mutation handle karni ho to ye useful hai.

```tsx
const mutation = useMutation({
  mutationFn: createProduct,
});

async function handleSubmit() {
  try {
    const result = await mutation.mutateAsync({
      title: "Laptop",
      price: 1000,
    });

    console.log("Created:", result);
  } catch (error) {
    console.log("Failed:", error);
  }
}
```

Difference:

- `mutate()` callback-based approach use karta hai.
- `mutateAsync()` Promise return karta hai.

---

# 21. useQuery vs useMutation

| useQuery | useMutation |
|---|---|
| Data fetch karta hai | Data modify karta hai |
| GET requests mein common | POST, PUT, PATCH, DELETE mein common |
| Query cache use karta hai | Mutation state manage karta hai |
| Data automatically refetch ho sakta hai | Usually manually invalidate/update karte hain |
| Query Key required | Query Key required nahi |

---

# 22. Prefetching

Kabhi hum chahte hain ke user page open kare us se pehle data fetch ho jaye.

Iske liye `prefetchQuery()` use hota hai.

```tsx
const queryClient = useQueryClient();

async function prefetchProducts() {
  await queryClient.prefetchQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });
}
```

Example: User products page par navigate karne wala hai. Navigation se pehle products ka data cache mein load kar sakte hain.

---

# 23. Query Cancellation

Kabhi user page leave kar deta hai jab API request abhi chal rahi hoti hai.

TanStack Query `AbortSignal` provide karta hai.

```tsx
const fetchProducts = async ({
  signal,
}: {
  signal: AbortSignal;
}) => {
  const response = await fetch("/api/products", {
    signal,
  });

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
};
```

Usage:

```tsx
useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
});
```

TanStack Query query function ko signal provide karta hai. Fetch API is signal ke through request cancel kar sakti hai.

---

# 24. React Query DevTools

DevTools se aap application ke andar queries aur cache inspect kar sakte hain.

Installation:

```bash
npm install @tanstack/react-query-devtools
```

Usage:

```tsx
import {
  ReactQueryDevtools,
} from "@tanstack/react-query-devtools";

function App() {
  return (
    <>
      <h1>My Application</h1>

      <ReactQueryDevtools initialIsOpen={false} />
    </>
  );
}
```

DevTools mein aap dekh sakte hain:

- Active queries.
- Inactive queries.
- Query keys.
- Cached data.
- Query status.
- Fetching status.
- Query errors.
- Refetch controls.

Development ke waqt ye debugging ke liye bohat useful hai.

---

# 25. TanStack Query with TypeScript

TanStack Query TypeScript ke saath achi type inference provide karta hai.

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}
```

API function:

```tsx
const fetchUsers = async (): Promise<User[]> => {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
};
```

Query:

```tsx
const { data, isSuccess } = useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers,
});

if (isSuccess) {
  data.forEach((user) => {
    console.log(user.name);
  });
}
```

TypeScript ko API function ke return type se data ka type automatically infer ho jata hai.

---

# 26. TanStack Query with Axios

TanStack Query fetch API tak limited nahi hai. Aap Axios bhi use kar sakte hain.

Installation:

```bash
npm install axios
```

API function:

```tsx
import axios from "axios";

const API = axios.create({
  baseURL: "https://api.example.com",
});

export const fetchUsers = async () => {
  const response = await API.get("/users");

  return response.data;
};
```

Query:

```tsx
const { data } = useQuery({
  queryKey: ["users"],
  queryFn: fetchUsers,
});
```

Axios interceptors ke through authentication headers aur centralized error handling bhi manage kar sakte hain.

---

# 27. TanStack Query with React Native / Expo

TanStack Query React Native applications mein bhi use ho sakta hai.

Example use cases:

- Products fetch karna.
- Orders fetch karna.
- User profile load karna.
- Cart data server se synchronize karna.
- Notifications fetch karna.
- Pagination aur infinite scrolling.

### Setup

```tsx
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,
      gcTime: 1000 * 60 * 10,
      retry: 2,
    },
  },
});
```

### App Provider

```tsx
import { QueryClientProvider } from "@tanstack/react-query";

import { queryClient } from "./src/lib/queryClient";

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MainApp />
    </QueryClientProvider>
  );
}
```

### Important React Native Note

React Native mein browser ke `window focus` events available nahi hote.

App foreground/background state ko manage karne ke liye React Native ka `AppState` use karke TanStack Query ke `focusManager` ke saath integrate kiya ja sakta hai.

Isi tarah network connectivity ke liye `onlineManager` aur NetInfo integration useful ho sakti hai.

---

# 28. TanStack Query vs Redux Toolkit

Dono libraries ka purpose different hai.

| Feature | TanStack Query | Redux Toolkit |
|---|---|---|
| Server State | Excellent | Manually manage karna hota hai |
| Client State | Main purpose nahi | Excellent |
| API Fetching | Built-in query system | createAsyncThunk ya RTK Query |
| Caching | Automatic query cache | RTK Query ke through |
| Mutations | useMutation | RTK Query mutations |
| Global State | Query cache | Redux store |
| DevTools | Query DevTools | Redux DevTools |
| Best Use | Server data | Complex client/global state |

### Kab TanStack Query Use Karein?

- Dashboard APIs.
- Products listing.
- User profiles.
- Orders.
- Blog applications.
- Search results.
- Pagination.
- Infinite scrolling.

### Kab Redux Toolkit Use Karein?

- Complex global application state.
- Multi-step workflows.
- Shared client-side business state.
- Cart state.
- Complex UI state.
- State transitions jinhein centralized manage karna ho.

### Dono Saath Use Kar Sakte Hain?

Bilkul.

Example:

```text
React Application
       |
       ├── Redux Toolkit
       |      |
       |      ├── Cart State
       |      ├── UI State
       |      └── User Preferences
       |
       └── TanStack Query
              |
              ├── Products API
              ├── Orders API
              ├── Users API
              └── Dashboard API
```

---

# 29. Best Practices

1. API functions ko components se separate rakhein.
2. Query Keys meaningful aur unique rakhein.
3. Dynamic variables ko Query Key mein include karein.
4. Har query ke liye proper error handling karein.
5. `staleTime` application ki requirements ke mutabiq set karein.
6. Successful mutations ke baad relevant queries invalidate karein.
7. Reusable custom hooks banayein.
8. TypeScript interfaces aur return types define karein.
9. Server state ko unnecessarily Redux mein duplicate na karein.
10. Optimistic updates carefully implement karein.
11. Authentication aur authorization backend par enforce karein.
12. Logout ya account switching par private cached data clear ya remove karein.

---

# 30. Common Mistakes

### Mistake 1: QueryClient ko component ke andar create karna

Incorrect:

```tsx
function App() {
  const queryClient = new QueryClient();

  return <QueryClientProvider client={queryClient} />;
}
```

Is se har render par naya QueryClient create ho sakta hai.

Correct:

```tsx
export const queryClient = new QueryClient();
```

### Mistake 2: Query Key mein dynamic variable include na karna

Incorrect:

```tsx
useQuery({
  queryKey: ["product"],
  queryFn: () => fetchProductById(productId),
});
```

Correct:

```tsx
useQuery({
  queryKey: ["product", productId],
  queryFn: () => fetchProductById(productId),
});
```

### Mistake 3: fetch API mein error throw na karna

Incorrect:

```tsx
const fetchUsers = async () => {
  const response = await fetch("/api/users");

  return response.json();
};
```

`fetch()` HTTP 404 ya 500 par automatically reject nahi karta.

Correct:

```tsx
const fetchUsers = async () => {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Request failed");
  }

  return response.json();
};
```

### Mistake 4: Mutation ke baad cache update na karna

Agar mutation ke baad displayed query ka data outdated ho gaya hai, to relevant query invalidate ya update karein.

```tsx
queryClient.invalidateQueries({
  queryKey: ["products"],
});
```

### Mistake 5: Har jagah useQuery use karna

Data fetch karne ke liye `useQuery()` aur server data modify karne ke liye generally `useMutation()` use karein.

---

# 31. Practice Projects

TanStack Query seekhne ke liye ye projects banayein:

### Beginner

1. Users Listing App.
2. Products Fetching App.
3. Single Product Details.
4. Search Users App.

### Intermediate

1. CRUD Application.
2. Blog Management System.
3. Pagination Products Dashboard.
4. Infinite Scroll Application.
5. Search + Filter + Sorting.

### Advanced

1. E-commerce Dashboard.
2. Real-Time Data Synchronization.
3. Optimistic Update Todo App.
4. Admin Dashboard with Multiple APIs.
5. React Native Expo Application with API Caching.

---

# 32. Learning Roadmap

TanStack Query ko is order mein learn karein:

```text
01. Introduction to TanStack Query
        |
02. Installation and Setup
        |
03. QueryClient
        |
04. QueryClientProvider
        |
05. useQuery()
        |
06. Query Keys
        |
07. Loading and Error States
        |
08. Caching
        |
09. staleTime and gcTime
        |
10. useMutation()
        |
11. Query Invalidation
        |
12. QueryClient Methods
        |
13. Dependent Queries
        |
14. Pagination
        |
15. Infinite Queries
        |
16. Optimistic Updates
        |
17. Query Cancellation
        |
18. Prefetching
        |
19. TypeScript Integration
        |
20. Axios Integration
        |
21. React Native Integration
        |
22. Performance and Best Practices
```

---

# 33. Official Documentation

TanStack Query ko properly learn karne ke liye official documentation follow karein:

- [TanStack Query Official Documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Installation](https://tanstack.com/query/latest/docs/framework/react/installation)
- [Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
- [Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)
- [Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [Pagination](https://tanstack.com/query/latest/docs/framework/react/guides/paginated-queries)
- [Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries)
- [TypeScript](https://tanstack.com/query/latest/docs/framework/react/typescript)

---

## Final Goal

TanStack Query seekhne ke baad aap React aur React Native applications mein professional API management implement kar sakenge.

Aapko specially **useQuery, useMutation, Query Keys, Caching, Query Invalidation, Pagination aur Optimistic Updates** par strong grip honi chahiye.