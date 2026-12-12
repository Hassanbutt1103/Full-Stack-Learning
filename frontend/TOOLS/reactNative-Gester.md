# React Native Gesture Handler – Complete Guide

## 1. React Native Gesture Handler Kya Hai?

React Native Gesture Handler (RNGH) aik powerful library hai jo React Native applications mein touch interactions aur gestures handle karne ke liye use hoti hai.

Mobile applications mein users different gestures perform karte hain, jaise:

- Tap
- Double Tap
- Long Press
- Swipe
- Pan
- Pinch
- Rotation
- Drag and Drop

React Native Gesture Handler in interactions ko efficiently detect aur handle karne ke liye APIs provide karta hai.

Ye native gesture recognition capabilities use karta hai, jiski wajah se complex touch interactions smoothly handle ki ja sakti hain.

### Example

Suppose hum Instagram jaisi application bana rahe hain.

User:
- Image par double tap karta hai to like hoti hai.
- Image par pinch karta hai to zoom hoti hai.
- Image ko drag karta hai to position change hoti hai.
- Story par tap karta hai to next story open hoti hai.
- Screen par long press karta hai to additional options appear hote hain.

Ye tamam interactions Gesture Handler se implement ki ja sakti hain.

### Main Features

1. Tap Gestures
2. Double Tap Gestures
3. Long Press Gestures
4. Pan Gestures
5. Swipe Gestures
6. Pinch Gestures
7. Rotation Gestures
8. Gesture Composition
9. Simultaneous Gestures
10. Sequential Gestures
11. Reanimated Integration
12. Native Gesture Recognition

---

# 2. Installation

Expo project mein Gesture Handler install karne ke liye:

```bash
npx expo install react-native-gesture-handler
```

Agar aap Reanimated ke saath use kar rahe hain:

```bash
npx expo install react-native-reanimated react-native-worklets
```

Expo compatible package versions automatically install karega.

### Import

```tsx
import {
  Gesture,
  GestureDetector,
} from 'react-native-gesture-handler';
```

### Official Documentation

https://docs.swmansion.com/react-native-gesture-handler/

---

# 3. Gesture Handler Setup

Gesture Handler use karne ke liye application ko `GestureHandlerRootView` ke andar wrap karna chahiye.

### App.tsx

```tsx
import { GestureHandlerRootView } from 'react-native-gesture-handler';

import { View, Text } from 'react-native';

export default function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <View>
        <Text>Hello World</Text>
      </View>
    </GestureHandlerRootView>
  );
}
```

### Expo Router Setup

Agar Expo Router use kar rahe hain:

`app/_layout.tsx`

```tsx
import { Stack } from 'expo-router';

import {
  GestureHandlerRootView,
} from 'react-native-gesture-handler';

export default function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <Stack />
    </GestureHandlerRootView>
  );
}
```

### GestureHandlerRootView Kya Hai?

Ye root container provide karta hai jiske andar Gesture Handler gestures recognize karta hai.

Iske baghair gestures properly work nahi kar sakte.

**Important:** Agar application mein multiple screens hain to root level par aik `GestureHandlerRootView` use karna generally sufficient hota hai.

---

# 4. Gesture Handler Architecture

Gesture Handler mein modern API ke andar do important concepts hain:

### 1. Gesture

`Gesture` object gesture ki configuration define karta hai.

Example:

```tsx
const tap = Gesture.Tap();
```

### 2. GestureDetector

`GestureDetector` gesture ko kisi React Native component ke saath attach karta hai.

Example:

```tsx
<GestureDetector gesture={tap}>
  <View>
    <Text>Tap Me</Text>
  </View>
</GestureDetector>
```

### Basic Flow

```text
User Touch
    |
    v
Gesture Recognition
    |
    v
Gesture Configuration
    |
    v
GestureDetector
    |
    v
Callback Execution
    |
    v
UI Update
```

---

# 5. Gesture States

