# Maestro – Complete React Native Expo Testing Guide

## 1. Maestro Kya Hai?

**Maestro** ek open-source UI Automation aur End-to-End (E2E) Testing framework hai, jo mobile aur web applications ko automatically test karne ke liye use hota hai.

React Native aur Expo applications mein Maestro ki madad se hum application ko bilkul real user ki tarah operate karke test kar sakte hain.

Example:

Suppose aapne ek Food Ordering application banayi hai.

Aap manually ye steps perform karte hain:

1. Application open karte hain.
2. Login screen par jate hain.
3. Email enter karte hain.
4. Password enter karte hain.
5. Login button press karte hain.
6. Restaurants screen open karte hain.
7. Kisi restaurant ko select karte hain.
8. Food cart mein add karte hain.
9. Checkout karte hain.

Maestro ye tamam steps automatically perform kar sakta hai aur verify kar sakta hai ke application expected behavior perform kar rahi hai ya nahi.

### Maestro Ke Main Features

1. Automated UI Testing
2. End-to-End Testing
3. YAML-Based Test Flows
4. Cross-Platform Testing
5. Android Testing
6. iOS Testing
7. React Native Testing
8. Expo Integration
9. Screenshot Capture
10. CI/CD Integration
11. Maestro Cloud
12. JavaScript Integration
13. Reusable Test Flows

---

## 2. E2E Testing Kya Hai?

E2E ka full form **End-to-End Testing** hai.

Iska matlab application ke complete user journey ko test karna.

Example:

```text
       Open Application
              |
              v
         Login Screen
              |
              v
        Enter Credentials
              |
              v
         Press Login
              |
              v
       Dashboard Screen
              |
              v
        Select Product
              |
              v
          Add to Cart
              |
              v
           Checkout
              |
              v
        Order Completed
```

Maestro is complete workflow ko automatically execute kar sakta hai.

### Testing Ki Different Types

| Testing | Purpose |
|---|---|
| Unit Testing | Individual functions test karna |
| Component Testing | Individual UI components test karna |
| Integration Testing | Multiple components ka interaction test karna |
| E2E Testing | Complete application workflow test karna |
| Regression Testing | Existing functionality dobara verify karna |
| Smoke Testing | Basic application functionality check karna |

Maestro mainly UI Automation aur E2E Testing ke liye use hota hai.

---

## 3. Maestro Kaise Kaam Karta Hai?

Maestro application ke internal code ko directly test nahi karta.

Ye device ke accessibility layer ke through application ko operate karta hai.

Example:

```text
        Maestro YAML File
               |
               v
          Maestro CLI
               |
               v
        Android / iOS Device
               |
               v
        Accessibility Layer
               |
               v
        React Native App
               |
               v
         User Interaction
               |
               v
        Result Verification
```

Maestro real user ki tarah:

- Screen par tap karta hai.
- Text input karta hai.
- Scroll karta hai.
- Buttons press karta hai.
- Screen par text verify karta hai.
- Navigation perform karta hai.

### Important Concept

Maestro ko React Native application ke andar koi separate JavaScript testing library install karne ki zaroorat nahi hoti.

Ye built application ko externally operate karta hai.

Isi wajah se same YAML flow ko Android aur iOS dono platforms par use kiya ja sakta hai.

---

## 4. Maestro Installation

Maestro CLI install karne ke liye:

### Linux / Ubuntu

Sabse pehle Java version check karein:

```bash
java -version
```

Maestro ke current CLI setup ke liye Java 17 ya higher required hai.

Agar Java installed nahi hai:

```bash
sudo apt update

sudo apt install openjdk-17-jdk
```

Verify:

```bash
java -version
```

Ab Maestro install karein:

```bash
curl -fsSL "https://get.maestro.mobile.dev" | bash
```

Terminal restart karein aur verify karein:

```bash
maestro --version
```

Help command:

```bash
maestro --help
```

### Android Setup

Android testing ke liye:

1. Android Studio install karein.
2. Android SDK configure karein.
3. Android Emulator create karein.
4. Emulator start karein.
5. ADB device connection verify karein.

Device check:

```bash
adb devices
```

Expected output:

