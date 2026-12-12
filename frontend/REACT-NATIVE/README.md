# React Native Expo — Complete Learning Guide

React Native aur Expo ek powerful mobile development ecosystem hai jiske zariye hum JavaScript ya TypeScript use karke Android aur iOS applications develop kar sakte hain.

Is repository ka purpose React Native Expo ko beginner se advanced level tak seekhna hai. Har topic ko practical examples, code snippets aur real-world use cases ke sath explain kiya jayega.

---

# Table of Contents

1. [Introduction to React Native](#1-introduction-to-react-native)
2. [What is Expo?](#2-what-is-expo)
3. [React Native vs Expo](#3-react-native-vs-expo)
4. [Development Environment Setup](#4-development-environment-setup)
5. [Create Your First Expo Project](#5-create-your-first-expo-project)
6. [Expo Project Structure](#6-expo-project-structure)
7. [Core Components](#7-core-components)
8. [JSX and TSX](#8-jsx-and-tsx)
9. [Props and State](#9-props-and-state)
10. [React Hooks](#10-react-hooks)
11. [Styling and Flexbox](#11-styling-and-flexbox)
12. [Layouts and Responsive Design](#12-layouts-and-responsive-design)
13. [Navigation with Expo Router](#13-navigation-with-expo-router)
14. [Forms and User Input](#14-forms-and-user-input)
15. [Lists and ScrollView](#15-lists-and-scrollview)
16. [API Integration](#16-api-integration)
17. [State Management](#17-state-management)
18. [Local Storage](#18-local-storage)
19. [Database Integration](#19-database-integration)
20. [Authentication](#20-authentication)
21. [Images and Media](#21-images-and-media)
22. [Camera and Image Picker](#22-camera-and-image-picker)
23. [Push Notifications](#23-push-notifications)
24. [Device Features](#24-device-features)
25. [Permissions](#25-permissions)
26. [Animations and Gestures](#26-animations-and-gestures)
27. [Maps and Location](#27-maps-and-location)
28. [File System](#28-file-system)
29. [App Configuration](#29-app-configuration)
30. [Environment Variables](#30-environment-variables)
31. [Error Handling and Debugging](#31-error-handling-and-debugging)
32. [Performance Optimization](#32-performance-optimization)
33. [Native Development](#33-native-development)
34. [Development Builds](#34-development-builds)
35. [Building Android and iOS Apps](#35-building-android-and-ios-apps)
36. [Publishing and Deployment](#36-publishing-and-deployment)
37. [Testing](#37-testing)
38. [Security Best Practices](#38-security-best-practices)
39. [Advanced Topics](#39-advanced-topics)
40. [Real-World Projects](#40-real-world-projects)
41. [Learning Roadmap](#41-learning-roadmap)

---

# 1. Introduction to React Native

React Native ek open-source framework hai jise Meta ne develop kiya hai.

Iski madad se hum JavaScript aur React use karke native mobile applications bana sakte hain.

React Native mein hum HTML elements use nahi karte. Iske bajaye native components use hote hain jo Android aur iOS ke actual UI elements ke sath integrate hote hain.

### React Native se kya bana sakte hain?

- E-commerce applications
- Food delivery applications
- Social media applications
- Chat applications
- Banking applications
- Booking applications
- Inventory management applications
- POS applications

### React Native Example

```tsx
import { View, Text } from "react-native";

export default function App() {
  return (
    <View>
      <Text>Hello React Native!</Text>
    </View>
  );
}
```

Yahan:

- `View` layout container ke liye use hota hai.
- `Text` text display karne ke liye use hota hai.

---

# 2. What is Expo?

Expo React Native ke upar built ek framework aur development platform hai.

Expo React Native application develop karne ke process ko easy banata hai.

Expo humein ready-made tools aur APIs provide karta hai jinse hum camera, notifications, location, file system aur doosre native features access kar sakte hain.

### Expo ke important features

| Feature | Description |
|---|---|
| Expo CLI | Project manage aur run karne ke liye |
| Expo Go | Development ke liye testing application |
| Expo Router | File-based navigation |
| Expo SDK | Ready-made native APIs |
| Expo Modules API | Custom native modules develop karne ke liye |
| Expo Build | Android aur iOS application build karne ke liye |
| Expo Update | Supported JavaScript updates deliver karne ke liye |
| Expo Submit | App stores par application submit karne ke liye |

### Expo ka basic workflow

```text
Developer
    |
    v
React Native + Expo
    |
    v
JavaScript / TypeScript
    |
    v
Expo SDK + Native Modules
    |
    v
Android / iOS
    |
    v
Mobile Application
```

---

# 3. React Native vs Expo

React Native aur Expo ek doosre ke alternatives nahi hain.

React Native mobile UI aur application development ka framework hai, jabke Expo React Native ke sath development tools, APIs aur services provide karta hai.

| React Native | Expo |
|---|---|
| Mobile framework | React Native development platform |
| Native UI components | Additional native APIs |
| Native configuration manually manage ho sakti hai | Configuration ko simplify karta hai |
| Navigation ke liye separate library | Expo Router available |
| Native build tools use kar sakte hain | Expo Build available |
| Native modules integrate kar sakte hain | Expo Modules API available |

**Important:** Expo use karne ka matlab ye nahi ke aap native Android ya iOS functionality access nahi kar sakte. Development builds aur native modules ke through custom native functionality bhi implement ki ja sakti hai.

---

# 4. Development Environment Setup

React Native Expo development ke liye following tools required hain:

| Tool | Purpose |
|---|---|
| Node.js LTS | JavaScript runtime |
| npm | Package management |
| VS Code | Code editor |
| Android Studio | Android emulator |
| Expo Go | Physical device testing |
| Git | Version control |

### Node.js Check

```bash
node -v
npm -v
```

### Expo Environment Check

```bash
npx expo-doctor
```

### Official Resources

- Node.js: https://nodejs.org/
- VS Code: https://code.visualstudio.com/
- Android Studio: https://developer.android.com/studio
- Expo: https://expo.dev/

---

# 5. Create Your First Expo Project

Expo project create karne ke liye:

```bash
npx create-expo-app@latest my-app
```

Project directory mein enter karein:

```bash
cd my-app
```

Application start karein:

```bash
npx expo start
```

Terminal mein QR code show hoga. Expo Go application se QR code scan karke app mobile par run kar sakte hain.

### Important Commands

```bash
# Start development server
npx expo start

# Android
npx expo start --android

# iOS
npx expo start --ios

# Web
npx expo start --web

# Clear Metro cache
npx expo start --clear

# Check project dependencies
npx expo install --check

# Check project health
npx expo-doctor
```

---

# 6. Expo Project Structure

Expo Router ke sath ek common project structure:

```text
my-app/
│
├── app/
│   ├── _layout.tsx
│   ├── index.tsx
│   │
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── register.tsx
│   │
│   ├── (tabs)/
│   │   ├── _layout.tsx
│   │   ├── index.tsx
│   │   ├── profile.tsx
│   │   └── settings.tsx
│   │
│   └── products/
│       ├── index.tsx
│       └── [id].tsx
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── components/
│   ├── Button.tsx
│   ├── Input.tsx
│   └── Header.tsx
│
├── constants/
│   └── Colors.ts
│
├── hooks/
│   └── useAuth.ts
│
├── services/
│   ├── api.ts
│   └── auth.ts
│
├── store/
│   └── index.ts
│
├── types/
│   └── index.ts
│
├── utils/
│   └── helpers.ts
│
├── app.json
├── package.json
├── tsconfig.json
└── README.md
```

### Folder Explanation

| Folder/File | Purpose |
|---|---|
| `app/` | Application screens aur routes |
| `components/` | Reusable UI components |
| `assets/` | Images, icons aur fonts |
| `constants/` | Colors aur static values |
| `hooks/` | Custom React hooks |
| `services/` | API aur external services |
| `store/` | Global state management |
| `types/` | TypeScript interfaces aur types |
| `utils/` | Helper functions |
| `app.json` | Expo configuration |
| `package.json` | Dependencies aur scripts |

---

# 7. Core Components

React Native mein UI banane ke liye built-in components provide kiye gaye hain.

### Important Components

| Component | Purpose |
|---|---|
| `View` | Container aur layout |
| `Text` | Text display |
| `Image` | Images display |
| `TextInput` | User input |
| `Button` | Basic button |
| `Pressable` | Custom clickable element |
| `TouchableOpacity` | Touchable UI |
| `ScrollView` | Scrollable content |
| `FlatList` | Large lists |
| `SectionList` | Grouped lists |
| `ActivityIndicator` | Loading indicator |
| `Modal` | Modal dialogs |
| `SafeAreaView` | Safe area handling |
| `KeyboardAvoidingView` | Keyboard handling |

### View Example

```tsx
import { View, Text, StyleSheet } from "react-native";

export default function HomeScreen() {
  return (
    <View style={styles.container}>
      <Text>Welcome to Expo</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
});
```

### Pressable Example

```tsx
import { Pressable, Text } from "react-native";

export default function App() {
  return (
    <Pressable onPress={() => console.log("Button clicked")}>
      <Text>Click Me</Text>
    </Pressable>
  );
}
```

---

# 8. JSX and TSX

React Native mein JSX aur TSX use hota hai.

### JSX

JSX JavaScript ke andar HTML jaisi syntax likhne ka tareeqa hai.

```jsx
import { View, Text } from "react-native";

export default function App() {
  return (
    <View>
      <Text>Hello World</Text>
    </View>
  );
}
```

### TSX

TSX TypeScript ke sath JSX use karne ke liye hota hai.

```tsx
import { View, Text } from "react-native";

interface User {
  name: string;
  age: number;
}

export default function App() {
  const user: User = {
    name: "Hassan",
    age: 24,
  };

  return (
    <View>
      <Text>{user.name}</Text>
      <Text>{user.age}</Text>
    </View>
  );
}
```

### JSX vs TSX

| JSX | TSX |
|---|---|
| JavaScript | TypeScript |
| `.jsx` extension | `.tsx` extension |
| Type checking limited | Static type checking |
| JavaScript projects | TypeScript projects |

---

# 9. Props and State

React Native mein Props aur State components ke darmiyan data manage karne ke liye use hote hain.

### Props

Props parent component se child component ko data pass karne ke liye use hote hain.

```tsx
import { View, Text } from "react-native";

interface UserProps {
  name: string;
  age: number;
}

function UserCard({ name, age }: UserProps) {
  return (
    <View>
      <Text>Name: {name}</Text>
      <Text>Age: {age}</Text>
    </View>
  );
}

export default function App() {
  return <UserCard name="Hassan" age={24} />;
}
```

### State

State component ka internal data hota hai jo change hone par UI ko update karta hai.

```tsx
import { useState } from "react";
import { View, Text, Button } from "react-native";

export default function App() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>Count: {count}</Text>

      <Button
        title="Increase"
        onPress={() => setCount(count + 1)}
      />
    </View>
  );
}
```

---

# 10. React Hooks

Hooks functional components mein state aur React features use karne ke liye hote hain.

### Important Hooks

| Hook | Purpose |
|---|---|
| `useState` | Local state |
| `useEffect` | Side effects |
| `useContext` | Context data |
| `useRef` | Mutable reference |
| `useMemo` | Expensive calculations optimize karna |
| `useCallback` | Function reference optimize karna |
| `useReducer` | Complex state management |
| Custom Hooks | Reusable logic |

### useState

```tsx
const [name, setName] = useState("Hassan");
```

### useEffect

```tsx
import { useEffect } from "react";

useEffect(() => {
  console.log("Component mounted");
}, []);
```

### useRef

```tsx
import { useRef } from "react";

const inputRef = useRef(null);
```

### Custom Hook

```tsx
import { useState } from "react";

export function useCounter() {
  const [count, setCount] = useState(0);

  const increase = () => {
    setCount((previous) => previous + 1);
  };

  return {
    count,
    increase,
  };
}
```

---

# 11. Styling and Flexbox

React Native mein CSS ki jagah JavaScript objects ke through styling hoti hai.

### StyleSheet

```tsx
import { View, Text, StyleSheet } from "react-native";

export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>React Native</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#ffffff",
    justifyContent: "center",
    alignItems: "center",
  },

  title: {
    fontSize: 24,
    fontWeight: "bold",
    color: "#000000",
  },
});
```

### Important Styling Properties

| Property | Purpose |
|---|---|
| `flex` | Available space occupy karna |
| `flexDirection` | Row ya column |
| `justifyContent` | Main axis alignment |
| `alignItems` | Cross axis alignment |
| `padding` | Inner spacing |
| `margin` | Outer spacing |
| `backgroundColor` | Background color |
| `borderRadius` | Rounded corners |
| `fontSize` | Text size |
| `fontWeight` | Text thickness |
| `width` | Width |
| `height` | Height |

### Flexbox Example

```tsx
const styles = StyleSheet.create({
  container: {
    flex: 1,
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
  },
});
```

**Important:** React Native mein default `flexDirection` column hota hai, jabke web CSS Flexbox mein default row hota hai.

---

# 12. Layouts and Responsive Design

Different mobile devices ki screen sizes different hoti hain. Is liye responsive design important hai.

### Dimensions

```tsx
import { Dimensions } from "react-native";

const { width, height } = Dimensions.get("window");

console.log(width, height);
```

### useWindowDimensions

```tsx
import { useWindowDimensions } from "react-native";

export default function App() {
  const { width } = useWindowDimensions();

  return (
    <View
      style={{
        width: width * 0.9,
        padding: 20,
      }}
    >
      <Text>Responsive UI</Text>
    </View>
  );
}
```

### Safe Areas

Safe area device ke status bar, notch aur home indicator ke around content ko properly display karne mein help karta hai.

Library:

```bash
npx expo install react-native-safe-area-context
```

---

# 13. Navigation with Expo Router

Expo Router file-based routing provide karta hai.

Iska matlab hai ke `app/` folder mein files create karne se application ke routes automatically create ho jate hain.

### Example Structure

```text
app/
│
├── _layout.tsx
├── index.tsx
│
├── about.tsx
│
└── profile/
    ├── index.tsx
    └── settings.tsx
```

### Routes

| File | Route |
|---|---|
| `index.tsx` | `/` |
| `about.tsx` | `/about` |
| `profile/index.tsx` | `/profile` |
| `profile/settings.tsx` | `/profile/settings` |

### Navigation

```tsx
import { Link, router } from "expo-router";
import { View, Text, Button } from "react-native";

export default function Home() {
  return (
    <View>
      <Text>Home Screen</Text>

      <Link href="/about">
        About Page
      </Link>

      <Button
        title="Open Profile"
        onPress={() => router.push("/profile")}
      />
    </View>
  );
}
```

### Dynamic Routes

File:

```text
app/products/[id].tsx
```

Example:

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function ProductDetails() {
  const { id } = useLocalSearchParams();

  return <Text>Product ID: {id}</Text>;
}
```

### Navigation Topics

- Stack Navigation
- Tab Navigation
- Drawer Navigation
- Dynamic Routes
- Route Parameters
- Nested Routes
- Authentication Redirects
- Deep Linking
- Protected Routes
- Navigation Layouts

---

# 14. Forms and User Input

Mobile applications mein forms user se information collect karne ke liye use hote hain.

### TextInput Example

```tsx
import { useState } from "react";
import { View, TextInput, Text, Button } from "react-native";

export default function Login() {
  const [email, setEmail] = useState("");

  return (
    <View>
      <TextInput
        placeholder="Enter Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
      />

      <Button
        title="Submit"
        onPress={() => console.log(email)}
      />
    </View>
  );
}
```

### Form Topics

- Text Inputs
- Password Inputs
- Email Validation
- Phone Number Input
- Form Submission
- Error Messages
- Loading States
- Keyboard Handling
- React Hook Form
- Zod Validation

### Recommended Libraries

```bash
npm install react-hook-form zod
```

---

# 15. Lists and ScrollView

React Native mein data lists display karne ke liye `FlatList` aur `SectionList` use hote hain.

### ScrollView

ScrollView tamam child components ko render karta hai.

```tsx
import { ScrollView, Text } from "react-native";

export default function App() {
  return (
    <ScrollView>
      <Text>Item 1</Text>
      <Text>Item 2</Text>
      <Text>Item 3</Text>
    </ScrollView>
  );
}
```

### FlatList

FlatList large datasets ke liye efficient list rendering provide karta hai.

```tsx
import { FlatList, Text } from "react-native";

const users = [
  { id: "1", name: "Hassan" },
  { id: "2", name: "Ali" },
  { id: "3", name: "Ahmed" },
];

export default function App() {
  return (
    <FlatList
      data={users}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Text>{item.name}</Text>
      )}
    />
  );
}
```

### List Topics

- ScrollView
- FlatList
- SectionList
- List Header
- List Footer
- Empty State
- Pull to Refresh
- Infinite Scrolling
- Pagination
- List Optimization

---

# 16. API Integration

Mobile applications aksar backend APIs ke sath communicate karti hain.

API integration ke zariye application server se data receive aur send karti hai.

### Fetch API

```tsx
import { useEffect, useState } from "react";
import { View, Text } from "react-native";

export default function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => response.json())
      .then((data) => setUsers(data))
      .catch((error) => console.log(error));
  }, []);

  return (
    <View>
      {users.map((user: any) => (
        <Text key={user.id}>{user.name}</Text>
      ))}
    </View>
  );
}
```

### Axios

Axios HTTP requests handle karne ke liye popular library hai.

```bash
npm install axios
```

```tsx
import axios from "axios";

const response = await axios.get(
  "https://jsonplaceholder.typicode.com/users"
);

console.log(response.data);
```

### API Topics

- GET Requests
- POST Requests
- PUT Requests
- PATCH Requests
- DELETE Requests
- Request Headers
- Authorization Tokens
- Error Handling
- Loading States
- API Interceptors
- Pagination
- File Uploads
- Network Connectivity

### Recommended API Libraries

- Axios
- TanStack Query
- RTK Query

---

# 17. State Management

Jab application bari ho jati hai to multiple components ke darmiyan data share karna difficult ho sakta hai.

State management libraries application ke global data ko manage karne mein help karti hain.

### State Management Options

| Library | Purpose |
|---|---|
| useState | Local state |
| useContext | Shared state |
| Redux Toolkit | Large application state |
| Zustand | Lightweight global state |
| Jotai | Atomic state management |
| TanStack Query | Server state management |

### Zustand Example

Installation:

```bash
npm install zustand
```

Store:

```tsx
import { create } from "zustand";

interface CounterStore {
  count: number;
  increase: () => void;
}

export const useCounterStore = create<CounterStore>((set) => ({
  count: 0,

  increase: () =>
    set((state) => ({
      count: state.count + 1,
    })),
}));
```

Component:

```tsx
import { Text, Button, View } from "react-native";
import { useCounterStore } from "./store";

export default function Counter() {
  const { count, increase } = useCounterStore();

  return (
    <View>
      <Text>{count}</Text>
      <Button title="Increase" onPress={increase} />
    </View>
  );
}
```

---

# 18. Local Storage

Local storage application ke device par data save karne ke liye use hoti hai.

### AsyncStorage

AsyncStorage simple key-value storage provide karta hai.

Installation:

```bash
npx expo install @react-native-async-storage/async-storage
```

Save Data:

```tsx
import AsyncStorage from "@react-native-async-storage/async-storage";

await AsyncStorage.setItem("username", "Hassan");
```

Get Data:

```tsx
const username = await AsyncStorage.getItem("username");

console.log(username);
```

Delete Data:

```tsx
await AsyncStorage.removeItem("username");
```

### Other Storage Options

| Technology | Purpose |
|---|---|
| AsyncStorage | Simple persistent key-value data |
| SecureStore | Sensitive small values |
| SQLite | Relational local database |
| MMKV | Fast key-value storage |
| FileSystem | Files store aur manage karna |

**Important:** Passwords aur sensitive authentication tokens ko plain AsyncStorage mein store nahi karna chahiye. SecureStore ya suitable secure storage use karein.

---

# 19. Database Integration

React Native application mein local aur remote databases dono use kiye ja sakte hain.

### Database Options

| Database | Purpose |
|---|---|
| SQLite | Local relational database |
| Firebase Firestore | Cloud NoSQL database |
| Supabase | PostgreSQL-based backend |
| MongoDB Atlas | Cloud document database |
| Appwrite | Backend services |
| Custom REST API | Apna backend |

### SQLite Installation

```bash
npx expo install expo-sqlite
```

### SQLite Example

```tsx
import * as SQLite from "expo-sqlite";

const db = await SQLite.openDatabaseAsync("app.db");

await db.execAsync(`
  CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
  );
`);

await db.runAsync(
  "INSERT INTO users (name) VALUES (?)",
  "Hassan"
);

const users = await db.getAllAsync(
  "SELECT * FROM users"
);

console.log(users);
```

### Database Topics

- Database Connection
- Table Creation
- Insert Data
- Read Data
- Update Data
- Delete Data
- Database Relationships
- Local Data Synchronization
- Offline-First Applications
- Data Migration

---

# 20. Authentication

Authentication user ki identity verify karne ke liye use hoti hai.

### Authentication Types

- Email and Password
- Phone OTP
- Google Login
- Apple Login
- Facebook Login
- JWT Authentication
- OAuth 2.0
- Biometric Authentication

### Typical Authentication Flow

```text
User
 |
 v
Login Screen
 |
 v
Enter Credentials
 |
 v
Backend API
 |
 v
Verify Credentials
 |
 v
Generate Access Token
 |
 v
Save Token Securely
 |
 v
Protected Screens
```

### Example: API Login

```tsx
const login = async (email: string, password: string) => {
  const response = await fetch(
    "https://api.example.com/auth/login",
    {
      method: "POST",

      headers: {
        "Content-Type": "application/json",
      },

      body: JSON.stringify({
        email,
        password,
      }),
    }
  );

  if (!response.ok) {
    throw new Error("Login failed");
  }

  return response.json();
};
```

### Important Topics

- Login
- Register
- Logout
- Access Tokens
- Refresh Tokens
- Token Expiration
- Secure Token Storage
- Protected Routes
- Session Management
- Role-Based Access Control

---

# 21. Images and Media

Images application UI ka important part hain.

React Native mein local aur remote images dono display ki ja sakti hain.

### Local Image

```tsx
import { Image } from "react-native";

<Image
  source={require("./assets/images/logo.png")}
  style={{
    width: 100,
    height: 100,
  }}
/>
```

### Remote Image

```tsx
<Image
  source={{
    uri: "https://example.com/image.png",
  }}
  style={{
    width: 200,
    height: 200,
  }}
/>
```

### Media Topics

- Local Images
- Remote Images
- Image Caching
- Image Compression
- Image Upload
- Video Playback
- Audio Playback
- Image Optimization

---

# 22. Camera and Image Picker

Expo camera aur media library ke liye ready-made APIs provide karta hai.

### Image Picker Installation

```bash
npx expo install expo-image-picker
```

### Image Picker Example

```tsx
import * as ImagePicker from "expo-image-picker";
import { Button, Image, View } from "react-native";
import { useState } from "react";

export default function App() {
  const [image, setImage] = useState<string | null>(null);

  const pickImage = async () => {
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ["images"],
      allowsEditing: true,
      quality: 0.8,
    });

    if (!result.canceled) {
      setImage(result.assets[0].uri);
    }
  };

  return (
    <View>
      <Button title="Select Image" onPress={pickImage} />

      {image && (
        <Image
          source={{ uri: image }}
          style={{ width: 200, height: 200 }}
        />
      )}
    </View>
  );
}
```

### Camera Installation

```bash
npx expo install expo-camera
```

### Camera Topics

- Camera Permissions
- Camera Preview
- Take Photo
- Record Video
- Image Gallery
- Image Editing
- Upload to Server

---

# 23. Push Notifications

Push notifications users ko application ke bahar bhi messages aur updates send karne ke liye use hoti hain.

Examples:

- New Order Received
- Payment Successful
- New Message
- Promotional Offers
- Order Status Updated

### Installation

```bash
npx expo install expo-notifications
```

### Notification Workflow

```text
Mobile Application
       |
       v
Request Permission
       |
       v
Generate Push Token
       |
       v
Send Token to Backend
       |
       v
Backend Stores Token
       |
       v
Send Notification
       |
       v
User Receives Notification
```

### Notification Topics

- Notification Permissions
- Push Tokens
- Local Notifications
- Remote Notifications
- Notification Channels
- Notification Listeners
- Notification Responses
- Deep Linking from Notifications

**Important:** Push notifications ko properly test karne ke liye development build aur platform-specific credentials ki zaroorat ho sakti hai. Expo Go ko production notification testing ka replacement na samjhein.

---

# 24. Device Features

Expo SDK device ke hardware aur software features access karne ke liye multiple modules provide karta hai.

### Important Device APIs

| Package | Purpose |
|---|---|
| expo-device | Device information |
| expo-battery | Battery information |
| expo-network | Network status |
| expo-location | Location |
| expo-camera | Camera |
| expo-sensors | Device sensors |
| expo-haptics | Vibration feedback |
| expo-brightness | Screen brightness |
| expo-local-authentication | Biometrics |

### Device Information Example

```bash
npx expo install expo-device
```

```tsx
import * as Device from "expo-device";

console.log(Device.deviceName);
console.log(Device.modelName);
console.log(Device.osName);
console.log(Device.osVersion);
```

---

# 25. Permissions

Mobile applications ko camera, microphone, location aur media access karne ke liye user ki permission required hoti hai.

### Common Permissions

- Camera
- Microphone
- Location
- Notifications
- Media Library
- Contacts
- Calendar
- Bluetooth

### Permission Example

```tsx
import * as ImagePicker from "expo-image-picker";

const permission =
  await ImagePicker.requestMediaLibraryPermissionsAsync();

if (permission.granted) {
  console.log("Permission granted");
} else {
  console.log("Permission denied");
}
```

### Important Concepts

- Request Permissions
- Check Permissions
- Permission Denied
- Permission Settings
- Android Permissions
- iOS Usage Descriptions
- Runtime Permissions

---

# 26. Animations and Gestures

Animations mobile application ko interactive aur smooth banati hain.

### React Native Animated

```tsx
import { Animated, Button } from "react-native";
import { useRef } from "react";

export default function App() {
  const opacity = useRef(new Animated.Value(0)).current;

  const show = () => {
    Animated.timing(opacity, {
      toValue: 1,
      duration: 1000,
      useNativeDriver: true,
    }).start();
  };

  return (
    <>
      <Animated.View
        style={{
          opacity,
          width: 100,
          height: 100,
          backgroundColor: "blue",
        }}
      />

      <Button title="Show" onPress={show} />
    </>
  );
}
```

### Recommended Libraries

```bash
npx expo install react-native-reanimated
```

```bash
npx expo install react-native-gesture-handler
```

### Animation Topics

- Fade Animation
- Slide Animation
- Scale Animation
- Rotation
- Spring Animation
- Shared Values
- Gesture Handling
- Swipe Gestures
- Drag and Drop
- Bottom Sheets

---

# 27. Maps and Location

Location-based applications ke liye GPS aur maps important hain.

Examples:

- Food Delivery
- Ride Booking
- Nearby Shops
- Tracking Applications
- Navigation Systems

### Location Installation

```bash
npx expo install expo-location
```

### Current Location Example

```tsx
import * as Location from "expo-location";

const getLocation = async () => {
  const permission =
    await Location.requestForegroundPermissionsAsync();

  if (!permission.granted) {
    return;
  }

  const location = await Location.getCurrentPositionAsync({});

  console.log(location.coords.latitude);
  console.log(location.coords.longitude);
};
```

### Maps

```bash
npx expo install react-native-maps
```

### Maps Topics

- Google Maps
- Apple Maps
- Current Location
- Location Permissions
- Map Markers
- Custom Markers
- Polylines
- Route Tracking
- Distance Calculation
- Nearby Places

---

# 28. File System

File system application ke andar files create, read, write aur manage karne ke liye use hota hai.

### Installation

```bash
npx expo install expo-file-system
```

### File System Topics

- Create Files
- Read Files
- Write Files
- Delete Files
- Download Files
- Upload Files
- Cache Management
- Document Storage
- PDF Handling

### Common Use Cases

- PDF Documents
- Invoice Generation
- Downloaded Images
- User Documents
- Export Reports
- Local Backups

---

# 29. App Configuration

Expo application ki configuration `app.json` ya `app.config.ts` mein define hoti hai.

### app.json Example

```json
{
  "expo": {
    "name": "My Application",
    "slug": "my-application",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "scheme": "myapp",
    "userInterfaceStyle": "automatic",
    "ios": {
      "bundleIdentifier": "com.example.myapp"
    },
    "android": {
      "package": "com.example.myapp"
    }
  }
}
```

### Important Configuration

| Property | Purpose |
|---|---|
| name | Application name |
| slug | Expo project identifier |
| version | App version |
| icon | App icon |
| splash | Splash screen |
| orientation | Screen orientation |
| scheme | Deep linking scheme |
| android.package | Android package name |
| ios.bundleIdentifier | iOS application identifier |
| plugins | Expo config plugins |
| permissions | Native permissions |

---

# 30. Environment Variables

Environment variables sensitive configuration aur different environments ki settings manage karne ke liye use hote hain.

### Example

`.env`

```env
EXPO_PUBLIC_API_URL=https://api.example.com
```

Use:

```tsx
const API_URL = process.env.EXPO_PUBLIC_API_URL;
```

### Important Environments

- Development
- Staging
- Production

**Security Note:** `EXPO_PUBLIC_` variables application ke client-side code mein accessible hoti hain. In mein passwords, private API keys ya database credentials store nahi karne chahiye.

Sensitive secrets backend par rakhein.

---

# 31. Error Handling and Debugging

Application development mein errors ko identify aur resolve karna important hai.

### Try Catch

```tsx
const getUsers = async () => {
  try {
    const response = await fetch(
      "https://api.example.com/users"
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    const data = await response.json();

    return data;
  } catch (error) {
    console.log("Error:", error);
  }
};
```

### Debugging Tools

- Expo Developer Tools
- React Native DevTools
- Console Logs
- Network Inspector
- Android Logcat
- Xcode Console
- Sentry

### Important Topics

- Runtime Errors
- TypeScript Errors
- API Errors
- Network Errors
- Native Build Errors
- Crash Reporting
- Debugging Performance

---

# 32. Performance Optimization

Production applications mein performance bohat important hoti hai.

### Important Techniques

1. FlatList use karein for large lists.
2. Unnecessary component re-renders avoid karein.
3. Images optimize karein.
4. API requests cache karein.
5. Pagination implement karein.
6. Heavy calculations optimize karein.
7. Unnecessary dependencies avoid karein.
8. Production builds test karein.

### Memoization

```tsx
import { memo } from "react";

const UserCard = memo(function UserCard({
  name,
}: {
  name: string;
}) {
  return <Text>{name}</Text>;
});
```

### Other Optimization Tools

- React.memo
- useMemo
- useCallback
- FlashList
- TanStack Query
- Hermes
- React Native DevTools

---

# 33. Native Development

React Native JavaScript aur TypeScript ke sath application logic develop karne ki facility deta hai.

Lekin kuch situations mein native Android aur iOS code bhi likhna padta hai.

### Native Technologies

| Platform | Language |
|---|---|
| Android | Kotlin |
| Android | Java |
| iOS | Swift |
| iOS | Objective-C |

### Native Development Concepts

- Native Modules
- Native Components
- Expo Modules API
- Config Plugins
- Android Manifest
- iOS Info.plist
- Gradle
- CocoaPods
- JSI
- TurboModules

### Prebuild

```bash
npx expo prebuild
```

Ye command Expo configuration se native Android aur iOS projects generate karti hai.

### Native Projects

```text
my-app/
│
├── android/
├── ios/
├── app/
├── assets/
└── package.json
```

**Important:** Agar Continuous Native Generation workflow use ho raha ho to `android/` aur `ios/` folders generated output hote hain. In folders ko manually modify karne ke bajaye config plugins aur supported configuration use karna behtar hota hai.

---

# 34. Development Builds

Expo Go ek convenient testing environment hai, lekin production applications ke liye development builds zyada flexible hote hain.

Development build aapki application ka customized development version hota hai jisme required native libraries include ki ja sakti hain.

### Expo Development Client

```bash
npx expo install expo-dev-client
```

### Development Build Workflow

```text
Expo Project
    |
    v
Install Native Dependencies
    |
    v
Create Development Build
    |
    v
Install on Device
    |
    v
Run Expo Development Server
    |
    v
Test Application
```

### Important Difference

| Expo Go | Development Build |
|---|---|
| Prebuilt Expo environment | Apni customized app |
| Limited native libraries | Custom native libraries |
| Quick testing | Advanced development |
| Learning aur prototyping | Production app development workflow |

---

# 35. Building Android and iOS Apps

Application development complete hone ke baad Android aur iOS ke liye build generate karna hota hai.

Expo Build service cloud mein application compile karne aur build artifacts generate karne mein help karti hai.

### Install EAS CLI

```bash
npm install -g eas-cli
```

### Login

```bash
eas login
```

### Configure Build

```bash
eas build:configure
```

### Build Android

```bash
eas build --platform android
```

### Build iOS

```bash
eas build --platform ios
```

### Build Both Platforms

```bash
eas build --platform all
```

### eas.json Example

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },

    "preview": {
      "distribution": "internal"
    },

    "production": {
      "autoIncrement": true
    }
  }
}
```

### Build Types

| Build | Purpose |
|---|---|
| Development | Development aur debugging |
| Preview | Internal testing |
| Production | Store release |

### Output Formats

- Android APK
- Android AAB
- iOS IPA

---

# 36. Publishing and Deployment

Application build hone ke baad usko app stores par publish kiya ja sakta hai.

### Android Publishing

Google Play Console par application publish hoti hai.

Steps:

1. Google Play Console account create karein.
2. Application create karein.
3. App information add karein.
4. AAB build generate karein.
5. Screenshots aur app icon upload karein.
6. Privacy policy provide karein.
7. Testing track par release karein.
8. Production release submit karein.

### iOS Publishing

Apple App Store Connect par application publish hoti hai.

Steps:

1. Apple Developer account create karein.
2. App Store Connect mein app create karein.
3. iOS build generate karein.
4. App metadata complete karein.
5. Screenshots upload karein.
6. TestFlight testing karein.
7. App review ke liye submit karein.

### OTA Updates

Expo Update supported JavaScript aur assets updates ko existing compatible app builds tak deliver karne mein help karta hai.

```bash
eas update --channel production --message "Bug fixes"
```

**Important:** OTA updates native code, native dependencies ya native configuration changes ka replacement nahi hain. Aisi changes ke liye new native build required hoti hai.

---

# 37. Testing

Testing ka purpose application ke bugs identify karna aur functionality verify karna hai.

### Testing Types

| Testing | Purpose |
|---|---|
| Unit Testing | Individual functions test karna |
| Component Testing | UI components test karna |
| Integration Testing | Multiple modules test karna |
| E2E Testing | Complete application flow test karna |
| Manual Testing | Real device par testing |

### Recommended Tools

- Jest
- React Native Testing Library
- Maestro
- Detox

### Example Test

```tsx
import { render, screen } from "@testing-library/react-native";
import App from "./App";

test("shows welcome text", () => {
  render(<App />);

  expect(
    screen.getByText("Hello Expo")
  ).toBeTruthy();
});
```

---

# 38. Security Best Practices

Mobile application security ko ignore nahi karna chahiye.

### Important Security Rules

1. API secrets frontend mein expose na karein.
2. Authentication tokens securely store karein.
3. HTTPS use karein.
4. Backend par user authorization verify karein.
5. User inputs validate karein.
6. Sensitive data logs mein print na karein.
7. Application dependencies updated rakhein.
8. Production builds test karein.
9. Database credentials client application mein expose na karein.
10. Secure API communication implement karein.

### Important Security Topics

- JWT Security
- OAuth
- Secure Storage
- SSL/TLS
- API Authorization
- Input Validation
- Biometric Authentication
- Session Expiration
- Root/Jailbreak Considerations

---

# 39. Advanced Topics

Jab basic aur intermediate concepts clear ho jayein to following advanced topics study karein.

### Architecture

- Feature-Based Architecture
- Clean Architecture
- MVVM Concepts
- Repository Pattern
- Service Layer
- Dependency Management
- Reusable Components
- Custom Hooks

### Offline Applications

- Offline Data Storage
- Data Synchronization
- Network Detection
- Queue-Based Requests
- Conflict Resolution
- Background Tasks

### Advanced Mobile Features

- Background Location
- Background Fetch
- Deep Linking
- Universal Links
- App Links
- In-App Purchases
- Biometrics
- Bluetooth
- NFC
- Native Modules

### Production Engineering

- CI/CD
- Automated Builds
- Crash Analytics
- Performance Monitoring
- App Versioning
- Release Channels
- OTA Updates
- Store Deployment

---

# 40. Real-World Projects

Learning ko practical banane ke liye ye projects develop karein.

| Level | Project | Concepts |
|---|---|---|
| Beginner | Counter App | useState, Components |
| Beginner | Todo App | CRUD, FlatList |
| Beginner | Weather App | API Integration |
| Intermediate | Notes App | SQLite, Local Storage |
| Intermediate | Authentication App | Login, JWT |
| Intermediate | E-commerce App | API, Cart, Navigation |
| Intermediate | Chat Application | Real-time APIs |
| Advanced | Food Delivery App | Maps, Orders, Notifications |
| Advanced | Social Media App | Feed, Uploads, Authentication |
| Advanced | Inventory App | SQLite, API, State Management |
| Advanced | POS Application | Products, Sales, Reports |

### Suggested Project Structure

```text
src/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── products/
│   ├── orders/
│   ├── profile/
│   └── settings/
│
├── components/
├── hooks/
├── services/
├── store/
├── types/
├── utils/
└── constants/
```

---

# 41. Learning Roadmap

React Native Expo ko following order mein learn karein.

### Phase 1: Fundamentals

- React Basics
- React Native Introduction
- Expo Introduction
- Project Setup
- Components
- JSX and TSX
- Props
- State
- Hooks

### Phase 2: UI Development

- Styling
- Flexbox
- Responsive Layouts
- Forms
- TextInput
- FlatList
- ScrollView
- Reusable Components

### Phase 3: Application Development

- Expo Router
- Stack Navigation
- Tab Navigation
- Dynamic Routes
- API Integration
- Axios
- State Management
- Form Validation

### Phase 4: Data Management

- AsyncStorage
- SecureStore
- SQLite
- Firebase
- Supabase
- Backend Integration
- Authentication

### Phase 5: Native Features

- Camera
- Image Picker
- Location
- Maps
- Push Notifications
- File System
- Permissions
- Device APIs

### Phase 6: Advanced Development

- Animations
- Gestures
- Performance Optimization
- Native Modules
- Development Builds
- Debugging
- Testing
- Security

### Phase 7: Production

- App Configuration
- Android Build
- iOS Build
- Expo Build
- Expo Update
- Play Store Deployment
- App Store Deployment
- Monitoring

---

# 42. Recommended Tools and Libraries

| Tool / Library | Purpose |
|---|---|
| Expo | React Native development platform |
| Expo Router | Navigation |
| TypeScript | Static typing |
| Zustand | Global state |
| Redux Toolkit | Advanced state management |
| TanStack Query | Server state |
| Axios | HTTP requests |
| React Hook Form | Forms |
| Zod | Validation |
| AsyncStorage | Local storage |
| Expo SecureStore | Secure key-value storage |
| Expo SQLite | Local database |
| React Native Reanimated | Animations |
| React Native Gesture Handler | Gestures |
| FlashList | Optimized lists |
| Sentry | Error monitoring |
| Maestro | E2E testing |

---

# 43. Prerequisites

React Native Expo start karne se pehle following technologies ki basic understanding honi chahiye:

- HTML fundamentals
- CSS fundamentals
- JavaScript ES6+
- TypeScript
- React Components
- React Props
- React State
- React Hooks
- Async/Await
- REST APIs
- JSON
- Git and GitHub
- Basic mobile application concepts

---

# 44. Learning Goals

Is repository ko complete karne ke baad aap:

- React Native applications develop kar sakenge.
- Expo SDK ke native features use kar sakenge.
- Android aur iOS applications create kar sakenge.
- File-based navigation implement kar sakenge.
- Backend APIs integrate kar sakenge.
- Authentication systems develop kar sakenge.
- Local aur remote databases integrate kar sakenge.
- Push notifications implement kar sakenge.
- Camera, maps aur location features use kar sakenge.
- Application performance optimize kar sakenge.
- Android aur iOS production builds generate kar sakenge.
- Applications ko Play Store aur App Store par publish kar sakenge.

---

# 45. Official Documentation and Resources

React Native aur Expo seekhne ke liye official documentation sab se important resource hai.

| Resource | Link |
|---|---|
| Expo Documentation | https://docs.expo.dev/ |
| React Native Documentation | https://reactnative.dev/docs/getting-started |
| Expo Router | https://docs.expo.dev/router/introduction/ |
| Expo SDK Reference | https://docs.expo.dev/versions/latest/ |
| Expo Development Builds | https://docs.expo.dev/develop/development-builds/introduction/ |
| Expo Build | https://docs.expo.dev/build/introduction/ |
| Expo Updates | https://docs.expo.dev/eas-update/introduction/ |
| React Documentation | https://react.dev/ |
| TypeScript Documentation | https://www.typescriptlang.org/docs/ |

---

# Conclusion

React Native Expo modern mobile application development ke liye ek powerful ecosystem hai. Iske through JavaScript aur TypeScript use karke Android aur iOS applications develop ki ja sakti hain.

Is repository mein hum React Native Expo ke fundamentals se lekar advanced native development, API integration, database management, authentication, performance optimization aur production deployment tak tamam important concepts step by step cover karenge.

**Our Goal:** Real-world production-ready mobile applications develop karna aur React Native Expo mein professional-level skills hasil karna.