Gesture Handler gestures different states se guzarti hain.

| State | Description |
|---|---|
| UNDETERMINED | Initial state |
| BEGAN | Gesture start hone ki process |
| ACTIVE | Gesture successfully recognize ho gayi |
| END | Active gesture successfully finish hui |
| FAILED | Gesture recognize nahi hui |
| CANCELLED | Gesture cancel ho gayi |

### Example

User screen par finger rakhta hai:

```text
UNDETERMINED
      |
      v
    BEGAN
      |
      v
    ACTIVE
      |
      v
     END
```

Agar gesture recognize nahi hoti to FAILED state bhi aa sakti hai.

---

# 6. Tap Gesture

Tap Gesture detect karti hai jab user kisi component ko tap karta hai.

### Example

```tsx
import {
  Gesture,
  GestureDetector,
} from 'react-native-gesture-handler';

import { View, Text } from 'react-native';

export default function App() {
  const tap = Gesture.Tap()
    .onStart(() => {
      console.log('User Started Tapping');
    })
    .onEnd(() => {
      console.log('Tap Completed');
    });

  return (
    <GestureDetector gesture={tap}>
      <View
        style={{
          padding: 30,
          backgroundColor: 'blue',
        }}
      >
        <Text style={{ color: 'white' }}>
          Tap Me
        </Text>
      </View>
    </GestureDetector>
  );
}
```

### Important Methods

| Method | Description |
|---|---|
| onBegin() | Gesture begin hone par |
| onStart() | Gesture active hone par |
| onEnd() | Gesture complete hone par |
| onFinalize() | Gesture end, fail ya cancel hone par |

---

# 7. Double Tap Gesture

Double Tap tab detect hota hai jab user short interval mein do baar tap karta hai.

Instagram mein image like karne ke liye double tap common example hai.

### Example

```tsx
const doubleTap = Gesture.Tap()
  .numberOfTaps(2)
  .onEnd(() => {
    console.log('Double Tap Detected');
  });
```

### Complete Component

```tsx
import {
  Gesture,
  GestureDetector,
} from 'react-native-gesture-handler';

import { View, Text } from 'react-native';

export default function App() {
  const doubleTap = Gesture.Tap()
    .numberOfTaps(2)
    .onEnd(() => {
      console.log('Image Liked!');
    });

  return (
    <GestureDetector gesture={doubleTap}>
      <View
        style={{
          flex: 1,
          justifyContent: 'center',
          alignItems: 'center',
        }}
      >
        <Text>Double Tap to Like</Text>
      </View>
    </GestureDetector>
  );
}
```

---

# 8. Long Press Gesture

Long Press tab detect hota hai jab user kisi component par specified duration tak finger hold karta hai.

### Example

```tsx
const longPress = Gesture.LongPress()
  .minDuration(800)
  .onStart(() => {
    console.log('Long Press Detected');
  });
```

### Configuration

```tsx
Gesture.LongPress()
  .minDuration(1000)
  .maxDistance(10);
```

| Property | Description |
|---|---|
| minDuration | Minimum hold duration |
| maxDistance | Finger movement ki maximum distance |
| numberOfPointers | Required fingers |

### Use Cases

- Context menus
- Delete options
- Message selection
- Image preview
- Reordering lists

---

# 9. Pan Gesture

Pan Gesture kisi element ko drag aur move karne ke liye use hoti hai.

Example:

- Cards drag karna.
- Bottom sheet move karna.
- Floating buttons move karna.
- Drag and drop interface.

### Example

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
} from 'react-native-reanimated';

import {
  Gesture,
  GestureDetector,
} from 'react-native-gesture-handler';

