# Expo SecureStore – Complete Guide

## 1. Expo SecureStore Kya Hai?

`Expo SecureStore` React Native aur Expo applications ki ek secure local storage library hai.

Iska use sensitive information ko device par securely store karne ke liye hota hai.

For example:

- Access Tokens
- Refresh Tokens
- Authentication Credentials
- API Keys
- Encryption Keys
- Sensitive User Information

Normally React Native mein `AsyncStorage` use hota hai, lekin AsyncStorage encrypted storage provide nahi karta.

Expo SecureStore Android ke encrypted SharedPreferences aur iOS ke Keychain-based storage mechanisms use karta hai.

### Simple Example

Jab user login karta hai:

1. Backend user credentials verify karta hai.
2. Backend access token return karta hai.
3. Mobile application token receive karti hai.
4. SecureStore token ko securely device par save karta hai.
5. Next time app open hone par token retrieve kiya ja sakta hai.

---

## 2. SecureStore Kaise Work Karta Hai?

SecureStore key-value storage system hai.

Example:

```text
Key                    Value
----------------------------------------
accessToken            eyJhbGciOiJIUzI1Ni...
refreshToken           eyJhbGciOiJIUzI1Ni...
apiKey                 xxxxxxxxxxxxxxxxx
```

Data encrypted platform storage mechanisms ke through protect hota hai.

**Important:** SecureStore encrypted storage provide karta hai, lekin iska matlab ye nahi ke application ka tamam data automatically secure ho jata hai.

---

## 3. AsyncStorage vs SecureStore

| Feature | AsyncStorage | SecureStore |
|---|---|---|
| Storage Type | Key-value | Secure Key-value |
| Encryption | No | Yes |
| Access Tokens | Not recommended | Suitable |
| User Preferences | Yes | Yes |
| Large Data | Not suitable for large datasets | Not suitable |
| Sensitive Data | No | Yes |
| React Native | Yes | Yes |
| Expo Support | Yes | Yes |

### Kab Kya Use Karna Hai?

**AsyncStorage:**
- Dark mode
- Language preference
- Shopping cart
- Recently viewed products
- Non-sensitive settings

**SecureStore:**
- Access token
- Refresh token
- Authentication secrets
- Encryption keys

---

## 4. SecureStore Install Karna

Expo project mein terminal open karein:

```bash
npx expo install expo-secure-store
```

Ye command Expo SDK ke compatible package version ko install karti hai.

Official documentation:

https://docs.expo.dev/versions/latest/sdk/securestore/

---

## 5. SecureStore Import Karna

```tsx
import * as SecureStore from "expo-secure-store";
```

Yahan hum namespace import use kar rahe hain.

Iske through SecureStore ke tamam methods access kar sakte hain.

---

## 6. setItemAsync() – Data Save Karna

`setItemAsync()` kisi key ke against sensitive string value save karta hai.

Syntax:

```tsx
await SecureStore.setItemAsync("key", "value");
```

Example:

```tsx
import * as SecureStore from "expo-secure-store";

const saveToken = async () => {
  try {
    await SecureStore.setItemAsync(
      "accessToken",
      "my-secret-access-token"
    );

    console.log("Token saved successfully");
  } catch (error) {
    console.log("Error saving token:", error);
  }
};
```

Yahan:

- `accessToken` storage key hai.
- `my-secret-access-token` actual value hai.
- `await` operation complete hone ka wait karta hai.

---

## 7. getItemAsync() – Data Retrieve Karna

`getItemAsync()` previously saved value retrieve karta hai.

Syntax:

```tsx
const value = await SecureStore.getItemAsync("key");
```

Example:

```tsx
const getToken = async () => {
  try {
    const token = await SecureStore.getItemAsync("accessToken");

    if (token !== null) {
      console.log("Token:", token);
    } else {
      console.log("Token not found");
    }
  } catch (error) {
    console.log("Error reading token:", error);
  }
};
```

Return type:

```tsx
Promise<string | null>
```

Agar key exist nahi karti ya key invalidate ho chuki ho to `null` mil sakta hai.

---

## 8. deleteItemAsync() – Data Delete Karna

Kisi specific key ka data delete karne ke liye:

```tsx
await SecureStore.deleteItemAsync("accessToken");
```

Example:

```tsx
const deleteToken = async () => {
  try {
    await SecureStore.deleteItemAsync("accessToken");

    console.log("Token deleted");
  } catch (error) {
    console.log("Delete error:", error);
  }
};
```

SecureStore mein AsyncStorage ki tarah general-purpose `clear()` method nahi hai.

Isliye apni required keys individually delete karein.

---

## 9. Object Save Karna

SecureStore string values store karta hai.

Agar object save karna ho to `JSON.stringify()` use karein.

Example:

