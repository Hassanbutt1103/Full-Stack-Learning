# Axios — Complete Guide

## 1. Axios Kya Hai?

**Axios** JavaScript ki ek Promise-based HTTP client library hai. Iska use frontend aur backend applications mein HTTP requests send karne aur APIs ke saath communicate karne ke liye hota hai.

Axios browser aur Node.js dono environments mein kaam karta hai.

Iski madad se hum:

- API se data fetch kar sakte hain.
- Backend ko data send kar sakte hain.
- Existing data update kar sakte hain.
- Records delete kar sakte hain.
- Authentication tokens send kar sakte hain.
- Request aur response intercept kar sakte hain.
- File upload aur download kar sakte hain.
- API errors handle kar sakte hain.
- Request cancel kar sakte hain.

### Simple Example

```tsx
import axios from "axios";

const response = await axios.get(
  "https://jsonplaceholder.typicode.com/users"
);

console.log(response.data);
```

Axios API request send karta hai aur response ko Promise ke through return karta hai.

---

## 2. Axios Kyun Use Karte Hain?

JavaScript mein API requests ke liye `fetch()` bhi available hai.

Lekin Axios additional features provide karta hai:

| Feature | Fetch API | Axios |
|---|---|---|
| HTTP Requests | Yes | Yes |
| Automatic JSON Response Parsing | No | Yes |
| Request Interceptors | No built-in | Yes |
| Response Interceptors | No built-in | Yes |
| Request Timeout | AbortController required | Built-in config |
| Request Cancellation | AbortController | AbortController |
| Error Handling | Manual HTTP status check | HTTP errors reject by default |
| Upload Progress | Supported | Supported |
| Download Progress | Supported | Supported |
| Request Configuration | Yes | Yes |
| TypeScript Support | Native types | Included types |

**Important:** Axios automatically JSON response parse karta hai, jabke Fetch API mein `response.json()` call karna parta hai.

---

## 3. Installation

### React + TypeScript

```bash
npm install axios
```

### React + JavaScript

```bash
npm install axios
```

### React Native / Expo

```bash
npm install axios
```

### Yarn

```bash
yarn add axios
```

### pnpm

```bash
pnpm add axios
```

Import:

```tsx
import axios from "axios";
```

---

# 4. HTTP Methods

Axios different HTTP methods support karta hai.

| Method | Purpose | Example |
|---|---|---|
| GET | Data read karna | Get Users |
| POST | New data create karna | Create User |
| PUT | Complete data update karna | Update User |
| PATCH | Partial data update karna | Update User Name |
| DELETE | Data delete karna | Delete User |
| HEAD | Response headers fetch karna | Check Resource |
| OPTIONS | Supported methods check karna | API Options |

### HTTP Request Flow

```text
React Application
       |
       v
     Axios
       |
       v
   HTTP Request
       |
       v
   Backend API
       |
       v
    Database
       |
       v
   HTTP Response
       |
       v
     Axios
       |
       v
   React UI Update
```

---

# 5. GET Request

GET request ka use backend se data fetch karne ke liye hota hai.

### Example

```tsx
import axios from "axios";

async function getUsers() {
  try {
    const response = await axios.get(
      "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response.data);
  } catch (error) {
    console.log("Error:", error);
  }
}
```

### Response

```json
[
  {
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret",
    "email": "Sincere@april.biz"
  }
]
```

### GET Request with Query Parameters

Kabhi humein API ko query parameters send karne hote hain.

Example:

```http
GET /api/users?page=1&limit=10
```

Axios:

```tsx
const response = await axios.get("/api/users", {
  params: {
    page: 1,
    limit: 10,
  },
});
```

Output URL:

```text
/api/users?page=1&limit=10
```

### Search Example

```tsx
const response = await axios.get("/api/products", {
  params: {
    search: "laptop",
    category: "electronics",
    sort: "price",
  },
});
```

---

# 6. POST Request

POST request ka use backend mein new record create karne ke liye hota hai.

Example:

```tsx
import axios from "axios";

async function createUser() {
  try {
    const response = await axios.post(
      "https://jsonplaceholder.typicode.com/users",
      {
        name: "Hassan",
        email: "hassan@example.com",
        username: "hassan123",
      }
    );

    console.log(response.data);
  } catch (error) {
    console.log(error);
  }
}
```

### POST Request Structure