export default function App() {
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);

  const pan = Gesture.Pan()
    .onUpdate((event) => {
      translateX.value = event.translationX;
      translateY.value = event.translationY;
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.value },
      { translateY: translateY.value },
    ],
  }));

  return (
    <GestureDetector gesture={pan}>
      <Animated.View
        style={[
          {
            width: 100,
            height: 100,
            backgroundColor: 'blue',
          },
          animatedStyle,
        ]}
      />
    </GestureDetector>
  );
}
```

### Pan Gesture Properties

| Property | Description |
|---|---|
| translationX | Horizontal movement |
| translationY | Vertical movement |
| velocityX | Horizontal movement speed |
| velocityY | Vertical movement speed |
| x | Current local X position |
| y | Current local Y position |

### Important Methods

```tsx
Gesture.Pan()
  .onBegin(() => {})
  .onStart(() => {})
  .onUpdate((event) => {})
  .onEnd((event) => {})
  .onFinalize(() => {});
```

---

# 10. Swipe Gesture

Swipe Gesture aik particular direction mein quick movement detect karne ke liye use hoti hai.

Swipe functionality different interfaces mein useful hai.

### Example

```tsx
const swipe = Gesture.Pan()
  .activeOffsetX([-20, 20])
  .onEnd((event) => {
    if (event.translationX > 100) {
      console.log('Swipe Right');
    }

    if (event.translationX < -100) {
      console.log('Swipe Left');
    }
  });
```

### Swipe Directions

- Swipe Left
- Swipe Right
- Swipe Up
- Swipe Down

### Use Cases

- Story navigation
- Carousel
- Card dismissal
- Drawer navigation
- Image gallery

**Note:** Swipe ke liye modern Gesture API mein `Gesture.Pan()` configure karna common approach hai.

---

# 11. Pinch Gesture

Pinch Gesture two fingers ke through element ko zoom in aur zoom out karne ke liye use hoti hai.

Example:

User image par do fingers rakhta hai aur unhein door karta hai.

Image zoom in ho jati hai.

Fingers paas laane par zoom out hoti hai.

### Example

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
} from 'react-native-reanimated';

import {
  Gesture,
  GestureDetector,
} from 'react-native-gesture-handler';

export default function App() {
  const scale = useSharedValue(1);

  const pinch = Gesture.Pinch()
    .onUpdate((event) => {
      scale.value = event.scale;
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      {
        scale: scale.value,
      },
    ],
  }));

  return (
    <GestureDetector gesture={pinch}>
      <Animated.View
        style={[
          {
            width: 200,
            height: 200,
            backgroundColor: 'blue',
          },
          animatedStyle,
        ]}
      />
    </GestureDetector>
  );
}
```

### Pinch Properties

| Property | Description |
|---|---|
| scale | Current scale |
| velocity | Scale change ki speed |
| focalX | Gesture focal point X |
| focalY | Gesture focal point Y |

### Use Cases

- Image zoom
- Map zoom
- Document viewer
- Photo editor

---

# 12. Rotation Gesture

Rotation Gesture two fingers ki help se element rotate karne ke liye use hoti hai.

### Example

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
} from 'react-native-reanimated';

import {
  Gesture,
  GestureDetector,
} from 'react-native-gesture-handler';

export default function App() {
  const rotation = useSharedValue(0);

  const rotate = Gesture.Rotation()
    .onUpdate((event) => {
      rotation.value = event.rotation;
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      {
        rotate: `${rotation.value}rad`,
      },
    ],
  }));

  return (
    <GestureDetector gesture={rotate}>
      <Animated.View
        style={[
          {
            width: 150,
            height: 150,
            backgroundColor: 'blue',
          },
          animatedStyle,
        ]}
      />
    </GestureDetector>
  );
}
```

### Rotation Properties

- rotation
- anchorX
- anchorY
- velocity

**Important:** Rotation Gesture ka angle radians mein hota hai, is liye React Native transform mein `rad` use kiya gaya hai.

---

# 13. Fling Gesture

Fling Gesture fast directional movement detect karne ke liye use hoti hai.

### Example

```tsx
const fling = Gesture.Fling()
  .direction(
    Directions.RIGHT
  )
  .onStart(() => {
    console.log('Right Fling Detected');
  });
