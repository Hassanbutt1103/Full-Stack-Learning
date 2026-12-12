# Sentry – Complete React Native Expo Guide

## 1. Sentry Kya Hai?

**Sentry** ek application monitoring aur error tracking platform hai jo developers ko applications mein aane wale errors, crashes aur performance issues identify karne mein help karta hai.

Jab aap application develop karte hain to development ke waqt sab kuch theek chal raha hota hai. Lekin jab application Play Store ya App Store par publish hoti hai, to real users ko different errors face ho sakte hain.

Example:

- Kisi user ki application crash ho jati hai.
- API request fail ho jati hai.
- Login functionality work nahi karti.
- Application slow ho jati hai.
- Screen load hone mein zyada time lagta hai.
- Kisi specific device par application freeze ho jati hai.

In problems ko identify karne ke liye Sentry use hota hai.

### Sentry Ke Main Features

1. Error Tracking
2. Crash Reporting
3. Performance Monitoring
4. Session Replay
5. Release Health
6. API Error Monitoring
7. User Context
8. Breadcrumbs
9. Source Maps
10. Application Logs

### Sentry Kaise Kaam Karta Hai?

```text
React Native / Expo Application
             |
             v
       Sentry SDK
             |
             v
      Error Detection
             |
             v
       Event Capture
             |
             v
       Sentry Server
             |
             v
       Sentry Dashboard
             |
             v
       Developer Debugging
             |
             v
         Bug Fix
```

Example:

Agar user checkout button press karta hai aur payment API fail ho jati hai, to Sentry error information collect karke dashboard par show kar sakta hai.

Developer dashboard mein error details check karke problem fix kar sakta hai.

---

## 2. Sentry Installation

React Native Expo project mein Sentry integrate karne ke liye official package:

```bash
npx expo install @sentry/react-native
```

Sentry setup ka easiest method official wizard hai:

```bash
npx sentry@latest wizard reactNative
```

Ye wizard automatically:

- Sentry SDK configure karta hai.
- Required dependencies install karta hai.
- Metro configuration update karta hai.
- Initialization code add karta hai.
- Source map upload configuration setup karta hai.
- Sentry account ke saath project connect karne mein help karta hai.

Wizard ke instructions follow karein.

**Important:** Expo SDK 50 aur uske baad `sentry-expo` deprecated hai. New projects mein `@sentry/react-native` use karein.

---

## 3. Sentry Account Setup

Sentry use karne ke liye account aur project create karna hota hai.

Steps:

1. Sentry website open karein.
2. Account create karein.
3. New project create karein.
4. Platform mein React Native select karein.
5. Project ka naam enter karein.
6. DSN copy karein.

Official website:

https://sentry.io/

### DSN Kya Hai?

DSN ka full form **Data Source Name** hai.

Ye application ko batata hai ke Sentry events kis project mein send karne hain.

Example:

```env
EXPO_PUBLIC_SENTRY_DSN=https://examplePublicKey@o123456.ingest.sentry.io/123456
```

Ye sirf illustrative example hai. Apne Sentry project ka actual DSN use karein.

DSN application mein public ho sakta hai, lekin `SENTRY_AUTH_TOKEN` ko kabhi application code ya public environment variable mein expose nahi karna chahiye.

---

## 4. Environment Variables

Project ki root directory mein `.env` file create karein:

```env
EXPO_PUBLIC_SENTRY_DSN=your_sentry_dsn
```

Sentry authentication token:

```env
SENTRY_AUTH_TOKEN=your_auth_token
```

**Security:**

- `EXPO_PUBLIC_SENTRY_DSN` application mein available ho sakta hai.
- `SENTRY_AUTH_TOKEN` sirf build-time configuration aur source map upload ke liye hai.
- Authentication token ko GitHub par push nahi karna chahiye.
- `.env` file ko `.gitignore` mein add karein.

---

## 5. Sentry Initialization

Sentry initialize karne ke liye application ke entry point mein `Sentry.init()` call karte hain.

Example:

```tsx
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  sendDefaultPii: false,

  tracesSampleRate: 0.2,
});
```

### Important Configuration Options

