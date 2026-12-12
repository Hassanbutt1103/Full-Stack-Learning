# FlashList – Complete React Native Guide

## 1. FlashList Kya Hai?

`FlashList` React Native ki ek high-performance list library hai, jise Shopify ne develop kiya hai.

React Native mein jab humein bohat saara data display karna hota hai, jaise:

- Products ki list
- Social media posts
- Chat messages
- Users ki list
- Notifications
- Orders aur transactions
- Images ki gallery

To hum normally `FlatList` use karte hain.

Lekin jab list mein hazaron records hon, to scrolling aur rendering performance ka issue aa sakta hai.

FlashList isi problem ko solve karne ke liye banayi gayi hai.

### FlashList Ke Benefits

1. Smooth scrolling provide karti hai.
2. Memory usage ko efficiently manage karti hai.
3. Existing components ko recycle karti hai.
4. Large datasets handle kar sakti hai.
5. Blank spaces aur unnecessary rendering ko reduce karti hai.
6. Grid aur horizontal lists support karti hai.
7. Masonry layouts support karti hai.
8. Chat aur infinite scrolling jaise use cases mein useful hai.

### FlashList Kaise Kaam Karti Hai?

FlashList ka important concept **View Recycling** hai.

Example:

Suppose aapki application mein 1,000 products hain.

Agar screen par sirf 6 products visible hain, to FlashList zaroorat ke mutabiq limited views render karti hai.

Jab user neeche scroll karta hai, to purane views ko destroy karne ke bajaye unhein naye data ke saath reuse kiya ja sakta hai.

Is process ko View Recycling kehte hain.

---

## 2. FlatList vs FlashList

| Feature | FlatList | FlashList |
|---|---|---|
| Large datasets | Supported | Optimized |
| View recycling | Virtualization | Recycling |
| Smooth scrolling | Good | Often better |
| Memory optimization | Good | Advanced recycling |
| Grid layout | Supported | Supported |
| Masonry layout | Not built-in | Supported |
| Chat lists | Supported | Supported |
| Dynamic item sizes | Supported | Supported |
| Performance | Good | High-performance focus |

### FlatList Example

```tsx
import { FlatList, Text } from "react-native";

const data = [
  { id: "1", title: "Product 1" },
  { id: "2", title: "Product 2" },
  { id: "3", title: "Product 3" },
];

export default function App() {
  return (
    <FlatList
      data={data}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Text>{item.title}</Text>
      )}
    />
  );
}
```

### FlashList Example

```tsx
import { FlashList } from "@shopify/flash-list";
import { Text } from "react-native";

const data = [
  { id: "1", title: "Product 1" },
  { id: "2", title: "Product 2" },
  { id: "3", title: "Product 3" },
];

export default function App() {
  return (
    <FlashList
      data={data}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Text>{item.title}</Text>
      )}
    />
  );
}
```

Dono ka basic structure almost same hai. Isliye FlatList se FlashList par migrate karna relatively easy hai.

---

## 3. Installation

Expo project mein FlashList install karne ke liye:

```bash
npx expo install @shopify/flash-list
```

Agar aap development build use kar rahe hain, to official Expo instructions ke mutabiq development client bhi install kar sakte hain:

```bash
npx expo install @shopify/flash-list expo-dev-client
```

React Native CLI project mein:

```bash
npm install @shopify/flash-list
```

### Important: FlashList Version 2

FlashList v2 React Native New Architecture require karti hai.

Agar aapka project old architecture use kar raha hai, to v2 work nahi karegi. Aise project mein compatible v1 version use karna hoga.

Expo project mein New Architecture ki compatibility apne Expo SDK aur React Native version ke mutabiq check karein.

---

## 4. Basic FlashList Setup

Sabse pehle FlashList import karein:

```tsx
import { FlashList } from "@shopify/flash-list";
```

Complete example:

```tsx
import React from "react";
import { View, Text, StyleSheet } from "react-native";
import { FlashList } from "@shopify/flash-list";

const users = [
  { id: "1", name: "Hassan" },
  { id: "2", name: "Ali" },
  { id: "3", name: "Ahmed" },
  { id: "4", name: "Usman" },
];

export default function UsersScreen() {
  return (
    <View style={styles.container}>
      <FlashList
        data={users}
        renderItem={({ item }) => (
          <View style={styles.card}>
            <Text>{item.name}</Text>
          </View>
        )}
        keyExtractor={(item) => item.id}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  card: {
    padding: 20,
    marginBottom: 10,
    backgroundColor: "#eeeeee",
    borderRadius: 10,
  },
});
```

### Important Props

- `data`: List ka actual data.
- `renderItem`: Har item ko render karne wala component.
- `keyExtractor`: Har item ki unique key.
- `ListHeaderComponent`: List ke top par content.
- `ListFooterComponent`: List ke bottom par content.
- `ListEmptyComponent`: Jab data empty ho.
- `ItemSeparatorComponent`: Items ke darmiyan separator.
- `horizontal`: Horizontal scrolling enable karta hai.
- `numColumns`: Grid columns define karta hai.
- `onEndReached`: List ke end ke qareeb pohanchne par callback.
- `onRefresh`: Pull-to-refresh callback.
- `refreshing`: Refresh indicator ki state.

---

## 5. FlashList Data Types with TypeScript

TypeScript ke saath FlashList use karna recommended hai.

```tsx
interface User {
  id: string;
  name: string;
  email: string;
  age: number;
}

const users: User[] = [
  {
    id: "1",
    name: "Hassan",
    email: "hassan@example.com",
    age: 24,
  },
  {
    id: "2",
    name: "Ali",
    email: "ali@example.com",
    age: 25,
  },
];
```

Component:

```tsx
import { FlashList } from "@shopify/flash-list";

export default function UsersScreen() {
  return (
    <FlashList<User>
      data={users}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <UserCard user={item} />
      )}
    />
  );
}
```

Is approach se TypeScript automatically `item` ka type identify kar leta hai.

---

## 6. renderItem Kya Hai?

`renderItem` ek function hai jo list ke har record ko UI mein convert karta hai.

Example:

```tsx
<FlashList
  data={users}
  renderItem={({ item, index }) => (
    <View>
      <Text>{index + 1}</Text>
      <Text>{item.name}</Text>
      <Text>{item.email}</Text>
    </View>
  )}
/>
```

`renderItem` ke andar generally ye properties milti hain:

| Property | Description |
|---|---|
| item | Current record |
| index | Current item ka index |
| target | Rendering target |
| extraData | Additional list data |

Complex UI ke liye separate component create karna better hai.

```tsx
interface UserCardProps {
  user: User;
}

const UserCard = React.memo(
  ({ user }: UserCardProps) => {
    return (
      <View>
        <Text>{user.name}</Text>
        <Text>{user.email}</Text>
      </View>
    );
  }
);
```

Usage:

```tsx
<FlashList
  data={users}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <UserCard user={item} />
  )}
/>
```

---

## 7. keyExtractor

`keyExtractor` har item ko unique identity provide karta hai.

```tsx
<FlashList
  data={users}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <Text>{item.name}</Text>
  )}
/>
```

Agar aapke data mein unique ID available nahi hai:

```tsx
keyExtractor={(item, index) => index.toString()}
```

Lekin dynamic lists mein index ko key ke taur par use karna avoid karein, kyunke data reorder ya update hone par unexpected UI issues aa sakte hain.

**Best Practice:** Database ya API se milne wali unique ID use karein.

---

## 8. View Recycling

FlashList ka sabse important feature View Recycling hai.

### Normal Rendering

Normal rendering mein list items ki views create aur unmount hoti rehti hain.

### Recycling

FlashList existing views ko reuse karti hai.

Example:

```text
Initial Screen:

Item 1
Item 2
Item 3
Item 4

Scroll Down:

Item 2
Item 3
Item 4
Item 5

Recycling:

Old Item 1 View → New Item 5 Data
```

Iska faida ye hai ke har naye item ke liye completely new view create karne ki zaroorat kam ho jati hai.

### Recycling Ka Important Rule

FlashList mein ek component ko different data items ke liye reuse kiya ja sakta hai.

Isliye component ke andar local state use karte waqt care karni chahiye.

Example:

```tsx
const ProductCard = ({ product }) => {
  const [liked, setLiked] = React.useState(false);

  return (
    <View>
      <Text>{product.name}</Text>
    </View>
  );
};
```

Agar component recycle hokar doosre product ke liye use hota hai, to purani local state naye product ko affect kar sakti hai.

Is problem ko handle karne ke liye `useRecyclingState` ya `useLayoutState` jaise FlashList hooks use kiye ja sakte hain.

---

## 9. useRecyclingState

`useRecyclingState` FlashList ka hook hai jo recycled components ke state ko manage karne mein help karta hai.

Example:

```tsx
import { useRecyclingState } from "@shopify/flash-list";

const ProductCard = ({ product }) => {
  const [liked, setLiked] = useRecyclingState(
    false,
    [product.id]
  );

  return (
    <View>
      <Text>{product.name}</Text>

      <Button
        title={liked ? "Liked" : "Like"}
        onPress={() => setLiked(!liked)}
      />
    </View>
  );
};
```

Jab `product.id` change hoti hai, hook state ko reset karne mein help karta hai.

**Use Case:**
- Like buttons
- Expand/collapse cards
- Selected states
- Item-specific UI state

---

## 10. useLayoutState

`useLayoutState` tab useful hai jab component ki state change hone se uski layout ya dimensions change hoti hain.

Example:

```tsx
import { useLayoutState } from "@shopify/flash-list";

const ExpandableCard = ({ item }) => {
  const [expanded, setExpanded] = useLayoutState(false);

  return (
    <View>
      <Text>{item.title}</Text>

      {expanded && (
        <Text>{item.description}</Text>
      )}

      <Button
        title="Toggle"
        onPress={() => setExpanded(!expanded)}
      />
    </View>
  );
};
```

Is hook se FlashList ko layout-affecting state changes track karne mein help milti hai.

---

## 11. getItemType

Agar aapki list mein different types ke items hain, to `getItemType` use kar sakte hain.

Example:

```tsx
const feedData = [
  {
    id: "1",
    type: "post",
    title: "First Post",
  },
  {
    id: "2",
    type: "video",
    title: "First Video",
  },
  {
    id: "3",
    type: "post",
    title: "Second Post",
  },
];
```

FlashList:

```tsx
<FlashList
  data={feedData}
  keyExtractor={(item) => item.id}
  getItemType={(item) => item.type}
  renderItem={({ item }) => {
    if (item.type === "video") {
      return <VideoCard item={item} />;
    }

    return <PostCard item={item} />;
  }}
/>
```

### getItemType Ka Faida

FlashList different item types ke liye suitable recycled views manage kar sakti hai.

**Use Cases:**

- Social media feeds
- Chat applications
- Notifications
- Mixed content lists
- Product listings

---

## 12. Horizontal FlashList

Agar aap horizontal scrolling list banana chahte hain:

```tsx
<FlashList
  data={products}
  horizontal
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

### Use Cases

- Product categories
- Featured products
- Recommended items
- Image galleries
- Trending posts

Example:

```tsx
<View>
  <Text>Featured Products</Text>

  <FlashList
    data={products}
    horizontal
    showsHorizontalScrollIndicator={false}
    keyExtractor={(item) => item.id}
    renderItem={({ item }) => (
      <ProductCard product={item} />
    )}
  />
</View>
```

---

## 13. Grid Layout

FlashList mein `numColumns` use karke grid layout create kar sakte hain.

Example:

```tsx
<FlashList
  data={products}
  numColumns={2}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

3-column grid:

```tsx
<FlashList
  data={products}
  numColumns={3}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

### Grid Use Cases

- E-commerce products
- Instagram-style image grid
- Categories
- Photo galleries
- Food menus

---

## 14. Masonry Layout

Masonry layout mein items ki height different ho sakti hai.

Example:

```text
┌──────────┐  ┌──────────┐
│          │  │          │
│ Image 1  │  │ Image 2  │
│          │  └──────────┘
│          │  ┌──────────┐
└──────────┘  │          │
┌──────────┐  │ Image 3  │
│ Image 4  │  │          │
└──────────┘  └──────────┘
```

FlashList v2 mein `masonry` prop use hota hai.

```tsx
<FlashList
  data={images}
  numColumns={2}
  masonry
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <ImageCard image={item} />
  )}
/>
```

Aap `optimizeItemArrangement` se columns ke darmiyan height difference ko reduce karne ki koshish kar sakte hain.

```tsx
<FlashList
  data={images}
  numColumns={2}
  masonry
  optimizeItemArrangement
  renderItem={({ item }) => (
    <ImageCard image={item} />
  )}
/>
```

---

## 15. Pull to Refresh

Jab user list ko neeche pull kare to API se fresh data load karne ke liye `onRefresh` use hota hai.

```tsx
import React, { useState } from "react";
import { FlashList } from "@shopify/flash-list";

export default function ProductsScreen() {
  const [refreshing, setRefreshing] = useState(false);

  const onRefresh = async () => {
    setRefreshing(true);

    try {
      await fetchProducts();
    } finally {
      setRefreshing(false);
    }
  };

  return (
    <FlashList
      data={products}
      renderItem={({ item }) => (
        <ProductCard product={item} />
      )}
      refreshing={refreshing}
      onRefresh={onRefresh}
    />
  );
}
```

### Important Props

- `refreshing`: Refresh indicator show karta hai.
- `onRefresh`: Refresh hone par execute hota hai.

---

## 16. Infinite Scrolling

Infinite scrolling mein user jab list ke end ke qareeb pohanchta hai to next page ka data load hota hai.

Example:

```tsx
<FlashList
  data={products}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
  onEndReached={loadMoreProducts}
  onEndReachedThreshold={0.5}
/>
```

### Complete Pagination Example

```tsx
import React, { useState, useCallback } from "react";
import { View, Text } from "react-native";
import { FlashList } from "@shopify/flash-list";

export default function ProductsScreen() {
  const [products, setProducts] = useState([]);
  const [page, setPage] = useState(1);
  const [loading, setLoading] = useState(false);
  const [hasMore, setHasMore] = useState(true);

  const loadProducts = useCallback(async () => {
    if (loading || !hasMore) return;

    setLoading(true);

    try {
      const response = await fetch(
        `https://api.example.com/products?page=${page}`
      );

      const result = await response.json();

      if (result.data.length === 0) {
        setHasMore(false);
        return;
      }

      setProducts((prev) => [
        ...prev,
        ...result.data,
      ]);

      setPage((prev) => prev + 1);
    } catch (error) {
      console.log(error);
    } finally {
      setLoading(false);
    }
  }, [page, loading, hasMore]);

  React.useEffect(() => {
    loadProducts();
  }, []);

  return (
    <FlashList
      data={products}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <ProductCard product={item} />
      )}
      onEndReached={loadProducts}
      onEndReachedThreshold={0.5}
      ListFooterComponent={
        loading ? <Text>Loading...</Text> : null
      }
    />
  );
}
```

**Note:** Ye simplified example hai. Production implementation mein initial loading, pagination race conditions, duplicate requests aur API errors ko properly handle karein.

---

## 17. Chat Application with FlashList

FlashList chat applications ke liye bhi useful hai.

Example:

```tsx
const messages = [
  {
    id: "1",
    text: "Hello",
    sender: "user",
  },
  {
    id: "2",
    text: "Hi, how are you?",
    sender: "other",
  },
];
```

Chat component:

```tsx
<FlashList
  data={messages}
  keyExtractor={(item) => item.id}
  inverted
  renderItem={({ item }) => (
    <MessageBubble message={item} />
  )}