```

Required import:

```tsx
import {
  Gesture,
  Directions,
} from 'react-native-gesture-handler';
```

### Use Cases

- Fast card switching
- Gallery navigation
- Quick directional actions
- Custom swipe navigation

---

# 14. Force Touch Gesture

Force Touch gesture pressure-based interaction ke liye use hoti hai.

```tsx
const forceTouch = Gesture.ForceTouch()
  .onChange((event) => {
    console.log(event.force);
  });
```

Iska support device hardware aur platform par depend karta hai.

Is liye is gesture ko essential functionality ke liye use karne se pehle device compatibility check karni chahiye.

---

# 15. Gesture Composition

Gesture Composition ka matlab multiple gestures ko combine karna hai.

Kabhi aik component par multiple gestures required hoti hain.

Example:

Aik image:
- Tap se select ho.
- Double tap se like ho.
- Pan se move ho.
- Pinch se zoom ho.
- Rotation se rotate ho.

Gesture Handler iske liye composition APIs provide karta hai.

### Main Composition Methods

1. Gesture.Race()
2. Gesture.Simultaneous()
3. Gesture.Exclusive()

---

## 15.1 Gesture.Race()

`Gesture.Race()` multiple gestures mein se jo gesture pehle activate hoti hai usko priority deta hai.

Example:

```tsx
const tap = Gesture.Tap()
  .onStart(() => {
    console.log('Tap');
  });

const pan = Gesture.Pan()
  .onStart(() => {
    console.log('Pan');
  });

const composed = Gesture.Race(
  tap,
  pan
);
```

Agar pan activate ho jaye to competing tap gesture cancel ho sakti hai.

### Use Cases

- Tap vs Drag
- Selection vs Movement
- Interactive Cards

---

## 15.2 Gesture.Simultaneous()

`Gesture.Simultaneous()` multiple gestures ko aik saath recognize karne ki permission deta hai.

Example:

```tsx
const pan = Gesture.Pan()
  .onUpdate((event) => {
    translateX.value = event.translationX;
  });

const pinch = Gesture.Pinch()
  .onUpdate((event) => {
    scale.value = event.scale;
  });

const composed = Gesture.Simultaneous(
  pan,
  pinch
);
```

Ab user aik saath image ko move aur zoom kar sakta hai.

### Use Cases

- Image editor
- Map application
- Photo viewer
- Canvas editor

---

## 15.3 Gesture.Exclusive()

`Gesture.Exclusive()` gestures ko priority order mein recognize karta hai.

Example:

```tsx
const singleTap = Gesture.Tap()
  .numberOfTaps(1)
  .onEnd(() => {
    console.log('Single Tap');
  });

const doubleTap = Gesture.Tap()
  .numberOfTaps(2)
  .onEnd(() => {
    console.log('Double Tap');
  });

const composed = Gesture.Exclusive(
  doubleTap,
  singleTap
);
```

Is example mein double tap ko single tap se higher priority di gayi hai.

### Difference

| Method | Behavior |
|---|---|
| Race | Jo pehle activate ho, woh win karti hai |
| Simultaneous | Multiple gestures saath chal sakti hain |
| Exclusive | Priority-based recognition |

---

# 16. Gesture Relations

Gesture relations ka purpose different gestures ke darmiyan coordination establish karna hai.

### requireExternalGestureToFail()

Aik gesture ko tab tak wait karwata hai jab tak external gesture fail na ho jaye.

```tsx
const parentGesture = Gesture.Tap();

const childGesture = Gesture.Tap()
  .requireExternalGestureToFail(parentGesture);
```

### simultaneousWithExternalGesture()

Do gestures ko simultaneously recognize karne ki permission deta hai.

```tsx
const pan = Gesture.Pan()
  .simultaneousWithExternalGesture(pinch);