```text
List of devices attached

emulator-5554    device
```

Agar emulator show nahi hota to Android SDK aur ADB configuration check karein.

### iOS Setup

iOS testing ke liye macOS aur Xcode required hain.

Linux machine par iOS Simulator locally run nahi kiya ja sakta.

iOS testing ke liye Mac ya suitable cloud testing environment use karein.

---

## 5. Maestro CLI Commands

Maestro terminal ke through tests execute karta hai.

Important commands:

### Version Check

```bash
maestro --version
```

### Help

```bash
maestro --help
```

### Run Test

```bash
maestro test flow.yaml
```

### Run Complete Folder

```bash
maestro test .maestro/
```

### Continuous Testing

```bash
maestro test --continuous .maestro/
```

Continuous mode mein flow files change hone par tests automatically rerun kiye ja sakte hain.

### Device Information

```bash
adb devices
```

### Start Device

```bash
maestro start-device
```

### Record Test

```bash
maestro record flow.yaml
```

### Maestro Cloud

```bash
maestro cloud app.apk .maestro/
```

Cloud testing ke liye account authentication aur compatible app artifact required hota hai.

---

## 6. Maestro Project Structure

Maestro ke tests ko application ke andar separate directory mein maintain karna recommended hai.

Example:

```text
MyExpoApp/
│
├── app/
│   ├── index.tsx
│   ├── login.tsx
│   └── profile.tsx
│
├── src/
│   ├── components/
│   ├── features/
│   ├── hooks/
│   └── services/
│
├── .maestro/
│   │
│   ├── config.yaml
│   │
│   ├── flows/
│   │   ├── login.yaml
│   │   ├── signup.yaml
│   │   ├── profile.yaml
│   │   └── checkout.yaml
│   │
│   ├── subflows/
│   │   ├── onboarding.yaml
│   │   └── authentication.yaml
│   │
│   └── regression/
│       ├── products.yaml
│       └── orders.yaml
│
├── package.json
├── app.json
└── README.md
```

### Folder Responsibilities

- `config.yaml`: Global Maestro configuration.
- `flows/`: Main test cases.
- `subflows/`: Reusable test sequences.
- `regression/`: Regression testing workflows.

---

## 7. First Maestro Test

Sabse pehle `.maestro` directory create karein:

```bash
mkdir -p .maestro
```

Ab `login.yaml` file create karein:

```yaml
appId: com.example.myapp

---

- launchApp

- assertVisible: "Welcome"

- tapOn: "Login"

- assertVisible: "Login Screen"
```

Run:

```bash
maestro test .maestro/login.yaml
```

Maestro:

1. Application launch karega.
2. Welcome text find karega.
3. Login button press karega.
4. Login Screen verify karega.

Agar koi step fail hota hai to Maestro failure details provide karega.

**Note:** `com.example.myapp` ko apni application ke actual Android package name ya iOS bundle identifier se replace karein.

---

# 8. YAML Syntax

Maestro tests YAML format mein likhe jate hain.

Example:

```yaml
appId: com.example.myapp

---

- launchApp

- tapOn: "Login"

- assertVisible: "Welcome Back"
```

### YAML Ke Important Elements

| Element | Description |
|---|---|
| `appId` | Application identifier |
| `---` | YAML document separator |
| `-` | Command list item |
| `launchApp` | Application launch |
| `tapOn` | Element tap |
| `assertVisible` | Element visible verify |
| `inputText` | Text input |
| `swipe` | Swipe gesture |

YAML mein indentation bohat important hai.

Incorrect indentation se flow parsing error aa sakta hai.

---

# 9. Important Maestro Commands

## 9.1 launchApp

Application launch karne ke liye:

```yaml
appId: com.example.myapp

---

- launchApp
```

Application ka state clear karne ke liye:

```yaml
- launchApp:
    clearState: true
```

Is se application ka local state clear ho sakta hai.

Agar data preserve karna ho:

```yaml
- launchApp:
    clearState: false
```

## 9.2 tapOn

Kisi button ya element ko press karne ke liye:

```yaml
- tapOn: "Login"
```

Text:

```yaml
- tapOn: "Submit"
```

