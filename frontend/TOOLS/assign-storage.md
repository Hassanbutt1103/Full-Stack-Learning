# AsyncStorage – Complete Guide

## 1. AsyncStorage Kya Hai?

`AsyncStorage` React Native ki ek local storage library hai jo mobile application ke device par data permanently store karti hai.

Iska use tab hota hai jab hum chahte hain ke:

- App close hone ke baad bhi data save rahe.
- App dobara open karne par purana data available ho.
- User ka login status remember rahe.
- User ki preferences save rahen.
- Cart ya recently viewed products ka data locally save ho.

**Example:**

Agar user kisi app mein login karta hai aur app close kar deta hai, to dobara open karne par app check kar sakti hai ke user pehle se logged in hai ya nahi.

Is tarah ke simple persistent data ke liye AsyncStorage use hota hai.

## 2. AsyncStorage Kaise Work Karta Hai?

AsyncStorage ek key-value storage system hai.

Is mein data `key` aur `value` ki form mein save hota hai.

Example:

```text
Key                  Value
--------------------------------
username             Hassan
theme                dark
language             english
isLoggedIn           true
```

Har value string ki form mein store hoti hai.

Agar humein object ya array store karna ho to `JSON.stringify()` aur `JSON.parse()` use karte hain.

## 3. AsyncStorage Install Karna

### React Native CLI

```bash
npm install @react-native-async-storage/async-storage
```

### Expo

```bash
npx expo install @react-native-async-storage/async-storage
```

Expo project mein package install karne ke baad agar native development build use kar rahe hain to zaroorat ke mutabiq development build dobara banana hota hai.

Official documentation:

https://react-native-async-storage.github.io/async-storage/

## 4. AsyncStorage Import Karna

Current v3 API mein `createAsyncStorage()` se storage instance create kar sakte hain:

```tsx
import { createAsyncStorage } from "@react-native-async-storage/async-storage";

const storage = createAsyncStorage("my-app");
```

Yahan `my-app` storage instance ka naam hai.

Legacy v2-compatible API bhi available hai:

```tsx
import AsyncStorage from "@react-native-async-storage/async-storage";
```

Agar aap existing project ya tutorials mein default import dekhte hain to ye backward-compatible API hai.

## 5. setItem() – Data Save Karna

`setItem()` kisi key ke against value save karta hai.

Syntax:

```tsx
await storage.setItem("key", "value");
```

Example:

```tsx
import { createAsyncStorage } from "@react-native-async-storage/async-storage";

const storage = createAsyncStorage("my-app");

const saveUsername = async () => {
  try {
    await storage.setItem("username", "Hassan");

    console.log("Username saved successfully");
  } catch (error) {
    console.log("Error saving username:", error);
  }
};
```

Agar same key pehle se exist karti hai to uski value overwrite ho jati hai.

## 6. getItem() – Data Read Karna

`getItem()` storage se saved data retrieve karta hai.

Syntax:

```tsx
const value = await storage.getItem("key");
```

Example:

```tsx
const getUsername = async () => {
  try {
    const username = await storage.getItem("username");

    console.log(username);
  } catch (error) {
    console.log("Error reading username:", error);
  }
};
```

Agar key exist nahi karti to `null` return hota hai.

```tsx
const username = await storage.getItem("username");

if (username !== null) {
  console.log("Username:", username);
} else {
  console.log("Username not found");
}
```

## 7. removeItem() – Data Delete Karna

Kisi specific key ka data delete karne ke liye `removeItem()` use hota hai.

```tsx
const removeUsername = async () => {
  try {
    await storage.removeItem("username");

    console.log("Username removed");
  } catch (error) {
    console.log(error);
  }
};
```

Agar key exist nahi karti to bhi operation safely complete ho sakta hai.

## 8. clear() – Storage Clear Karna

`clear()` current storage instance ka tamam data delete karta hai.

```tsx
await storage.clear();
```

**Important:** Agar app mein multiple storage libraries ya shared storage use ho rahi hain to global clear operation se doosre components ka data bhi affect ho sakta hai. Sirf apni required keys delete karna zyada safe hai.

## 9. JSON.stringify() – Object Save Karna