/>
```

### Maintain Visible Content Position

FlashList v2 mein `maintainVisibleContentPosition` available hai aur default mein enabled hota hai.

Chat example:

```tsx
<FlashList
  data={messages}
  keyExtractor={(item) => item.id}
  maintainVisibleContentPosition={{
    autoscrollToBottomThreshold: 0.2,
    startRenderingFromBottom: true,
  }}
  renderItem={({ item }) => (
    <MessageBubble message={item} />
  )}
/>
```

Is se naye messages add hone par visible content ki position maintain karne mein help milti hai.

### onStartReached

Chat mein purane messages load karne ke liye:

```tsx
<FlashList
  data={messages}
  keyExtractor={(item) => item.id}
  onStartReached={loadOlderMessages}
  onStartReachedThreshold={0.1}
  renderItem={({ item }) => (
    <MessageBubble message={item} />
  )}
/>
```

---

## 18. List Header and Footer

### ListHeaderComponent

```tsx
<FlashList
  data={products}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
  ListHeaderComponent={
    <View>
      <Text>Our Products</Text>
      <Text>Explore available products</Text>
    </View>
  }
/>
```

### ListFooterComponent

```tsx
<FlashList
  data={products}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
  ListFooterComponent={
    <Text>End of Products</Text>
  }
/>
```

### ListEmptyComponent

```tsx
<FlashList
  data={products}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
  ListEmptyComponent={
    <Text>No products found</Text>
  }
/>
```

---

## 19. Item Separator

Items ke darmiyan spacing ya divider add karne ke liye:

```tsx
<FlashList
  data={users}
  renderItem={({ item }) => (
    <UserCard user={item} />
  )}
  ItemSeparatorComponent={() => (
    <View
      style={{
        height: 1,
        backgroundColor: "#dddddd",
      }}
    />
  )}
/>
```

---

## 20. scrollToIndex and scrollToOffset

FlashList ko kisi specific item ya position par scroll karne ke liye ref use karte hain.

### scrollToIndex

```tsx
import React, { useRef } from "react";
import { FlashList } from "@shopify/flash-list";

const listRef = useRef(null);

<FlashList
  ref={listRef}
  data={products}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

Button:

```tsx
<Button
  title="Go to Product 10"
  onPress={() => {
    listRef.current?.scrollToIndex({
      index: 9,
      animated: true,
    });
  }}
/>
```

### scrollToOffset

```tsx
listRef.current?.scrollToOffset({
  offset: 500,
  animated: true,
});
```

Iska matlab list ko 500 pixels ke scroll offset par move karna hai.

---

## 21. Horizontal and Vertical Lists

Vertical list default hoti hai:

```tsx
<FlashList
  data={products}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

Horizontal list:

```tsx
<FlashList
  data={products}
  horizontal
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

Nested horizontal lists ke case mein vertical parent list ko bhi FlashList rakhna useful ho sakta hai, especially jab complex nested layouts hon.

---

## 22. Performance Optimization

FlashList ka main purpose performance improve karna hai, lekin developer ko bhi kuch best practices follow karni chahiye.

### 1. React.memo Use Karein

```tsx
const ProductCard = React.memo(({ product }) => {
  return (
    <View>
      <Text>{product.name}</Text>
      <Text>{product.price}</Text>
    </View>
  );
});
```

Is se unnecessary child renders reduce karne mein help mil sakti hai.

### 2. useCallback Use Karein

```tsx
const renderItem = useCallback(
  ({ item }) => <ProductCard product={item} />,
  []
);
```

### 3. Stable keyExtractor

```tsx
keyExtractor={(item) => item.id}
```

Unique aur stable keys use karein.

### 4. getItemType Use Karein

Different item types ke liye:

```tsx
getItemType={(item) => item.type}
```

### 5. Heavy Calculations Avoid Karein

`renderItem` ke andar expensive calculations na karein.

### 6. Images Optimize Karein

Large uncompressed images list scrolling ko affect kar sakti hain.

Image dimensions, compression aur caching ka khayal rakhein.

### 7. Release Build Mein Performance Test Karein

Development mode mein performance results production se different ho sakte hain.

Isliye release build mein testing zaroor karein.

---

## 23. drawDistance

`drawDistance` list ke visible area ke aas paas kitni additional distance tak items render kiye jayen, isko control karta hai.

Example:

```tsx
<FlashList
  data={products}
  drawDistance={500}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

### Iska Effect

- Zyada draw distance: Items pehle render ho sakte hain, lekin resources zyada use ho sakte hain.
- Kam draw distance: Rendering workload kam ho sakta hai, lekin fast scrolling par items late appear ho sakte hain.

Is property ko actual device performance test karke tune karein.

---

## 24. extraData

Jab list ke data ke ilawa koi external state `renderItem` ko affect karti ho, to `extraData` use kar sakte hain.

Example:

```tsx
const [selectedId, setSelectedId] = useState(null);

<FlashList
  data={users}
  extraData={selectedId}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <UserCard
      user={item}
      selected={selectedId === item.id}
      onPress={() => setSelectedId(item.id)}
    />
  )}
/>
```

`extraData` ko immutable state updates ke saath use karna chahiye.

---

## 25. FlashList v1 vs v2

FlashList ke v1 aur v2 mein kuch important differences hain.

| Feature | v1 | v2 |
|---|---|---|
| New Architecture | Not required | Required |
| Item size estimates | Recommended | Not required |
| Automatic sizing | Limited | Improved |
| Masonry | Separate component | `masonry` prop |
| Recycling | Supported | Supported |
| Visible content position | Supported | Enabled by default |
| Layout handling | Previous implementation | Improved |

### Important v2 Changes

FlashList v2 mein ye props deprecated ya removed hain:

```tsx
estimatedItemSize
estimatedListSize
estimatedFirstItemOffset
onBlankArea
disableAutoLayout
```

Purane v1 tutorials mein aapko `estimatedItemSize` nazar aa sakta hai.

Lekin v2 mein iski zaroorat nahi hai.

**v2 Example:**

```tsx
<FlashList
  data={products}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

---

## 26. FlashList vs FlatList vs ScrollView

| Feature | ScrollView | FlatList | FlashList |
|---|---|---|---|
| Small data | Good | Good | Good |
| Large data | Not recommended | Good | Excellent use case |
| Virtualization | No | Yes | Yes |
| View recycling | No | No equivalent recycling model | Yes |
| Memory efficiency | Low for large lists | Better | Recycling optimized |
| Pagination | Manual | Supported | Supported |
| Grid | Manual | Supported | Supported |
| Masonry | Manual | Not built-in | Supported |

### Kab Kya Use Karein?

**ScrollView:**
- Small content
- Settings screens
- Static pages
- Simple forms

**FlatList:**
- Normal lists
- Small ya medium datasets
- Standard React Native requirements

**FlashList:**
- Large datasets
- Social media feeds
- E-commerce applications
- Chat messages
- Complex cards
- High-performance scrolling requirements

---

## 27. Recommended Folder Structure

Agar aap apne React Native Expo project mein FlashList use kar rahe hain to ye structure maintain kar sakte hain:

```text
src/
│
├── components/
│   └── common/
│       ├── AppButton.tsx
│       └── Loader.tsx
│
├── features/
│   │
│   ├── products/
│   │   ├── components/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductList.tsx
│   │   │   └── ProductHeader.tsx
│   │   │
│   │   ├── hooks/
│   │   │   └── useProducts.ts
│   │   │
│   │   ├── screens/
│   │   │   └── ProductsScreen.tsx
│   │   │
│   │   └── types/
│   │       └── product.types.ts
│   │
│   └── users/
│       ├── components/
│       │   └── UserCard.tsx
│       │
│       └── screens/
│           └── UsersScreen.tsx
│
└── services/
    └── api.ts
```