```tsx
axios.post(url, data, config);
```

| Parameter | Description |
|---|---|
| url | API endpoint |
| data | Backend ko send hone wala data |
| config | Headers aur additional configuration |

---

# 7. PUT Request

PUT request ka use existing resource ko completely update karne ke liye hota hai.

Example:

```tsx
async function updateUser() {
  try {
    const response = await axios.put(
      "/api/users/1",
      {
        name: "Hassan Butt",
        email: "newemail@example.com",
        username: "hassanbutt",
      }
    );

    console.log(response.data);
  } catch (error) {
    console.log(error);
  }
}
```

### PUT vs PATCH

**PUT:** Generally complete resource replace/update karne ke liye.

**PATCH:** Resource ke specific fields update karne ke liye.

---

# 8. PATCH Request

Agar sirf user ka name update karna hai to PATCH use kar sakte hain.

```tsx
async function updateUserName() {
  try {
    const response = await axios.patch(
      "/api/users/1",
      {
        name: "Hassan Butt",
      }
    );

    console.log(response.data);
  } catch (error) {
    console.log(error);
  }
}
```

Backend sirf specified field update kar sakta hai.

---

# 9. DELETE Request

DELETE request ka use record delete karne ke liye hota hai.

```tsx
async function deleteUser() {
  try {
    const response = await axios.delete(
      "/api/users/1"
    );

    console.log("User deleted:", response.data);
  } catch (error) {
    console.log(error);
  }
}
```

---

# 10. Axios Response Structure

Axios request execute hone par response object return karta hai.

```tsx
const response = await axios.get("/api/users");
```

Response structure:

```tsx
{
  data: {},
  status: 200,
  statusText: "OK",
  headers: {},
  config: {},
  request: {}
}
```

### Important Properties

| Property | Description |
|---|---|
| data | Actual API response data |
| status | HTTP status code |
| statusText | HTTP status message |
| headers | Response headers |
| config | Request configuration |
| request | Original request object |

### Example

```tsx
const response = await axios.get("/api/users");

console.log(response.data);
console.log(response.status);
console.log(response.headers);
```

Normally application mein sabse zyada `response.data` use hota hai.

---

# 11. Axios Instance

Professional applications mein har component ke andar API URL aur headers repeat karna achi practice nahi hai.

Is problem ko solve karne ke liye Axios Instance use karte hain.

`axios.create()` se custom Axios instance create hota hai.

### api.ts

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",

  timeout: 10000,

  headers: {
    "Content-Type": "application/json",
  },
});
```

Ab API request:

```tsx
import { api } from "./api";

const response = await api.get("/users");
```

Instead of:

```tsx
axios.get("https://api.example.com/users");
```

Har request mein base URL repeat karne ki zaroorat nahi.

### Axios Instance Configuration

```tsx
const api = axios.create({
  baseURL: "https://api.example.com",

  timeout: 10000,

  headers: {
    "Content-Type": "application/json",
  },

  withCredentials: true,
});
```

| Option | Description |
|---|---|
| baseURL | Common API URL |
| timeout | Request maximum waiting time |
| headers | Default request headers |
| withCredentials | Cross-origin credentials/cookies |
| params | Default query parameters |
| responseType | Expected response format |

`withCredentials` tab use karein jab cross-origin cookie-based authentication ki requirement ho aur backend CORS configuration bhi properly set ho.

---

# 12. Environment Variables

Production applications mein API URL ko environment variables mein rakhna chahiye.

### React + Vite

`.env`

```env
VITE_API_URL=https://api.example.com
```

`api.ts`

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
});
```

### Next.js

`.env.local`

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

`api.ts`

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
});
```

**Security Note:** Frontend environment variables private secrets ke liye nahi hoti. `VITE_` aur `NEXT_PUBLIC_` variables browser bundle mein expose ho sakti hain.

---

# 13. Request Interceptors

Interceptors Axios ka powerful feature hain.

Request interceptor HTTP request send hone se pehle execute hota hai.

Iska use:

- Authentication token attach karna.
- Common headers add karna.
- Request logging.
- Request configuration modify karna.
- Common request validation.

### Example

```tsx
import axios from "axios";

const api = axios.create({
  baseURL: "https://api.example.com",
});

api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem("accessToken");

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },

  (error) => {
    return Promise.reject(error);
  }
);

