# Data Structures & Algorithms (DSA)

A complete guide to learning Data Structures and Algorithms from beginner to advanced level using JavaScript.

---

# Table of Contents

1. Introduction to DSA
2. What is Data Structure?
3. What is Algorithm?
4. Time Complexity
5. Space Complexity
6. Big O Notation
7. Arrays
8. Strings
9. Objects & Hash Tables
10. Linked Lists
11. Stack
12. Queue
13. Hash Maps & Hash Sets
14. Recursion
15. Searching Algorithms
16. Sorting Algorithms
17. Two Pointers
18. Sliding Window
19. Binary Search
20. Prefix Sum
21. Trees
22. Binary Search Tree (BST)
23. Heap & Priority Queue
24. Graphs
25. Graph Traversal (BFS & DFS)
26. Greedy Algorithms
27. Backtracking
28. Dynamic Programming
29. Trie
30. Bit Manipulation
31. Common Problem-Solving Patterns
32. DSA Interview Preparation
33. Practice Platforms
34. Complete Learning Roadmap

---

# 1. Introduction to DSA

DSA stands for:

- **D = Data Structures**
- **A = Algorithms**

DSA computer science ka fundamental concept hai. Iska purpose data ko efficiently store, organize, access aur process karna hai.

Example:

Suppose Facebook par 1 million users hain.

Har user ke:
- Name
- Profile
- Posts
- Likes
- Comments
- Friends

Agar humein kisi specific user ka data find karna ho, to hum different data structures aur algorithms use kar sakte hain.

DSA humein sikhata hai ke large amounts of data ko efficiently kaise handle karna hai.

### DSA kyun important hai?

1. Application performance improve hoti hai.
2. Large datasets efficiently handle hote hain.
3. Memory usage optimize hoti hai.
4. Searching aur sorting fast hoti hai.
5. Backend systems scalable bante hain.
6. Technical interviews mein DSA test hota hai.

---

# 2. What is Data Structure?

Data Structure aik method hai jiski help se hum computer memory mein data ko organize aur store karte hain.

Different problems ke liye different data structures use hote hain.

### Example

Suppose humein 5 users store karne hain:

```javascript
const users = [
  "Hassan",
  "Ali",
  "Ahmed",
  "Usman",
  "Bilal"
];
```

Yahan Array aik data structure hai.

Data structures ki major categories:

### Linear Data Structures

Is mein data sequential order mein arrange hota hai.

- Array
- Linked List
- Stack
- Queue

### Non-Linear Data Structures

Is mein data sequential form mein arrange nahi hota.

- Tree
- Graph
- Heap
- Trie

---

# 3. What is Algorithm?

Algorithm kisi problem ko solve karne ke liye step-by-step instructions ka collection hota hai.

### Example: Find a User

Suppose humein users ki list mein Hassan ko find karna hai.

```javascript
const users = ["Ali", "Ahmed", "Hassan", "Bilal"];

function findUser(name) {
  for (let i = 0; i < users.length; i++) {
    if (users[i] === name) {
      return i;
    }
  }

  return -1;
}

console.log(findUser("Hassan"));
```

Output:

```text
2
```

Yahan loop aik algorithm implement kar raha hai.

---

# 4. Time Complexity

Time Complexity batati hai ke input size increase hone par algorithm ka execution time kis tarah grow karta hai.

Important baat:

Time Complexity actual seconds calculate nahi karti. Ye operations ki growth measure karti hai.

### Example

```javascript
function example(arr) {
  console.log(arr[0]);
}
```

Chahe array mein 10 elements hon ya 1 million, function sirf aik operation perform karega.

Iski complexity:

```text
O(1)
```

### Common Time Complexities

| Complexity | Name | Explanation |
|---|---|---|
| O(1) | Constant | Input size se farq nahi parta |
| O(log n) | Logarithmic | Har step mein input reduce hota hai |
| O(n) | Linear | Har element visit hota hai |
| O(n log n) | Linearithmic | Efficient sorting algorithms |
| O(n²) | Quadratic | Nested loops |
| O(2ⁿ) | Exponential | Har step par possibilities double hoti hain |
| O(n!) | Factorial | Bohat zyada combinations |