AsyncStorage directly JavaScript objects store nahi karta.

Is liye object ko string mein convert karna hota hai.

Example:

```tsx
const user = {
  id: 1,
  name: "Hassan",
  email: "hassan@example.com",
  role: "developer",
};

const saveUser = async () => {
  try {
    await storage.setItem("user", JSON.stringify(user));

    console.log("User saved");
  } catch (error) {
    console.log(error);
  }
};
```

Yahan:

```tsx
JSON.stringify(user)
```

Object ko JSON string mein convert karta hai.

## 10. JSON.parse() – Object Read Karna

Jab storage se object read karte hain to wo string hota hai.

Usay dobara JavaScript object mein convert karne ke liye `JSON.parse()` use karte hain.

```tsx
const getUser = async () => {
  try {
    const userData = await storage.getItem("user");

    if (userData !== null) {
      const user = JSON.parse(userData);

      console.log(user.name);
      console.log(user.email);
    }
  } catch (error) {
    console.log(error);
  }
};
```

## 11. Reusable Storage Utility Banana

Har component mein AsyncStorage ka code repeat karne ke bajaye reusable utility bana sakte hain.

### Project Structure

```text
src/
│
├── storage/
│   └── storage.ts
│
├── components/
│
├── screens/
│
└── App.tsx
```

### storage.ts

```tsx
import { createAsyncStorage } from "@react-native-async-storage/async-storage";

const storage = createAsyncStorage("my-app");

export const setData = async (
  key: string,
  value: unknown
): Promise<void> => {
  try {
    await storage.setItem(key, JSON.stringify(value));
  } catch (error) {
    console.error("Storage Save Error:", error);
    throw error;
  }
};

export const getData = async <T,>(key: string): Promise<T | null> => {
  try {
    const value = await storage.getItem(key);

    if (value === null) {
      return null;
    }

    return JSON.parse(value) as T;
  } catch (error) {
    console.error("Storage Read Error:", error);
    throw error;
  }
};

export const removeData = async (key: string): Promise<void> => {
  try {
    await storage.removeItem(key);
  } catch (error) {
    console.error("Storage Delete Error:", error);
    throw error;
  }
};

export const clearStorage = async (): Promise<void> => {
  try {
    await storage.clear();
  } catch (error) {
    console.error("Storage Clear Error:", error);
    throw error;
  }
};
```

Ab kisi bhi component mein reusable functions use kar sakte hain.

```tsx
import { setData, getData, removeData } from "../storage/storage";

interface User {
  id: number;
  name: string;
  email: string;
}

const user: User = {
  id: 1,
  name: "Hassan",
  email: "hassan@example.com",
};

// Save
await setData("user", user);

// Read
const savedUser = await getData<User>("user");

// Delete
await removeData("user");
```

## 12. AsyncStorage With useState

React Native mein AsyncStorage ko `useState` ke saath use kar sakte hain.

Example:

```tsx
import React, { useEffect, useState } from "react";
import { View, Text, Button } from "react-native";
import { createAsyncStorage } from "@react-native-async-storage/async-storage";

const storage = createAsyncStorage("my-app");

export default function App() {
  const [username, setUsername] = useState("");

  const saveUsername = async () => {
    await storage.setItem("username", "Hassan");

    setUsername("Hassan");
  };

  const loadUsername = async () => {
    const value = await storage.getItem("username");

    if (value !== null) {
      setUsername(value);
    }
  };

  useEffect(() => {
    loadUsername();
  }, []);

  return (
    <View style={{ padding: 30 }}>
      <Text>Username: {username}</Text>

      <Button title="Save Username" onPress={saveUsername} />
    </View>
  );
}
```

**Explanation:**

1. `useState` username ko manage karta hai.
2. `saveUsername()` username ko storage mein save karta hai.
3. `loadUsername()` saved username read karta hai.
4. `useEffect()` component load hone par data retrieve karta hai.

## 13. Login System With AsyncStorage

AsyncStorage ka common use login state remember karna hai.

Example:

```tsx
const saveLoginStatus = async () => {
  await storage.setItem("isLoggedIn", "true");
};

const checkLoginStatus = async () => {
  const status = await storage.getItem("isLoggedIn");

  if (status === "true") {
    console.log("User already logged in");
  } else {
    console.log("User needs to login");
  }
};

const logout = async () => {
  await storage.removeItem("isLoggedIn");

  console.log("User logged out");
};
```

Aap user ki non-sensitive information bhi store kar sakte hain:

```tsx
const user = {
  id: 1,
  name: "Hassan",
  email: "hassan@example.com",
};

await storage.setItem("user", JSON.stringify(user));
```

**Security Note:** AsyncStorage encrypted storage nahi hai. Passwords, access tokens aur sensitive credentials ko plain AsyncStorage mein store nahi karna chahiye. Sensitive values ke liye Keychain/Keystore-based secure storage, jaise Expo SecureStore, consider karein.

Expo SecureStore:

https://docs.expo.dev/versions/latest/sdk/securestore/

## 14. AsyncStorage With Multiple Keys

Agar multiple values save karni hon to current v3 API mein `setMany()` use kar sakte hain.

```tsx
await storage.setMany({
  username: "Hassan",
  email: "hassan@example.com",
  theme: "dark",
});
```

Multiple values read karna:

```tsx
const data = await storage.getMany([
  "username",
  "email",
  "theme",
]);

console.log(data);
```

Result:

```tsx
{
  username: "Hassan",
  email: "hassan@example.com",
  theme: "dark"
}
```

Multiple keys delete karna:

```tsx
await storage.removeMany([
  "username",
  "email",
]);
```

## 15. getAllKeys() – All Keys Retrieve Karna

Storage mein available keys ki list hasil karne ke liye:

```tsx
const keys = await storage.getAllKeys();

console.log(keys);
```

Example output:

```tsx
[
  "username",
  "email",
  "theme",
  "isLoggedIn"
]
```

## 16. AsyncStorage With Dark Mode

User ki theme preference save kar sakte hain.

```tsx
const saveTheme = async (theme: string) => {
  await storage.setItem("theme", theme);
};

const getTheme = async () => {
  const theme = await storage.getItem("theme");

  return theme ?? "light";
};
```

Use:

```tsx
await saveTheme("dark");
```

App dobara open hone par:

```tsx
const theme = await getTheme();

console.log(theme);
```

## 17. AsyncStorage With Shopping Cart

Shopping cart ka data bhi locally save kiya ja sakta hai.

```tsx
interface CartItem {
  id: number;
  name: string;
  price: number;
  quantity: number;
}

const cart: CartItem[] = [
  {
    id: 1,
    name: "Laptop",
    price: 1000,
    quantity: 1,
  },
  {
    id: 2,
    name: "Mouse",
    price: 20,
    quantity: 2,
  },
];
```

Save cart:

```tsx
await storage.setItem("cart", JSON.stringify(cart));
```

Read cart:

```tsx
const cartData = await storage.getItem("cart");

const savedCart: CartItem[] = cartData
  ? JSON.parse(cartData)
  : [];

console.log(savedCart);
```

## 18. AsyncStorage With Expo

Expo project mein AsyncStorage install karein:

```bash
npx expo install @react-native-async-storage/async-storage
```

Component mein use karein:

```tsx
import AsyncStorage from "@react-native-async-storage/async-storage";

const saveData = async () => {
  await AsyncStorage.setItem("name", "Hassan");
};

const readData = async () => {
  const value = await AsyncStorage.getItem("name");

  console.log(value);
};
```

Yahan default import backward-compatible API use kar raha hai. Naye v3 code mein `createAsyncStorage()` preferred hai.

## 19. AsyncStorage vs LocalStorage

| Feature | AsyncStorage | LocalStorage |
|---|---|---|
| Platform | React Native | Web Browser |
| Storage | Mobile device | Browser |
| API | Promise-based | Synchronous |
| Data format | Strings | Strings |
| Persistence | Persistent | Persistent |
| Async | Yes | No |

AsyncStorage React Native applications ke liye hai, jabke LocalStorage web applications ke liye use hota hai.

## 20. AsyncStorage vs SecureStore