```

### blockExternalGesture()

External gesture ko block karta hai jab current gesture activate ho.

```tsx
const pan = Gesture.Pan()
  .blockExternalGesture(scrollGesture);
```

In relations ka use nested scroll views, carousels aur complex gesture interfaces mein hota hai.

---

# 17. Gesture Handler with Reanimated

Gesture Handler aur Reanimated aksar aik saath use hote hain.

Gesture Handler user interactions detect karta hai.

Reanimated animated values aur UI updates manage karta hai.

### Architecture

```text
User Interaction
       |
       v
Gesture Handler
       |
       v
Gesture Events
       |
       v
Reanimated Worklets
       |
       v
Shared Values
       |
       v
Animated Styles
       |
       v
UI Update
```

### Responsibilities

| Library | Responsibility |
|---|---|
| Gesture Handler | Touch and Gesture Recognition |
| Reanimated | Animation Execution |
| Shared Values | Animated State |
| Worklets | UI Runtime Calculations |

### Combined Example

```tsx
const pan = Gesture.Pan()
  .onUpdate((event) => {
    translateX.value = event.translationX;
    translateY.value = event.translationY;
  });

const animatedStyle = useAnimatedStyle(() => ({
  transform: [
    { translateX: translateX.value },
    { translateY: translateY.value },
  ],
}));
```

---

# 18. Gesture Event Properties

Har gesture ke apne event properties hote hain.

### Common Properties

| Property | Description |
|---|---|
| x | Local X coordinate |
| y | Local Y coordinate |
| absoluteX | Screen X coordinate |
| absoluteY | Screen Y coordinate |
| numberOfPointers | Active fingers |
| pointerType | Pointer type |
| state | Gesture state |

### Pan-Specific Properties

```tsx
event.translationX
event.translationY

event.velocityX
event.velocityY
```

### Pinch-Specific Properties

```tsx
event.scale
event.velocity
event.focalX
event.focalY
```

### Rotation-Specific Properties

```tsx
event.rotation
event.velocity
event.anchorX
event.anchorY
```

---

# 19. Gesture Configuration

Gesture Handler gestures ko configure karne ke liye different methods provide karta hai.

### Minimum Distance

```tsx
const pan = Gesture.Pan()
  .minDistance(10);
```

Gesture activate hone se pehle minimum movement required hogi.

### Active Offset X

```tsx
const pan = Gesture.Pan()
  .activeOffsetX([-20, 20]);
```

Horizontal movement ke liye activation threshold define karta hai.

### Active Offset Y

```tsx
const pan = Gesture.Pan()
  .activeOffsetY([-20, 20]);
```

Vertical movement ke liye activation threshold define karta hai.

### Enable / Disable Gesture

```tsx
const tap = Gesture.Tap()
  .enabled(true);
```

### Max Duration

```tsx
const tap = Gesture.Tap()
  .maxDuration(300);
```

### Number of Pointers

```tsx
const pan = Gesture.Pan()
  .minPointers(1)
  .maxPointers(2);
```

---

# 20. Swipeable Components

Gesture Handler ki help se swipeable components create kar sakte hain.

Example:

Chat application mein user message ko left swipe karta hai aur reply option appear hota hai.

### Basic Architecture

```text
Message Card
     |
     v
Pan Gesture
     |
     v
Horizontal Movement
     |
     v
Threshold Check
     |
     v
Reveal Action
```

Modern Gesture API ke through custom swipeable component create kiya ja sakta hai.

Purane `Swipeable` component ke liye:

```tsx
import {
  Swipeable,
} from 'react-native-gesture-handler';
```

Example:

```tsx
<Swipeable
  renderRightActions={() => (
    <View>
      <Text>Delete</Text>
    </View>
  )}
>
  <View>
    <Text>Swipe Me</Text>
  </View>