### O(1) Example

```javascript
function getFirst(arr) {
  return arr[0];
}
```

### O(n) Example

```javascript
function printUsers(users) {
  for (const user of users) {
    console.log(user);
  }
}
```

### O(n²) Example

```javascript
function printPairs(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length; j++) {
      console.log(arr[i], arr[j]);
    }
  }
}
```

Agar array mein 10 elements hain to nested loops total 100 iterations perform karenge.

---

# 5. Space Complexity

Space Complexity batati hai ke algorithm execute hone ke dauran kitni additional memory use karta hai.

### O(1) Space

```javascript
function sum(a, b) {
  return a + b;
}
```

Is function ko input size ke hisaab se additional memory allocate nahi karni parti.

### O(n) Space

```javascript
function duplicateArray(arr) {
  const result = [];

  for (const item of arr) {
    result.push(item);
  }

  return result;
}
```

Agar input array mein 1000 elements hain to result array bhi 1000 elements store karega.

Isliye space complexity O(n) hai.

---

# 6. Big O Notation

Big O notation algorithm ki performance describe karne ka mathematical method hai.

Ye generally worst-case growth ko represent karti hai.

Example:

```javascript
function search(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;
    }
  }

  return -1;
}
```

Best Case: O(1)

Worst Case: O(n)

Average Case: O(n)

### Important Concepts

- Big O: Upper bound, commonly worst-case analysis.
- Big Omega (Ω): Lower bound.
- Big Theta (Θ): Tight asymptotic bound.

---

# 7. Arrays

Array aik linear data structure hai jo multiple values ko aik variable mein store karta hai.

```javascript
const numbers = [10, 20, 30, 40, 50];
```

Har element ka aik index hota hai.

```text
Index:  0   1   2   3   4
Value: 10  20  30  40  50
```

### Access Element

```javascript
console.log(numbers[2]);
```

Output:

```text
30
```

Complexity: O(1)

### Insert Element

```javascript
numbers.push(60);
```

End par insertion generally O(1) amortized hoti hai.

### Remove Element

```javascript
numbers.pop();
```

Last element remove karta hai.

Complexity: O(1)

### Search Element

```javascript
numbers.indexOf(30);
```

Complexity: O(n)

### Important Array Methods

- push()
- pop()
- shift()
- unshift()
- splice()
- slice()
- map()
- filter()
- reduce()
- find()
- findIndex()
- includes()

### Array Interview Problems

1. Find maximum number.
2. Find minimum number.
3. Reverse an array.
4. Remove duplicates.
5. Find second largest number.
6. Find missing number.
7. Move zeros to the end.
8. Rotate array.
9. Merge two sorted arrays.
10. Find two numbers whose sum equals target.

---

# 8. Strings

String characters ka sequence hoti hai.

```javascript
const name = "Hassan";
```

### Reverse String

```javascript
function reverseString(str) {
  return str.split("").reverse().join("");
}

console.log(reverseString("Hassan"));
```

Output:

```text
nassaH
```

### Check Palindrome

Palindrome wo string hoti hai jo reverse karne par bhi same rahe.

Examples:

- madam
- level
- racecar

```javascript
function isPalindrome(str) {
  return str === str.split("").reverse().join("");
}

console.log(isPalindrome("madam"));
```

### Important String Problems

1. Reverse a string.
2. Check palindrome.
3. Count vowels.
4. Find duplicate characters.
5. Find first non-repeating character.
6. Check anagram.
7. Find longest substring.
8. Remove duplicate characters.

---

# 9. Objects & Hash Tables

JavaScript mein objects key-value pairs store karte hain.

```javascript
const user = {
  id: 1,
  name: "Hassan",
  age: 24
};
```

Data ko key ki help se access kar sakte hain.

```javascript
console.log(user.name);
```

Output:

```text
Hassan
```