Test ID:

```yaml
- tapOn:
    id: "login_button"
```

Coordinates:

```yaml
- tapOn:
    point: "50%,50%"
```

Coordinates ka use tab karein jab element ko accessibility selector se identify karna possible na ho.

## 9.3 inputText

Input field mein text enter karne ke liye:

```yaml
- tapOn: "Email"

- inputText: "test@example.com"
```

Password:

```yaml
- tapOn: "Password"

- inputText: "password123"
```

## 9.4 eraseText

Input field ka existing text remove karne ke liye:

```yaml
- eraseText: 20
```

Ye specified number of characters erase karne ki koshish karta hai.

## 9.5 assertVisible

Check karta hai ke element screen par visible hai ya nahi.

```yaml
- assertVisible: "Welcome"
```

Test ID:

```yaml
- assertVisible:
    id: "dashboard_title"
```

## 9.6 assertNotVisible

Verify karta hai ke koi element visible nahi hai.

```yaml
- assertNotVisible: "Login Screen"
```

## 9.7 assertTrue

Kisi expression ka result true verify karne ke liye:

```yaml
- assertTrue: ${1 + 1 == 2}
```

## 9.8 scroll

Screen ko scroll karne ke liye:

```yaml
- scroll
```

Direction specify karne ke liye:

```yaml
- scroll:
    direction: DOWN
    duration: 500
```

## 9.9 swipe

Swipe gesture perform karne ke liye:

```yaml
- swipe:
    direction: LEFT
```

Available directions:

- UP
- DOWN
- LEFT
- RIGHT

## 9.10 pressKey

Device key press karne ke liye:

```yaml
- pressKey: Back
```

Keyboard actions:

```yaml
- pressKey: Enter
```

## 9.11 waitForAnimationToEnd

Animation complete hone ka wait karne ke liye:

```yaml
- waitForAnimationToEnd
```

## 9.12 takeScreenshot

Screenshot capture karne ke liye:

```yaml
- takeScreenshot: login-screen
```

Ye testing aur debugging ke liye useful hai.

---

# 10. React Native testID

React Native applications mein `testID` Maestro ke liye bohat important hai.

Example:

```tsx
import { View, Text, TextInput, Pressable } from "react-native";

export default function LoginScreen() {
  return (
    <View>
      <Text>Login</Text>

      <TextInput
        testID="email_input"
        placeholder="Enter Email"
      />

      <TextInput
        testID="password_input"
        placeholder="Enter Password"
        secureTextEntry
      />

      <Pressable testID="login_button">
        <Text>Login</Text>
      </Pressable>
    </View>
  );
}
```

Maestro test:

```yaml
appId: com.example.myapp

---

- launchApp

- tapOn:
    id: "email_input"

- inputText: "test@example.com"

- tapOn:
    id: "password_input"

- inputText: "password123"

- tapOn:
    id: "login_button"
```

### testID Kyun Important Hai?

Agar aap visible text ke through element select karte hain:

```yaml
- tapOn: "Login"
```

Aur future mein button ka text change ho jaye:

```text
Login → Sign In
```

To test fail ho sakta hai.

Lekin agar aap `testID` use karte hain:

```yaml
- tapOn:
    id: "login_button"
```

To button ka visible text change hone ke bawajood selector stable reh sakta hai.

**Best Practice:** Important interactive elements ko unique `testID` assign karein.

---

# 11. Complete Login Testing

React Native Login Screen:

```tsx
import React from "react";
import {
  View,
  Text,
  TextInput,
  Pressable,
} from "react-native";

export default function LoginScreen() {
  return (
    <View>
      <Text>Welcome Back</Text>

      <TextInput
        testID="email_input"
        placeholder="Email"
      />

      <TextInput
        testID="password_input"
        placeholder="Password"
        secureTextEntry
      />

      <Pressable testID="login_button">
        <Text>Login</Text>
      </Pressable>
    </View>
  );
}
```

Maestro Flow:

`.maestro/flows/login.yaml`