| Feature | AsyncStorage | SecureStore |
|---|---|---|
| Purpose | General local data | Sensitive data |
| Encryption | No | Secure platform storage |
| Performance | General storage | Secure storage |
| Best for | Theme, preferences, cart | Tokens, credentials |
| React Native | Yes | Yes |

Sensitive information ke liye SecureStore ya kisi suitable secure-storage solution ko prefer karein.

## 21. AsyncStorage vs SQLite

| Feature | AsyncStorage | SQLite |
|---|---|---|
| Storage type | Key-value | Relational database |
| Data | Strings | Tables and records |
| Queries | Basic key lookup | SQL queries |
| Relations | No | Yes |
| Best for | Small local data | Structured large datasets |

Agar application mein inventory, transactions, offline records aur relational data manage karna ho to SQLite better option ho sakta hai.

## 22. Common Mistakes

### Mistake 1: Object Directly Save Karna

Incorrect:

```tsx
await storage.setItem("user", user);
```

Correct:

```tsx
await storage.setItem("user", JSON.stringify(user));
```

### Mistake 2: JSON.parse() Use Na Karna

Incorrect:

```tsx
const user = await storage.getItem("user");

console.log(user.name);
```

Correct:

```tsx
const data = await storage.getItem("user");

const user = data ? JSON.parse(data) : null;

console.log(user?.name);
```

### Mistake 3: await Use Na Karna

Incorrect:

```tsx
const user = storage.getItem("user");
```

Correct:

```tsx
const user = await storage.getItem("user");
```

### Mistake 4: Error Handling Ignore Karna

Recommended:

```tsx
try {
  await storage.setItem("name", "Hassan");
} catch (error) {
  console.error("Something went wrong:", error);
}
```

### Mistake 5: Sensitive Data Store Karna

Passwords aur sensitive credentials ko normal AsyncStorage mein save na karein.

## 23. Best Practices

1. Storage keys ke meaningful names rakhein.
2. Reusable storage utility create karein.
3. `try/catch` ke through errors handle karein.
4. Objects aur arrays ke liye JSON serialization use karein.
5. Sensitive data ke liye secure storage use karein.
6. Unnecessary large data store na karein.
7. Storage clear karte waqt doosri libraries ka data affect hone se bachain.
8. TypeScript interfaces define karein.
9. Invalid JSON ko safely handle karein.
10. API response aur local cache ko manage karne ke liye proper strategy banayein.

## 24. Recommended Project Structure

```text
src/
│
├── components/
│
├── screens/
│
├── hooks/
│
├── services/
│
├── storage/
│   ├── storage.ts
│   ├── authStorage.ts
│   └── userStorage.ts
│
├── types/
│   └── user.ts
│
├── navigation/
│
└── App.tsx
```

## 25. Practice Projects

AsyncStorage seekhne ke liye ye projects banayein:

**Beginner:**
- Username Save App
- Theme Switcher
- Language Preference App

**Intermediate:**
- Login State Persistence
- Shopping Cart
- Notes App
- Recently Viewed Products

**Advanced:**
- Offline-first React Native App
- Persistent Redux Store
- TanStack Query Cache Persistence
- Local Data Synchronization

## 26. Learning Roadmap

```text
AsyncStorage
    |
    ├── Installation
    |
    ├── setItem()
    |
    ├── getItem()
    |
    ├── removeItem()
    |
    ├── clear()
    |
    ├── JSON.stringify()
    |
    ├── JSON.parse()
    |
    ├── Reusable Storage Utility
    |
    ├── TypeScript Integration
    |
    ├── Login Persistence
    |
    ├── Cart Persistence
    |
    └── SecureStore Integration
```

## 27. Official Documentation

- AsyncStorage: https://react-native-async-storage.github.io/async-storage/
- GitHub: https://github.com/react-native-async-storage/async-storage
- Expo SecureStore: https://docs.expo.dev/versions/latest/sdk/securestore/
- React Native: https://reactnative.dev/

---

**Conclusion:**

AsyncStorage React Native mein local persistent key-value data store karne ke liye useful library hai. Is se app restart hone ke baad bhi saved data available rehta hai. Lekin sensitive information ke liye encrypted secure storage use karna chahiye.