Hash Table aik data structure hai jo keys ko hash function ke through indexes ya buckets mein map karta hai.

Iski average lookup, insertion aur deletion complexity O(1) hoti hai.

### JavaScript Map

```javascript
const users = new Map();

users.set(1, "Hassan");
users.set(2, "Ali");

console.log(users.get(1));
```

### JavaScript Set

Set unique values store karta hai.

```javascript
const numbers = new Set([1, 2, 2, 3, 3, 4]);

console.log(numbers);
```

Output:

```text
Set(4) {1, 2, 3, 4}
```

### Important Problems

1. Two Sum.
2. Count frequency.
3. Find duplicates.
4. First unique character.
5. Group anagrams.

---

# 10. Linked Lists

Linked List aik linear data structure hai jahan elements nodes ki form mein store hote hain.

Har node mein:

1. Data
2. Next node ka reference

hota hai.

### Structure

```text
Head
 |
 v
[10 | Next] → [20 | Next] → [30 | null]
```

Array ke opposite Linked List mein elements ko contiguous memory locations par store karna zaroori nahi hota.

### Node Implementation

```javascript
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}
```

### Linked List Implementation

```javascript
class LinkedList {
  constructor() {
    this.head = null;
  }

  add(data) {
    const newNode = new Node(data);

    if (!this.head) {
      this.head = newNode;
      return;
    }

    let current = this.head;

    while (current.next) {
      current = current.next;
    }

    current.next = newNode;
  }
}
```

### Types of Linked Lists

1. Singly Linked List
2. Doubly Linked List
3. Circular Linked List

### Complexity

| Operation | Complexity |
|---|---|
| Access | O(n) |
| Search | O(n) |
| Insert at Head | O(1) |
| Delete at Head | O(1) |
| Insert at Tail | O(n) without tail pointer |

### Important Problems

1. Reverse Linked List.
2. Detect Cycle.
3. Find Middle Node.
4. Merge Two Sorted Lists.
5. Remove Nth Node From End.
6. Find Intersection.

---

# 11. Stack

Stack aik linear data structure hai jo LIFO principle follow karta hai.

LIFO = Last In, First Out.

Jo element sab se last mein insert hota hai, woh sab se pehle remove hota hai.

### Real-Life Example

Browser history ya plates ka stack.

```text
       30  ← Top
       20
       10
```

### Operations

- Push: Element add karna.
- Pop: Top element remove karna.
- Peek: Top element check karna.
- isEmpty: Check whether stack is empty.

### Implementation

```javascript
class Stack {
  constructor() {
    this.items = [];
  }

  push(value) {
    this.items.push(value);
  }

  pop() {
    return this.items.pop();
  }

  peek() {
    return this.items[this.items.length - 1];
  }

  isEmpty() {
    return this.items.length === 0;
  }
}

const stack = new Stack();

stack.push(10);
stack.push(20);
stack.push(30);

console.log(stack.pop());
```

Output:

```text
30
```

### Applications

- Undo/Redo functionality.
- Browser navigation.
- Function call stack.
- Expression evaluation.
- Parentheses validation.

---

# 12. Queue

Queue aik linear data structure hai jo FIFO principle follow karta hai.

FIFO = First In, First Out.

Jo element pehle insert hota hai, woh pehle remove hota hai.

### Real-Life Example

Bank ki waiting line.

```text
Front                  Rear
  ↓                      ↓
[10] → [20] → [30] → [40]
```

### Operations

- Enqueue: Element add karna.
- Dequeue: Element remove karna.
- Front: First element check karna.
- isEmpty: Queue empty check karna.

### Implementation

```javascript
class Queue {
  constructor() {
    this.items = [];
    this.front = 0;
  }

  enqueue(value) {
    this.items.push(value);
  }

  dequeue() {
    if (this.isEmpty()) return undefined;

    const value = this.items[this.front];
    this.front++;

    return value;
  }

  isEmpty() {
    return this.front >= this.items.length;
  }
}
```