| Option | Description |
|---|---|
| `dsn` | Sentry project ka DSN |
| `debug` | SDK debugging logs enable karta hai |
| `tracesSampleRate` | Performance transactions ka sample rate |
| `sendDefaultPii` | Default personally identifiable information collection control karta hai |
| `environment` | Development, staging ya production environment |
| `release` | Application release identifier |
| `beforeSend` | Event send hone se pehle modify ya filter karta hai |

### Development Configuration

```tsx
Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  debug: __DEV__,

  environment: __DEV__
    ? "development"
    : "production",

  tracesSampleRate: __DEV__ ? 1.0 : 0.2,
});
```

**Note:** `tracesSampleRate: 1.0` ka matlab 100% eligible transactions capture karna hai. Production mein apni traffic aur Sentry quota ke mutabiq sampling configure karein.

---

## 6. Sentry.wrap()

Sentry ko application ke root component ke saath wrap karna important hai.

Example:

```tsx
import React from "react";
import * as Sentry from "@sentry/react-native";

function App() {
  return (
    // Your application
    <RootNavigator />
  );
}

export default Sentry.wrap(App);
```

Agar aap Expo Router use kar rahe hain, to root layout ko wrap karein.

`app/_layout.tsx`:

```tsx
import * as Sentry from "@sentry/react-native";
import { Stack } from "expo-router";

function RootLayout() {
  return <Stack />;
}

export default Sentry.wrap(RootLayout);
```

Is se Sentry application ke React errors ko monitor karne mein help karta hai.

---

## 7. Error Tracking

Error tracking Sentry ka sabse important feature hai.

Jab application mein JavaScript error occur hota hai, Sentry usko capture karke dashboard par report kar sakta hai.

### Automatic Error Tracking

Example:

```tsx
function UserScreen() {
  const user = null;

  return (
    <View>
      <Text>{user.name}</Text>
    </View>
  );
}
```

Is code mein `user` null hai aur uski property access karne par error aa sakta hai.

React error boundary ke through Sentry React errors capture kar sakta hai.

### Manual Error Tracking

Agar aap manually error capture karna chahte hain:

```tsx
import * as Sentry from "@sentry/react-native";

try {
  throw new Error("Something went wrong!");
} catch (error) {
  Sentry.captureException(error);
}
```

### captureException()

Ye method actual error ya exception Sentry ko send karta hai.

```tsx
Sentry.captureException(
  new Error("Payment failed")
);
```

### captureMessage()

Agar aap kisi important event ya custom message ko report karna chahte hain:

```tsx
Sentry.captureMessage(
  "User completed checkout"
);
```

Message severity bhi specify kar sakte hain:

```tsx
Sentry.captureMessage(
  "Payment service is unavailable",
  "error"
);
```

Common levels:

- `fatal`
- `error`
- `warning`
- `log`
- `info`
- `debug`

---

## 8. Error Boundary

React Error Boundary components ke render process mein aane wale errors ko catch karne mein help karti hai.

Sentry apna error boundary component provide karta hai.

Example:

```tsx
import React from "react";
import * as Sentry from "@sentry/react-native";
import { Text, View } from "react-native";

function ErrorFallback() {
  return (
    <View>
      <Text>
        Something went wrong!
      </Text>
    </View>
  );
}

export default function App() {
  return (
    <Sentry.ErrorBoundary
      fallback={ErrorFallback}
    >
      <RootNavigator />
    </Sentry.ErrorBoundary>
  );
}
```

### Error Boundary Kya Karti Hai?

Agar child component render karte waqt error throw karta hai:

1. Error Boundary error catch karti hai.
2. Sentry error report karta hai.
3. Fallback UI display hoti hai.
4. Application ka affected UI recover karne ki koshish karta hai.

**Important:** Error Boundaries event handlers, asynchronous callbacks aur kuch other errors ko automatically catch nahi karti. In cases mein manual error handling use karein.

---

## 9. API Error Tracking

Real-world applications mein APIs fail ho sakti hain.

Example:

- Network unavailable
- Server error
- Unauthorized request
- Request timeout
- Invalid response

Sentry ke saath API errors manually report kar sakte hain.

### Axios Example

```tsx
import axios from "axios";
import * as Sentry from "@sentry/react-native";

const api = axios.create({
  baseURL: "https://api.example.com",
});

api.interceptors.response.use(
  (response) => response,

  (error) => {
    Sentry.captureException(error);

    return Promise.reject(error);
  }
);

export default api;
```