```tsx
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

const saveUser = async () => {
  try {
    await SecureStore.setItemAsync(
      "user",
      JSON.stringify(user)
    );

    console.log("User saved");
  } catch (error) {
    console.log(error);
  }
};
```

### Object Retrieve Karna

```tsx
const getUser = async () => {
  try {
    const userData = await SecureStore.getItemAsync("user");

    if (userData) {
      const user: User = JSON.parse(userData);

      console.log(user.name);
      console.log(user.email);
    }
  } catch (error) {
    console.log("Error:", error);
  }
};
```

---

## 10. Reusable SecureStore Utility Banana

Professional projects mein har component ke andar SecureStore methods repeat nahi karne chahiye.

Reusable utility create karein.

### Project Structure

```text
src/
│
├── storage/
│   └── secureStorage.ts
│
├── services/
│
├── hooks/
│
├── screens/
│
├── components/
│
└── App.tsx
```

### secureStorage.ts

```tsx
import * as SecureStore from "expo-secure-store";

export const saveSecureData = async (
  key: string,
  value: string
): Promise<void> => {
  try {
    await SecureStore.setItemAsync(key, value);
  } catch (error) {
    console.error("Secure Storage Save Error:", error);
    throw error;
  }
};

export const getSecureData = async (
  key: string
): Promise<string | null> => {
  try {
    return await SecureStore.getItemAsync(key);
  } catch (error) {
    console.error("Secure Storage Read Error:", error);
    throw error;
  }
};

export const deleteSecureData = async (
  key: string
): Promise<void> => {
  try {
    await SecureStore.deleteItemAsync(key);
  } catch (error) {
    console.error("Secure Storage Delete Error:", error);
    throw error;
  }
};
```

### Usage

```tsx
import {
  saveSecureData,
  getSecureData,
  deleteSecureData,
} from "../storage/secureStorage";

// Save
await saveSecureData("accessToken", "secret-token");

// Read
const token = await getSecureData("accessToken");

// Delete
await deleteSecureData("accessToken");
```

---

## 11. JWT Authentication With SecureStore

Real-world mobile applications mein SecureStore ka sabse common use authentication tokens save karna hai.

### Authentication Flow

```text
User
 |
 | Login Credentials
 |
 v
React Native App
 |
 | POST /api/auth/login
 |
 v
Backend API
 |
 | Verify Credentials
 |
 v
Database
 |
 | User Verified
 |
 v
Backend
 |
 | Access Token + Refresh Token
 |
 v
React Native App
 |
 | Save Tokens
 |
 v
Expo SecureStore
```

### Example Login API

```tsx
import * as SecureStore from "expo-secure-store";
import axios from "axios";

const API_URL = "https://api.example.com";

interface LoginResponse {
  accessToken: string;
  refreshToken: string;
}

export const login = async (
  email: string,
  password: string
) => {
  try {
    const response = await axios.post<LoginResponse>(
      `${API_URL}/api/auth/login`,
      {
        email,
        password,
      }
    );

    const { accessToken, refreshToken } = response.data;

    await SecureStore.setItemAsync(
      "accessToken",
      accessToken
    );

    await SecureStore.setItemAsync(
      "refreshToken",
      refreshToken
    );

    return response.data;
  } catch (error) {
    console.log("Login Error:", error);
    throw error;
  }
};
```

Ab tokens device ke secure storage mein save ho jayenge.

**Note:** Example mein API URL aur response structure placeholder hain. Apne backend ke mutabiq replace karein.

---

## 12. Logout System

Logout ke waqt saved authentication tokens delete karne chahiye.

```tsx
import * as SecureStore from "expo-secure-store";

export const logout = async () => {
  try {
    await SecureStore.deleteItemAsync("accessToken");

    await SecureStore.deleteItemAsync("refreshToken");

    console.log("User logged out successfully");
  } catch (error) {
    console.log("Logout Error:", error);
    throw error;
  }
};
```

Agar backend refresh token revoke endpoint provide karta hai to logout ke waqt server-side revocation bhi implement karein.

---

## 13. App Restart Hone Par Login Check Karna

Jab user application dobara open karta hai to saved token check kar sakte hain.

```tsx
import * as SecureStore from "expo-secure-store";

const checkAuthentication = async () => {
  try {
    const token = await SecureStore.getItemAsync("accessToken");

    if (token) {
      console.log("Token exists");
      return true;
    }

    console.log("User needs login");
    return false;
  } catch (error) {
    console.log(error);
    return false;
  }
};
```

**Important:** Sirf token exist karna ye prove nahi karta ke token valid ya unexpired hai. Backend se token verify karna zaroori hai.

---

## 14. SecureStore With useEffect

Application start hone par authentication check karne ka example:

```tsx
import React, { useEffect, useState } from "react";
import { View, Text, ActivityIndicator } from "react-native";
import * as SecureStore from "expo-secure-store";

export default function App() {
  const [loading, setLoading] = useState(true);
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  useEffect(() => {
    const checkLogin = async () => {
      try {
        const token = await SecureStore.getItemAsync("accessToken");

        setIsLoggedIn(token !== null);
      } catch (error) {
        console.log(error);
      } finally {
        setLoading(false);
      }
    };

    checkLogin();
  }, []);

  if (loading) {
    return <ActivityIndicator />;
  }

  return (
    <View>
      <Text>
        {isLoggedIn ? "Welcome Back!" : "Please Login"}
      </Text>
    </View>
  );
}
```

Production application mein token validate karne ke baad hi authenticated navigation allow karni chahiye.

---

## 15. requireAuthentication – Biometric Authentication

SecureStore mein `requireAuthentication` option bhi available hai.

Iska use karne se stored value access karne ke liye device authentication required ho sakti hai.

For example:

- Fingerprint
- Face ID
- Device authentication

Example:

```tsx
import * as SecureStore from "expo-secure-store";

const saveSecret = async () => {
  try {
    await SecureStore.setItemAsync(
      "privateData",
      "my-secret-information",
      {
        requireAuthentication: true,
        authenticationPrompt: "Authenticate to access your data",
      }
    );

    console.log("Secret saved");
  } catch (error) {
    console.log("Authentication or save failed:", error);
  }
};
```

### Retrieve Protected Data

```tsx
const getSecret = async () => {
  try {
    const value = await SecureStore.getItemAsync(
      "privateData",
      {
        requireAuthentication: true,
        authenticationPrompt: "Authenticate to continue",
      }
    );

    console.log(value);
  } catch (error) {
    console.log("Authentication failed:", error);
  }
};
```

**Important:**

- `requireAuthentication` platform ke mutabiq different behavior rakh sakta hai.
- iOS par biometric enrollment change hone se protected key invalidate ho sakti hai.
- Android aur iOS par authentication behavior exactly same nahi hai.
- Biometric authentication real device par test karein.
- Expo Go mein biometric configuration ki limitations ho sakti hain.

---

## 16. isAvailableAsync() – SecureStore Availability

Check kar sakte hain ke device par SecureStore available hai ya nahi.

```tsx
const checkSecureStore = async () => {
  const available = await SecureStore.isAvailableAsync();

  console.log(available);
};
```

Return:

```tsx
true
```

Ya:

```tsx
false
```

Ye API availability check karta hai, tamam authentication permissions ya biometric configuration nahi.

---

## 17. canUseBiometricAuthentication()

Biometric authentication support check karne ke liye:

```tsx
const checkBiometrics = async () => {
  const supported =
    await SecureStore.canUseBiometricAuthentication();

  console.log(supported);
};
```

Agar device par supported biometric authentication available ho to `true` return hota hai.

Warna `false`.

---

## 18. SecureStore Options

SecureStore mein different configuration options available hain.

| Option | Purpose |
|---|---|
| requireAuthentication | Access ke waqt device authentication |
| authenticationPrompt | Authentication prompt ka message |
| keychainService | Storage service identifier |
| keychainAccessible | iOS Keychain accessibility |
| accessGroup | iOS Keychain sharing |
| requireConfirmation | Android authentication confirmation hint |

Example:

```tsx
await SecureStore.setItemAsync(
  "secret",
  "my-private-value",
  {
    requireAuthentication: true,
    authenticationPrompt: "Verify your identity",
  }
);
```

Har option har platform par available nahi hota.

---

## 19. Keychain Accessibility

iOS par `keychainAccessible` option control karta hai ke stored data kis condition mein accessible ho.

Common options:

```tsx
SecureStore.WHEN_UNLOCKED
```

Data device unlock hone par accessible hota hai.

```tsx
SecureStore.AFTER_FIRST_UNLOCK
```

Device restart ke baad pehli unlock ke baad data accessible hota hai.

```tsx
SecureStore.WHEN_UNLOCKED_THIS_DEVICE_ONLY
```

Data unlock hone par accessible hota hai aur doosre device par migration ke liye intended nahi hota.

Example:

```tsx
await SecureStore.setItemAsync(
  "accessToken",
  "secret-token",
  {
    keychainAccessible:
      SecureStore.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
  }
);
```

Ye option iOS-specific hai.

---

## 20. SecureStore With Axios

Axios interceptor ke through har API request mein access token automatically attach kar sakte hain.

### api.ts

```tsx
import axios from "axios";
import * as SecureStore from "expo-secure-store";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 10000,
});

api.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync("accessToken");

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

Ab API request:

```tsx
const getProfile = async () => {
  const response = await api.get("/api/profile");

  return response.data;
};
```

Axios interceptor automatically Authorization header attach karega.

---

## 21. SecureStore With Refresh Token

JWT authentication mein access token expire ho sakta hai.

Isliye refresh token use kiya jata hai.

```text
API Request
    |
    v