</Swipeable>
```

Custom interactive swipe interfaces ke liye modern Gesture API bhi use kar sakte hain.

---

# 21. Gesture Handler with FlatList

FlatList ke andar gestures use karte waqt nested gesture conflicts ka khayal rakhna zaroori hai.

Example:

Aik list mein har item swipeable ho sakta hai.

```tsx
import { FlatList, View, Text } from 'react-native';

const data = [
  { id: '1', title: 'Item One' },
  { id: '2', title: 'Item Two' },
  { id: '3', title: 'Item Three' },
];

export default function App() {
  return (
    <FlatList
      data={data}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <View>
          <Text>{item.title}</Text>
        </View>
      )}
    />
  );
}
```

Agar har item ke andar Pan Gesture use kar rahe hain to vertical scrolling aur horizontal swiping ke beech proper gesture coordination configure karein.

---

# 22. Gesture Handler vs React Native PanResponder

React Native mein gestures handle karne ke liye built-in `PanResponder` bhi available hai.

Lekin Gesture Handler advanced gesture recognition ke liye dedicated solution provide karta hai.

| Feature | Gesture Handler | PanResponder |
|---|---|---|
| Native Gesture Recognition | Yes | JS Responder System |
| Complex Gestures | Advanced | Manual |
| Pinch | Built-in Gesture | Manual |
| Rotation | Built-in Gesture | Manual |
| Reanimated Integration | Excellent | More Manual |
| Gesture Composition | Yes | No Equivalent API |
| Complex UI | Better Suitable | More Manual Work |

### Kab Gesture Handler Use Karein?

- Drag and drop.
- Interactive image viewer.
- Bottom sheets.
- Swipeable lists.
- Maps.
- Complex mobile interfaces.

---

# 23. Performance Best Practices

Professional applications mein following practices follow karein:

1. Root par GestureHandlerRootView use karein.
2. Complex animations ke liye Reanimated integrate karein.
3. Gesture callbacks mein unnecessary JS operations avoid karein.
4. UI thread par lightweight calculations rakhein.
5. Shared Values use karein.
6. Unnecessary gesture recognizers avoid karein.
7. Nested gestures ko properly coordinate karein.
8. Gesture activation thresholds configure karein.
9. Different screen sizes par testing karein.
10. Android aur iOS dono par test karein.
11. Gesture callbacks mein network requests directly execute na karein.
12. UI updates ke liye appropriate animation architecture use karein.

---

# 24. Common Errors

## Error 1: GestureDetector Not Working

**Reason:**

Application `GestureHandlerRootView` ke andar wrap nahi hai.

**Solution:**

Root layout mein:

```tsx
<GestureHandlerRootView style={{ flex: 1 }}>
  <App />
</GestureHandlerRootView>
```

## Error 2: Reanimated Worklet Error

**Reason:**

Reanimated aur Worklets ki incompatible configuration ya versions.

**Solution:**

Expo compatible versions install karein:

```bash
npx expo install react-native-reanimated react-native-worklets
```

## Error 3: Gesture Conflict

**Reason:**

Multiple gestures aik hi component ya nested components par conflict kar rahi hain.

**Solution:**

`Gesture.Race()`, `Gesture.Simultaneous()` aur `Gesture.Exclusive()` use karein.

## Error 4: Gesture Not Working Inside Modal

**Reason:**

Modal ka content gesture root ke appropriate context mein nahi ho sakta.

**Solution:**

Modal ke gesture content ko appropriate `GestureHandlerRootView` mein wrap karein.

---

# 25. Recommended Folder Structure

Professional React Native project mein gestures ko organize karne ke liye:

```text
src/
│
├── gestures/
│   │
│   ├── hooks/
│   │   ├── usePanGesture.ts
│   │   ├── useTapGesture.ts
│   │   ├── usePinchGesture.ts
│   │   └── useRotationGesture.ts
│   │
│   ├── components/
│   │   ├── SwipeableCard.tsx
│   │   ├── DraggableCard.tsx
│   │   └── ZoomableImage.tsx
│   │
│   ├── animations/
│   │   ├── pan.animation.ts
│   │   └── swipe.animation.ts
│   │
│   └── constants/
│       └── gesture.config.ts
│
├── components/
│
├── features/
│   ├── gallery/
│   ├── chat/
│   └── dashboard/
│
└── app/
    └── index.tsx