export default api;
```

Ab har API request ke saath token automatically attach ho jayega.

### Without Interceptor

```tsx
axios.get("/users", {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});

axios.get("/products", {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

### With Interceptor

```tsx
api.get("/users");

api.get("/products");

api.get("/orders");
```

Token automatically attach hoga.

**Note:** Browser applications mein sensitive authentication tokens ko localStorage mein store karne ke security risks hote hain. HttpOnly, Secure aur suitable SameSite cookies ek alternative hain. React Native mein secure token storage ke liye Expo SecureStore consider karein.

---

# 14. Response Interceptors

Response interceptor server ka response receive hone ke baad execute hota hai.

Iska use:

- Common response handling.
- Authentication errors.
- Global error handling.
- Response transformation.
- Logging.

### Example

```tsx
api.interceptors.response.use(
  (response) => {
    return response;
  },

  (error) => {
    if (error.response?.status === 401) {
      console.log("Unauthorized access");
    }

    return Promise.reject(error);
  }
);
```

Ab application ki requests mein common 401 handling centralize ki ja sakti hai.

### Response Interceptor Flow

```text
API Request
    |
    v
Backend Server
    |
    v
API Response
    |
    v
Response Interceptor
    |
    ├── Success
    |     |
    |     v
    |  Return Data
    |
    └── Error
          |
          v
      Error Handling
```

---

# 15. Error Handling

Axios errors ko properly handle karna bohat zaroori hai.

Axios mein common error properties:

| Property | Description |
|---|---|
| error.message | Error message |
| error.response | Server response |
| error.response.data | Backend error response |
| error.response.status | HTTP status code |
| error.request | Request send hui lekin response nahi mila |
| error.config | Request configuration |

### Example

```tsx
import axios from "axios";

async function getUsers() {
  try {
    const response = await api.get("/users");

    return response.data;
  } catch (error) {
    if (axios.isAxiosError(error)) {
      console.log("Message:", error.message);

      console.log(
        "Status:",
        error.response?.status
      );

      console.log(
        "Server Error:",
        error.response?.data
      );
    } else {
      console.log("Unexpected error:", error);
    }
  }
}
```

### Different Error Conditions

```tsx
try {
  const response = await api.get("/users");

  console.log(response.data);
} catch (error) {
  if (axios.isAxiosError(error)) {
    if (error.response) {
      // Server ne response return kiya.
      console.log(error.response.status);
    } else if (error.request) {
      // Request send hui, response receive nahi hua.
      console.log("No response received");
    } else {
      // Request configure karte waqt error.
      console.log(error.message);
    }
  }
}
```

---

# 16. HTTP Status Codes

API responses mein status codes important hote hain.

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

Example:

```tsx
try {
  await api.get("/users");
} catch (error) {
  if (axios.isAxiosError(error)) {
    switch (error.response?.status) {
      case 401:
        console.log("Please login");
        break;

      case 403:
        console.log("Access denied");
        break;

      case 404:
        console.log("Resource not found");
        break;

      case 500:
        console.log("Server error");
        break;

      default:
        console.log("Something went wrong");
    }
  }
}
```

---

# 17. Authentication with Axios

Backend authentication mein commonly Bearer Token use hota hai.

Example request:

```http
GET /api/profile
Authorization: Bearer ACCESS_TOKEN
```

Axios:

```tsx
const response = await api.get("/profile", {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

Lekin professional applications mein token ko har request mein manually send karne ke bajaye request interceptor use karna better hai.

### Token Interceptor

```tsx
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("accessToken");

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

### Important

Agar refresh token system implement kar rahe hain to:

1. Access token expire ho sakta hai.
2. Backend 401 response return kar sakta hai.
3. Refresh endpoint se new access token lena hota hai.
4. Original request retry karni hoti hai.
5. Concurrent requests ke liye duplicate refresh requests prevent karni hoti hain.

Refresh-token implementation mein request loops aur concurrent refresh handling ka khaas khayal rakhein.

---

# 18. Request Timeout

Kabhi server response dene mein bohat time leta hai.

Axios mein timeout configure kar sakte hain.

```tsx
const response = await axios.get("/api/users", {
  timeout: 5000,
});
```

Iska matlab request 5 seconds ke timeout ke baad fail ho sakti hai.

Global timeout:

```tsx
const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 10000,
});
```

Production applications mein appropriate timeout set karna important hai.

---

# 19. Request Cancellation

Kabhi API request ko cancel karna hota hai.

Axios modern `AbortController` support karta hai.

```tsx
const controller = new AbortController();

try {
  const response = await api.get("/users", {
    signal: controller.signal,
  });

  console.log(response.data);
} catch (error) {
  if (axios.isCancel(error)) {
    console.log("Request cancelled");
  }
}

// Request cancel
controller.abort();
```

### React useEffect Example

```tsx
import { useEffect, useState } from "react";
import axios from "axios";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await api.get("/users", {
          signal: controller.signal,
        });

        setUsers(response.data);
      } catch (error) {
        if (!axios.isCancel(error)) {
          console.log(error);
        }
      }
    }

    fetchUsers();

    return () => {
      controller.abort();
    };
  }, []);

  return <div>Users: {users.length}</div>;
}
```

Component unmount hone par request cancel ho sakti hai.

---

# 20. File Upload with Axios

Axios se files upload karne ke liye `FormData` use kar sakte hain.

Example:

```tsx
async function uploadFile(file: File) {
  const formData = new FormData();

  formData.append("file", file);

  const response = await api.post(
    "/upload",
    formData
  );

  return response.data;
}
```

### React File Input

```tsx
function FileUpload() {
  const handleUpload = async (
    event: React.ChangeEvent<HTMLInputElement>
  ) => {
    const file = event.target.files?.[0];

    if (!file) return;

    const formData = new FormData();

    formData.append("file", file);

    try {
      const response = await api.post(
        "/upload",
        formData
      );

      console.log(response.data);
    } catch (error) {
      console.log(error);
    }
  };

  return (
    <input
      type="file"
      onChange={handleUpload}
    />
  );
}
```

Browser mein `FormData` ke saath `Content-Type` manually set karne ki zaroorat nahi hoti. Browser boundary automatically set karta hai.

### Multiple Files

```tsx
const formData = new FormData();

files.forEach((file) => {
  formData.append("files", file);
});

await api.post("/upload/multiple", formData);
```

---

# 21. Upload Progress

Axios upload progress track karne ke liye `onUploadProgress` provide karta hai.

```tsx
async function uploadFile(file: File) {
  const formData = new FormData();

  formData.append("file", file);

  await api.post("/upload", formData, {
    onUploadProgress: (progressEvent) => {
      const total = progressEvent.total;

      if (total) {
        const percentage = Math.round(
          (progressEvent.loaded * 100) / total
        );

        console.log(`${percentage}% uploaded`);
      }
    },
  });
}
```

Iski madad se progress bar create kar sakte hain.

---

# 22. Download Files

Axios se files download bhi kar sakte hain.

```tsx
async function downloadFile() {
  const response = await api.get("/reports/file", {
    responseType: "blob",
  });

  const url = window.URL.createObjectURL(response.data);

  const link = document.createElement("a");

  link.href = url;
  link.download = "report.pdf";

  link.click();

  window.URL.revokeObjectURL(url);
}
```

`responseType: "blob"` browser mein binary file response handle karne ke liye useful hai.

---

# 23. Axios with TypeScript

Axios TypeScript ke saath built-in type definitions provide karta hai.

### Define Interface

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}
```

### Typed GET Request

```tsx
const response = await api.get<User[]>("/users");

const users = response.data;
```

Ab TypeScript ko pata hai ke response mein users ki array hogi.

### Typed POST Request

```tsx
interface CreateUserInput {
  name: string;
  email: string;
}

const response = await api.post<User>(
  "/users",
  {
    name: "Hassan",
    email: "hassan@example.com",
  } satisfies CreateUserInput
);
```

### Typed API Function

```tsx
export const getUsers = async (): Promise<User[]> => {
  const response = await api.get<User[]>("/users");

  return response.data;
};
```

### Typed Error Handling

```tsx
interface ApiError {
  message: string;
  errors?: Record<string, string[]>;
}

try {
  await api.get<User[]>("/users");
} catch (error) {
  if (axios.isAxiosError<ApiError>(error)) {
    console.log(error.response?.data.message);
  }
}
```

---

# 24. Axios with React

React applications mein Axios ko separate API service ke taur par organize karna chahiye.

### Project Structure

```text
src/
│
├── services/
│   ├── api.ts
│   ├── authApi.ts
│   ├── userApi.ts
│   └── productApi.ts
│
├── hooks/
│   └── useUsers.ts
│
├── components/
│   └── Users.tsx
│
├── types/
│   └── user.types.ts
│
└── App.tsx
```

### api.ts

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
});
```

### userApi.ts

```tsx
import { api } from "./api";

import type { User } from "../types/user.types";

export const getUsers = async (): Promise<User[]> => {
  const response = await api.get<User[]>("/users");

  return response.data;
};

export const getUserById = async (
  id: number
): Promise<User> => {
  const response = await api.get<User>(`/users/${id}`);

  return response.data;
};
```

### Users.tsx

```tsx
import { useEffect, useState } from "react";

import { getUsers } from "../services/userApi";

import type { User } from "../types/user.types";

function Users() {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    getUsers()
      .then(setUsers)
      .catch(console.error);
  }, []);

  return (
    <div>
      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}

export default Users;
```

---

# 25. Axios with TanStack Query

Axios aur TanStack Query ek saath use karna React applications mein bohat useful hai.

Axios HTTP requests handle karta hai, jabke TanStack Query caching, loading states aur server-state synchronization manage karta hai.

### Architecture

```text
React Component
       |
       v
TanStack Query
       |
       v
Custom Query Hook
       |
       v
Axios API Function
       |
       v
Backend API
```

### Step 1: Install

```bash
npm install axios @tanstack/react-query
```

### Step 2: Axios Instance

`services/api.ts`

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 10000,
});
```

### Step 3: API Function

`services/userApi.ts`

```tsx
import { api } from "./api";

