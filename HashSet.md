Here’s a **clean, GitHub-ready Markdown note** you can directly paste into your wiki. I’ve structured it in a way that’s actually useful during revision/interviews (not just theory dump).

---

# 🔹 HashSet in DSA (Quick Notes)

## 📌 What is a HashSet?

* A **HashSet** stores **unique elements only**
* Internally uses **hashing**
* No duplicates allowed
* Order is **not guaranteed**

---

## ⚡ When to use HashSet

Use HashSet when:

* You need to check **existence quickly**
* You want to **remove duplicates**
* You are tracking **visited elements**
* You need **O(1) lookup**

---

## ⏱ Complexity

| Operation | Time |
| --------- | ---- |
| Insert    | O(1) |
| Delete    | O(1) |
| Search    | O(1) |

---

## 🧠 Common Patterns

### 1️⃣ Presence Check

```js
let set = new Set(nums);

if (set.has(x)) {
    // element exists
}
```

---

### 2️⃣ Remove Duplicates

```js
let unique = [...new Set(nums)];
```

---

### 3️⃣ Pair Problems (Very Common)

👉 Example: Two Sum variant

```js
let set = new Set();

for (let num of nums) {
    if (set.has(target - num)) {
        return true;
    }
    set.add(num);
}
```

---

### 4️⃣ Cancel-Out Pattern

👉 Used in problems like finding unique elements

```js
let set = new Set();

for (let num of nums) {
    if (set.has(num)) {
        set.delete(num);
    } else {
        set.add(num);
    }
}
```

---

### 5️⃣ Visited Tracking (DFS/BFS)

```js
let visited = new Set();

if (!visited.has(node)) {
    visited.add(node);
}
```

---

## ⚠️ Important Things to Remember

### ❌ No Index Access

```js
set[0] // ❌ not allowed
```

---

### ✅ How to Get Values

```js
[...set]                // convert to array
set.values().next().value // first value
```

---

### ❌ No Duplicates

```js
set.add(1);
set.add(1); // ignored
```

---

### 🔁 Iteration

```js
for (let val of set) {
    console.log(val);
}
```

---

## 🧩 When NOT to use HashSet

* When you need **frequency/count** → use Map
* When order matters → use Array
* When you need **sorted data** → use Tree/Heap

---

## 🎯 Interview Triggers (Think HashSet)

If you see:

* “check if element exists”
* “find duplicates”
* “unique elements”
* “visited nodes”
* “pair sum / complement”

👉 Think: **HashSet**

---

## 💡 Pro Tip

> If you only need **presence**, use Set
> If you need **count**, use Map

---

## 🧠 One-line Summary

> **HashSet = Fast lookup + uniqueness**