```

### Folder Responsibilities

| Folder | Responsibility |
|---|---|
| gestures/ | Gesture logic |
| hooks/ | Reusable gesture hooks |
| components/ | Gesture-based components |
| animations/ | Gesture animations |
| constants/ | Gesture configurations |
| features/ | Application features |

---

# 26. Complete Learning Roadmap

| Level | Topics |
|---|---|
| Beginner | Gesture Handler Introduction |
| Beginner | Installation |
| Beginner | GestureHandlerRootView |
| Beginner | Gesture API |
| Beginner | GestureDetector |
| Beginner | Gesture States |
| Beginner | Tap Gesture |
| Beginner | Double Tap |
| Beginner | Long Press |
| Intermediate | Pan Gesture |
| Intermediate | Swipe Gesture |
| Intermediate | Fling Gesture |
| Intermediate | Pinch Gesture |
| Intermediate | Rotation Gesture |
| Intermediate | Gesture Events |
| Intermediate | Gesture Configuration |
| Advanced | Gesture.Race |
| Advanced | Gesture.Simultaneous |
| Advanced | Gesture.Exclusive |
| Advanced | Gesture Relations |
| Advanced | Reanimated Integration |
| Advanced | Swipeable Components |
| Advanced | Nested Gesture Handling |
| Advanced | Performance Optimization |

---

# 27. Practical Projects

Gesture Handler seekhne ke baad ye projects develop karein.

### Beginner Projects

1. Tap Counter
2. Double Tap Like Button
3. Long Press Button
4. Swipe Detector
5. Draggable Box

### Intermediate Projects

1. Swipeable Cards
2. Expandable Bottom Sheet
3. Zoomable Image Viewer
4. Interactive Carousel
5. Swipe-to-Delete List
6. Custom Drawer

### Advanced Projects

1. Tinder-Style Swipe Interface
2. Instagram-Style Story Viewer
3. Google Maps-Style Zoom Interface
4. Drag and Drop Dashboard
5. Photo Editor
6. Interactive Whiteboard
7. Multi-Touch Image Editor

---

# 28. Official Documentation

- [React Native Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/)
- [Installation Guide](https://docs.swmansion.com/react-native-gesture-handler/docs/fundamentals/installation/)
- [Gesture API](https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/gesture/)
- [Pan Gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/pan-gesture/)
- [Pinch Gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/pinch-gesture/)
- [Rotation Gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/rotation-gesture/)
- [Gesture Composition](https://docs.swmansion.com/react-native-gesture-handler/docs/fundamentals/gesture-composition/)

---

# 29. Final Summary

React Native Gesture Handler aik advanced library hai jo mobile applications mein touch interactions aur gesture recognition handle karne ke liye use hoti hai.

Iski madad se developers swipeable cards, draggable components, zoomable images, interactive bottom sheets aur complex multi-touch interfaces develop kar sakte hain.

**Remember:**

- Gesture Handler = Gesture Recognition
- Gesture = Gesture Configuration
- GestureDetector = Gesture Attachment
- Tap = Single Tap
- LongPress = Long Press
- Pan = Drag and Move
- Pinch = Zoom In / Zoom Out
- Rotation = Rotate Elements
- Fling = Fast Directional Movement
- Gesture.Race = First Active Gesture Wins
- Gesture.Simultaneous = Multiple Gestures Together
- Gesture.Exclusive = Priority-Based Gestures
- Reanimated = High-Performance Animations

**Important:** Gesture Handler aur Reanimated ko combine karke professional-level interactive mobile interfaces develop kiye ja sakte hain.