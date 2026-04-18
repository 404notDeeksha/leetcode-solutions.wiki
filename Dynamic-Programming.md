## 🧠 What is Dynamic Programming (DP)?

Solve problems by **breaking into overlapping subproblems** and **reusing results** (memoization/tabulation). It is a :
- A problem-solving technique
- Used to avoid recomputation

---

## 🎯 What’s expected from you

* Define **state** (`dp[i]`, `dp[i][j]`)
* Identify **choices**
* Write **recurrence**
* Set **base cases**
* Choose **top-down or bottom-up**
* Optimize space (if possible)

---

## 🧰 Must-know basics

* Recursion
* Arrays / 2D arrays
* Time complexity
* Prefix thinking (build from smaller → bigger)

---

## 🧠 How to approach

1. State kya hai?
2. Choices kya hai?
3. Recurrence?
4. Base case?
5. Loop / memo?

---

## 📦 Core DP Patterns + Problems

### 1. **1D DP (Fibonacci-type)**

f(n)=f(n-1)+f(n-2)

* Climbing Stairs
* Min Cost Climbing Stairs
* House Robber

---

### 2. **Pick / Not Pick (0/1 Knapsack)**

* Partition Equal Subset Sum
* Target Sum
* 0/1 Knapsack Problem

---

### 3. **Grid DP (2D paths)**

* Unique Paths
* Minimum Path Sum
* Unique Paths II

---

### 4. **String DP**

* Longest Common Subsequence
* Edit Distance
* Longest Palindromic Subsequence

---

## ⚡ Memory hook

* “Ways?” → Fibonacci DP
* “Take/skip?” → Knapsack
* “Grid?” → 2D DP
* “Strings?” → LCS DP


Got it—you want a **tight, ordered path + what to search/watch** so DP actually sticks.

---

# 🧠 0) Goal (keep this in mind)

> “State → Choices → Recurrence → Base → Build (memo/tabulation)”

---

# 1️⃣ Learn the *idea* (30–60 min)

### What to search

* **“dynamic programming explained simply”**
* **“overlapping subproblems + optimal substructure”**

### Good resources

* freeCodeCamp (DP intro video)
* Abdul Bari (clear basics)

👉 Don’t go deep—just understand *why DP exists*.

---

# 2️⃣ Recursion → same problem

### Problem

* Fibonacci Number

### What to search

* “fibonacci recursion tree”
* “why recursion is slow”

👉 Build the pain: repeated calls.

---

# 3️⃣ Memoization (top-down DP)

### Same problem again

* Fibonacci with cache

### What to search

* “memoization javascript example”
* “top down dp”

👉 Idea: **store results**

---

# 4️⃣ Tabulation (bottom-up DP)

### Same again

* Fibonacci iterative

### What to search

* “tabulation dp bottom up”
* “space optimization dp”

👉 Idea: **build from 0 → n**

---

# 5️⃣ First real DP pattern (lock it)

### Problems (in order)

* Climbing Stairs
* Min Cost Climbing Stairs
* House Robber

### What to search

* “climbing stairs dp intuition”
* “house robber dp explanation”

👉 Same pattern, different story = brain locks pattern

---

# 6️⃣ Expand to next pattern

### Pick / Not Pick

* Partition Equal Subset Sum
* Target Sum

### What to search

* “0/1 knapsack intuition”
* “subset sum dp”

---

# 7️⃣ 2D thinking (grid)

* Unique Paths
* Minimum Path Sum

### What to search

* “grid dp intuition”

---

# 🧠 Daily structure (important)

Do this per problem:

1. Try recursion (even if slow)
2. See repetition
3. Add memo
4. Convert to tabulation
5. Say pattern out loud

---

# ⚡ Keywords cheat sheet (revise these)

* state
* transition
* recurrence
* base case
* memoization
* tabulation
* overlapping subproblems

---

# 🚀 One-line roadmap

> Fibonacci → Climbing Stairs → House Robber → Knapsack → Grid DP

--