export interface User {
  id: number;
  name: string;
  email: string;
}

export const getUsers = async (): Promise<User[]> => {
  const response = await api.get<User[]>("/users");

  return response.data;
};
```

### Step 4: Custom Query Hook

`hooks/useUsers.ts`

```tsx
import { useQuery } from "@tanstack/react-query";

import { getUsers } from "../services/userApi";

export const useUsers = () => {
  return useQuery({
    queryKey: ["users"],
    queryFn: getUsers,
    staleTime: 1000 * 60 * 5,
  });
};
```

### Step 5: Component

`components/Users.tsx`

```tsx
import { useUsers } from "../hooks/useUsers";

function Users() {
  const {
    data,
    isPending,
    isError,
    error,
  } = useUsers();

  if (isPending) {
    return <p>Loading users...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <div>
      {data.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default Users;
```

Ab Axios aur TanStack Query dono apna apna kaam handle kar rahe hain.

---

# 26. Axios with React Native / Expo

React Native Expo applications mein bhi Axios use kar sakte hain.

Example:

```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 15000,
  headers: {
    Accept: "application/json",
  },
});
```

### API Request

```tsx
const response = await api.get("/products");

console.log(response.data);
```

### Expo SecureStore with Axios

Authentication token ko secure storage mein rakhne ke liye Expo SecureStore use kar sakte hain.

Installation:

```bash
npx expo install expo-secure-store
```

Request interceptor:

```tsx
import axios from "axios";
import * as SecureStore from "expo-secure-store";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 15000,
});

