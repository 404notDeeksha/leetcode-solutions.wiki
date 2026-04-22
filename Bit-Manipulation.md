## 🔢 Bit Manipulation (XOR) — Quick Notes for Interviews

---

### 📌 What is Bit Manipulation?

Bit manipulation involves operating directly on the **binary representation** of numbers using operators like:

* `&` (AND)
* `|` (OR)
* `^` (XOR)
* `~` (NOT)
* `<<` (Left shift)
* `>>` (Right shift)

👉 Most interview problems focus on **XOR** because of its powerful cancellation property.

---

## ⚡ XOR — The Most Important Operator

### 🔑 Core Properties

* `a ^ a = 0` → cancels itself
* `a ^ 0 = a` → identity
* XOR is **commutative & associative**
  → Order does NOT matter

---

### 🧠 Binary Rule

| A | B | A ^ B |
| - | - | ----- |
| 0 | 0 | 0     |
| 0 | 1 | 1     |
| 1 | 0 | 1     |
| 1 | 1 | 0     |

👉 XOR gives **1 when bits differ**

---

## 💡 Key Patterns (VERY IMPORTANT)

---

### 1. 🧩 Single Number (All duplicates twice except one)

👉 Pattern:

```id="o5l1cx"
result ^= num
```

👉 Use when:

* Every element appears **twice except one**

---

### 2. 🔍 Missing Number (0 → n range)

👉 Pattern:

```id="8s5q3r"
xor ^= i ^ nums[i]
```

👉 Use when:

* Numbers are in **continuous range**
* Exactly **one missing**

---

### 3. 🧪 Two Unique Numbers (others appear twice)

👉 Idea:

* XOR all → gives `a ^ b`
* Find a differing bit
* Split into two groups

---

### 4. 🔢 Check if number is power of 2

```id="2t5mql"
n & (n - 1) === 0
```

👉 Removes lowest set bit

---

### 5. 🔁 Remove lowest set bit

```id="l9qk7v"
n & (n - 1)
```

---

### 6. 📊 Count set bits

```id="u2j9pm"
while(n){
  n = n & (n - 1);
  count++;
}
```

---

## 🧠 How to Recognize XOR Problems

Look for these signals:

* “Every element appears twice except one”
* “Find missing number in range”
* “Find unique element”
* “Constant space required”
* “No extra data structures allowed”

👉 Trigger thought: **Can I cancel duplicates?**

---

## ⚠️ Common Mistakes

* Writing `xor ^ =` instead of `xor ^=`
* Forgetting XOR properties
* Confusing with prefix sum ❌
* Using XOR when elements don’t follow pairing rules ❌

---

## 🚫 When NOT to Use XOR

* When elements are not paired logically
* When frequency > 2 (needs different handling)
* When order or subarrays matter

---

## 🧠 Mental Models

* **XOR = cancellation tool**
* **Sum = arithmetic tool**
* **HashMap = frequency tool**

---

## ⏱️ Complexity

* Time: **O(n)**
* Space: **O(1)**

---

## 🔥 Final Takeaway

👉
**“Whenever you see duplicate cancellation or a missing element in a range, think XOR first.”**

---