```yaml
appId: com.example.myapp

---

- launchApp:
    clearState: true

- assertVisible: "Welcome Back"

- tapOn:
    id: "email_input"

- inputText: "test@example.com"

- tapOn:
    id: "password_input"

- inputText: "password123"

- tapOn:
    id: "login_button"

- assertVisible: "Dashboard"
```

Is test mein login workflow automatically execute hota hai.

**Note:** Ye example assume karta hai ke successful login ke baad Dashboard screen display hoti hai.

---

# 12. Signup Testing

Signup form test karne ke liye:

```yaml
appId: com.example.myapp

---

- launchApp

- tapOn: "Create Account"

- assertVisible: "Sign Up"

- tapOn:
    id: "name_input"

- inputText: "Hassan Butt"

- tapOn:
    id: "email_input"

- inputText: "hassan@example.com"

- tapOn:
    id: "password_input"

- inputText: "Password123"

- tapOn:
    id: "signup_button"

- assertVisible: "Account Created"
```

Is se signup workflow verify kiya ja sakta hai.

---

# 13. Conditional Testing

Kabhi application ki state different ho sakti hai.

Example:

- First launch par onboarding show hoti hai.
- Next launch par onboarding show nahi hoti.
- Kabhi permission dialog appear hota hai.
- Kabhi session already authenticated hota hai.

Maestro mein conditional flow ke liye `runFlow` aur `when` use kar sakte hain.

Example:

```yaml
appId: com.example.myapp

---

- launchApp

- runFlow:
    when:
      visible: "Get Started"
    commands:
      - tapOn: "Get Started"

- assertVisible: "Login"
```

Iska matlab:

Agar `Get Started` visible ho to button press karo.

Agar visible nahi ho to next command execute karo.

---

# 14. Reusable Subflows

Agar multiple tests mein login process repeat hota hai to usko separate file mein maintain kar sakte hain.

Structure:

```text
.maestro/
│
├── flows/
│   ├── products.yaml
│   └── checkout.yaml
│
└── subflows/
    └── login.yaml
```

`subflows/login.yaml`:

```yaml
appId: com.example.myapp

---

- tapOn:
    id: "email_input"

- inputText: "test@example.com"

- tapOn:
    id: "password_input"

- inputText: "password123"

- tapOn:
    id: "login_button"

- assertVisible: "Dashboard"
```

Main flow:

`flows/products.yaml`

```yaml
appId: com.example.myapp

---

- launchApp

- runFlow: ../subflows/login.yaml

- tapOn: "Products"

- assertVisible: "Product List"
```

Is approach se code duplication kam hoti hai.

---

# 15. Variables

Maestro flows mein variables use kar sakte hain.

Example:

```yaml
appId: com.example.myapp

env:
  EMAIL: test@example.com
  PASSWORD: password123

---

- launchApp

- tapOn:
    id: "email_input"

- inputText: ${EMAIL}

- tapOn:
    id: "password_input"

- inputText: ${PASSWORD}

- tapOn:
    id: "login_button"
```

Variable syntax:

```yaml
${VARIABLE_NAME}
```

### CLI Environment Variables

Command line se variables provide kar sakte hain:

```bash
maestro test \
  -e EMAIL=test@example.com \
  -e PASSWORD=password123 \
  .maestro/flows/login.yaml
```

Production credentials ko YAML files ya Git repository mein hardcode na karein.

---

# 16. JavaScript Integration

Maestro YAML flows ke andar JavaScript expressions use kar sakta hai.

Example:

```yaml
appId: com.example.myapp

---

- evalScript: ${output.total = 100 + 200}

- assertTrue: ${output.total == 300}
```

### Random Data Generate Karna

```yaml
- evalScript: ${output.randomEmail = 'user' + Date.now() + '@example.com'}

- inputText: ${output.randomEmail}
```

### JavaScript Scripts

Complex logic ke liye `runScript` command aur separate JavaScript files use kar sakte hain.

Example:

```javascript
// generate.js

const randomNumber = Math.floor(
  Math.random() * 10000
);

output.email = `user${randomNumber}@example.com`;
```

Flow:

```yaml
appId: com.example.myapp

---

- runScript: generate.js

- tapOn:
    id: "email_input"

- inputText: ${output.email}
```

---

# 17. Loop Testing