Ab jab API request fail hogi, interceptor error capture kar sakta hai.

### API Usage

```tsx
const getUsers = async () => {
  try {
    const response = await api.get("/users");

    return response.data;
  } catch (error) {
    console.log("API Error:", error);

    throw error;
  }
};
```

**Security Tip:** API requests mein passwords, authorization headers, access tokens aur sensitive response data ko Sentry mein blindly send na karein.

---

## 10. Breadcrumbs

Breadcrumbs application mein user ke actions aur events ka sequence record karne ke liye use hote hain.

Example:

```text
User opened application
        |
        v
Opened Products Screen
        |
        v
Selected Product
        |
        v
Added Product to Cart
        |
        v
Opened Checkout
        |
        v
Payment Failed
```

Agar payment fail ho jaye to developer breadcrumbs check karke samajh sakta hai ke error se pehle user ne kya actions perform kiye thay.

### Add Breadcrumb

```tsx
Sentry.addBreadcrumb({
  category: "navigation",
  message: "User opened products screen",
  level: "info",
});
```

### API Breadcrumb

```tsx
Sentry.addBreadcrumb({
  category: "api",
  message: "Fetching products",
  level: "info",
});
```

### User Action Breadcrumb

```tsx
Sentry.addBreadcrumb({
  category: "user-action",
  message: "User clicked checkout",
  level: "info",
});
```

Breadcrumbs manually bhi add kiye ja sakte hain aur SDK integrations bhi automatically breadcrumbs generate kar sakti hain.

---

## 11. User Context

Kabhi kabhi developer ko identify karna hota hai ke error kis authenticated user ke session mein occur hua.

Sentry `setUser()` provide karta hai.

Example:

```tsx
Sentry.setUser({
  id: "123",
  username: "hassan",
});
```

Email bhi set ki ja sakti hai:

```tsx
Sentry.setUser({
  id: "123",
  email: "user@example.com",
});
```

### Logout Par User Clear Karna

```tsx
Sentry.setUser(null);
```

### Important

User data sirf tab send karein jab aapke paas appropriate legal basis aur user privacy controls hon.

Passwords, payment details aur sensitive personal information kabhi Sentry user context mein add na karein.

---

## 12. Tags

Tags errors ko categorize aur filter karne ke liye use hote hain.

Example:

```tsx
Sentry.setTag("screen", "checkout");

Sentry.setTag("platform", "mobile");

Sentry.setTag("feature", "payment");
```

Ab Sentry dashboard mein in tags ke through events filter kar sakte hain.

### Tag Use Cases

- Application screen
- User role
- Payment provider
- Application environment
- Feature name
- API service

---

## 13. Extra Context

Agar aap kisi error ke saath additional information attach karna chahte hain to `setExtra()` use kar sakte hain.

Example:

```tsx
Sentry.setExtra("productId", "12345");

Sentry.setExtra("orderStatus", "pending");
```

Multiple values ke liye:

```tsx
Sentry.setContext("order", {
  orderId: "ORD-123",
  status: "pending",
  total: 2500,
});
```

Is information se developer ko issue debug karne mein help mil sakti hai.

Sensitive information attach karne se avoid karein.

---

## 14. Performance Monitoring

Sentry sirf errors track nahi karta, balkay application ki performance bhi monitor kar sakta hai.

Example:

- Application startup time
- Screen loading time
- API response time
- Slow operations
- Navigation performance
- Database operation timing

### Performance Configuration

```tsx
Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  tracesSampleRate: 0.2,
});
```

### Custom Transaction / Span

Aap custom operation ko measure karne ke liye spans create kar sakte hain.

```tsx
import * as Sentry from "@sentry/react-native";

async function fetchProducts() {
  return Sentry.startSpan(
    {
      name: "Fetch Products",
      op: "http.client",
    },
    async () => {
      const response = await fetch(
        "https://api.example.com/products"
      );

      return response.json();
    }
  );
}
```

Is se operation ki duration aur related performance information Sentry mein record ho sakti hai.

---

## 15. React Navigation Monitoring

Agar aap React Navigation use karte hain, to Sentry navigation performance monitor karne ke liye integration provide karta hai.

Example:

```tsx
import * as Sentry from "@sentry/react-native";

const navigationIntegration =
  Sentry.reactNavigationIntegration();

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  integrations: [
    navigationIntegration,
  ],

  tracesSampleRate: 0.2,
});
```

Navigation container ke saath integration:

```tsx
import {
  NavigationContainer,
} from "@react-navigation/native";

import * as Sentry from "@sentry/react-native";

const navigationIntegration =
  Sentry.reactNavigationIntegration();

function App() {
  return (
    <NavigationContainer
      ref={navigationIntegration.registerNavigationContainer}
    >
      <RootNavigator />
    </NavigationContainer>
  );
}
```

Integration ko initialize karne aur navigation container register karne ke liye official SDK version ke mutabiq setup follow karein.

---

## 16. Session Replay

Session Replay Sentry ka advanced feature hai.

Iski madad se developer user session ka visual replay dekh sakta hai aur samajh sakta hai ke error se pehle application mein kya hua.

Example:

```text
User Opens Application
         |
         v
Opens Products
         |
         v
Selects Product
         |
         v
Adds to Cart
         |
         v
Opens Checkout
         |
         v
Checkout Error
         |
         v
Developer Reviews Replay
```

### Session Replay Ke Benefits

- UI issues identify karna.
- Navigation problems understand karna.
- User interactions review karna.
- Error reproduce karne mein help lena.
- Difficult bugs diagnose karna.

### Privacy

Session Replay mein sensitive information mask karna bohat important hai.

Passwords, payment information, personal messages aur sensitive fields ko record hone se protect karein.

Session Replay native application build mein supported hota hai; Expo Go mein tamam native monitoring features available nahi hote.

---

## 17. Release Health

Release Health se aap different application versions ki stability monitor kar sakte hain.

Example:

```text
Application Version 1.0.0

Crash Free Sessions: 98%

Application Version 1.0.1

Crash Free Sessions: 95%

Application Version 1.0.2

Crash Free Sessions: 99%
```

Is se developer compare kar sakta hai ke new release mein crashes increase hue hain ya decrease.

### Release Tracking

Application release identify karne ke liye release information configure ki ja sakti hai.

Example:

```tsx
Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  release: "my-app@1.0.0",
});
```

Production configuration mein release aur uploaded source map metadata ka match hona zaroori hai.

---

## 18. Source Maps

Source Maps Sentry ka bohat important feature hain.

Production JavaScript code aksar minified hota hai.

Example:

```js
function a(b){return b.name}
```

Agar production mein error aaye to developer ko readable source code ke bajaye minified stack trace mil sakta hai.

Source Maps original source code aur generated code ke darmiyan mapping provide karti hain.

```text
Original TypeScript Code
          |
          v
      Metro Bundler
          |
          v
    Production Bundle
          |
          v
       Source Map
          |
          v
     Sentry Upload
          |
          v
  Readable Stack Trace
```

### Benefits

- Original file name identify hota hai.
- Correct line number milta hai.
- Error ki exact location samajh aati hai.
- Production debugging easy hoti hai.

### Source Maps Upload

Expo ke EAS Build ke saath wizard configuration source maps upload automate kar sakti hai.

Build environment mein:

```env
SENTRY_AUTH_TOKEN=your_auth_token
```

Token ko EAS environment mein secret ke taur par configure karein.

`SENTRY_AUTH_TOKEN` ko application bundle mein expose na karein.

---

## 19. Expo Updates Integration

Agar aap Expo EAS Update use karte hain, to update-specific metadata ko Sentry events ke saath associate kar sakte hain.

Is se identify karna easy hota hai ke error kis OTA update mein occur hua.

Example:

```tsx
import * as Sentry from "@sentry/react-native";
import * as Updates from "expo-updates";

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
});

Sentry.setTag(
  "expo-update-id",
  Updates.updateId ?? "unknown"
);

Sentry.setTag(
  "expo-embedded-update",
  String(Updates.isEmbeddedLaunch)
);
```

Is tarah update information Sentry events mein available ho sakti hai.

---

## 20. Logging

Logging ka matlab application ke important events record karna hai.

Example:

```tsx
console.log("User logged in");

console.error("Payment failed");

console.warn("API response is slow");
```

Lekin normal console logs aur Sentry Logs alag concepts hain.

Sentry SDK ke supported logging features ko configure karke structured logs send kiye ja sakte hain.