api.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync("accessToken");

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

Ab token automatically requests ke saath attach hoga.

---

# 27. Global Axios Configuration

Aap default Axios configuration bhi define kar sakte hain.

```tsx
import axios from "axios";

axios.defaults.baseURL = "https://api.example.com";

axios.defaults.timeout = 10000;

axios.defaults.headers.common["Accept"] = "application/json";
```

Ab default Axios instance ki requests mein ye settings apply hongi.

Lekin multiple APIs ya different authentication systems hon to separate Axios instances use karna better hai.

---

# 28. Multiple Axios Instances

Suppose application mein do backend APIs hain:

- Main application API.
- Authentication API.

Aap separate instances create kar sakte hain.

### api.ts

```tsx
import axios from "axios";

export const mainApi = axios.create({
  baseURL: "https://api.example.com",
});

export const authApi = axios.create({
  baseURL: "https://auth.example.com",
});
```

Usage:

```tsx
const users = await mainApi.get("/users");

const login = await authApi.post("/login", {
  email: "user@example.com",
  password: "password",
});
```

Is tarah different APIs ke headers, tokens aur interceptors independently manage kar sakte hain.

---

# 29. Axios Best Practices

Professional projects mein ye practices follow karein:

1. Axios instance create karein.
2. Base URL environment variables mein rakhein.
3. Request timeout configure karein.
4. API functions separate files mein rakhein.
5. TypeScript interfaces define karein.
6. Request interceptors mein common headers manage karein.
7. Response interceptors mein centralized error handling karein.
8. Authentication tokens securely store karein.
9. File uploads mein FormData use karein.
10. API errors properly handle karein.
11. Components mein unnecessary duplicate API logic avoid karein.
12. TanStack Query ke saath caching aur server-state management karein.
13. Multiple backend services ke liye separate Axios instances rakhein.
14. Logout par relevant private cached data clear karein.
15. Production mein sensitive information console logs mein expose na karein.