### Responsibilities

- `ProductCard`: Single product ka UI.
- `ProductList`: FlashList configuration.
- `ProductsScreen`: Complete screen.
- `useProducts`: API aur pagination logic.
- `product.types.ts`: TypeScript interfaces.
- `api.ts`: API communication.

---

## 28. Common Mistakes

### Mistake 1: Missing Unique Keys

Incorrect:

```tsx
<FlashList
  data={products}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

Better:

```tsx
<FlashList
  data={products}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => (
    <ProductCard product={item} />
  )}
/>
```

### Mistake 2: renderItem Ke Andar Heavy Logic

Avoid:

```tsx
renderItem={({ item }) => {
  const result = expensiveCalculation(item);

  return <Text>{result}</Text>;
}}
```

Heavy calculations ko memoize ya component ke suitable logic layer mein move karein.

### Mistake 3: Recycled Component State Ignore Karna

Ek recycled component different records display kar sakta hai.

Item-specific state ko correctly reset karein.

### Mistake 4: Development Mode Mein Performance Judge Karna

FlashList ki performance release build mein test karein.

### Mistake 5: Har Project Mein FlashList Use Karna

Agar screen par sirf 5–10 static items hain, to simple `ScrollView` ya `FlatList` bhi sufficient ho sakti hai.

---

## 29. Real-World Projects

FlashList in projects mein useful hai:

### E-commerce App

- Products listing
- Search results
- Categories
- Orders
- Reviews

### Social Media App

- News feed
- Posts
- Comments
- User profiles
- Notifications

### Food Ordering App

- Restaurants listing
- Food items
- Popular dishes
- Restaurant menus
- Order history

### Chat Application

- Messages
- Conversations
- Previous messages
- Infinite message history

### Dashboard Application

- Transactions
- Users
- Reports
- Activity logs

---

## 30. Learning Roadmap

FlashList seekhne ke liye ye sequence follow karein:

1. FlashList installation
2. Basic FlashList setup
3. `data` and `renderItem`
4. TypeScript integration
5. `keyExtractor`
6. View Recycling
7. `useRecyclingState`
8. `useLayoutState`
9. `getItemType`
10. Horizontal FlashList
11. Grid layout
12. Masonry layout
13. Pull to Refresh
14. Infinite Scrolling
15. Chat List
16. Scroll Methods
17. Performance Optimization
18. FlatList to FlashList Migration

### Practice Projects

- Simple Users List
- Products Grid
- Infinite Scroll Products
- Social Media Feed
- Chat Messages Screen
- Pinterest-style Masonry Gallery

---

## 31. Official Documentation

FlashList ko detail mein samajhne ke liye official resources:

- Official Documentation: https://shopify.github.io/flash-list/
- Installation: https://shopify.github.io/flash-list/docs/
- Usage: https://shopify.github.io/flash-list/docs/usage/
- FlashList v2 Changes: https://shopify.github.io/flash-list/docs/v2-changes/
- Migration Guide: https://shopify.github.io/flash-list/docs/v2-migration/
- GitHub Repository: https://github.com/Shopify/flash-list

---

## 32. Final Summary

FlashList React Native mein large aur complex lists ko efficiently display karne ke liye ek powerful library hai.

Iska sabse important concept **View Recycling** hai, jisme existing views ko naye data ke saath reuse kiya jata hai.

Agar aap social media, e-commerce, food ordering ya chat application develop kar rahe hain, to FlashList aapki list rendering performance improve karne mein help kar sakti hai.

**Remember:**

- Small static content ke liye `ScrollView`.
- Normal lists ke liye `FlatList`.
- Large aur performance-sensitive lists ke liye `FlashList`.
- FlashList v2 ke liye React Native New Architecture required hai.