Example:

```tsx
Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  enableLogs: true,
});
```

Structured log example:

```tsx
Sentry.logger.info("User opened checkout");

Sentry.logger.error("Payment request failed");
```

SDK version aur project plan ke mutabiq logging features ki availability verify karein.

**Important:** Logs mein access tokens, passwords aur sensitive information record na karein.

---

## 21. Custom Error Handling

Production application mein errors ko properly handle karna zaroori hai.

Example:

```tsx
import * as Sentry from "@sentry/react-native";

async function createOrder(orderData) {
  try {
    const response = await fetch(
      "https://api.example.com/orders",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(orderData),
      }
    );

    if (!response.ok) {
      throw new Error("Order creation failed");
    }

    return await response.json();

  } catch (error) {
    Sentry.captureException(error);

    throw error;
  }
}
```

Is example mein:

1. API request execute hoti hai.
2. Response status check hota hai.
3. Failure par error throw hota hai.
4. Sentry error capture karta hai.
5. Error calling function tak propagate hota hai.

---

## 22. Sentry Dashboard

Sentry Dashboard mein multiple sections hotay hain.

### Issues

Application ke errors aur exceptions show karta hai.

### Performance

Slow transactions aur application performance show karta hai.

### Releases

Application releases aur unki stability track karta hai.

### User Feedback

Users ki taraf se submit ki gayi feedback reports manage karta hai.

### Replays

Supported applications ke user sessions ka replay show karta hai.

### Logs

Structured application logs ko search aur analyze karne mein help karta hai.

---

## 23. Expo Go vs Development Build

Sentry integrate karte waqt ye difference samajhna zaroori hai.

| Feature | Expo Go | Development / Production Build |
|---|---|---|
| Basic JS error reporting | Limited testing possible | Supported |
| Native crash reporting | Not fully supported | Supported |
| Native performance monitoring | Limited | Supported |
| Session Replay | Native features unavailable | Supported |
| Source Maps | Build workflow limited | Supported |
| Native integrations | Limited | Supported |

Production application ki proper monitoring ke liye EAS Build ya native development build use karein.

---

## 24. Common Errors and Troubleshooting

### Error 1: Events Dashboard Mein Show Nahi Ho Rahe

Possible reasons:

- Incorrect DSN
- Sentry initialization missing
- Internet connection issue
- Incorrect project configuration

Solution:

```tsx
Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  debug: true,
});
```

Debug logs check karein.

### Error 2: Source Maps Upload Nahi Ho Rahe

Possible reasons:

- Invalid authentication token
- Missing EAS environment variable
- Incorrect organization slug
- Incorrect project name

Solution:

EAS build environment mein `SENTRY_AUTH_TOKEN` verify karein.

### Error 3: Readable Stack Trace Nahi Aa Rahi

Possible reasons:

- Source maps upload nahi hui.
- Release mismatch hai.
- Wrong build metadata use ho raha hai.

Solution:

Source map upload aur release identifiers verify karein.

### Error 4: Expo Go Mein Native Features Work Nahi Kar Rahe

Native crash reporting aur Session Replay ke liye development ya production build use karein.

### Error 5: Duplicate Errors

Possible reasons:

- Same error multiple places par capture ho raha hai.
- Automatic aur manual reporting dono enabled hain.

Solution:

Error handling flow check karein aur unnecessary duplicate `captureException()` calls remove karein.

---

## 25. Recommended Folder Structure

React Native Expo project mein Sentry configuration ko separate file mein rakhna useful hai.

```text
src/
│
├── config/
│   └── sentry.ts
│
├── components/
│   └── ErrorFallback.tsx
│
├── features/
│   ├── auth/
│   ├── products/
│   └── orders/
│
├── services/
│   ├── api.ts
│   └── error-handler.ts
│
├── hooks/
│
└── app/
```

### sentry.ts

```tsx
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,

  debug: __DEV__,

  environment: __DEV__
    ? "development"
    : "production",

  tracesSampleRate: __DEV__ ? 1.0 : 0.2,

  sendDefaultPii: false,
});

export default Sentry;
```

### error-handler.ts

```tsx
import * as Sentry from "@sentry/react-native";

export function reportError(error: unknown) {
  Sentry.captureException(error);
}
```

Usage:

```tsx
import { reportError } from "@/services/error-handler";

try {
  await performAction();
} catch (error) {
  reportError(error);
}
```

---

## 26. Best Practices

1. Application ke entry point par Sentry initialize karein.
2. Root component ko `Sentry.wrap()` se wrap karein.
3. Development aur production environments separate rakhein.
4. Production mein appropriate sampling rate use karein.
5. Source Maps upload properly configure karein.
6. Authentication tokens expose na karein.
7. Sensitive user data capture na karein.
8. API errors ko properly report karein.
9. Error Boundary implement karein.
10. Release Health monitor karein.
11. Production builds mein testing karein.
12. Duplicate errors capture karne se avoid karein.
13. User logout par Sentry user context clear karein.
14. Session Replay mein sensitive data mask karein.

---

## 27. Sentry vs Firebase Crashlytics

Dono tools mobile application monitoring ke liye use hote hain.

| Feature | Sentry | Firebase Crashlytics |
|---|---|---|
| Crash Reporting | Yes | Yes |
| JavaScript Errors | Yes | Supported |
| Native Crash Reporting | Yes | Yes |
| Performance Monitoring | Yes | Firebase Performance separate |
| Session Replay | Yes | No equivalent built-in replay |
| Breadcrumbs | Yes | Yes, through logs |
| Source Maps | Yes | Supported mapping workflows |
| Release Health | Yes | Crash-free metrics |
| React Native Support | Yes | Yes |

### Sentry Kab Use Karein?

- React Native applications
- Detailed error tracking
- Performance monitoring
- Session Replay
- Backend aur frontend tracing
- Production debugging

### Crashlytics Kab Use Karein?

- Firebase ecosystem
- Mobile crash reporting
- Crash-free user metrics
- Firebase-based application monitoring

---

## 28. Real-World Use Cases

### E-commerce Application

- Checkout errors
- Payment failures
- Product API failures
- Cart issues
- Slow product screens

### Food Ordering Application

- Restaurant loading errors
- Order placement failures
- Payment issues
- User authentication errors
- Location-related errors

### Social Media Application

- Feed loading issues
- Image upload errors
- Chat failures
- Navigation crashes
- Notification problems

### Banking Application

- Authentication errors
- Transaction failures
- API errors
- Application crashes

Banking applications mein privacy aur security requirements ko specially follow karna zaroori hai.

---

## 29. Learning Roadmap

Sentry seekhne ke liye ye sequence follow karein:

1. Sentry Introduction
2. Account and Project Setup
3. Installation
4. DSN Configuration
5. Sentry Initialization
6. Sentry.wrap()
7. Error Tracking
8. captureException()
9. captureMessage()
10. Error Boundary
11. API Error Monitoring
12. Breadcrumbs
13. User Context
14. Tags and Extra Context
15. Performance Monitoring
16. Navigation Monitoring
17. Session Replay
18. Release Health
19. Source Maps
20. Expo EAS Integration
21. Logging
22. Production Monitoring

### Practice Projects

- React Native Error Tracking App
- API Error Monitoring
- Expo Crash Reporting
- Performance Monitoring Dashboard
- Session Replay Integration

---

## 30. Official Documentation

Sentry ko detail mein seekhne ke liye official resources:

- Sentry Website: https://sentry.io/
- Expo Integration: https://docs.expo.dev/guides/using-sentry/
- React Native Documentation: https://docs.sentry.io/platforms/react-native/
- Sentry GitHub: https://github.com/getsentry/sentry-react-native
- Performance Monitoring: https://docs.sentry.io/platforms/react-native/tracing/
- Session Replay: https://docs.sentry.io/platforms/react-native/session-replay/

---

## 31. Final Summary

Sentry ek powerful monitoring platform hai jo React Native aur Expo applications mein errors, crashes aur performance issues identify karne mein help karta hai.

Iska main purpose production application ko monitor karna aur developers ko real-world problems debug karne ke liye useful information provide karna hai.

**Remember:**

- Error Tracking = Application errors capture karna.
- Crash Reporting = Application crashes monitor karna.
- Performance Monitoring = Slow operations identify karna.
- Breadcrumbs = User actions ka sequence record karna.
- Session Replay = User session ko visually review karna.
- Source Maps = Production errors ka original source identify karna.
- Release Health = Application versions ki stability monitor karna.