---

# 30. Common Mistakes

### Mistake 1: response.data Access Na Karna

Incorrect:

```tsx
const users = await axios.get("/users");

console.log(users);
```

Correct:

```tsx
const response = await axios.get("/users");

console.log(response.data);
```

### Mistake 2: HTTP Errors Check Na Karna

Fetch API ki tarah Axios mein non-2xx response automatically reject hota hai, lekin custom `validateStatus` configuration is behavior ko change kar sakti hai.

### Mistake 3: Har Request Mein Base URL Repeat Karna

Incorrect:

```tsx
axios.get("https://api.example.com/users");

axios.get("https://api.example.com/products");
```

Correct:

```tsx
const api = axios.create({
  baseURL: "https://api.example.com",
});

api.get("/users");

api.get("/products");
```

### Mistake 4: Request Interceptor Mein Config Return Na Karna

Incorrect:

```tsx
api.interceptors.request.use((config) => {
  config.headers.Authorization = "Bearer token";
});
```

Correct:

```tsx
api.interceptors.request.use((config) => {
  config.headers.Authorization = "Bearer token";

  return config;
});
```

### Mistake 5: FormData Ke Saath Incorrect Content-Type

Browser mein FormData use karte waqt manually multipart Content-Type set karne se boundary-related problems aa sakti hain.

Correct:

```tsx
const formData = new FormData();

formData.append("file", file);

await api.post("/upload", formData);
```

---

# 31. Axios Learning Roadmap

```text
01. Introduction to Axios
        |
02. Installation
        |
03. HTTP Methods
        |
04. GET Requests
        |
05. POST Requests
        |
06. PUT and PATCH
        |
07. DELETE Requests
        |
08. Response Structure
        |
09. Query Parameters
        |
10. Axios Instances
        |
11. Environment Variables
        |
12. Request Interceptors
        |
13. Response Interceptors
        |
14. Error Handling
        |
15. Authentication
        |
16. Timeout Configuration
        |
17. Request Cancellation
        |
18. File Upload
        |
19. File Download
        |
20. Upload Progress
        |
21. TypeScript
        |
22. React Integration
        |
23. TanStack Query Integration
        |
24. React Native / Expo
        |
25. Advanced API Architecture
```

---

# 32. Practice Projects

### Beginner Projects

1. Users Fetching Application.
2. Products Listing Application.
3. Weather API Application.
4. Search Users Application.

### Intermediate Projects

1. User CRUD Application.
2. Blog API Integration.
3. File Upload System.
4. Authentication System.
5. Product Search and Pagination.

### Advanced Projects

1. Complete Admin Dashboard.
2. JWT Authentication with Refresh Tokens.
3. E-commerce API Integration.
4. Centralized API Error Handling.
5. React Native Application with Secure Authentication.

---

# 33. Official Documentation

Axios ki official documentation se additional concepts aur latest APIs learn karein:

- [Axios Official Documentation](https://axios-http.com/)
- [Getting Started](https://axios-http.com/docs/intro)
- [Request Configuration](https://axios-http.com/docs/req_config)
- [Response Schema](https://axios-http.com/docs/res_schema)
- [Error Handling](https://axios-http.com/docs/handling_errors)
- [Interceptors](https://axios-http.com/docs/interceptors)
- [Cancellation](https://axios-http.com/docs/cancellation)
- [TypeScript Support](https://axios-http.com/docs/typescript)

---

## Final Goal

Axios seekhne ke baad aap React, Next.js, Node.js aur React Native applications mein professional API integration implement kar sakenge.

Sabse important concepts hain: **Axios Instance, HTTP Methods, Interceptors, Authentication, Error Handling, File Upload aur TanStack Query Integration.**