Agar aap multiple records ya repeated actions test karna chahte hain to loops use kar sakte hain.

Example:

```yaml
appId: com.example.myapp

---

- repeat:
    times: 3
    commands:
      - tapOn: "Add to Cart"
```

Is se button 3 times press hoga.

### Repeat While

Condition ke mutabiq repeat karne ke liye `while` option bhi use kiya ja sakta hai.

Example:

```yaml
- repeat:
    while:
      visible: "Load More"
    commands:
      - tapOn: "Load More"
```

Loop ko carefully configure karein taake unnecessary infinite execution na ho.

---

# 18. Scroll Until Visible

Agar list mein kisi specific item ko find karna ho:

```yaml
- scrollUntilVisible:
    element:
      id: "product_20"
    direction: DOWN
```

Ye automatically scroll karta hai jab tak target element visible na ho jaye.

Use cases:

- Product lists
- Long forms
- Settings screens
- Notifications
- Chat history

---

# 19. Permission Testing

Mobile applications mein permissions important hoti hain.

Example:

- Camera
- Location
- Notifications
- Photos
- Microphone

Maestro system permission dialogs ke saath bhi interact kar sakta hai.

Example:

```yaml
appId: com.example.myapp

---

- launchApp

- runFlow:
    when:
      visible: "Allow"
    commands:
      - tapOn: "Allow"
```

Actual permission dialog ka text Android aur iOS versions ke mutabiq different ho sakta hai.

Isliye platform-specific tests mein exact visible text verify karein.

---

# 20. Deep Linking Testing

Maestro ke `openLink` command se application ke deep links test kar sakte hain.

Example:

```yaml
appId: com.example.myapp

---

- launchApp

- openLink: "myapp://products/123"

- assertVisible: "Product Details"
```

Use cases:

- Product detail links
- Email verification links
- Password reset links
- Payment redirects
- Notification navigation

---

# 21. Expo Integration

Maestro React Native Expo applications ke saath compatible hai.

Expo Go, development builds aur EAS builds ke saath testing possible hai.

### Expo Go

Expo Go mein custom app identifier ke saath normal `launchApp` use nahi hota, kyunke application Expo Go container ke andar run hoti hai.

Development server start karein:

```bash
npx expo start
```

Maestro flow mein development URL open kar sakte hain:

```yaml
appId: host.exp.Exponent

---

- openLink: "exp://127.0.0.1:8081"
```

Device aur development server ke network configuration ke mutabiq URL change ho sakta hai.

### Development Build

Development build ke liye:

```bash
npx expo install expo-dev-client
```

Build:

```bash
eas build --profile development --platform android
```

Build install karne ke baad actual application identifier ke saath flow run karein.

```yaml
appId: com.example.myapp

---

- launchApp

- assertVisible: "Welcome"
```

### Production Build

Production-like testing ke liye:

```bash
eas build --profile production --platform android
```

APK ya compatible application artifact ko emulator par install karke Maestro tests run karein.

---

# 22. Maestro Configuration

Global settings ke liye `.maestro/config.yaml` use kar sakte hain.

Example:

```yaml
appId: com.example.myapp

---
```

Flow-specific settings aur global configuration ke liye official configuration reference check karein.

Configuration mein environment, execution behavior aur test-related settings organize ki ja sakti hain.

---

# 23. Assertions

Assertions ka purpose expected result verify karna hai.

### Text Visible

```yaml
- assertVisible: "Welcome"
```

### Text Not Visible

```yaml
- assertNotVisible: "Error"
```

### Element By ID

```yaml
- assertVisible:
    id: "profile_name"
```

### Multiple Assertions

```yaml
- assertVisible: "Dashboard"

- assertVisible: "Products"

- assertVisible: "Orders"

- assertVisible: "Profile"
```

Agar required element visible na ho to test fail ho sakta hai.

---

# 24. Screenshot and Video Recording

Testing ke waqt screenshots capture karna debugging ke liye useful hai.

```yaml
- takeScreenshot: dashboard
```

Complete flow recording ke liye:

```bash
maestro record .maestro/flows/login.yaml
```

Is se test execution ki recording generate ki ja sakti hai.