Access Token
    |
    v
Backend
    |
    v
Token Expired?
    |
   Yes
    |
    v
Refresh Token
    |
    v
Backend Refresh API
    |
    v
New Access Token
    |
    v
SecureStore Update
    |
    v
Retry Original Request
```

Example:

```tsx
const refreshAccessToken = async () => {
  const refreshToken =
    await SecureStore.getItemAsync("refreshToken");

  if (!refreshToken) {
    throw new Error("Refresh token not found");
  }

  const response = await axios.post(
    "https://api.example.com/api/auth/refresh",
    {
      refreshToken,
    }
  );

  const newAccessToken = response.data.accessToken;

  await SecureStore.setItemAsync(
    "accessToken",
    newAccessToken
  );

  return newAccessToken;
};
```

Production implementation mein refresh-token rotation, concurrent requests, retry limits aur refresh failure par logout handling bhi implement karein.

---

## 22. SecureStore Limitations

SecureStore har tarah ka data store karne ke liye nahi bana.

Important limitations:

1. Large files store karne ke liye suitable nahi.
2. Database replacement nahi hai.
3. Android par large values ke liye storage limitations ho sakti hain.
4. iOS Keychain data app uninstall ke baad bhi kabhi preserve kar sakta hai.
5. Android par app uninstall hone par stored data remove ho jata hai.
6. Biometric-protected keys invalidate ho sakti hain.
7. Backup aur restore behavior platform ke mutabiq different hota hai.

Isliye important authentication flows ko sirf local storage par depend nahi karna chahiye.

---

## 23. Best Practices

1. Access aur refresh tokens SecureStore mein save karein.
2. Passwords ko unnecessarily locally store na karein.
3. Sensitive data AsyncStorage mein save na karein.
4. Reusable storage utility create karein.
5. Har operation mein error handling karein.
6. Token expiry backend se verify karein.
7. Logout par tokens delete karein.
8. Refresh token rotation implement karein.
9. Biometric authentication ko carefully configure karein.
10. Production build mein security behavior test karein.

---

## 24. Recommended Project Structure

```text
src/
│
├── api/
│   └── api.ts
│
├── storage/
│   ├── secureStorage.ts
│   └── authStorage.ts
│
├── services/
│   └── authService.ts
│
├── hooks/
│   └── useAuth.ts
│
├── context/
│   └── AuthContext.tsx
│
├── screens/
│   ├── LoginScreen.tsx
│   └── HomeScreen.tsx
│
├── navigation/
│   └── AppNavigator.tsx
│
└── App.tsx
```

---

## 25. AsyncStorage + SecureStore Together

Professional React Native application mein dono libraries ek saath use ho sakti hain.

Example:

```text
Application
    |
    ├── AsyncStorage
    |      |
    |      ├── Theme
    |      ├── Language
    |      ├── Cart
    |      └── Preferences
    |
    └── SecureStore
           |
           ├── Access Token
           ├── Refresh Token
           └── Encryption Keys
```

Dono ka purpose different hai.

AsyncStorage general local data ke liye aur SecureStore sensitive information ke liye use karein.

---

## 26. Practice Projects

### Beginner

- Secure Token Storage
- Save and Read Secret
- Secure Login State

### Intermediate

- JWT Authentication App
- Logout System
- Axios Authentication Interceptor
- Refresh Token System

### Advanced

- Biometric Authentication App
- Secure Authentication Architecture
- Token Rotation System
- React Native Authentication with Backend

---

## 27. Learning Roadmap

```text
Expo SecureStore
    |
    ├── Installation
    |
    ├── setItemAsync()
    |
    ├── getItemAsync()
    |
    ├── deleteItemAsync()
    |
    ├── JSON.stringify()
    |
    ├── JSON.parse()
    |
    ├── Reusable Storage Utility
    |
    ├── JWT Authentication
    |
    ├── Axios Interceptors
    |
    ├── Refresh Tokens
    |
    ├── Biometric Authentication
    |
    └── Production Security
```

---

## 28. Official Documentation

- Expo SecureStore: https://docs.expo.dev/versions/latest/sdk/securestore/
- Expo Data Storage Guide: https://docs.expo.dev/develop/user-interface/store-data/
- Expo GitHub: https://github.com/expo/expo
- React Native: https://reactnative.dev/

---

## Conclusion

Expo SecureStore React Native applications mein sensitive information securely store karne ke liye useful library hai.

Iska sabse important use JWT access tokens, refresh tokens aur authentication-related secrets ko device par store karna hai.

**Remember:**

- AsyncStorage = General Local Storage
- SecureStore = Encrypted Local Storage
- SQLite = Structured Local Database
- Backend Database = Central Application Data