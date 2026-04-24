# ⚡ Core Idea

* Build info **from start → i**
* Use it to answer queries about **subarrays in O(1)**

👉 Think:

> “If I know prefix till `i`, I can compute any subarray ending at `i`”

---

# 🧠 1. Prefix Sum (Most Important)

### Definition

```
prefix[i] = nums[0] + nums[1] + ... + nums[i]
```

### Subarray Sum Trick

```
sum(l → r) = prefix[r] - prefix[l-1]
```

---

# 🔥 2. Subarray Sum = K (Top Interview Trick)

👉 Use **hashmap + prefix sum**

### Idea

If:

```
prefix[j] - prefix[i] = k
```

Then:

```
prefix[i] = prefix[j] - k
```

### Pattern

```js
let map = new Map();
map.set(0, 1); // VERY IMPORTANT
let sum = 0, count = 0;

for (let num of nums) {
    sum += num;

    if (map.has(sum - k)) {
        count += map.get(sum - k);
    }

    map.set(sum, (map.get(sum) || 0) + 1);
}
```

### 🔑 Key Insight

* You’re **not checking subarrays directly**
* You’re checking **how many times (sum - k) appeared before**

---

# ⚡ 3. Why `map.set(0,1)`?

👉 Handles case:

```
prefix itself == k
```

Without it → you miss subarrays starting from index 0

---

# 🧩 4. Variants You MUST Recognize

### ✅ Count subarrays with sum = k

→ Prefix + hashmap

### ✅ Longest subarray with sum = k

→ Store **first occurrence only**

```js
if (!map.has(sum)) map.set(sum, i);
```

---

### ✅ Subarray sum = 0

→ Same pattern, just k = 0

---

### ✅ Equal 0s and 1s

👉 Convert:

```
0 → -1
```

Then problem becomes:

```
sum = 0
```

---

### ✅ Binary array sum (0/1 only)

👉 Use prefix OR sliding window (both valid)

---

# ⚡ 5. Prefix XOR Pattern (VERY COMMON)

### Key Properties of XOR

* `a ^ a = 0`
* `a ^ 0 = a`

### Trick

```
xor(l → r) = prefixXor[r] ^ prefixXor[l-1]
```

### Subarray XOR = k

```
prefixXor ^ k = previous prefix
```

Same hashmap logic as sum!

---

# ⚡ 6. Prefix Frequency Trick

Used when:

* You care about **counts, not sums**

Example:
👉 “Number of subarrays with equal frequency”

Use:

```
map of prefix states
```

---

# ⚡ 7. Prefix Mod Trick (CRUCIAL)

### Subarray sum divisible by k

👉 Key Idea:

```
(prefix[j] - prefix[i]) % k = 0
```

Means:

```
prefix[j] % k == prefix[i] % k
```

### Pattern

```js
let map = new Map();
map.set(0, 1);
let sum = 0, count = 0;

for (let num of nums) {
    sum += num;
    let mod = ((sum % k) + k) % k;

    if (map.has(mod)) {
        count += map.get(mod);
    }

    map.set(mod, (map.get(mod) || 0) + 1);
}
```

---

# ⚡ 8. Prefix Min/Max (Kadane Link)

👉 Used in:

* Max subarray
* Min subarray

Idea:

```
current sum - minimum prefix seen so far
```

---

# 🚨 Common Mistakes

* ❌ Forgetting `map.set(0,1)`
* ❌ Overwriting index (when longest needed)
* ❌ Negative modulo bug (`% k`)
* ❌ Using sliding window where negatives exist (won’t work)

---

# 🧠 Recognition Cheat Code

If question says:

* “subarray”
* “count”
* “sum / XOR / divisible”
* “exact k”

👉 80% chance = **Prefix + HashMap**

---

# 💡 One-Line Mental Model

> “Store what I’ve seen so far, and use it to validate current state.”