Production-level implementation mein circular queue ya optimized queue use karna behtar hota hai.

### Applications

- Task scheduling.
- Print queue.
- Background jobs.
- Message processing.
- BFS algorithm.

---

# 13. Recursion

Recursion aik programming technique hai jahan function apne aap ko call karta hai.

Har recursive function mein do important cheezein hoti hain:

1. Base Case: Jahan recursion stop hoti hai.
2. Recursive Case: Jahan function khud ko call karta hai.

### Example: Factorial

5! = 5 × 4 × 3 × 2 × 1

```javascript
function factorial(n) {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}

console.log(factorial(5));
```

Output:

```text
120
```

### Recursion Flow

```text
factorial(5)
    |
5 * factorial(4)
    |
4 * factorial(3)
    |
3 * factorial(2)
    |
2 * factorial(1)
    |
1 * factorial(0)
    |
    1
```

### Important Problems

1. Factorial.
2. Fibonacci.
3. Sum of array.
4. Reverse string.
5. Tree traversal.
6. Generate subsets.
7. Generate permutations.

---

# 14. Searching Algorithms

Searching algorithms data ke andar specific element find karne ke liye use hote hain.

### 1. Linear Search

Har element ko one by one check karta hai.

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;
    }
  }

  return -1;
}
```

Time Complexity: O(n)

### 2. Binary Search

Binary Search sorted array mein element search karta hai.

Har step par search space half ho jata hai.

```javascript
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) {
      return mid;
    }

    if (arr[mid] < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return -1;
}
```

Time Complexity: O(log n)

Important: Binary Search ke liye input sorted hona chahiye.

---

# 15. Sorting Algorithms

Sorting ka matlab data ko kisi specific order mein arrange karna hai.

Example:

```text
Before:
[5, 2, 8, 1, 9]

