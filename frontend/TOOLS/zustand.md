# Zustand — Complete Learning Guide

Zustand ek lightweight state management library hai jo React aur React Native applications mein global state manage karne ke liye use hoti hai.

Zustand ki madad se hum application ka data multiple components ke darmiyan share kar sakte hain, bina unnecessary Context Providers aur complex reducers ke.

Is repository ka purpose Zustand ko beginner se advanced level tak seekhna hai, jismein practical examples, TypeScript, API integration, middleware, persistence aur real-world application architecture cover ki jayegi.

---

# Table of Contents

1. [Introduction to State Management](#1-introduction-to-state-management)
2. [What is Zustand?](#2-what-is-zustand)
3. [Why Use Zustand?](#3-why-use-zustand)
4. [Zustand vs Other State Management Libraries](#4-zustand-vs-other-state-management-libraries)
5. [Installation and Setup](#5-installation-and-setup)
6. [Understanding Zustand Store](#6-understanding-zustand-store)
7. [Creating Your First Store](#7-creating-your-first-store)
8. [Understanding State and Actions](#8-understanding-state-and-actions)
9. [The set Function](#9-the-set-function)
10. [The get Function](#10-the-get-function)
11. [Reading State in Components](#11-reading-state-in-components)
12. [Selectors](#12-selectors)
13. [Updating State](#13-updating-state)
14. [Deleting and Resetting State](#14-deleting-and-resetting-state)
15. [Multiple Stores](#15-multiple-stores)
16. [TypeScript with Zustand](#16-typescript-with-zustand)
17. [Async Actions](#17-async-actions)
18. [API Integration](#18-api-integration)
19. [Middleware](#19-middleware)
20. [Persist Middleware](#20-persist-middleware)
21. [Zustand with React Native](#21-zustand-with-react-native)
22. [Zustand with Expo](#22-zustand-with-expo)
23. [Local Storage and Secure Storage](#23-local-storage-and-secure-storage)
24. [DevTools Middleware](#24-devtools-middleware)
25. [Immer Middleware](#25-immer-middleware)
26. [Subscribe and SubscribeWithSelector](#26-subscribe-and-subscribewithselector)
27. [Combine Middleware](#27-combine-middleware)
28. [Slices Pattern](#28-slices-pattern)
29. [Vanilla Store](#29-vanilla-store)
30. [Zustand with React Context](#30-zustand-with-react-context)
31. [Shopping Cart Example](#31-shopping-cart-example)
32. [Authentication Store](#32-authentication-store)
33. [Performance Optimization](#33-performance-optimization)
34. [Best Practices](#34-best-practices)
35. [Testing Zustand Stores](#35-testing-zustand-stores)
36. [Common Mistakes](#36-common-mistakes)
37. [Real-World Projects](#37-real-world-projects)
38. [Learning Roadmap](#38-learning-roadmap)
39. [Official Documentation](#39-official-documentation)

---

# 1. Introduction to State Management

React applications mein State se murad application ka woh data hai jo time ke sath change ho sakta hai.

Example:

- User information
- Login status
- Shopping cart
- Products
- Selected language
- Theme
- Notifications
- Application settings

### React Local State

React mein `useState` ke through local component state manage hoti hai.

```tsx
import { useState } from "react";
import { View, Text, Button } from "react-native";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>{count}</Text>

      <Button
        title="Increase"
        onPress={() => setCount(count + 1)}
      />
    </View>
  );
}
```

Is example mein `count` sirf Counter component ke andar available hai.

Agar multiple components ko same data ki zaroorat ho to state ko share karna padta hai.

### State Management ki zaroorat kyun hoti hai?

Suppose ek e-commerce application hai:

```text
Application
│
├── Navbar
│   └── Cart Count
│
├── Product Page
│   └── Add to Cart
│
├── Cart Page
│   └── Cart Products
│
└── Checkout Page
    └── Total Price
```

In tamam components ko shopping cart ka data chahiye.

Agar har component apni separate state maintain kare to data synchronize karna difficult ho jayega.

Global State Management is problem ko solve karti hai.

---

# 2. What is Zustand?

Zustand ek lightweight state management library hai jo React applications mein global state manage karne ke liye use hoti hai.

Zustand mein hum ek Store create karte hain. Store ke andar state aur us state ko update karne wale actions define karte hain.

Components directly store se required data access kar sakte hain.

### Zustand Architecture

```text
             React Application
                    |
                    |
              Zustand Store
                    |
          ---------------------
          |                   |
        State               Actions
          |                   |
          |                   |
      User Data          Update User
      Cart Data          Add to Cart
      Theme              Change Theme
      Products           Update Products
          |                   |
          ---------------------
                    |
                    |
             React Components
                    |
          ---------------------
          |         |         |
        Home      Cart      Profile
```

### Simple Example

```tsx
import { create } from "zustand";

interface CounterStore {
  count: number;
  increase: () => void;
}

export const useCounterStore = create<CounterStore>()((set) => ({
  count: 0,

  increase: () =>
    set((state) => ({
      count: state.count + 1,
    })),
}));
```

Yahan:

- `create` store create karta hai.
- `count` state hai.
- `increase` action hai.
- `set` state update karta hai.

---

# 3. Why Use Zustand?

Zustand ko React developers is liye use karte hain kyun ke ye simple aur flexible state management provide karta hai.

### Important Features

| Feature | Description |
|---|---|
| Lightweight | Minimal API aur simple implementation |
| Simple API | Store create karna easy |
| No Provider Required | Normal stores ke liye Provider ki zaroorat nahi |
| Global State | Multiple components mein data share |
| Selectors | Required state subscribe karna |
| Middleware | Additional functionality |
| Persistence | State storage mein save karna |
| TypeScript | Type-safe state management |
| Async Actions | API requests handle karna |
| Vanilla Store | React ke baghair store create karna |

### Zustand ke Benefits

1. Redux ke muqable mein kam boilerplate.
2. State aur actions ek hi store mein manage hote hain.
3. Components sirf required state subscribe kar sakte hain.
4. Middleware ke through functionality extend ki ja sakti hai.
5. React Native aur Expo applications mein bhi use hota hai.

---

# 4. Zustand vs Other State Management Libraries

React ecosystem mein multiple state management solutions available hain.

| Feature | Zustand | Redux Toolkit | Context API |
|---|---|---|---|
| Setup | Simple | More structured | Built-in |
| Boilerplate | Low | Moderate | Low |
| Global State | Yes | Yes | Yes |
| Middleware | Yes | Yes | Not built-in |
| Async Logic | Store actions | Thunks / RTK Query | Custom logic |
| DevTools | Supported | Supported | Limited |
| Provider | Usually not required | Provider required | Provider required |
| Best Use | Simple to complex shared state | Structured large applications | Limited shared state |

### Zustand kab use karein?

- Authentication state
- Shopping cart
- User profile
- Theme management
- Application settings
- Filters and sorting
- Multi-step forms
- React Native application state

**Important:** Zustand har situation mein Redux ya Context API ka replacement nahi hai. State management solution application ki requirements ke mutabiq select karni chahiye.

---

# 5. Installation and Setup

Zustand install karne ke liye:

```bash
npm install zustand
```

Yarn:

```bash
yarn add zustand
```

pnpm:

```bash
pnpm add zustand
```

### TypeScript

Zustand TypeScript support built-in provide karta hai.

Is liye TypeScript use karne ke liye separate Zustand types package install karne ki zaroorat nahi hoti.

### Project Structure

```text
zustand-learning/
│
├── src/
│   │
│   ├── components/
│   │   ├── Counter.tsx
│   │   ├── UserProfile.tsx
│   │   └── Cart.tsx
│   │
│   ├── store/
│   │   ├── counterStore.ts
│   │   ├── userStore.ts
│   │   ├── cartStore.ts
│   │   └── authStore.ts
│   │
│   ├── services/
│   │   └── api.ts
│   │
│   ├── types/
│   │   └── index.ts
│   │
│   ├── App.tsx
│   │
│   └── main.tsx
│
├── package.json
└── README.md
```

---

# 6. Understanding Zustand Store

Store Zustand ka central part hota hai.

Store ke andar hum state aur actions define karte hain.

### Store ke Components

```text
Store
│
├── State
│   ├── count
│   ├── name
│   └── users
│
└── Actions
    ├── increase()
    ├── updateName()
    └── addUser()
```

### Example

```tsx
import { create } from "zustand";

interface UserStore {
  name: string;
  age: number;

  updateName: (name: string) => void;
  updateAge: (age: number) => void;
}

export const useUserStore = create<UserStore>()((set) => ({
  name: "Hassan",
  age: 24,

  updateName: (name) => set({ name }),

  updateAge: (age) => set({ age }),
}));
```

Yahan:

- `name` aur `age` state properties hain.
- `updateName` aur `updateAge` actions hain.
- `set` state ko update karta hai.

---

# 7. Creating Your First Store

Chaliye ek simple Counter Store create karte hain.

### Step 1: Store Create Karein

File: `store/counterStore.ts`

```tsx
import { create } from "zustand";

interface CounterState {
  count: number;

  increase: () => void;
  decrease: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>()((set) => ({
  count: 0,

  increase: () =>
    set((state) => ({
      count: state.count + 1,
    })),

  decrease: () =>
    set((state) => ({
      count: state.count - 1,
    })),

  reset: () =>
    set({
      count: 0,
    }),
}));
```

### Step 2: Component Mein Use Karein

File: `components/Counter.tsx`

```tsx
import { View, Text, Button } from "react-native";
import { useCounterStore } from "../store/counterStore";

export default function Counter() {
  const count = useCounterStore((state) => state.count);

  const increase = useCounterStore(
    (state) => state.increase
  );

  const decrease = useCounterStore(
    (state) => state.decrease
  );

  const reset = useCounterStore(
    (state) => state.reset
  );

  return (
    <View>
      <Text>Count: {count}</Text>

      <Button title="Increase" onPress={increase} />

      <Button title="Decrease" onPress={decrease} />

      <Button title="Reset" onPress={reset} />
    </View>
  );
}
```

Ab Counter component global Zustand store ko use kar raha hai.

---

# 8. Understanding State and Actions

Zustand mein state aur actions ek hi store mein define kiye ja sakte hain.

### State

State application ka data hota hai.

```tsx
interface UserState {
  name: string;
  email: string;
  isLoggedIn: boolean;
}
```

### Actions

Actions state ko update karne wale functions hote hain.

```tsx
interface UserActions {
  updateName: (name: string) => void;
  updateEmail: (email: string) => void;
  logout: () => void;
}
```

### Complete Store

```tsx
import { create } from "zustand";

interface UserStore {
  name: string;
  email: string;
  isLoggedIn: boolean;

  updateName: (name: string) => void;
  updateEmail: (email: string) => void;
  logout: () => void;
}

export const useUserStore = create<UserStore>()((set) => ({
  name: "Hassan",
  email: "hassan@example.com",
  isLoggedIn: true,

  updateName: (name) => set({ name }),

  updateEmail: (email) => set({ email }),

  logout: () =>
    set({
      name: "",
      email: "",
      isLoggedIn: false,
    }),
}));
```

---

# 9. The set Function

`set` Zustand ka important function hai.

Iska purpose store ki state update karna hai.

### Syntax

```tsx
set({
  property: value,
});
```

### Example

```tsx
set({
  name: "Ali",
});
```

### Previous State ke Sath Update

```tsx
set((state) => ({
  count: state.count + 1,
}));
```

Yahan `state` current store state hoti hai.

### Multiple Properties Update

```tsx
set({
  name: "Hassan",
  age: 24,
  isActive: true,
});
```

### Important: Shallow Merge

Zustand ka `set` default mein updated object ko existing top-level state ke sath shallow merge karta hai.

Example:

```tsx
set({
  name: "Ali",
});
```

Is se doosri top-level properties automatically remove nahi hoti.

### Replace Entire State

Agar complete store state replace karni ho:

```tsx
set(
  {
    count: 0,
    increase: () => {},
  },
  true
);
```

`true` ka matlab hai existing state ko replace karna.

**Caution:** Complete state replace karte waqt actions aur required properties bhi include karni hoti hain. Warna store ki functionality break ho sakti hai.

---

# 10. The get Function

`get` function store ki current state access karne ke liye use hota hai.

Ye store ke actions ke andar current values read karne mein useful hai.

### Example

```tsx
import { create } from "zustand";

interface CounterStore {
  count: number;

  increase: () => void;
  double: () => void;
}

export const useCounterStore = create<CounterStore>()(
  (set, get) => ({
    count: 0,

    increase: () =>
      set({
        count: get().count + 1,
      }),

    double: () =>
      set({
        count: get().count * 2,
      }),
  })
);
```

### set vs get

| Function | Purpose |
|---|---|
| `set` | State update |
| `get` | Current state read |

### Important Difference

```tsx
set((state) => ({
  count: state.count + 1,
}));
```

Ye current state ke basis par update karta hai.

```tsx
set({
  count: get().count + 1,
});
```

Ye `get()` se current state read karta hai aur phir update karta hai.

---

# 11. Reading State in Components

Zustand store ko React components mein directly use kiya ja sakta hai.

### Example

```tsx
const count = useCounterStore((state) => state.count);
```

Yahan:

- `useCounterStore` store hook hai.
- `state` complete store state hai.
- `state.count` required property hai.

### Multiple Properties

```tsx
const name = useUserStore((state) => state.name);

const email = useUserStore((state) => state.email);
```

### Actions Access Karna

```tsx
const logout = useUserStore((state) => state.logout);
```

### Important Concept

Zustand ke normal bound store ko React component ke bahar bhi imperative methods ke through access kiya ja sakta hai:

```tsx
const user = useUserStore.getState();

console.log(user.name);
```

Component ke andar React hook use karein, aur component ke bahar `getState()` use kar sakte hain.

---

# 12. Selectors

Selectors Zustand mein specific state properties subscribe karne ke liye use hote hain.

### Example

```tsx
const count = useCounterStore((state) => state.count);
```

Is component ko sirf `count` ki value chahiye.

Agar store ki koi unrelated property change hoti hai to component ko us wajah se re-render hone ki zaroorat nahi hoti.

### Without Selector

```tsx
const store = useCounterStore();
```

Is se component complete store state subscribe karta hai.

### With Selector

```tsx
const count = useCounterStore((state) => state.count);
```

Is se component sirf selected value subscribe karta hai.

### Multiple Values with useShallow

Agar ek selector se object ya array return kar rahe hain to `useShallow` use kar sakte hain.

```tsx
import { useShallow } from "zustand/react/shallow";

const { count, name } = useCounterStore(
  useShallow((state) => ({
    count: state.count,
    name: state.name,
  }))
);
```

`useShallow` shallow comparison ke through unnecessary re-renders avoid karne mein help karta hai.

### Derived State

Derived state woh value hoti hai jo existing state se calculate hoti hai.

```tsx
const total = useCartStore((state) =>
  state.items.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  )
);
```

Is example mein total price separately store karne ke bajaye cart items se calculate ho rahi hai.

---

# 13. Updating State

Zustand mein state update karne ke multiple ways hain.

### 1. Simple Update

```tsx
set({
  name: "Hassan",
});
```

### 2. Previous State Update

```tsx
set((state) => ({
  count: state.count + 1,
}));
```

### 3. Multiple Values

```tsx
set({
  name: "Ali",
  age: 25,
});
```

### 4. Array Update

```tsx
addUser: (user) =>
  set((state) => ({
    users: [...state.users, user],
  })),
```

### 5. Array Item Remove

```tsx
removeUser: (id) =>
  set((state) => ({
    users: state.users.filter(
      (user) => user.id !== id
    ),
  })),
```

### 6. Object Update

Nested objects ko immutable tareeqe se update karna hota hai.

```tsx
set((state) => ({
  user: {
    ...state.user,
    name: "Hassan",
  },
}));
```

---

# 14. Deleting and Resetting State

Zustand mein state reset karne ke liye custom action create kiya ja sakta hai.

### Reset Example

```tsx
import { create } from "zustand";

interface CounterStore {
  count: number;
  increase: () => void;
  reset: () => void;
}

const initialState = {
  count: 0,
};

export const useCounterStore = create<CounterStore>()((set) => ({
  ...initialState,

  increase: () =>
    set((state) => ({
      count: state.count + 1,
    })),

  reset: () => set(initialState),
}));
```

### Delete Array Item

```tsx
removeProduct: (id) =>
  set((state) => ({
    products: state.products.filter(
      (product) => product.id !== id
    ),
  })),
```

### Clear All Items

```tsx
clearProducts: () =>
  set({
    products: [],
  }),
```

---

# 15. Multiple Stores

Zustand mein multiple independent stores create kiye ja sakte hain.

Example:

```text
store/
│
├── authStore.ts
├── userStore.ts
├── cartStore.ts
├── productStore.ts
└── themeStore.ts
```

### Auth Store

```tsx
import { create } from "zustand";

interface AuthStore {
  token: string | null;
  isAuthenticated: boolean;

  login: (token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>()((set) => ({
  token: null,
  isAuthenticated: false,

  login: (token) =>
    set({
      token,
      isAuthenticated: true,
    }),

  logout: () =>
    set({
      token: null,
      isAuthenticated: false,
    }),
}));
```

### Theme Store

```tsx
import { create } from "zustand";

interface ThemeStore {
  theme: "light" | "dark";
  toggleTheme: () => void;
}

export const useThemeStore = create<ThemeStore>()((set) => ({
  theme: "light",

  toggleTheme: () =>
    set((state) => ({
      theme: state.theme === "light" ? "dark" : "light",
    })),
}));
```

### Multiple Stores Use Karna

```tsx
const token = useAuthStore((state) => state.token);

const theme = useThemeStore((state) => state.theme);
```

Har store ko uski responsibility ke mutabiq separate rakhna application ko maintain karna easy banata hai.

---

# 16. TypeScript with Zustand

TypeScript ke sath Zustand use karna recommended hai, especially medium aur large applications mein.

### Interface Define Karna

```tsx
interface CounterState {
  count: number;

  increase: (value: number) => void;
  decrease: (value: number) => void;
}
```

### Typed Store

```tsx
import { create } from "zustand";

interface CounterState {
  count: number;
  increase: (value: number) => void;
}

export const useCounterStore = create<CounterState>()((set) => ({
  count: 0,

  increase: (value) =>
    set((state) => ({
      count: state.count + value,
    })),
}));
```

### Typed Object

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

interface UserStore {
  users: User[];
  addUser: (user: User) => void;
}

export const useUserStore = create<UserStore>()((set) => ({
  users: [],

  addUser: (user) =>
    set((state) => ({
      users: [...state.users, user],
    })),
}));
```

### TypeScript Benefits

- Type safety
- Autocomplete
- Better code readability
- Compile-time error detection
- Easier refactoring
- Better maintainability

---

# 17. Async Actions

Zustand asynchronous actions support karta hai.

Iska matlab hai ke API requests aur asynchronous operations store ke andar define ki ja sakti hain.

### Example

```tsx
import { create } from "zustand";

interface User {
  id: number;
  name: string;
}

interface UserStore {
  users: User[];
  loading: boolean;
  error: string | null;

  fetchUsers: () => Promise<void>;
}

export const useUserStore = create<UserStore>()((set) => ({
  users: [],
  loading: false,
  error: null,

  fetchUsers: async () => {
    set({
      loading: true,
      error: null,
    });

    try {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      if (!response.ok) {
        throw new Error("Failed to fetch users");
      }

      const data: User[] = await response.json();

      set({
        users: data,
        loading: false,
      });
    } catch (error) {
      set({
        error:
          error instanceof Error
            ? error.message
            : "Something went wrong",

        loading: false,
      });
    }
  },
}));
```

### Component

```tsx
import { useEffect } from "react";
import { View, Text, Button } from "react-native";
import { useUserStore } from "../store/userStore";

export default function Users() {
  const users = useUserStore((state) => state.users);
  const loading = useUserStore((state) => state.loading);
  const error = useUserStore((state) => state.error);
  const fetchUsers = useUserStore((state) => state.fetchUsers);

  useEffect(() => {
    fetchUsers();
  }, [fetchUsers]);

  if (loading) {
    return <Text>Loading...</Text>;
  }

  if (error) {
    return <Text>{error}</Text>;
  }

  return (
    <View>
      {users.map((user) => (
        <Text key={user.id}>{user.name}</Text>
      ))}

      <Button title="Refresh" onPress={fetchUsers} />
    </View>
  );
}
```

### Async Topics

- Fetch API
- Axios
- Loading State
- Error State
- API Response
- Request Cancellation
- Retry Logic
- Pagination
- Infinite Scrolling

---

# 18. API Integration

Zustand ko backend APIs ke sath integrate kiya ja sakta hai.

Example: E-commerce products API.

### API Service

File: `services/api.ts`

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
  headers: {
    "Content-Type": "application/json",
  },
});
```

Installation:

```bash
npm install axios
```

### Product Store

File: `store/productStore.ts`

```tsx
import { create } from "zustand";
import { api } from "../services/api";

interface Product {
  id: number;
  title: string;
  price: number;
}

interface ProductStore {
  products: Product[];
  loading: boolean;
  error: string | null;

  fetchProducts: () => Promise<void>;
}

export const useProductStore = create<ProductStore>()((set) => ({
  products: [],
  loading: false,
  error: null,

  fetchProducts: async () => {
    set({
      loading: true,
      error: null,
    });

    try {
      const response = await api.get("/products");

      set({
        products: response.data,
        loading: false,
      });
    } catch (error) {
      set({
        error: "Unable to load products",
        loading: false,
      });
    }
  },
}));
```

### Important Architecture

```text
React Component
       |
       v
Zustand Store
       |
       v
API Service
       |
       v
Axios / Fetch
       |
       v
Backend API
       |
       v
Database
```

**Important:** Zustand global client-side state manage karta hai. Server data caching, automatic refetching aur request synchronization ke liye TanStack Query ya RTK Query bhi use kiya ja sakta hai.

---

# 19. Middleware

Middleware Zustand store ki functionality extend karne ke liye use hota hai.

Middleware store create hone ke process ko wrap karta hai aur additional behavior provide karta hai.

### Important Middleware

| Middleware | Purpose |
|---|---|
| persist | State storage mein save karna |
| devtools | Redux DevTools integration |
| immer | Immutable updates easy banana |
| subscribeWithSelector | Specific state changes subscribe karna |
| combine | Initial state aur actions combine karna |
| redux | Reducer aur dispatch pattern |

### Middleware Import

```tsx
import {
  persist,
  devtools,
  combine,
  subscribeWithSelector,
} from "zustand/middleware";
```

Immer ka middleware separate path se import hota hai:

```tsx
import { immer } from "zustand/middleware/immer";
```

---

# 20. Persist Middleware

Persist middleware store ki state ko storage mein save karta hai.

Iska benefit ye hai ke application reload ya restart hone ke baad bhi saved state restore ho sakti hai.

### Web Example

```tsx
import { create } from "zustand";
import { persist } from "zustand/middleware";

interface CounterStore {
  count: number;
  increase: () => void;
}

export const useCounterStore = create<CounterStore>()(
  persist(
    (set) => ({
      count: 0,

      increase: () =>
        set((state) => ({
          count: state.count + 1,
        })),
    }),
    {
      name: "counter-storage",
    }
  )
);
```

Default web storage `localStorage` hoti hai.

### Persist Options

| Option | Purpose |
|---|---|
| `name` | Storage key |
| `storage` | Custom storage engine |
| `partialize` | Selective state persistence |
| `version` | Storage version |
| `migrate` | Old persisted state migrate karna |
| `merge` | Persisted aur initial state merge karna |
| `onRehydrateStorage` | Rehydration lifecycle handle karna |

### Selective Persistence

Har state property persist karna zaroori nahi hota.

```tsx
persist(
  (set) => ({
    name: "Hassan",
    temporaryMessage: "",

    updateName: (name: string) => set({ name }),
  }),
  {
    name: "user-storage",

    partialize: (state) => ({
      name: state.name,
    }),
  }
);
```

Yahan sirf `name` persist hoga.

---

# 21. Zustand with React Native

Zustand React Native applications mein bhi global state manage karne ke liye use hota hai.

Examples:

- Authentication
- Shopping Cart
- User Profile
- Selected Location
- Theme
- Notifications
- Application Settings

### Installation

```bash
npm install zustand
```

React Native mein `localStorage` available nahi hoti. Is liye persistence ke liye suitable native storage provide karni hoti hai.

### Recommended Storage

- AsyncStorage
- MMKV
- Expo SecureStore

### Example: User Store

```tsx
import { create } from "zustand";

interface UserStore {
  name: string;
  setName: (name: string) => void;
}

export const useUserStore = create<UserStore>()((set) => ({
  name: "",

  setName: (name) => set({ name }),
}));
```

Component:

```tsx
import { View, Text, Button } from "react-native";
import { useUserStore } from "../store/userStore";

export default function Profile() {
  const name = useUserStore((state) => state.name);
  const setName = useUserStore((state) => state.setName);

  return (
    <View>
      <Text>{name}</Text>

      <Button
        title="Update Name"
        onPress={() => setName("Hassan")}
      />
    </View>
  );
}
```

---

# 22. Zustand with Expo

Expo applications mein Zustand ko React Native ki tarah use kiya ja sakta hai.

### Installation

```bash
npx expo install zustand
```

Agar npm installation use karni ho:

```bash
npm install zustand
```

### Expo Project Structure

```text
my-expo-app/
│
├── app/
│   ├── _layout.tsx
│   ├── index.tsx
│   ├── login.tsx
│   └── profile.tsx
│
├── store/
│   ├── authStore.ts
│   ├── cartStore.ts
│   └── userStore.ts
│
├── services/
│   └── api.ts
│
├── components/
│
├── assets/
│
├── app.json
└── package.json
```

### Expo Router Screen

```tsx
import { View, Text, Button } from "react-native";
import { useCounterStore } from "../store/counterStore";

export default function HomeScreen() {
  const count = useCounterStore((state) => state.count);

  const increase = useCounterStore(
    (state) => state.increase
  );

  return (
    <View>
      <Text>Count: {count}</Text>

      <Button title="Increase" onPress={increase} />
    </View>
  );
}
```

Zustand store ko use karne ke liye Expo Router mein additional Provider create karna zaroori nahi hota.

---

# 23. Local Storage and Secure Storage

React Native applications mein Zustand ke sath persistent storage integrate ki ja sakti hai.

### AsyncStorage Installation

```bash
npx expo install @react-native-async-storage/async-storage
```

### AsyncStorage with Zustand

```tsx
import { create } from "zustand";

import {
  persist,
  createJSONStorage,
} from "zustand/middleware";

import AsyncStorage from "@react-native-async-storage/async-storage";

interface UserStore {
  name: string;
  setName: (name: string) => void;
}

export const useUserStore = create<UserStore>()(
  persist(
    (set) => ({
      name: "",

      setName: (name) => set({ name }),
    }),
    {
      name: "user-storage",

      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### How It Works

```text
User Updates State
        |
        v
Zustand Store
        |
        v
Persist Middleware
        |
        v
AsyncStorage
        |
        v
Application Restart
        |
        v
Stored State Rehydrated
```

### SecureStore

Sensitive small values jaise authentication tokens ke liye Expo SecureStore use kiya ja sakta hai.

Installation:

```bash
npx expo install expo-secure-store
```

SecureStore ko Zustand ke sath integrate karne ke liye custom storage adapter create kar sakte hain.

```tsx
import * as SecureStore from "expo-secure-store";

export const secureStorage = {
  getItem: (name: string) => SecureStore.getItemAsync(name),

  setItem: (name: string, value: string) =>
    SecureStore.setItemAsync(name, value),

  removeItem: (name: string) =>
    SecureStore.deleteItemAsync(name),
};
```

Use:

```tsx
import { create } from "zustand";
import {
  persist,
  createJSONStorage,
} from "zustand/middleware";

import { secureStorage } from "../services/secureStorage";

interface AuthStore {
  token: string | null;
  setToken: (token: string | null) => void;
}

export const useAuthStore = create<AuthStore>()(
  persist(
    (set) => ({
      token: null,

      setToken: (token) => set({ token }),
    }),
    {
      name: "auth-storage",
      storage: createJSONStorage(() => secureStorage),
    }
  )
);
```

**Security Note:** SecureStore sensitive small values ke liye hai. Is mein large application datasets store nahi karne chahiye. Persist middleware ki rehydration ko handle karna bhi important hai, especially jab application startup par authentication check kar rahi ho.

---

# 24. DevTools Middleware

DevTools middleware Zustand ko Redux DevTools ke sath integrate karta hai.

Is se developers state changes inspect aur debug kar sakte hain.

### Installation

```bash
npm install @redux-devtools/extension
```

### Example

```tsx
import { create } from "zustand";
import { devtools } from "zustand/middleware";

interface CounterStore {
  count: number;
  increase: () => void;
}

export const useCounterStore = create<CounterStore>()(
  devtools(
    (set) => ({
      count: 0,

      increase: () =>
        set(
          (state) => ({
            count: state.count + 1,
          }),
          false,
          "counter/increase"
        ),
    }),
    {
      name: "Counter Store",
    }
  )
);
```

### Benefits

- State changes inspect karna
- Actions track karna
- Debugging
- Time travel debugging
- State history inspect karna

Development ke dauran DevTools useful hota hai.

---

# 25. Immer Middleware

Normally nested objects update karte waqt spread operator use karna padta hai.

Complex nested state mein ye code lengthy ho sakta hai.

Immer middleware is process ko easy banata hai.

### Installation

```bash
npm install immer
```

### Without Immer

```tsx
set((state) => ({
  user: {
    ...state.user,
    address: {
      ...state.user.address,
      city: "Lahore",
    },
  },
}));
```

### With Immer

```tsx
import { create } from "zustand";
import { immer } from "zustand/middleware/immer";

interface UserStore {
  user: {
    name: string;
    address: {
      city: string;
    };
  };

  updateCity: (city: string) => void;
}

export const useUserStore = create<UserStore>()(
  immer((set) => ({
    user: {
      name: "Hassan",

      address: {
        city: "Muridke",
      },
    },

    updateCity: (city) =>
      set((state) => {
        state.user.address.city = city;
      }),
  }))
);
```

Immer internally immutable updates handle karta hai, is liye draft state ko mutate karne jaisi syntax likh sakte hain.

---

# 26. Subscribe and SubscribeWithSelector

Zustand mein React components ke bahar bhi store changes listen kiye ja sakte hain.

### Basic Subscribe

```tsx
const unsubscribe = useCounterStore.subscribe((state) => {
  console.log("New count:", state.count);
});
```

Jab store update hoga to callback execute hoga.

### Unsubscribe

```tsx
unsubscribe();
```

### SubscribeWithSelector Middleware

Agar sirf specific property ki changes listen karni hon to `subscribeWithSelector` use karein.

```tsx
import { create } from "zustand";
import { subscribeWithSelector } from "zustand/middleware";

interface CounterStore {
  count: number;
  increase: () => void;
}

export const useCounterStore = create<CounterStore>()(
  subscribeWithSelector((set) => ({
    count: 0,

    increase: () =>
      set((state) => ({
        count: state.count + 1,
      })),
  }))
);
```

### Specific Property Subscribe Karna

```tsx
const unsubscribe = useCounterStore.subscribe(
  (state) => state.count,

  (count, previousCount) => {
    console.log("Current:", count);
    console.log("Previous:", previousCount);
  }
);
```

### Use Cases

- Analytics
- Logging
- External integrations
- Background listeners
- State synchronization

---

# 27. Combine Middleware

`combine` middleware initial state aur actions ko separate define karne mein help karta hai.

### Example

```tsx
import { create } from "zustand";
import { combine } from "zustand/middleware";

export const useCounterStore = create(
  combine(
    {
      count: 0,
    },

    (set) => ({
      increase: () =>
        set((state) => ({
          count: state.count + 1,
        })),

      reset: () =>
        set({
          count: 0,
        }),
    })
  )
);
```

### Benefits

- Cleaner store structure
- State aur actions separate
- Type inference
- Less repetitive code

---

# 28. Slices Pattern

Large applications mein ek single store bohat bara ho sakta hai.

Slices pattern store ko multiple logical sections mein divide karne ke liye use hota hai.

### Example Structure

```text
store/
│
├── slices/
│   ├── authSlice.ts
│   ├── userSlice.ts
│   ├── cartSlice.ts
│   └── productSlice.ts
│
└── index.ts
```

### Cart Slice

```tsx
import type { StateCreator } from "zustand";

export interface CartSlice {
  cart: string[];

  addToCart: (product: string) => void;
}

export const createCartSlice: StateCreator<CartSlice> = (set) => ({
  cart: [],

  addToCart: (product) =>
    set((state) => ({
      cart: [...state.cart, product],
    })),
});
```

### Auth Slice

```tsx
import type { StateCreator } from "zustand";

export interface AuthSlice {
  token: string | null;

  login: (token: string) => void;
  logout: () => void;
}

export const createAuthSlice: StateCreator<AuthSlice> = (set) => ({
  token: null,

  login: (token) => set({ token }),

  logout: () => set({ token: null }),
});
```

### Combine Slices

```tsx
import { create } from "zustand";

import {
  createCartSlice,
  type CartSlice,
} from "./slices/cartSlice";

import {
  createAuthSlice,
  type AuthSlice,
} from "./slices/authSlice";

type AppStore = CartSlice & AuthSlice;

export const useAppStore = create<AppStore>()((...args) => ({
  ...createCartSlice(...args),
  ...createAuthSlice(...args),
}));
```

### Benefits

1. Code modular rehta hai.
2. Responsibilities separate hoti hain.
3. Store maintain karna easy hota hai.
4. Multiple developers parallel kaam kar sakte hain.
5. Large applications ke liye useful hai.

**Important:** Jab slices ek doosre ki state ya actions access karti hain to combined store ka shared type carefully define karna chahiye.

---

# 29. Vanilla Store

Zustand ka `createStore` API React ke baghair standalone store create karne ke liye use hota hai.

### Example

```tsx
import { createStore } from "zustand/vanilla";

interface CounterState {
  count: number;
  increase: () => void;
}

export const counterStore = createStore<CounterState>()((set) => ({
  count: 0,

  increase: () =>
    set((state) => ({
      count: state.count + 1,
    })),
}));
```

### Access State

```tsx
console.log(counterStore.getState().count);
```

### Update State

```tsx
counterStore.getState().increase();
```

### Subscribe

```tsx
const unsubscribe = counterStore.subscribe((state) => {
  console.log(state.count);
});
```

### React Component Mein Vanilla Store

```tsx
import { useStore } from "zustand";
import { counterStore } from "./counterStore";

export default function Counter() {
  const count = useStore(
    counterStore,
    (state) => state.count
  );

  return <Text>{count}</Text>;
}
```

Vanilla stores testing, external systems aur advanced architecture mein useful ho sakte hain.

---

# 30. Zustand with React Context

Normally Zustand stores ko Provider ki zaroorat nahi hoti.

Lekin kuch use cases mein React Context ke through store instance provide karna useful hota hai.

Examples:

- Multiple independent store instances
- Component-specific state
- Dynamically created stores
- Per-request state isolation

### Example

```tsx
import { createContext, useContext, useState } from "react";
import { createStore } from "zustand/vanilla";
import { useStore } from "zustand";

interface CounterStore {
  count: number;
  increase: () => void;
}

const createCounterStore = () =>
  createStore<CounterStore>()((set) => ({
    count: 0,

    increase: () =>
      set((state) => ({
        count: state.count + 1,
      })),
  }));

type CounterStoreApi = ReturnType<typeof createCounterStore>;

const CounterContext = createContext<CounterStoreApi | null>(null);

export function CounterProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  const [store] = useState(() => createCounterStore());

  return (
    <CounterContext.Provider value={store}>
      {children}
    </CounterContext.Provider>
  );
}

export function useCounter<T>(
  selector: (state: CounterStore) => T
) {
  const store = useContext(CounterContext);

  if (!store) {
    throw new Error("CounterProvider is missing");
  }

  return useStore(store, selector);
}
```

---

# 31. Shopping Cart Example

Ab Zustand ka practical example dekhte hain.

E-commerce application mein shopping cart manage karne ke liye Zustand use karte hain.

### Requirements

- Product add karna
- Product remove karna
- Quantity increase karna
- Quantity decrease karna
- Total calculate karna
- Cart clear karna

### Cart Store

File: `store/cartStore.ts`

```tsx
import { create } from "zustand";

interface Product {
  id: number;
  name: string;
  price: number;
}

interface CartItem extends Product {
  quantity: number;
}

interface CartStore {
  items: CartItem[];

  addToCart: (product: Product) => void;
  removeFromCart: (id: number) => void;

  increaseQuantity: (id: number) => void;
  decreaseQuantity: (id: number) => void;

  clearCart: () => void;
}

export const useCartStore = create<CartStore>()((set) => ({
  items: [],

  addToCart: (product) =>
    set((state) => {
      const existing = state.items.find(
        (item) => item.id === product.id
      );

      if (existing) {
        return {
          items: state.items.map((item) =>
            item.id === product.id
              ? { ...item, quantity: item.quantity + 1 }
              : item
          ),
        };
      }

      return {
        items: [
          ...state.items,
          {
            ...product,
            quantity: 1,
          },
        ],
      };
    }),

  removeFromCart: (id) =>
    set((state) => ({
      items: state.items.filter(
        (item) => item.id !== id
      ),
    })),

  increaseQuantity: (id) =>
    set((state) => ({
      items: state.items.map((item) =>
        item.id === id
          ? { ...item, quantity: item.quantity + 1 }
          : item
      ),
    })),

  decreaseQuantity: (id) =>
    set((state) => ({
      items: state.items
        .map((item) =>
          item.id === id
            ? { ...item, quantity: item.quantity - 1 }
            : item
        )
        .filter((item) => item.quantity > 0),
    })),

  clearCart: () =>
    set({
      items: [],
    }),
}));
```

### Calculate Total

```tsx
const total = useCartStore((state) =>
  state.items.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  )
);
```

### Component

```tsx
import { View, Text, Button } from "react-native";
import { useCartStore } from "../store/cartStore";

export default function Cart() {
  const items = useCartStore((state) => state.items);

  const increase = useCartStore(
    (state) => state.increaseQuantity
  );

  const decrease = useCartStore(
    (state) => state.decreaseQuantity
  );

  const remove = useCartStore(
    (state) => state.removeFromCart
  );

  return (
    <View>
      {items.map((item) => (
        <View key={item.id}>
          <Text>{item.name}</Text>

          <Text>Price: {item.price}</Text>

          <Text>Quantity: {item.quantity}</Text>

          <Button
            title="+"
            onPress={() => increase(item.id)}
          />

          <Button
            title="-"
            onPress={() => decrease(item.id)}
          />

          <Button
            title="Remove"
            onPress={() => remove(item.id)}
          />
        </View>
      ))}
    </View>
  );
}
```

---

# 32. Authentication Store

Authentication state global store mein manage ki ja sakti hai.

### Requirements

- Login
- Logout
- Token Management
- User Information
- Authentication Status

### Auth Store

```tsx
import { create } from "zustand";

interface User {
  id: string;
  name: string;
  email: string;
}

interface AuthStore {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;

  login: (user: User, token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>()((set) => ({
  user: null,
  token: null,
  isAuthenticated: false,

  login: (user, token) =>
    set({
      user,
      token,
      isAuthenticated: true,
    }),

  logout: () =>
    set({
      user: null,
      token: null,
      isAuthenticated: false,
    }),
}));
```

### Login Component

```tsx
import { View, Button } from "react-native";
import { useAuthStore } from "../store/authStore";

export default function Login() {
  const login = useAuthStore((state) => state.login);

  const handleLogin = () => {
    login(
      {
        id: "1",
        name: "Hassan",
        email: "hassan@example.com",
      },
      "sample-access-token"
    );
  };

  return (
    <View>
      <Button title="Login" onPress={handleLogin} />
    </View>
  );
}
```

**Important:** Real application mein token backend se receive karein aur SecureStore jaise secure storage mein persist karein. Upar diya gaya token sirf learning example hai.

---

# 33. Performance Optimization

Zustand lightweight hai, lekin large applications mein performance optimization phir bhi important hoti hai.

### 1. Selectors Use Karein

Avoid:

```tsx
const store = useCounterStore();
```

Recommended:

```tsx
const count = useCounterStore((state) => state.count);
```

### 2. useShallow Use Karein

```tsx
import { useShallow } from "zustand/react/shallow";

const { count, name } = useCounterStore(
  useShallow((state) => ({
    count: state.count,
    name: state.name,
  }))
);
```

### 3. Unnecessary State Avoid Karein

Har component ki local state ko global store mein rakhna zaroori nahi.

### 4. Stores Separate Rakhein

```text
store/
├── authStore.ts
├── cartStore.ts
├── productStore.ts
└── settingsStore.ts
```

### 5. Derived Values Calculate Karein

Agar total price cart items se calculate ho sakti hai to unnecessarily separate state mein store na karein.

### 6. Server State Separate Rakhein

API caching aur synchronization ke liye TanStack Query use karna useful ho sakta hai.

---

# 34. Best Practices

Professional applications mein Zustand use karte waqt following practices follow karein.

### Store Organization

- Har domain ke liye separate store rakhein.
- Large stores ko slices mein divide karein.
- State aur actions clearly define karein.
- TypeScript interfaces use karein.
- Store files ko components se separate rakhein.

### State Management

- Sirf shared state ko global banayein.
- Temporary UI state ko local component mein rakhein.
- State ko directly mutate na karein.
- Nested updates carefully handle karein.
- Derived state ko calculate karein.

### Persistence

- Sirf required state persist karein.
- Sensitive data secure storage mein rakhein.
- Persisted state ki versioning aur migration ka khayal rakhein.
- Rehydration ke dauran loading state handle karein.

### API Integration

- API services separate rakhein.
- Loading aur error states handle karein.
- Server state aur client state ka difference samjhein.
- Authentication tokens securely manage karein.

---

# 35. Testing Zustand Stores

Zustand stores ko React components se independently test kiya ja sakta hai.

### Installation

```bash
npm install -D vitest
```

### Store

```tsx
import { create } from "zustand";

interface CounterStore {
  count: number;
  increase: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterStore>()((set) => ({
  count: 0,

  increase: () =>
    set((state) => ({
      count: state.count + 1,
    })),

  reset: () => set({ count: 0 }),
}));
```

### Test

```tsx
import { describe, it, expect, beforeEach } from "vitest";
import { useCounterStore } from "./counterStore";

describe("Counter Store", () => {
  beforeEach(() => {
    useCounterStore.setState({
      count: 0,
    });
  });

  it("should increase count", () => {
    useCounterStore.getState().increase();

    expect(
      useCounterStore.getState().count
    ).toBe(1);
  });

  it("should reset count", () => {
    useCounterStore.setState({
      count: 10,
    });

    useCounterStore.getState().reset();

    expect(
      useCounterStore.getState().count
    ).toBe(0);
  });
});
```

### Testing Topics

- Store Testing
- Action Testing
- Async Action Testing
- State Reset
- Mock API Requests
- Component Testing
- Integration Testing

---

# 36. Common Mistakes

### 1. Complete Store Subscribe Karna

Avoid:

```tsx
const store = useCounterStore();
```

Better:

```tsx
const count = useCounterStore((state) => state.count);
```

### 2. Nested State Directly Update Karna

Avoid:

```tsx
state.user.name = "Ali";
```

Normal Zustand store mein immutable update karein:

```tsx
set((state) => ({
  user: {
    ...state.user,
    name: "Ali",
  },
}));
```

Ya Immer middleware use karein.

### 3. Har State Global Banana

Har input field, modal aur temporary UI value ko global store mein rakhna zaroori nahi.

### 4. Sensitive Data Expose Karna

Passwords aur private credentials ko normal client-side state ya public environment variables mein store na karein.

### 5. Persist Everything

Application ki har state ko storage mein save karna performance aur security problems create kar sakta hai.

### 6. Server State Ko Client State Samajhna

API data caching aur background synchronization ke liye dedicated server-state library consider karein.

---

# 37. Real-World Projects

Zustand ki practice ke liye following projects develop karein.

| Level | Project | Concepts |
|---|---|---|
| Beginner | Counter App | create, set, selectors |
| Beginner | Theme Switcher | Global state |
| Beginner | User Profile | State updates |
| Intermediate | Todo Application | CRUD operations |
| Intermediate | Shopping Cart | Arrays, derived state |
| Intermediate | Authentication App | Auth store, persistence |
| Intermediate | Notes Application | Local storage |
| Advanced | E-commerce App | Multiple stores, API |
| Advanced | Food Delivery App | Cart, location, orders |
| Advanced | Chat Application | Messages, subscriptions |
| Advanced | Inventory System | Products, stock, filters |
| Advanced | POS Application | Sales, cart, reports |

### Recommended Folder Structure for Large Applications

```text
src/
│
├── features/
│   │
│   ├── auth/
│   │   ├── authStore.ts
│   │   ├── authService.ts
│   │   └── types.ts
│   │
│   ├── cart/
│   │   ├── cartStore.ts
│   │   ├── cartService.ts
│   │   └── types.ts
│   │
│   ├── products/
│   │   ├── productStore.ts
│   │   ├── productService.ts
│   │   └── types.ts
│   │
│   └── orders/
│       ├── orderStore.ts
│       ├── orderService.ts
│       └── types.ts
│
├── components/
├── hooks/
├── services/
├── utils/
└── types/
```

---

# 38. Learning Roadmap

Zustand ko following order mein learn karein.

### Phase 1: Fundamentals

- State Management
- Global State
- Zustand Introduction
- Installation
- Store Creation
- State
- Actions
- set()
- get()

### Phase 2: Core Concepts

- Reading State
- Updating State
- Selectors
- useShallow
- Multiple Stores
- Reset State
- Array Updates
- Object Updates

### Phase 3: TypeScript

- Store Interfaces
- State Types
- Action Types
- Typed Arrays
- Typed Objects
- Async Actions
- Type Inference

### Phase 4: Middleware

- Persist
- DevTools
- Immer
- Combine
- SubscribeWithSelector

### Phase 5: Advanced Concepts

- Slices Pattern
- Vanilla Store
- React Context Integration
- Custom Storage
- State Rehydration
- Testing
- Performance Optimization

### Phase 6: Real-World Development

- Authentication
- API Integration
- Shopping Cart
- E-commerce State
- React Native Integration
- Expo Integration
- Production Architecture

---

# 39. Official Documentation

Zustand seekhne ke liye official documentation aur GitHub repository use karein.

| Resource | Link |
|---|---|
| Official Documentation | https://zustand.docs.pmnd.rs/ |
| Getting Started | https://zustand.docs.pmnd.rs/getting-started/introduction |
| Installation | https://zustand.docs.pmnd.rs/getting-started/introduction |
| TypeScript Guide | https://zustand.docs.pmnd.rs/learn/guides/beginner-typescript |
| Advanced TypeScript | https://zustand.docs.pmnd.rs/learn/guides/advanced-typescript |
| Middleware Reference | https://zustand.docs.pmnd.rs/reference/middlewares |
| Persist Middleware | https://zustand.docs.pmnd.rs/reference/middlewares/persist |
| Slices Pattern | https://zustand.docs.pmnd.rs/learn/guides/slices-pattern |
| GitHub Repository | https://github.com/pmndrs/zustand |
| npm Package | https://www.npmjs.com/package/zustand |

---

# Conclusion

Zustand React aur React Native applications mein global state management ke liye ek lightweight aur flexible solution hai.

Is repository mein hum Zustand ke basic concepts se lekar advanced middleware, TypeScript, API integration, persistence, authentication aur production-level architecture tak tamam important topics step by step cover karenge.

**Our Goal:** Zustand ko practically understand karna aur real-world React / React Native applications mein clean, scalable aur maintainable state management implement karna.