Use cases:

- Bug reports
- QA documentation
- Test evidence
- Client demonstrations
- Regression analysis

---

# 25. Maestro Studio

Maestro Studio ek visual testing environment hai.

Iski madad se YAML commands manually likhne ke bajaye application screen inspect karke test flows create kar sakte hain.

### Maestro Studio Features

1. Visual Screen Inspection
2. Device Connection
3. Element Selection
4. YAML Generation
5. Live Test Execution
6. Flow Debugging

Official Studio:

https://maestro.dev/

---

# 26. Maestro Cloud

Maestro Cloud ek cloud-based testing platform hai.

Iski madad se multiple devices aur configurations par tests execute kar sakte hain.

Example:

```text
          GitHub Repository
                 |
                 v
             CI Pipeline
                 |
                 v
           Build APK / App
                 |
                 v
            Maestro Cloud
                 |
        +--------+--------+
        |                 |
        v                 v
    Android            iOS
    Testing           Testing
        |                 |
        v                 v
      Results           Results
        |                 |
        +--------+--------+
                 |
                 v
           Test Report
```

### Cloud Testing Benefits

- Multiple device testing
- Parallel execution
- Centralized reports
- CI/CD integration
- Scalable test execution

Basic CLI example:

```bash
maestro cloud app.apk .maestro/
```

Cloud account aur project configuration ke mutabiq additional options bhi required ho sakte hain.

---

# 27. CI/CD Integration

Maestro ko GitHub Actions ke saath integrate kar sakte hain.

Example workflow:

`.github/workflows/mobile-tests.yml`

```yaml
name: Mobile E2E Tests

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  maestro-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Install Maestro
        run: |
          curl -fsSL "https://get.maestro.mobile.dev" | bash

      - name: Add Maestro to PATH
        run: echo "$HOME/.maestro/bin" >> $GITHUB_PATH

      - name: Run Maestro Tests
        run: |
          maestro test .maestro/
```

**Important:** Ye basic workflow example hai. Real CI setup mein Android emulator ya Maestro Cloud configure karna bhi zaroori hai. Sirf CLI install karne se test device automatically available nahi hota.

---

# 28. Maestro vs Detox vs Appium

| Feature | Maestro | Detox | Appium |
|---|---|---|---|
| Testing Type | E2E UI | E2E | E2E UI |
| Language | YAML + JavaScript | JavaScript / TypeScript | Multiple languages |
| Setup | Simple | More setup | More setup |
| React Native | Supported | Strong support | Supported |
| Expo | Supported | Additional configuration | Supported |
| Cross Platform | Yes | Primarily mobile | Yes |
| Device Interaction | Accessibility layer | App instrumentation | WebDriver |
| Test Creation | Simple YAML | Code-based | Code-based |

### Maestro Kab Use Karein?

- Expo application testing
- React Native E2E testing
- Login aur signup workflows
- Checkout testing
- Regression testing
- Automated UI testing

### Detox Kab Use Karein?

- React Native application ke deeply integrated E2E tests
- JavaScript/TypeScript-based test workflows
- More control over app testing environment

### Appium Kab Use Karein?

- Multiple application frameworks
- Cross-platform automation
- Complex enterprise testing requirements
- Web aur mobile automation

---

# 29. Common Errors

### Error 1: No Devices Found

Check:

```bash
adb devices
```

Solution:

- Android emulator start karein.
- ADB configuration verify karein.
- Device connection check karein.

### Error 2: Application Not Found

Check karein:

```yaml
appId: com.example.myapp
```

Actual package name ya bundle identifier use karein.

### Error 3: Element Not Found

Example:

```yaml
- tapOn: "Login"
```

Possible reasons:

- Text different hai.
- Element screen par visible nahi.
- Screen load nahi hui.
- Accessibility identifier missing hai.

Solution:

React Native component mein `testID` add karein:

```tsx
<Pressable testID="login_button">
  <Text>Login</Text>
</Pressable>
```

Maestro:

```yaml
- tapOn:
    id: "login_button"
```

### Error 4: Test Flaky Hai

Possible reasons:

- Network delay
- Animation
- Dynamic content
- Permission dialogs
- Incorrect selectors