After:
[1, 2, 5, 8, 9]
```

### 1. Bubble Sort

Adjacent elements compare karta hai aur zaroorat par unhein swap karta hai.

```javascript
function bubbleSort(arr) {
  const result = [...arr];

  for (let i = 0; i < result.length; i++) {
    for (let j = 0; j < result.length - i - 1; j++) {
      if (result[j] > result[j + 1]) {
        [result[j], result[j + 1]] =
          [result[j + 1], result[j]];
      }
    }
  }

  return result;
}
```

Average Complexity: O(n²)

### 2. Selection Sort

Har iteration mein minimum element find karta hai aur usay correct position par place karta hai.

Time Complexity: O(n²)

### 3. Insertion Sort

Elements ko gradually sorted portion mein insert karta hai.

Best Case: O(n)

Worst Case: O(n²)

### 4. Merge Sort

Array ko smaller parts mein divide karta hai, phir sorted parts ko merge karta hai.

Time Complexity: O(n log n)

### 5. Quick Sort

Pivot select karta hai aur elements ko pivot se smaller aur larger groups mein divide karta hai.

Average Complexity: O(n log n)

Worst Case: O(n²)

### Sorting Comparison

| Algorithm | Best | Average | Worst |
|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) |
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Insertion Sort | O(n) | O(n²) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |

---

# 16. Two Pointers Technique

Two Pointers aik problem-solving technique hai jahan hum do indexes ya pointers use karte hain.

Usually sorted arrays aur strings ke problems mein useful hoti hai.

### Example

Find whether two numbers equal a target.

```javascript
function twoSum(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left < right) {
    const sum = arr[left] + arr[right];

    if (sum === target) {
      return [left, right];
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return [];
}

console.log(twoSum([1, 2, 4, 6, 8], 10));
```

Output:

```text
[1, 4]
```

Time Complexity: O(n)

### Important Problems

1. Two Sum II.
2. Valid Palindrome.
3. Container With Most Water.
4. Remove Duplicates.
5. Three Sum.

---

# 17. Sliding Window

Sliding Window technique arrays aur strings ke continuous subarrays ya substrings par operations perform karne ke liye use hoti hai.

Is mein hum aik window maintain karte hain aur zaroorat ke mutabiq usay move ya resize karte hain.

### Example

Find maximum sum of any 3 consecutive elements.

```javascript
function maxSum(arr, k) {
  let sum = 0;

  for (let i = 0; i < k; i++) {
    sum += arr[i];
  }

  let max = sum;

  for (let i = k; i < arr.length; i++) {
    sum += arr[i] - arr[i - k];
    max = Math.max(max, sum);
  }

  return max;
}

console.log(maxSum([2, 1, 5, 1, 3, 2], 3));
```

Output:

```text
9
```

### Types

1. Fixed Size Sliding Window.
2. Variable Size Sliding Window.

### Important Problems

1. Maximum Sum Subarray.
2. Longest Substring Without Repeating Characters.
3. Minimum Size Subarray Sum.
4. Permutation in String.
5. Longest Repeating Character Replacement.

---

# 18. Prefix Sum

Prefix Sum aik technique hai jahan hum array ke previous elements ka cumulative sum calculate karke store karte hain.

Iska purpose repeated range-sum queries ko fast banana hai.

### Example

```javascript
const arr = [2, 4, 6, 8];

const prefix = [0];

for (let i = 0; i < arr.length; i++) {
  prefix.push(prefix[i] + arr[i]);
}

console.log(prefix);
```

Output:

```text
[0, 2, 6, 12, 20]
```

Agar humein index 1 se 3 tak ka sum chahiye:

```javascript
const sum = prefix[4] - prefix[1];

console.log(sum);
```

Output:

```text
18
```

Preprocessing: O(n)

Range Sum Query: O(1)

---

# 19. Trees

Tree aik non-linear hierarchical data structure hai.

Is mein nodes parent-child relationship mein connected hote hain.

### Tree Structure

```text
          A
        /   \
       B     C
      / \   / \
     D   E F   G
```

### Important Terminology

- Root: Tree ka first node.
- Parent: Jis node ke children hon.
- Child: Parent se connected node.
- Leaf: Jis node ka koi child na ho.
- Edge: Do nodes ke darmiyan connection.
- Depth: Root se kisi node tak edges ki count.
- Height: Node se deepest leaf tak longest path.

### Types of Trees

1. Binary Tree.
2. Binary Search Tree.
3. AVL Tree.
4. Red-Black Tree.
5. Heap.
6. Trie.
7. B-Tree.

---

# 20. Binary Search Tree (BST)

BST aik special Binary Tree hai.

Is mein:

- Left subtree ke values node se smaller hote hain.
- Right subtree ke values node se greater hote hain.

### Example

```text
          50
        /    \
       30     70
      / \    / \
     20 40  60 80
```

### Search Implementation

```javascript
function searchBST(root, target) {
  if (!root) return false;

  if (root.value === target) {
    return true;
  }

  if (target < root.value) {
    return searchBST(root.left, target);
  }

  return searchBST(root.right, target);
}
```

Average Search: O(log n)

Worst Case: O(n)

### Important Problems

1. Search in BST.
2. Insert into BST.
3. Delete Node.
4. Validate BST.
5. Lowest Common Ancestor.
6. Find Minimum and Maximum.

---

# 21. Tree Traversal

Tree Traversal ka matlab tree ke tamam nodes ko specific order mein visit karna hai.

### 1. Inorder Traversal

Left → Root → Right

BST mein inorder traversal sorted values provide karta hai.

### 2. Preorder Traversal

Root → Left → Right

### 3. Postorder Traversal

Left → Right → Root

### 4. Level Order Traversal

Tree ko level by level visit karta hai.

Is mein generally Queue use hoti hai.

### Example

```javascript
function inorder(root) {
  if (!root) return;

  inorder(root.left);

  console.log(root.value);

  inorder(root.right);
}
```

---

# 22. Heap & Priority Queue

Heap aik special tree-based data structure hai.

Iska use priority-based processing ke liye hota hai.

### Types

**Min Heap**

Parent node ki value children se smaller ya equal hoti hai.

```text
       10
      /  \
     20   30
```

**Max Heap**

Parent node ki value children se greater ya equal hoti hai.

```text
       90
      /  \
     70   60
```

### Operations

| Operation | Complexity |
|---|---|
| Find Min/Max | O(1) |
| Insert | O(log n) |
| Remove Root | O(log n) |
| Build Heap | O(n) |

### Applications

- Task scheduling.
- Priority queues.
- Top K elements.
- Dijkstra's Algorithm.
- Heap Sort.

---

# 23. Graphs

Graph aik non-linear data structure hai jo vertices aur edges par based hota hai.

- Vertex: Node.
- Edge: Connection between nodes.

### Example

```text
       A
      / \
     B   C
     |   |
     D---E
```

Graphs real-world relationships represent karne ke liye use hote hain.

### Types of Graphs

1. Directed Graph.
2. Undirected Graph.
3. Weighted Graph.
4. Unweighted Graph.
5. Cyclic Graph.
6. Acyclic Graph.
7. Connected Graph.
8. Disconnected Graph.

### Graph Representation

**1. Adjacency Matrix**

2D array ke through connections represent karte hain.

```javascript
const graph = [
  [0, 1, 1],
  [1, 0, 0],
  [1, 0, 0]
];
```

**2. Adjacency List**

Har node ke connected nodes ki list maintain hoti hai.

```javascript
const graph = {
  A: ["B", "C"],
  B: ["A", "D"],
  C: ["A"],
  D: ["B"]
};
```

Adjacency List sparse graphs ke liye memory efficient hoti hai.

---

# 24. BFS (Breadth First Search)

BFS graph traversal algorithm hai.

Ye graph ko level by level explore karta hai.

BFS mein Queue use hoti hai.

### Implementation

```javascript
function bfs(graph, start) {
  const visited = new Set();
  const queue = [start];

  visited.add(start);

  while (queue.length > 0) {
    const node = queue.shift();

    console.log(node);

    for (const neighbor of graph[node]) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }
}
```

Time Complexity: O(V + E)

V = Vertices

E = Edges

### Applications

- Shortest path in unweighted graphs.
- Social network connections.
- Level-order traversal.
- Network broadcasting.

---

# 25. DFS (Depth First Search)

DFS graph traversal algorithm hai.

Ye aik path ko maximum depth tak explore karta hai, phir backtrack karta hai.

DFS recursion ya Stack se implement hota hai.

### Implementation

```javascript
function dfs(graph, node, visited = new Set()) {
  if (visited.has(node)) return;

  visited.add(node);

  console.log(node);

  for (const neighbor of graph[node]) {
    dfs(graph, neighbor, visited);
  }
}
```

Time Complexity: O(V + E)

### Applications

- Cycle detection.
- Connected components.
- Path finding.
- Maze solving.
- Topological sorting.

---

# 26. Greedy Algorithms

Greedy Algorithm har step par locally best choice select karta hai.

Iska goal overall optimal solution find karna hota hai.

Lekin har problem mein locally best choice global best solution nahi deti.

### Example: Activity Selection

Aik set of activities mein maximum non-overlapping activities select karna.

Greedy approach mein usually earliest finishing activity select ki jati hai.

### Applications

- Activity Selection.
- Huffman Coding.
- Fractional Knapsack.
- Minimum Spanning Tree.
- Dijkstra's Algorithm (non-negative edge weights).

---

# 27. Backtracking

Backtracking aik problem-solving technique hai jahan hum possible solutions explore karte hain.

Agar koi decision valid solution tak nahi le jata, to hum previous state par wapas aate hain.

Is process ko backtracking kehte hain.

### Example

Maze solving:

```text
Start → Path A → Dead End
          |
       Backtrack
          |
       Path B → Destination
```

### Applications

- Sudoku Solver.
- N-Queens Problem.
- Permutations.
- Combinations.
- Word Search.
- Maze Solving.

---

# 28. Dynamic Programming (DP)

Dynamic Programming aik optimization technique hai jo overlapping subproblems ke results ko store karti hai taake same calculation repeatedly perform na karni pare.

DP mein do important properties hoti hain:

1. Overlapping Subproblems.
2. Optimal Substructure.

### Example: Fibonacci

Normal Recursion:

```javascript
function fibonacci(n) {
  if (n <= 1) return n;

  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

Is implementation mein same calculations repeatedly hoti hain.

Time Complexity: O(2ⁿ) approximately.

### Memoization (Top-Down DP)

```javascript
function fibonacci(n, memo = {}) {
  if (n <= 1) return n;

  if (memo[n] !== undefined) {
    return memo[n];
  }

  memo[n] =
    fibonacci(n - 1, memo) +
    fibonacci(n - 2, memo);

  return memo[n];
}
```

Time Complexity: O(n)

### Tabulation (Bottom-Up DP)

```javascript
function fibonacci(n) {
  if (n <= 1) return n;

  const dp = [0, 1];

  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }

  return dp[n];
}
```

Time Complexity: O(n)

### Important DP Problems

1. Fibonacci.
2. Climbing Stairs.
3. House Robber.
4. Coin Change.
5. Longest Common Subsequence.
6. Longest Increasing Subsequence.
7. 0/1 Knapsack.
8. Unique Paths.
9. Edit Distance.

---

# 29. Trie

Trie aik tree-based data structure hai jo strings aur prefixes efficiently store aur search karne ke liye use hota hai.

Isay Prefix Tree bhi kehte hain.

### Example

Words:

```text
CAT
CAR
CARE
```

Trie:

```text
       Root
        |
        C
        |
        A
       / \
      T   R
          |
          E
```

### Applications

- Search autocomplete.
- Dictionary.
- Spell checker.
- Prefix search.
- Search suggestions.

---

# 30. Bit Manipulation

Bit Manipulation mein binary bits ke upar operations perform karte hain.

Computer numbers ko binary form mein represent karta hai.

Example:

```text
5 = 0101
3 = 0011
```

### Important Operators

| Operator | Name | Purpose |
|---|---|---|
| & | AND | Dono bits 1 hon to 1 |
| \| | OR | Kisi aik bit ke 1 hone par 1 |
| ^ | XOR | Bits different hon to 1 |
| ~ | NOT | Bits invert karta hai |
| << | Left Shift | Bits left shift karta hai |
| >> | Right Shift | Bits right shift karta hai |

### Example

```javascript
console.log(5 & 3);
```

Output:

```text
1
```

### Applications

- Check even/odd.
- Check whether a number is power of two.
- Find unique number.
- Bit masks.
- Memory-efficient flags.

Note: JavaScript bitwise operators 32-bit integer representation par operate karte hain.

---

# 31. Common Problem-Solving Patterns

DSA problems solve karne ke liye kuch common patterns learn karna important hai.

| Pattern | Use Case |
|---|---|
| Two Pointers | Pair searching |
| Sliding Window | Continuous subarrays |
| Binary Search | Sorted data |
| Fast & Slow Pointers | Linked List cycles |
| Hashing | Fast lookup |
| Prefix Sum | Range sum |
| Recursion | Divide into smaller problems |
| Backtracking | Explore possibilities |
| Dynamic Programming | Repeated subproblems |
| BFS | Level-wise traversal |
| DFS | Deep traversal |
| Greedy | Local optimal choices |
| Monotonic Stack | Next greater/smaller element |
| Topological Sort | Dependency ordering |
| Union Find | Connected components |

---

# 32. DSA Interview Preparation

Technical interviews mein commonly ye topics pooche jate hain:

### Beginner Level

- Arrays
- Strings
- Loops
- Objects
- Hash Maps
- Basic Searching
- Basic Sorting
- Time Complexity

### Intermediate Level

- Linked Lists
- Stack
- Queue
- Recursion
- Binary Search
- Two Pointers
- Sliding Window
- Trees
- BFS
- DFS

### Advanced Level

- Graph Algorithms
- Dynamic Programming
- Backtracking
- Heaps
- Tries
- Greedy Algorithms
- Advanced Binary Search
- Bit Manipulation

### Important Interview Questions

1. Two Sum.
2. Valid Anagram.
3. Contains Duplicate.
4. Best Time to Buy and Sell Stock.
5. Maximum Subarray.
6. Valid Parentheses.
7. Reverse Linked List.
8. Merge Two Sorted Lists.
9. Binary Tree Level Order Traversal.
10. Maximum Depth of Binary Tree.
11. Number of Islands.
12. Course Schedule.
13. Climbing Stairs.
14. Coin Change.
15. Longest Substring Without Repeating Characters.

---

# 33. Practice Platforms

DSA practice ke liye ye platforms useful hain:

### 1. LeetCode

Coding interviews aur algorithm problems ke liye.

https://leetcode.com/

### 2. HackerRank

Beginner-friendly programming aur DSA practice.

https://www.hackerrank.com/

### 3. GeeksforGeeks

Data Structures aur Algorithms ki detailed explanations.

https://www.geeksforgeeks.org/

### 4. NeetCode

Interview preparation aur structured DSA roadmap.

https://neetcode.io/

### 5. Codeforces

Competitive programming aur advanced problem-solving.

https://codeforces.com/

---

# 34. Complete DSA Learning Roadmap

Recommended learning sequence:

## Phase 1: Fundamentals

- Programming fundamentals
- Time Complexity
- Space Complexity
- Big O Notation
- Arrays
- Strings
- Objects
- Hash Maps
- Hash Sets

## Phase 2: Basic Data Structures

- Linked Lists
- Stack
- Queue
- Recursion

## Phase 3: Core Algorithms

- Linear Search
- Binary Search
- Bubble Sort
- Selection Sort
- Insertion Sort
- Merge Sort
- Quick Sort

## Phase 4: Problem-Solving Patterns

- Two Pointers
- Sliding Window
- Prefix Sum
- Fast & Slow Pointers
- Hashing
- Binary Search Patterns

## Phase 5: Trees & Graphs

- Binary Trees
- Binary Search Trees
- Tree Traversal
- Heaps
- Priority Queues
- Graphs
- BFS
- DFS

## Phase 6: Advanced Algorithms

- Greedy Algorithms
- Backtracking
- Dynamic Programming
- Trie
- Union Find
- Topological Sorting
- Shortest Path Algorithms
- Minimum Spanning Tree
- Bit Manipulation

## Phase 7: Interview Preparation

- Solve Easy problems.
- Move towards Medium problems.
- Practice selected Hard problems.
- Analyze Time Complexity.
- Analyze Space Complexity.
- Learn multiple approaches.
- Practice explaining solutions.

---

# 35. Recommended Daily Practice

Consistency is more important than solving hundreds of problems in one day.

| Time | Activity |
|---|---|
| 30 Minutes | Learn a new concept |
| 30 Minutes | Understand implementation |
| 45 Minutes | Solve coding problems |
| 15 Minutes | Review previous problems |

### Weekly Target

- 5 days learning and coding.
- 1 day revision.
- 1 day solving mixed problems.

### Important Rules

1. Pehle problem ko khud understand karo.
2. Direct solution copy mat karo.
3. Brute-force approach samjho.
4. Phir optimized solution find karo.
5. Time Complexity calculate karo.
6. Space Complexity calculate karo.
7. Same problem kuch din baad dobara solve karo.

---

# Final Thoughts

DSA sirf coding interview pass karne ke liye nahi hai. Ye programming fundamentals aur problem-solving skills improve karta hai.

Aik strong developer ko ye samajhna chahiye:

- Data ko efficiently kaise store karna hai.
- Data ko quickly kaise search karna hai.
- Algorithms ko optimize kaise karna hai.
- Memory usage kaise reduce karni hai.
- Large input sizes ko efficiently kaise handle karna hai.

**Remember: Learn the concept → Understand the logic → Implement in JavaScript → Analyze complexity → Solve problems.**

Happy Coding! 🚀