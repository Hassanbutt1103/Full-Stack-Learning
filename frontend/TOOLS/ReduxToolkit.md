# Redux Toolkit — Complete Learning Guide

Redux Toolkit (RTK) React aur React Native applications mein global state management ke liye Redux ka official recommended approach hai.

Redux Toolkit ki madad se hum application ka shared data centrally manage kar sakte hain. Is mein `configureStore`, `createSlice`, `createAsyncThunk`, `RTK Query` aur multiple useful utilities available hain.

Is repository ka purpose Redux Toolkit ko beginner se advanced level tak practically seekhna hai.

---

# Table of Contents

1. [Introduction to State Management](#1-introduction-to-state-management)
2. [What is Redux?](#2-what-is-redux)
3. [What is Redux Toolkit?](#3-what-is-redux-toolkit)
4. [Why Use Redux Toolkit?](#4-why-use-redux-toolkit)
5. [Redux Architecture](#5-redux-architecture)
6. [Core Redux Concepts](#6-core-redux-concepts)
7. [Redux Toolkit Installation](#7-redux-toolkit-installation)
8. [Project Structure](#8-project-structure)
9. [Creating Redux Store](#9-creating-redux-store)
10. [Understanding configureStore](#10-understanding-configurestore)
11. [Understanding createSlice](#11-understanding-createslice)
12. [Initial State](#12-initial-state)
13. [Reducers](#13-reducers)
14. [Actions](#14-actions)
15. [PayloadAction](#15-payloadaction)
16. [Dispatch](#16-dispatch)
17. [Provider](#17-provider)
18. [useSelector](#18-useselector)
19. [useDispatch](#19-usedispatch)
20. [Complete Counter Example](#20-complete-counter-example)
21. [Multiple Slices](#21-multiple-slices)
22. [Updating Objects and Arrays](#22-updating-objects-and-arrays)
23. [Deleting and Resetting State](#23-deleting-and-resetting-state)
24. [TypeScript with Redux Toolkit](#24-typescript-with-redux-toolkit)
25. [createAsyncThunk](#25-createasyncthunk)
26. [Async Lifecycle Actions](#26-async-lifecycle-actions)
27. [API Integration with Axios](#27-api-integration-with-axios)
28. [Extra Reducers](#28-extra-reducers)
29. [Selectors](#29-selectors)
30. [Memoized Selectors with createSelector](#30-memoized-selectors-with-createselector)
31. [Middleware](#31-middleware)
32. [Redux DevTools](#32-redux-devtools)
33. [Immer](#33-immer)
34. [RTK Query](#34-rtk-query)
35. [createEntityAdapter](#35-createentityadapter)
36. [Listener Middleware](#36-listener-middleware)
37. [combineSlices](#37-combineslices)
38. [State Persistence](#38-state-persistence)
39. [Redux Toolkit with React Native](#39-redux-toolkit-with-react-native)
40. [Redux Toolkit with Expo](#40-redux-toolkit-with-expo)
41. [Authentication Management](#41-authentication-management)
42. [Shopping Cart Example](#42-shopping-cart-example)
43. [Performance Optimization](#43-performance-optimization)
44. [Testing Redux Toolkit](#44-testing-redux-toolkit)
45. [Best Practices](#45-best-practices)
46. [Common Mistakes](#46-common-mistakes)
47. [Redux Toolkit vs Zustand](#47-redux-toolkit-vs-zustand)
48. [Real-World Projects](#48-real-world-projects)
49. [Learning Roadmap](#49-learning-roadmap)
50. [Official Documentation](#50-official-documentation)

---

# 1. Introduction to State Management

React applications mein state se murad application ka woh data hai jo time ke sath change hota rehta hai.

Examples:

- User information
- Authentication status
- Shopping cart
- Products
- Notifications
- Application theme
- Selected language
- User settings

### React Local State

React mein `useState` hook local component state manage karta hai.

```tsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```

Yahan `count` sirf Counter component ke andar available hai.

### Global State Management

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

Global state management ke through hum shared data ko ek central store mein rakh sakte hain.

---

# 2. What is Redux?

Redux ek predictable state management library hai jo JavaScript applications mein global state manage karne ke liye use hoti hai.

Redux mein application ka shared state ek central Store mein maintain hota hai.

Components directly store ko modify nahi karte. Woh actions dispatch karte hain aur reducers state update karte hain.

### Redux Architecture

```text
        React Components
                |
                |
             Dispatch
                |
                v
              Action
                |
                v
              Reducer
                |
                v
               Store
                |
                |
          Updated State
                |
                v
        React Components
```

### Redux ke Important Concepts

- Store
- Actions
- Reducers
- Dispatch
- Selectors
- Middleware

In concepts ko samajhna Redux Toolkit seekhne ke liye important hai.

---

# 3. What is Redux Toolkit?

Redux Toolkit Redux ka official recommended approach hai.

Ye Redux ke traditional setup ko simple banata hai aur common state management tasks ke liye ready-made utilities provide karta hai.

### Redux Toolkit Important APIs

| API | Purpose |
|---|---|
| `configureStore` | Redux store create karna |
| `createSlice` | State aur reducers define karna |
| `createAsyncThunk` | Async operations manage karna |
| `createSelector` | Memoized selectors create karna |
| `createEntityAdapter` | Normalized data manage karna |
| `createListenerMiddleware` | Actions aur state changes listen karna |
| `combineSlices` | Multiple slices combine karna |
| `createApi` | RTK Query API create karna |

Redux Toolkit internally Redux aur Immer jaise tools use karta hai.

---

# 4. Why Use Redux Toolkit?

Traditional Redux mein store configuration, actions aur reducers ke liye kaafi boilerplate code likhna padta tha.

Redux Toolkit in problems ko simplify karta hai.

### Benefits

1. Less boilerplate code.
2. Centralized state management.
3. Built-in Redux DevTools integration.
4. TypeScript support.
5. Immutable state updates with Immer.
6. Async operations support.
7. API fetching and caching with RTK Query.
8. Middleware support.
9. Large applications ke liye scalable architecture.

### Redux vs Redux Toolkit

| Feature | Traditional Redux | Redux Toolkit |
|---|---|---|
| Store Setup | Manual | configureStore |
| Reducers | Switch statements | createSlice |
| Actions | Manually create | Automatically generated |
| Immutable Updates | Manual | Immer |
| Async Operations | Middleware setup | createAsyncThunk |
| DevTools | Manual setup | Integrated defaults |
| Boilerplate | More | Less |

**Important:** Modern Redux applications ke liye Redux Toolkit recommended approach hai. Traditional Redux ka basic understanding phir bhi useful hai.

---

# 5. Redux Architecture

Redux predictable unidirectional data flow follow karta hai.

### Complete Flow

```text
User Interaction
       |
       v
React Component
       |
       v
Dispatch Action
       |
       v
Redux Reducer
       |
       v
New State
       |
       v
Redux Store
       |
       v
useSelector
       |
       v
Component Re-render
```

### Example

User Counter button click karta hai:

```text
1. User clicks Increase
          |
          v
2. Component dispatches increment()
          |
          v
3. Action reaches reducer
          |
          v
4. Reducer updates count
          |
          v
5. Store saves new state
          |
          v
6. Component receives updated count
```

Redux ka data flow predictable hota hai kyun ke state updates actions aur reducers ke through hoti hain.

---

# 6. Core Redux Concepts

Redux ke basic concepts samajhna zaroori hai.

### Store

Store application ki global state contain karta hai.

```tsx
const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

### Action

Action ek object hota hai jo describe karta hai ke application mein kya event hua.

```tsx
{
  type: "counter/increment"
}
```

### Reducer

Reducer decide karta hai ke action ke response mein state kaise update hogi.

```tsx
increment: (state) => {
  state.value += 1;
}
```

### Dispatch

Dispatch action ko Redux store tak bhejta hai.

```tsx
dispatch(increment());
```

### Selector

Selector store se required state read karta hai.

```tsx
const count = useSelector(
  (state) => state.counter.value
);
```

---

# 7. Redux Toolkit Installation

React project mein Redux Toolkit install karein:

```bash
npm install @reduxjs/toolkit react-redux
```

Yahan do packages install hote hain:

| Package | Purpose |
|---|---|
| `@reduxjs/toolkit` | Redux store, slices, reducers aur utilities |
| `react-redux` | React components ke sath Redux integration |

### TypeScript

Redux Toolkit aur React Redux ke apne TypeScript types included hain.

Separate `@types` packages install karne ki zaroorat nahi.

---

# 8. Project Structure

Recommended Redux Toolkit project structure:

```text
redux-toolkit-learning/
│
├── src/
│   │
│   ├── app/
│   │   ├── store.ts
│   │   └── hooks.ts
│   │
│   ├── features/
│   │   │
│   │   ├── counter/
│   │   │   ├── counterSlice.ts
│   │   │   └── Counter.tsx
│   │   │
│   │   ├── auth/
│   │   │   ├── authSlice.ts
│   │   │   └── Login.tsx
│   │   │
│   │   ├── users/
│   │   │   ├── usersSlice.ts
│   │   │   └── Users.tsx
│   │   │
│   │   └── cart/
│   │       ├── cartSlice.ts
│   │       └── Cart.tsx
│   │
│   ├── services/
│   │   └── api.ts
│   │
│   ├── components/
│   │
│   ├── App.tsx
│   └── main.tsx
│
├── package.json
└── README.md
```

### Folder Responsibilities

**app/**

Redux store aur typed hooks.

**features/**

Application ke different features aur unke slices.

**services/**

API clients aur external services.

**components/**

Reusable React components.

---

# 9. Creating Redux Store

Redux Toolkit mein store create karne ke liye `configureStore` use hota hai.

File: `src/app/store.ts`

```tsx
import { configureStore } from "@reduxjs/toolkit";

export const store = configureStore({
  reducer: {},
});
```

Ye ek basic Redux store create karta hai.

Ab is store mein different feature reducers add kar sakte hain.

### Add a Reducer

```tsx
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "../features/counter/counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

Yahan:

- `store` central Redux store hai.
- `counter` state ka key hai.
- `counterReducer` counter slice ko manage karta hai.

Ab global state ka structure kuch is tarah hoga:

```tsx
{
  counter: {
    value: 0
  }
}
```

---

# 10. Understanding configureStore

`configureStore` Redux Toolkit ka main store configuration function hai.

### Syntax

```tsx
configureStore({
  reducer: {},
  middleware: (getDefaultMiddleware) => getDefaultMiddleware(),
  devTools: true,
});
```

### Important Options

| Option | Description |
|---|---|
| `reducer` | Root reducer ya reducers object |
| `middleware` | Additional middleware configure karna |
| `devTools` | Redux DevTools enable/disable |
| `preloadedState` | Initial store state provide karna |
| `enhancers` | Store enhancers configure karna |

### Multiple Reducers

```tsx
export const store = configureStore({
  reducer: {
    counter: counterReducer,
    auth: authReducer,
    cart: cartReducer,
    users: usersReducer,
  },
});
```

Redux Toolkit automatically in reducers ko combine karta hai.

### Middleware Add Karna

```tsx
export const store = configureStore({
  reducer: rootReducer,

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(loggerMiddleware),
});
```

Default middleware ko preserve karne ke liye `getDefaultMiddleware()` use karein.

---

# 11. Understanding createSlice

`createSlice` Redux Toolkit ka sab se important API hai.

Iski madad se hum ek hi jagah:

- Slice name
- Initial state
- Reducers
- Action creators
- Slice reducer

define kar sakte hain.

### Syntax

```tsx
createSlice({
  name: "counter",
  initialState: {},
  reducers: {},
});
```

### Example

File: `counterSlice.ts`

```tsx
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",

  initialState: {
    value: 0,
  },

  reducers: {
    increment: (state) => {
      state.value += 1;
    },

    decrement: (state) => {
      state.value -= 1;
    },
  },
});

export const { increment, decrement } = counterSlice.actions;

export default counterSlice.reducer;
```

### Understanding the Code

`name`

Slice ki unique identity define karta hai.

`initialState`

Slice ki starting state define karta hai.

`reducers`

State update karne wale functions define karta hai.

`counterSlice.actions`

Automatically generated action creators provide karta hai.

`counterSlice.reducer`

Slice ka reducer provide karta hai.

---

# 12. Initial State

Initial state woh data hota hai jahan se Redux slice start hoti hai.

### Example

```tsx
const initialState = {
  count: 0,
  name: "Hassan",
  isActive: true,
};
```

Is initial state ko `createSlice` mein use kar sakte hain.

```tsx
const counterSlice = createSlice({
  name: "counter",
  initialState,
  reducers: {},
});
```

### Typed Initial State

```tsx
interface CounterState {
  count: number;
  name: string;
  isActive: boolean;
}

const initialState: CounterState = {
  count: 0,
  name: "Hassan",
  isActive: true,
};
```

---

# 13. Reducers

Reducer ek function hota hai jo current state aur action receive karta hai aur updated state produce karta hai.

Redux Toolkit mein reducers `createSlice` ke andar define kiye jate hain.

### Example

```tsx
reducers: {
  increment: (state) => {
    state.count += 1;
  },

  decrement: (state) => {
    state.count -= 1;
  },
}
```

### Reducer with Payload

```tsx
reducers: {
  incrementByAmount: (state, action) => {
    state.count += action.payload;
  },
}
```

### Important Concept: Immer

Redux Toolkit reducers ke andar direct mutation jaisi syntax allow karta hai:

```tsx
state.count += 1;
```

Lekin Redux state internally immutable update hoti hai.

Redux Toolkit is functionality ke liye Immer use karta hai.

**Note:** Ye syntax `createSlice` aur `createReducer` ke andar safe hai. Normal Redux state ko component mein directly mutate nahi karna chahiye.

---

# 14. Actions

Action describe karta hai ke application mein kya event hua.

Redux Toolkit mein `createSlice` automatically action creators generate karta hai.

### Example

```tsx
const counterSlice = createSlice({
  name: "counter",

  initialState: {
    count: 0,
  },

  reducers: {
    increment: (state) => {
      state.count += 1;
    },
  },
});
```

Generated action:

```tsx
counterSlice.actions.increment();
```

Is action ka type hoga:

```text
counter/increment
```

### Export Actions

```tsx
export const { increment } = counterSlice.actions;
```

### Action Dispatch

```tsx
dispatch(increment());
```

Action dispatch hone par related reducer execute hota hai.

---

# 15. PayloadAction

`PayloadAction` Redux Toolkit ka TypeScript type hai.

Iska use action ke payload ko type-safe banane ke liye hota hai.

### Example

```tsx
import {
  createSlice,
  PayloadAction,
} from "@reduxjs/toolkit";

interface CounterState {
  count: number;
}

const initialState: CounterState = {
  count: 0,
};

const counterSlice = createSlice({
  name: "counter",
  initialState,

  reducers: {
    incrementByAmount: (
      state,
      action: PayloadAction<number>
    ) => {
      state.count += action.payload;
    },
  },
});
```

### String Payload

```tsx
updateName: (
  state,
  action: PayloadAction<string>
) => {
  state.name = action.payload;
}
```

### Object Payload

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

addUser: (
  state,
  action: PayloadAction<User>
) => {
  state.users.push(action.payload);
}
```

### Why PayloadAction?

- Type safety
- Better autocomplete
- Clear function contracts
- Compile-time error detection

---

# 16. Dispatch

`dispatch` action ko Redux store tak bhejne ke liye use hota hai.

### Syntax

```tsx
dispatch(action());
```

### Example

```tsx
const dispatch = useDispatch();

dispatch(increment());
```

### Payload ke Sath

```tsx
dispatch(incrementByAmount(5));
```

### Object Payload

```tsx
dispatch(
  addUser({
    id: 1,
    name: "Hassan",
    email: "hassan@example.com",
  })
);
```

Dispatch ke through Redux ko bataya jata hai ke kaunsa action perform karna hai.

---

# 17. Provider

React application mein Redux store ko available karwane ke liye React Redux ka `Provider` use hota hai.

### Example

File: `main.tsx`

```tsx
import React from "react";
import ReactDOM from "react-dom/client";

import { Provider } from "react-redux";

import App from "./App";
import { store } from "./app/store";

ReactDOM.createRoot(
  document.getElementById("root")!
).render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>
);
```

### Provider ka Purpose

Provider:

1. Redux store ko React component tree mein available karta hai.
2. `useSelector` ko store access karne deta hai.
3. `useDispatch` ko actions dispatch karne deta hai.

**Important:** React Redux ke hooks use karne ke liye component ko Provider ke andar hona chahiye.

---

# 18. useSelector

`useSelector` React Redux ka hook hai.

Iska use Redux store se state read karne ke liye hota hai.

### Syntax

```tsx
const value = useSelector(
  (state) => state.counter.value
);
```

### Example

```tsx
import { useSelector } from "react-redux";

export default function Counter() {
  const count = useSelector(
    (state) => state.counter.count
  );

  return <h2>{count}</h2>;
}
```

### Multiple Properties

```tsx
const name = useSelector(
  (state) => state.user.name
);

const email = useSelector(
  (state) => state.user.email
);
```

### Important

`useSelector` selected value ke changes observe karta hai.

Jab selected value change hoti hai to component re-render hota hai.

---

# 19. useDispatch

`useDispatch` hook Redux store ke dispatch function tak access provide karta hai.

### Example

```tsx
import { useDispatch } from "react-redux";

import { increment } from "./counterSlice";

export default function Counter() {
  const dispatch = useDispatch();

  return (
    <button onClick={() => dispatch(increment())}>
      Increase
    </button>
  );
}
```

### Payload ke Sath

```tsx
dispatch(incrementByAmount(10));
```

### useSelector vs useDispatch

| Hook | Purpose |
|---|---|
| `useSelector` | Store se data read karna |
| `useDispatch` | Actions dispatch karna |

---

# 20. Complete Counter Example

Ab Redux Toolkit ka complete counter application banate hain.

### Step 1: Counter Slice

File: `features/counter/counterSlice.ts`

```tsx
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

interface CounterState {
  count: number;
}

const initialState: CounterState = {
  count: 0,
};

const counterSlice = createSlice({
  name: "counter",

  initialState,

  reducers: {
    increment: (state) => {
      state.count += 1;
    },

    decrement: (state) => {
      state.count -= 1;
    },

    incrementByAmount: (
      state,
      action: PayloadAction<number>
    ) => {
      state.count += action.payload;
    },

    reset: (state) => {
      state.count = 0;
    },
  },
});

export const {
  increment,
  decrement,
  incrementByAmount,
  reset,
} = counterSlice.actions;

export default counterSlice.reducer;
```

### Step 2: Store

File: `app/store.ts`

```tsx
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "../features/counter/counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;

export type AppDispatch = typeof store.dispatch;
```

### Step 3: Provider

```tsx
import { Provider } from "react-redux";
import { store } from "./app/store";

import App from "./App";

export default function Root() {
  return (
    <Provider store={store}>
      <App />
    </Provider>
  );
}
```

### Step 4: Counter Component

```tsx
import { useSelector, useDispatch } from "react-redux";

import {
  increment,
  decrement,
  incrementByAmount,
  reset,
} from "./counterSlice";

import type { RootState } from "../../app/store";

export default function Counter() {
  const count = useSelector(
    (state: RootState) => state.counter.count
  );

  const dispatch = useDispatch();

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => dispatch(increment())}>
        Increase
      </button>

      <button onClick={() => dispatch(decrement())}>
        Decrease
      </button>

      <button onClick={() => dispatch(incrementByAmount(5))}>
        Increase by 5
      </button>

      <button onClick={() => dispatch(reset())}>
        Reset
      </button>
    </div>
  );
}
```

Ab counter ka complete state Redux store mein manage ho raha hai.

---

# 21. Multiple Slices

Large applications mein different features ke liye separate slices create ki jati hain.

Example:

```text
features/
│
├── auth/
│   └── authSlice.ts
│
├── users/
│   └── usersSlice.ts
│
├── products/
│   └── productsSlice.ts
│
├── cart/
│   └── cartSlice.ts
│
└── orders/
    └── ordersSlice.ts
```

### Store Mein Combine Karna

```tsx
import { configureStore } from "@reduxjs/toolkit";

import authReducer from "../features/auth/authSlice";
import userReducer from "../features/users/usersSlice";
import productReducer from "../features/products/productsSlice";
import cartReducer from "../features/cart/cartSlice";

export const store = configureStore({
  reducer: {
    auth: authReducer,
    users: userReducer,
    products: productReducer,
    cart: cartReducer,
  },
});
```

### Resulting State

```tsx
{
  auth: {
    token: null,
    isAuthenticated: false
  },

  users: {
    users: []
  },

  products: {
    products: []
  },

  cart: {
    items: []
  }
}
```

Har slice apni responsibility manage karti hai.

---

# 22. Updating Objects and Arrays

Redux Toolkit mein Immer ki wajah se arrays aur nested objects update karna easy hota hai.

### Updating Object

```tsx
updateUserName: (
  state,
  action: PayloadAction<string>
) => {
  state.user.name = action.payload;
}
```

### Adding Array Item

```tsx
addUser: (
  state,
  action: PayloadAction<User>
) => {
  state.users.push(action.payload);
}
```

### Removing Array Item

```tsx
removeUser: (
  state,
  action: PayloadAction<number>
) => {
  state.users = state.users.filter(
    (user) => user.id !== action.payload
  );
}
```

### Updating Specific Array Item

```tsx
updateUser: (
  state,
  action: PayloadAction<User>
) => {
  const index = state.users.findIndex(
    (user) => user.id === action.payload.id
  );

  if (index !== -1) {
    state.users[index] = action.payload;
  }
}
```

### Updating Nested Objects

```tsx
updateCity: (
  state,
  action: PayloadAction<string>
) => {
  state.user.address.city = action.payload;
}
```

Ye mutation-style syntax `createSlice` ke andar Immer ke through immutable update mein convert hoti hai.

---

# 23. Deleting and Resetting State

Redux Toolkit mein items delete aur state reset karne ke liye reducers define kiye ja sakte hain.

### Delete Item

```tsx
removeProduct: (
  state,
  action: PayloadAction<number>
) => {
  state.products = state.products.filter(
    (product) => product.id !== action.payload
  );
}
```

### Clear Array

```tsx
clearProducts: (state) => {
  state.products = [];
}
```

### Reset Complete Slice

```tsx
const initialState = {
  count: 0,
  name: "",
};

const counterSlice = createSlice({
  name: "counter",
  initialState,

  reducers: {
    reset: () => initialState,
  },
});
```

Reducer initial state return karta hai aur slice reset ho jati hai.

---

# 24. TypeScript with Redux Toolkit

Redux Toolkit TypeScript ke sath strongly integrate hota hai.

Recommended approach ye hai ke RootState aur AppDispatch types store se infer karein.

### Store Types

File: `app/store.ts`

```tsx
import { configureStore } from "@reduxjs/toolkit";

export const store = configureStore({
  reducer: {},
});

export type RootState = ReturnType<typeof store.getState>;

export type AppDispatch = typeof store.dispatch;
```

### Typed Hooks

File: `app/hooks.ts`

```tsx
import { useDispatch, useSelector } from "react-redux";

import type { RootState, AppDispatch } from "./store";

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();

export const useAppSelector = useSelector.withTypes<RootState>();
```

Ye typed hooks React Redux ke modern TypeScript API ke through create hote hain.

### Component Mein Use

```tsx
import {
  useAppDispatch,
  useAppSelector,
} from "../../app/hooks";

import { increment } from "./counterSlice";

export default function Counter() {
  const count = useAppSelector(
    (state) => state.counter.count
  );

  const dispatch = useAppDispatch();

  return (
    <button onClick={() => dispatch(increment())}>
      Count: {count}
    </button>
  );
}
```

### TypeScript Benefits

- Type-safe state
- Typed action payloads
- Better autocomplete
- Better reducer type inference
- Compile-time errors
- Easier refactoring

---

# 25. createAsyncThunk

`createAsyncThunk` asynchronous operations handle karne ke liye use hota hai.

Examples:

- API requests
- Login requests
- User fetching
- Product fetching
- Database-related API operations
- File uploads

### Installation

`createAsyncThunk` Redux Toolkit package ke andar included hai.

### Syntax

```tsx
createAsyncThunk(
  "feature/actionName",
  async (argument, thunkAPI) => {
    // Async operation
  }
);
```

### Example: Fetch Users

File: `features/users/usersSlice.ts`

```tsx
import {
  createSlice,
  createAsyncThunk,
} from "@reduxjs/toolkit";

import type { PayloadAction } from "@reduxjs/toolkit";

interface User {
  id: number;
  name: string;
  email: string;
}

interface UsersState {
  users: User[];
  loading: boolean;
  error: string | null;
}

const initialState: UsersState = {
  users: [],
  loading: false,
  error: null,
};

export const fetchUsers = createAsyncThunk(
  "users/fetchUsers",

  async () => {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    return (await response.json()) as User[];
  }
);

const usersSlice = createSlice({
  name: "users",
  initialState,

  reducers: {
    clearUsers: (state) => {
      state.users = [];
    },
  },

  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })

      .addCase(
        fetchUsers.fulfilled,
        (state, action: PayloadAction<User[]>) => {
          state.loading = false;
          state.users = action.payload;
        }
      )

      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error =
          action.error.message ?? "Something went wrong";
      });
  },
});

export const { clearUsers } = usersSlice.actions;

export default usersSlice.reducer;
```

### Component

```tsx
import { useEffect } from "react";

import {
  useAppDispatch,
  useAppSelector,
} from "../../app/hooks";

import { fetchUsers } from "./usersSlice";

export default function Users() {
  const dispatch = useAppDispatch();

  const { users, loading, error } = useAppSelector(
    (state) => state.users
  );

  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <div>
      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

---

# 26. Async Lifecycle Actions

`createAsyncThunk` automatically three lifecycle actions generate karta hai.

| Lifecycle | Purpose |
|---|---|
| `pending` | Request start hui |
| `fulfilled` | Request successfully complete hui |
| `rejected` | Request fail ho gayi |

### Flow

```text
dispatch(fetchUsers())
          |
          v
       pending
          |
          v
      API Request
          |
     -----------
     |         |
   Success   Failure
     |         |
     v         v
 fulfilled  rejected
     |         |
     v         v
 Update     Store Error
 Users      State
```

### Important Concepts

**pending**

Loading state true karna.

**fulfilled**

API se receive hone wala data store mein save karna.

**rejected**

Error message save karna.

### rejectWithValue

Agar backend se custom error message return karna ho:

```tsx
export const loginUser = createAsyncThunk(
  "auth/login",

  async (
    credentials: { email: string; password: string },
    { rejectWithValue }
  ) => {
    try {
      const response = await fetch("/api/login", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(credentials),
      });

      const data = await response.json();

      if (!response.ok) {
        return rejectWithValue(data.message);
      }

      return data;
    } catch {
      return rejectWithValue("Network error");
    }
  }
);
```

`rejectWithValue` custom rejected payload provide karta hai.

---

# 27. API Integration with Axios

Redux Toolkit ke sath Axios use karke backend API integration ki ja sakti hai.

### Installation

```bash
npm install axios
```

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

### Async Thunk

```tsx
import { createAsyncThunk } from "@reduxjs/toolkit";

import { api } from "../../services/api";

export const fetchProducts = createAsyncThunk(
  "products/fetchProducts",

  async () => {
    const response = await api.get("/products");

    return response.data;
  }
);
```

### API Architecture

```text
React Component
       |
       v
    Dispatch
       |
       v
 createAsyncThunk
       |
       v
    API Service
       |
       v
      Axios
       |
       v
   Backend API
       |
       v
    Database
       |
       v
 Async Lifecycle
       |
       v
 Redux Store
       |
       v
 useSelector
```

**Note:** `createAsyncThunk` manual API lifecycle management ke liye useful hai. Standard API caching aur automatic refetching ke liye RTK Query bhi consider karein.

---

# 28. Extra Reducers

`extraReducers` un actions ko handle karta hai jo current slice ke normal `reducers` object ke andar define nahi kiye gaye.

Common use cases:

- `createAsyncThunk` lifecycle actions
- Doosri slices ke actions
- External action creators

### Example

```tsx
const usersSlice = createSlice({
  name: "users",

  initialState: {
    users: [],
    loading: false,
  },

  reducers: {},

  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
      })

      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.users = action.payload;
      })

      .addCase(fetchUsers.rejected, (state) => {
        state.loading = false;
      });
  },
});
```

### reducers vs extraReducers

| reducers | extraReducers |
|---|---|
| Slice ke apne actions define karta hai | External actions handle karta hai |
| Action creators generate karta hai | Automatically action creators generate nahi karta |
| createSlice ke andar define hota hai | Builder callback ya object form mein define hota hai |

---

# 29. Selectors

Selectors Redux store se required data retrieve karne ke functions hote hain.

### Basic Selector

```tsx
export const selectCount = (state: RootState) =>
  state.counter.count;
```

Component:

```tsx
const count = useAppSelector(selectCount);
```

### Multiple Selectors

```tsx
export const selectUsers = (state: RootState) =>
  state.users.users;

export const selectLoading = (state: RootState) =>
  state.users.loading;
```

### Why Use Selectors?

- Reusable state access
- Cleaner components
- Centralized state reading
- Derived data calculations
- Memoization

---

# 30. Memoized Selectors with createSelector

`createSelector` Reselect utility hai jo Redux Toolkit ke through available hai.

Iska use derived data calculate karne aur unnecessary recalculations avoid karne ke liye hota hai.

### Example

Suppose store mein products available hain aur humein expensive products filter karne hain.

```tsx
import { createSelector } from "@reduxjs/toolkit";

import type { RootState } from "../../app/store";

const selectProducts = (state: RootState) =>
  state.products.products;

export const selectExpensiveProducts = createSelector(
  [selectProducts],

  (products) =>
    products.filter((product) => product.price > 1000)
);
```

Component:

```tsx
const expensiveProducts = useAppSelector(
  selectExpensiveProducts
);
```

### Benefits

- Memoization
- Avoid unnecessary calculations
- Reusable selectors
- Better performance

**Important:** Memoization tab useful hoti hai jab derived calculation expensive ho ya returned reference stability important ho.

---

# 31. Middleware

Middleware Redux ke dispatch process ke darmiyan execute hota hai.

Middleware actions ko inspect, modify, delay ya additional side effects handle kar sakta hai.

### Redux Flow with Middleware

```text
Component
    |
    v
Dispatch
    |
    v
Middleware
    |
    v
Reducer
    |
    v
Store
```

### Common Middleware

| Middleware | Purpose |
|---|---|
| Redux Thunk | Async operations |
| Logger | Actions aur state logging |
| Listener Middleware | Actions par side effects |
| Custom Middleware | Application-specific logic |

### Custom Logger Middleware

```tsx
import type { Middleware } from "@reduxjs/toolkit";

export const loggerMiddleware: Middleware =
  (store) => (next) => (action) => {
    console.log("Dispatching:", action);

    const result = next(action);

    console.log("Updated State:", store.getState());

    return result;
  };
```

### Add Middleware

```tsx
export const store = configureStore({
  reducer: rootReducer,

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(loggerMiddleware),
});
```

`configureStore` already useful default middleware configure karta hai. Custom middleware add karte waqt defaults preserve karein.

---

# 32. Redux DevTools

Redux DevTools application state aur actions debug karne ke liye use hota hai.

Redux Toolkit `configureStore` ke through DevTools integration automatically enable karta hai, unless disable kiya gaya ho.

### Features

- Current state inspect karna
- Dispatched actions dekhna
- Action payload inspect karna
- Previous state compare karna
- State changes track karna
- Time travel debugging

### DevTools Extension

Browser extension:

https://github.com/reduxjs/redux-devtools

### Store Configuration

```tsx
export const store = configureStore({
  reducer: rootReducer,

  devTools: process.env.NODE_ENV !== "production",
});
```

---

# 33. Immer

Immer immutable state updates ko simple banata hai.

Redux mein state ko directly mutate nahi karna chahiye.

Lekin Redux Toolkit ke `createSlice` aur `createReducer` Immer use karte hain.

### Without Immer

```tsx
return {
  ...state,

  user: {
    ...state.user,

    name: "Hassan",
  },
};
```

### With Redux Toolkit

```tsx
updateName: (state) => {
  state.user.name = "Hassan";
}
```

Redux Toolkit internally immutable update create karta hai.

### Benefits

- Cleaner code
- Nested updates easy
- Less spread operators
- Immutable state handling
- Fewer manual mistakes

---

# 34. RTK Query

RTK Query Redux Toolkit ka data fetching aur caching solution hai.

Iska purpose API requests, loading states, caching aur data synchronization ko simplify karna hai.

### RTK Query Features

- API fetching
- Automatic caching
- Loading states
- Error handling
- Cache invalidation
- Automatic refetching
- Mutations
- Query subscriptions
- Generated React hooks

### API Slice

File: `services/api.ts`

```tsx
import {
  createApi,
  fetchBaseQuery,
} from "@reduxjs/toolkit/query/react";

interface User {
  id: number;
  name: string;
  email: string;
}

export const api = createApi({
  reducerPath: "api",

  baseQuery: fetchBaseQuery({
    baseUrl: "https://jsonplaceholder.typicode.com",
  }),

  endpoints: (builder) => ({
    getUsers: builder.query<User[], void>({
      query: () => "/users",
    }),

    getUserById: builder.query<User, number>({
      query: (id) => `/users/${id}`,
    }),
  }),
});

export const {
  useGetUsersQuery,
  useGetUserByIdQuery,
} = api;
```

### Add API Reducer to Store

```tsx
import { configureStore } from "@reduxjs/toolkit";

import { api } from "../services/api";

export const store = configureStore({
  reducer: {
    [api.reducerPath]: api.reducer,
  },

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(api.middleware),
});
```

### Use API Hook

```tsx
import { useGetUsersQuery } from "../services/api";

export default function Users() {
  const {
    data: users,
    isLoading,
    isError,
  } = useGetUsersQuery();

  if (isLoading) {
    return <p>Loading...</p>;
  }

  if (isError) {
    return <p>Something went wrong</p>;
  }

  return (
    <div>
      {users?.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

### Query vs Mutation

| Query | Mutation |
|---|---|
| Data retrieve karna | Data create/update/delete karna |
| GET requests | POST, PUT, PATCH, DELETE |
| Cache data | Cache update/invalidation |
| Example: Get Users | Example: Add User |

### Mutation Example

```tsx
addUser: builder.mutation<
  User,
  Partial<User>
>({
  query: (body) => ({
    url: "/users",
    method: "POST",
    body,
  }),
}),
```

Generated hook:

```tsx
useAddUserMutation
```

Component:

```tsx
const [addUser, { isLoading }] = useAddUserMutation();

const handleAddUser = async () => {
  await addUser({
    name: "Hassan",
    email: "hassan@example.com",
  });
};
```

### Cache Invalidation

RTK Query mein tags ke through cache invalidation manage ki ja sakti hai.

```tsx
export const api = createApi({
  reducerPath: "api",

  baseQuery: fetchBaseQuery({
    baseUrl: "/api",
  }),

  tagTypes: ["Users"],

  endpoints: (builder) => ({
    getUsers: builder.query<User[], void>({
      query: () => "/users",

      providesTags: ["Users"],
    }),

    addUser: builder.mutation<User, Partial<User>>({
      query: (body) => ({
        url: "/users",
        method: "POST",
        body,
      }),

      invalidatesTags: ["Users"],
    }),
  }),
});
```

Jab user add hoga to related users query ka cache invalidate ho sakta hai aur active query refetch ho sakti hai.

### When to Use RTK Query?

- Backend data fetching
- Product listings
- User management
- Pagination
- Search
- API caching
- CRUD applications

**Important:** RTK Query optional hai. Redux Toolkit use karne ke liye RTK Query use karna compulsory nahi.

---

# 35. createEntityAdapter

`createEntityAdapter` normalized data manage karne ke liye Redux Toolkit ki utility hai.

Large collections of records ko manage karne mein useful hota hai.

### Normalized State

Instead of:

```tsx
{
  users: [
    { id: 1, name: "Hassan" },
    { id: 2, name: "Ali" }
  ]
}
```

Normalized structure:

```tsx
{
  ids: [1, 2],

  entities: {
    1: { id: 1, name: "Hassan" },
    2: { id: 2, name: "Ali" }
  }
}
```

### Example

```tsx
import {
  createEntityAdapter,
  createSlice,
} from "@reduxjs/toolkit";

interface User {
  id: number;
  name: string;
}

const usersAdapter = createEntityAdapter<User>();

const initialState = usersAdapter.getInitialState({
  loading: false,
});

const usersSlice = createSlice({
  name: "users",

  initialState,

  reducers: {
    addUser: usersAdapter.addOne,

    addUsers: usersAdapter.addMany,

    updateUser: usersAdapter.updateOne,

    removeUser: usersAdapter.removeOne,

    clearUsers: usersAdapter.removeAll,
  },
});
```

### Benefits

- Normalized state
- Easy CRUD operations
- Reusable selectors
- Better entity management
- Less manual array handling

---

# 36. Listener Middleware

Listener Middleware Redux Toolkit ka feature hai jo dispatched actions ya state changes ke response mein side effects execute karne ke liye use hota hai.

Examples:

- Logout ke baad cleanup
- Debounced search
- Analytics events
- Background operations
- Delayed actions
- State synchronization

### Example

```tsx
import {
  configureStore,
  createListenerMiddleware,
  createSlice,
} from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",

  initialState: {
    count: 0,
  },

  reducers: {
    increment: (state) => {
      state.count += 1;
    },
  },
});

const listenerMiddleware = createListenerMiddleware();

listenerMiddleware.startListening({
  actionCreator: counterSlice.actions.increment,

  effect: async (action, listenerApi) => {
    console.log("Counter incremented");

    console.log(
      listenerApi.getState()
    );
  },
});

export const store = configureStore({
  reducer: {
    counter: counterSlice.reducer,
  },

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().prepend(
      listenerMiddleware.middleware
    ),
});
```

### Listener Middleware vs createAsyncThunk

| createAsyncThunk | Listener Middleware |
|---|---|
| Async request lifecycle | Action-based side effects |
| pending/fulfilled/rejected | Custom listener effects |
| API requests | Debounce, workflows, reactions |
| Request-specific logic | Cross-feature side effects |

---

# 37. combineSlices

`combineSlices` Redux Toolkit ka API hai jo multiple slice reducers ko combine karne mein help karta hai.

Ye large applications aur lazy-loaded features mein useful ho sakta hai.

### Example

```tsx
import { combineSlices } from "@reduxjs/toolkit";

import counterSlice from "../features/counter/counterSlice";
import authSlice from "../features/auth/authSlice";

export const rootReducer = combineSlices(
  counterSlice,
  authSlice
);
```

Store:

```tsx
import { configureStore } from "@reduxjs/toolkit";

import { rootReducer } from "./rootReducer";

export const store = configureStore({
  reducer: rootReducer,
});
```

Simple applications mein `configureStore` ke reducer object ka use bhi bilkul suitable hai.

---

# 38. State Persistence

Redux store ka data normally application memory mein hota hai.

Page refresh ya application restart ke baad state reset ho sakti hai.

Persistence ka purpose selected state ko storage mein save karna hai.

### Web Storage

Web applications mein:

- localStorage
- sessionStorage

use ki ja sakti hain.

### Redux Persist

`redux-persist` ek separate library hai jo Redux state ko persist aur rehydrate karne mein help karti hai.

Installation:

```bash
npm install redux-persist
```

### Basic Configuration

```tsx
import { configureStore } from "@reduxjs/toolkit";

import {
  persistReducer,
  persistStore,
} from "redux-persist";

import storage from "redux-persist/lib/storage";

import authReducer from "../features/auth/authSlice";

const persistConfig = {
  key: "root",
  storage,

  whitelist: ["auth"],
};

const persistedReducer = persistReducer(
  persistConfig,
  authReducer
);

export const store = configureStore({
  reducer: {
    auth: persistedReducer,
  },

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredActions: [
          "persist/PERSIST",
          "persist/REHYDRATE",
          "persist/REGISTER",
          "persist/FLUSH",
          "persist/PAUSE",
          "persist/PURGE",
        ],
      },
    }),
});

export const persistor = persistStore(store);
```

### Persistence Topics

- Persisting State
- Rehydration
- Whitelist
- Blacklist
- Storage Configuration
- State Migration
- Selective Persistence

**Security Note:** Passwords aur sensitive credentials ko normal localStorage mein persist na karein. Authentication tokens ke liye appropriate secure storage consider karein.

---

# 39. Redux Toolkit with React Native

Redux Toolkit React Native applications mein bhi use hota hai.

Common use cases:

- Authentication
- User Profile
- Shopping Cart
- Product Management
- Notifications
- App Settings
- Selected Location
- Orders

### Installation

```bash
npm install @reduxjs/toolkit react-redux
```

### React Native Project Structure

```text
my-react-native-app/
│
├── src/
│   │
│   ├── app/
│   │   ├── store.ts
│   │   └── hooks.ts
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── cart/
│   │   ├── products/
│   │   └── users/
│   │
│   ├── components/
│   │
│   ├── services/
│   │
│   └── screens/
│
├── App.tsx
└── package.json
```

### Provider in React Native

File: `App.tsx`

```tsx
import { Provider } from "react-redux";

import { store } from "./src/app/store";

import HomeScreen from "./src/screens/HomeScreen";

export default function App() {
  return (
    <Provider store={store}>
      <HomeScreen />
    </Provider>
  );
}
```

### Component

```tsx
import {
  View,
  Text,
  Button,
} from "react-native";

import {
  useAppDispatch,
  useAppSelector,
} from "../app/hooks";

import { increment } from "../features/counter/counterSlice";

export default function HomeScreen() {
  const count = useAppSelector(
    (state) => state.counter.count
  );

  const dispatch = useAppDispatch();

  return (
    <View>
      <Text>Count: {count}</Text>

      <Button
        title="Increase"
        onPress={() => dispatch(increment())}
      />
    </View>
  );
}
```

---

# 40. Redux Toolkit with Expo

Expo application mein Redux Toolkit setup karne ka process React Native jaisa hi hai.

### Installation

```bash
npm install @reduxjs/toolkit react-redux
```

### Official Expo Redux TypeScript Template

Redux team ka official Expo template bhi available hai:

```bash
npx tiged reduxjs/redux-templates/packages/expo-template-redux-typescript my-expo-app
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
├── src/
│   │
│   ├── app/
│   │   ├── store.ts
│   │   └── hooks.ts
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── cart/
│   │   └── products/
│   │
│   └── services/
│
├── package.json
└── tsconfig.json
```

### Expo Router Provider

File: `app/_layout.tsx`

```tsx
import { Stack } from "expo-router";

import { Provider } from "react-redux";

import { store } from "../src/app/store";

export default function RootLayout() {
  return (
    <Provider store={store}>
      <Stack />
    </Provider>
  );
}
```

Ab Expo Router ke tamam screens Redux store access kar sakte hain.

### Native Persistence

React Native aur Expo mein persistence ke liye:

| Storage | Use |
|---|---|
| AsyncStorage | General non-sensitive data |
| Expo SecureStore | Sensitive small values |
| MMKV | Fast local key-value storage |

Storage library ko Redux persistence solution ke sath integrate karne ke liye appropriate adapter/configuration chahiye.

---

# 41. Authentication Management

Redux Toolkit authentication-related client state manage kar sakta hai.

### Requirements

- Login
- Logout
- User Information
- Authentication Status
- Access Token
- Loading State
- Error Handling

### Auth Slice

```tsx
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

interface User {
  id: string;
  name: string;
  email: string;
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
}

const initialState: AuthState = {
  user: null,
  token: null,
  isAuthenticated: false,
};

const authSlice = createSlice({
  name: "auth",

  initialState,

  reducers: {
    login: (
      state,
      action: PayloadAction<{
        user: User;
        token: string;
      }>
    ) => {
      state.user = action.payload.user;
      state.token = action.payload.token;
      state.isAuthenticated = true;
    },

    logout: (state) => {
      state.user = null;
      state.token = null;
      state.isAuthenticated = false;
    },
  },
});

export const { login, logout } = authSlice.actions;

export default authSlice.reducer;
```

### Component

```tsx
import {
  useAppDispatch,
  useAppSelector,
} from "../app/hooks";

import {
  login,
  logout,
} from "./authSlice";

export default function Auth() {
  const dispatch = useAppDispatch();

  const user = useAppSelector(
    (state) => state.auth.user
  );

  const handleLogin = () => {
    dispatch(
      login({
        user: {
          id: "1",
          name: "Hassan",
          email: "hassan@example.com",
        },

        token: "example-token",
      })
    );
  };

  return (
    <div>
      <h2>{user?.name ?? "Guest"}</h2>

      <button onClick={handleLogin}>
        Login
      </button>

      <button onClick={() => dispatch(logout())}>
        Logout
      </button>
    </div>
  );
}
```

**Important:** Ye learning example hai. Real authentication mein backend verification, secure token storage aur server-side authorization bhi implement karni hoti hai.

---

# 42. Shopping Cart Example

Redux Toolkit e-commerce applications mein cart management ke liye use ho sakta hai.

### Requirements

- Add Product
- Remove Product
- Update Quantity
- Increase Quantity
- Decrease Quantity
- Calculate Total
- Clear Cart

### Cart Slice

File: `features/cart/cartSlice.ts`

```tsx
import {
  createSlice,
  PayloadAction,
} from "@reduxjs/toolkit";

interface Product {
  id: number;
  name: string;
  price: number;
}

interface CartItem extends Product {
  quantity: number;
}

interface CartState {
  items: CartItem[];
}

const initialState: CartState = {
  items: [],
};

const cartSlice = createSlice({
  name: "cart",

  initialState,

  reducers: {
    addToCart: (
      state,
      action: PayloadAction<Product>
    ) => {
      const existingItem = state.items.find(
        (item) => item.id === action.payload.id
      );

      if (existingItem) {
        existingItem.quantity += 1;
      } else {
        state.items.push({
          ...action.payload,
          quantity: 1,
        });
      }
    },

    removeFromCart: (
      state,
      action: PayloadAction<number>
    ) => {
      state.items = state.items.filter(
        (item) => item.id !== action.payload
      );
    },

    increaseQuantity: (
      state,
      action: PayloadAction<number>
    ) => {
      const item = state.items.find(
        (item) => item.id === action.payload
      );

      if (item) {
        item.quantity += 1;
      }
    },

    decreaseQuantity: (
      state,
      action: PayloadAction<number>
    ) => {
      const item = state.items.find(
        (item) => item.id === action.payload
      );

      if (item) {
        item.quantity -= 1;
      }

      state.items = state.items.filter(
        (item) => item.quantity > 0
      );
    },

    clearCart: (state) => {
      state.items = [];
    },
  },
});

export const {
  addToCart,
  removeFromCart,
  increaseQuantity,
  decreaseQuantity,
  clearCart,
} = cartSlice.actions;

export default cartSlice.reducer;
```

### Calculate Total with Selector

```tsx
export const selectCartTotal = (state: RootState) =>
  state.cart.items.reduce(
    (total, item) =>
      total + item.price * item.quantity,
    0
  );
```

### Component

```tsx
import {
  useAppDispatch,
  useAppSelector,
} from "../../app/hooks";

import {
  addToCart,
  removeFromCart,
  increaseQuantity,
  decreaseQuantity,
} from "./cartSlice";

export default function Cart() {
  const dispatch = useAppDispatch();

  const items = useAppSelector(
    (state) => state.cart.items
  );

  const total = useAppSelector(selectCartTotal);

  return (
    <div>
      {items.map((item) => (
        <div key={item.id}>
          <h3>{item.name}</h3>

          <p>Price: {item.price}</p>

          <p>Quantity: {item.quantity}</p>

          <button
            onClick={() => dispatch(increaseQuantity(item.id))}
          >
            +
          </button>

          <button
            onClick={() => dispatch(decreaseQuantity(item.id))}
          >
            -
          </button>

          <button
            onClick={() => dispatch(removeFromCart(item.id))}
          >
            Remove
          </button>
        </div>
      ))}

      <h2>Total: {total}</h2>
    </div>
  );
}
```

---

# 43. Performance Optimization

Redux Toolkit applications mein performance improve karne ke liye following techniques useful hain.

### 1. Specific Selectors Use Karein

Avoid:

```tsx
const state = useAppSelector((state) => state);
```

Better:

```tsx
const count = useAppSelector(
  (state) => state.counter.count
);
```

### 2. Memoized Selectors

Expensive calculations ke liye `createSelector` use karein.

### 3. Normalized State

Large collections ke liye `createEntityAdapter` consider karein.

### 4. Component Separation

Large components ko smaller components mein divide karein.

### 5. Avoid Unnecessary Global State

Har component ki local state ko Redux mein rakhna zaroori nahi.

### 6. RTK Query

API caching aur duplicate requests manage karne ke liye RTK Query use karein.

### 7. Avoid Unnecessary Recalculations

Derived data ke liye selectors use karein.

---

# 44. Testing Redux Toolkit

Redux Toolkit mein reducers, actions aur async logic test ki ja sakti hai.

### Installation

```bash
npm install -D vitest
```

### Counter Reducer Test

```tsx
import { describe, it, expect } from "vitest";

import counterReducer, {
  increment,
  decrement,
} from "./counterSlice";

describe("Counter Slice", () => {
  const initialState = {
    count: 0,
  };

  it("should return initial state", () => {
    expect(
      counterReducer(undefined, { type: "unknown" })
    ).toEqual(initialState);
  });

  it("should increment count", () => {
    const result = counterReducer(
      initialState,
      increment()
    );

    expect(result.count).toBe(1);
  });

  it("should decrement count", () => {
    const result = counterReducer(
      initialState,
      decrement()
    );

    expect(result.count).toBe(-1);
  });
});
```

### Testing Topics

- Reducer Testing
- Action Testing
- Selector Testing
- Async Thunk Testing
- API Mocking
- Store Testing
- Component Testing
- Integration Testing

---

# 45. Best Practices

Professional Redux Toolkit applications mein following practices follow karein.

### Store Organization

- Feature-based folders use karein.
- Har feature ke liye separate slice rakhein.
- Root store centralized rakhein.
- Typed hooks create karein.
- Reusable selectors define karein.

### State Management

- Sirf shared state ko Redux mein rakhein.
- Local UI state ko component ke andar manage karein.
- Reducers ko predictable rakhein.
- State mein unnecessary duplicate data avoid karein.
- Large collections normalize karein.

### API Integration

- Standard data fetching ke liye RTK Query consider karein.
- Custom async workflows ke liye `createAsyncThunk` use karein.
- API services organize rakhein.
- Loading aur error states handle karein.
- Cache invalidation samjhein.

### Security

- Passwords Redux store mein persist na karein.
- Sensitive tokens ko appropriate secure storage mein rakhein.
- Backend authorization ko Redux state par depend na karein.
- Client-side authentication state ko security boundary na samjhein.

### Code Quality

- TypeScript use karein.
- Consistent naming conventions follow karein.
- Reducers aur selectors ko separate responsibilities dein.
- Unnecessary middleware avoid karein.
- Tests write karein.

---

# 46. Common Mistakes

### 1. Provider Use Na Karna

React Redux hooks use karne se pehle application ko Provider ke andar wrap karna zaroori hai.

### 2. Wrong State Path

Agar store mein reducer is tarah register hai:

```tsx
reducer: {
  counter: counterReducer,
}
```

To state access is tarah hogi:

```tsx
state.counter.count
```

### 3. Normal Component Mein State Mutate Karna

Avoid:

```tsx
const state = useAppSelector((state) => state.counter);

state.count = 10;
```

State updates reducers ke through dispatch karein.

### 4. Wrong Payload Type

Agar reducer `PayloadAction<number>` expect karta hai to string payload dispatch nahi karni chahiye.

### 5. Har API Request ke Liye Manual Logic

Agar application mein standard CRUD aur caching requirements hain to RTK Query consider karein.

### 6. Entire State Subscribe Karna

Specific state properties select karein taake unnecessary re-renders avoid ho sakein.

### 7. Non-Serializable Data Store Karna

Redux state mein functions, Promises, class instances aur other non-serializable values store karne se avoid karein.

Dates ko bhi aksar ISO strings ke form mein store karna better hota hai.

---

# 47. Redux Toolkit vs Zustand

Redux Toolkit aur Zustand dono global state management solutions hain, lekin inka architecture aur workflow different hai.

| Feature | Redux Toolkit | Zustand |
|---|---|---|
| Architecture | Structured Redux flow | Simple store-based flow |
| Setup | Store + Provider | Usually direct store |
| State Updates | Actions and reducers | Store actions |
| Boilerplate | Moderate | Low |
| Middleware | Extensive ecosystem | Middleware support |
| Async Operations | Thunks / RTK Query | Async store actions |
| API Caching | RTK Query | External solution often used |
| DevTools | Redux DevTools | Redux DevTools middleware |
| TypeScript | Excellent | Excellent |
| Large Applications | Strong structured patterns | Flexible and lightweight |
| React Native | Supported | Supported |

### Redux Toolkit Kab Use Karein?

- Large applications
- Complex state transitions
- Structured architecture
- Extensive middleware requirements
- API caching with RTK Query
- Centralized debugging

### Zustand Kab Use Karein?

- Lightweight applications
- Simple global state
- Minimal setup
- Smaller feature stores
- Flexible state management

Dono libraries useful hain. Selection application ki complexity aur team requirements ke mutabiq honi chahiye.

---

# 48. Real-World Projects

Redux Toolkit ki practice ke liye following projects develop karein.

| Level | Project | Concepts |
|---|---|---|
| Beginner | Counter App | Store, Slice, Reducer |
| Beginner | Theme Switcher | Global State |
| Beginner | User Profile | Actions, Payload |
| Intermediate | Todo Application | CRUD, Multiple Slices |
| Intermediate | Authentication App | Async Thunk |
| Intermediate | Shopping Cart | Array and Object Updates |
| Intermediate | Product Dashboard | API Integration |
| Advanced | E-commerce App | RTK Query, Cache |
| Advanced | Food Ordering App | Cart, Orders, Auth |
| Advanced | Chat Application | Middleware, Async Logic |
| Advanced | Inventory System | Entity Adapter |
| Advanced | POS Application | Multiple Slices, Reports |

### Recommended Large Application Structure

```text
src/
│
├── app/
│   ├── store.ts
│   └── hooks.ts
│
├── features/
│   │
│   ├── auth/
│   │   ├── authSlice.ts
│   │   ├── authAPI.ts
│   │   └── types.ts
│   │
│   ├── users/
│   │   ├── usersSlice.ts
│   │   ├── usersAPI.ts
│   │   └── types.ts
│   │
│   ├── products/
│   │   ├── productsSlice.ts
│   │   ├── productsAPI.ts
│   │   └── types.ts
│   │
│   ├── cart/
│   │   ├── cartSlice.ts
│   │   └── types.ts
│   │
│   └── orders/
│       ├── ordersSlice.ts
│       ├── ordersAPI.ts
│       └── types.ts
│
├── services/
│   └── api.ts
│
├── components/
├── hooks/
├── utils/
└── types/
```

---

# 49. Learning Roadmap

Redux Toolkit ko following order mein learn karein.

### Phase 1: Redux Fundamentals

- State Management
- Redux Introduction
- Redux Architecture
- Store
- Actions
- Reducers
- Dispatch
- Selectors
- Unidirectional Data Flow

### Phase 2: Redux Toolkit Basics

- Redux Toolkit Installation
- configureStore
- createSlice
- Initial State
- Reducers
- Actions
- PayloadAction
- Provider
- useSelector
- useDispatch

### Phase 3: State Management

- Multiple Slices
- Object Updates
- Array Updates
- Delete Operations
- Reset State
- Typed State
- Typed Hooks

### Phase 4: Async Operations

- createAsyncThunk
- Pending
- Fulfilled
- Rejected
- Extra Reducers
- API Integration
- Axios
- Error Handling

### Phase 5: Advanced Redux Toolkit

- Middleware
- Redux DevTools
- Immer
- createSelector
- createEntityAdapter
- Listener Middleware
- combineSlices
- State Persistence

### Phase 6: RTK Query

- createApi
- fetchBaseQuery
- Queries
- Mutations
- Generated Hooks
- Cache
- Cache Invalidation
- Pagination
- Refetching

### Phase 7: Real-World Development

- Authentication
- Shopping Cart
- E-commerce
- React Native Integration
- Expo Integration
- Testing
- Performance Optimization
- Production Architecture

---

# 50. Official Documentation

Redux Toolkit seekhne ke liye official documentation ko follow karein.

| Resource | Link |
|---|---|
| Redux Toolkit Documentation | https://redux-toolkit.js.org/ |
| Redux Getting Started | https://redux.js.org/introduction/getting-started |
| Redux Toolkit Introduction | https://redux.js.org/toolkit/introduction/getting-started |
| Redux Quick Start | https://redux.js.org/tutorials/quick-start |
| configureStore | https://redux-toolkit.js.org/api/configureStore |
| createSlice | https://redux-toolkit.js.org/api/createSlice |
| createAsyncThunk | https://redux-toolkit.js.org/api/createAsyncThunk |
| createSelector | https://redux-toolkit.js.org/api/createSelector |
| createEntityAdapter | https://redux-toolkit.js.org/api/createEntityAdapter |
| RTK Query | https://redux-toolkit.js.org/rtk-query/overview |
| TypeScript Guide | https://redux-toolkit.js.org/usage/usage-with-typescript |
| React Redux Hooks | https://react-redux.js.org/api/hooks |
| React Redux Provider | https://react-redux.js.org/api/provider |
| Redux GitHub | https://github.com/reduxjs/redux-toolkit |
| Redux DevTools | https://github.com/reduxjs/redux-devtools |

---

# Conclusion

Redux Toolkit React aur React Native applications ke liye powerful aur structured state management solution hai.

Is repository mein hum Redux fundamentals se lekar advanced Redux Toolkit concepts, TypeScript, async operations, RTK Query, middleware, persistence aur real-world application architecture tak tamam important topics practically learn karenge.

**Our Goal:** Redux Toolkit ko deeply understand karna aur scalable, maintainable React / React Native applications mein professional state management implement karna.