Solution:

- Stable `testID` use karein.
- Assertions add karein.
- Conditional flows use karein.
- Appropriate waits use karein.
- Tests ko independent banayein.

### Error 5: App Launch Nahi Hoti

Check:

- Application installed hai?
- Correct package identifier hai?
- Device connected hai?
- Build compatible hai?

---

# 30. Best Practices

1. Har important UI element ko unique `testID` dein.
2. Tests ko small aur independent rakhein.
3. Login jaise common workflows ke liye subflows banayein.
4. Test credentials ko environment variables mein rakhein.
5. Har important action ke baad assertions use karein.
6. Hardcoded coordinates avoid karein.
7. Unnecessary fixed waits avoid karein.
8. Permission dialogs test karein.
9. Android aur iOS dono par test karein.
10. CI/CD pipeline mein E2E tests run karein.
11. Screenshots aur recordings se failures debug karein.
12. Production-like builds mein tests execute karein.
13. Critical user journeys ko priority dein.

---

# 31. Real-World Projects

### Food Ordering Application

Maestro se ye workflows test kar sakte hain:

- Login
- Restaurant listing
- Restaurant details
- Food selection
- Add to cart
- Checkout
- Order confirmation

### E-commerce Application

- User registration
- Product search
- Product details
- Wishlist
- Cart
- Payment
- Order history

### Social Media Application

- Signup
- Login
- Create post
- Upload image
- Like post
- Add comment
- Follow user

### Banking Application

- Authentication
- Account overview
- Transaction history
- Transfer workflow
- Confirmation screens

Banking applications mein test environments aur dummy financial data use karein.

---

# 32. Learning Roadmap

Maestro seekhne ke liye ye sequence follow karein:

1. E2E Testing Fundamentals
2. Maestro Introduction
3. Maestro Installation
4. Android Emulator Setup
5. YAML Syntax
6. First Test Flow
7. `launchApp`
8. `tapOn`
9. `inputText`
10. `assertVisible`
11. `assertNotVisible`
12. `scroll`
13. `swipe`
14. `testID`
15. Login Testing
16. Signup Testing
17. Conditional Testing
18. Variables
19. JavaScript Integration
20. Reusable Subflows
21. Permission Testing
22. Deep Linking
23. Screenshot Capture
24. Video Recording
25. Expo Integration
26. Maestro Cloud
27. GitHub Actions Integration
28. Regression Testing

### Practice Projects

- Login E2E Test
- Signup E2E Test
- Product Listing Test
- Food Ordering Test
- Shopping Cart Test
- Payment Workflow Test
- Complete Expo Application Test Suite

---

# 33. Official Documentation

Maestro ko detail mein seekhne ke liye official resources:

- Official Website: https://maestro.dev/
- Documentation: https://docs.maestro.dev/
- Quick Start: https://docs.maestro.dev/get-started/quickstart
- React Native Integration: https://docs.maestro.dev/get-started/supported-platform/react-native
- Maestro CLI: https://docs.maestro.dev/maestro-cli
- Maestro Flows: https://docs.maestro.dev/flows
- Maestro Cloud: https://docs.maestro.dev/maestro-cloud
- GitHub Repository: https://github.com/mobile-dev-inc/maestro

---

# 34. Final Summary

Maestro ek powerful open-source UI Automation aur E2E Testing framework hai jo React Native aur Expo applications ko automatically test karne ke liye use hota hai.

Iska sabse important concept **YAML-Based Flows** hai, jisme hum simple commands likh kar real user interactions automate kar sakte hain.

**Remember:**

- Maestro = UI Automation Framework
- E2E Testing = Complete user journey testing
- YAML = Test flows define karne ka format
- `launchApp` = Application launch
- `tapOn` = Element click
- `inputText` = Text enter
- `assertVisible` = UI verify
- `testID` = Stable element identification
- Subflows = Reusable test sequences
- Maestro Cloud = Cloud-based test execution
- CI/CD = Automated testing pipeline

Agar aap React Native ya Expo mein production-level application develop kar rahe hain, to Maestro critical user workflows ko automatically verify karne ke liye bohat useful tool hai.