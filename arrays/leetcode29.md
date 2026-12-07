# LeetCode 29: Divide Two Integers

## 1. Problem Statement
Given `dividend` and `divisor`, calculate their division without using `*`, `/`, `%`. Decimal part ignore karna hai (truncate towards zero). Integer overflow handle karna hai.

## 2. Core Idea: Repeated Subtraction + Doubling
Normal division ko repeated subtraction se solve kar sakte hain.

Example: `10 / 3`
- 10 - 3 = 7
- 7 - 3 = 4
- 4 - 3 = 1
Total 3 times subtract hua, answer = 3.

**Problem:** Agar dividend bahut bada ho, toh ek-ek subtraction slow hoga.

**Optimization:** Divisor ko repeatedly double karenge aur largest possible multiple subtract karenge.

Example: `43 / 3`

| Multiple | Value | Quotient contribution |
|---|---:|---:|
| 3 × 1 | 3 | 1 |
| 3 × 2 | 6 | 2 |
| 3 × 4 | 12 | 4 |
| 3 × 8 | 24 | 8 |

Ab largest possible multiple subtract karenge:
- 43 - 24 = 19 → answer = 8
- 19 - 12 = 7 → answer = 12
- 7 - 6 = 1 → answer = 14

Final answer = **14**.

**Algorithm:**
1. Divisor ko double karte jao jab tak next double remaining dividend se bada na ho.
2. Largest possible multiple subtract karo.
3. Us multiple ka quotient contribution answer mein add karo.
4. Repeat until remaining dividend is smaller than divisor.

## 3. Bit Manipulation Concepts

### A. Left Shift (`<<`)
`x << 1` means bits ko ek position left shift karna. Positive numbers ke liye, overflow na ho toh ye `x * 2` ke equivalent hai.

```cpp
3 << 1   // 6
6 << 1   // 12
12 << 1  // 24
```

Binary example:
```text
3       = 0011
3 << 1  = 0110  (6)
```

Is question mein:
- `temp = temp << 1` → divisor multiple double hota hai.
- `count = count << 1` → quotient contribution double hota hai.

### B. XOR (`^`) for Sign
XOR ka result 1 hota hai jab dono values different hon.

```cpp
bool negative = (dividend < 0) ^ (divisor < 0);
```
- Same signs → positive answer.
- Different signs → negative answer.

## 4. Complete C++ Code

```cpp
class Solution {
public:
    int divide(int dividend, int divisor) {

        // Handle overflow
        if (dividend == INT_MIN && divisor == -1)
            return INT_MAX;

        // Find answer sign using XOR
        bool negative = (dividend < 0) ^ (divisor < 0);

        // Convert to positive long long
        long long a = abs((long long)dividend);
        long long b = abs((long long)divisor);

        long long ans = 0;

        while (a >= b) {

            long long temp = b;
            long long count = 1;

            // Keep doubling
            while (a >= (temp << 1)) {
                temp = temp << 1;
                count = count << 1;
            }

            // Subtract and update answer
            a -= temp;
            ans += count;
        }

        // Apply sign
        if (negative)
            ans = -ans;

        return (int)ans;
    }
};
```

## 5. Dry Run: 43 / 3

Initial: `a = 43`, `b = 3`, `ans = 0`

| Iteration | temp | count | Remaining a | ans |
|---|---:|---:|---:|---:|
| 1 | 24 | 8 | 19 | 8 |
| 2 | 12 | 4 | 7 | 12 |
| 3 | 6 | 2 | 1 | 14 |

Now `a = 1`, which is smaller than `b = 3`. Stop.

Final answer = **14**.

## 6. Important Edge Cases

| Input | Output | Reason |
|---|---:|---|
| 10 / 3 | 3 | Decimal ignored |
| 7 / -3 | -2 | Different signs |
| -7 / -3 | 2 | Same signs |
| INT_MIN / -1 | INT_MAX | Overflow handled |

**Why use `long long`?**

`INT_MIN = -2147483648`. Its positive equivalent `2147483648` cannot fit inside an `int`. Isliye pehle `long long` mein convert karke `abs()` use karte hain.

Note: LeetCode guarantees divisor is not zero.

## 7. Complexity
- **Time:** O(log² N) — outer loop aur inner doubling loop dono logarithmic hain.
- **Space:** O(1) — only constant extra variables.

## 8. Interview Explanation
"I will avoid repeated single subtraction because it can be slow. Instead, I repeatedly double the divisor and its quotient contribution using left shift. I subtract the largest multiple that fits into the remaining dividend, add its contribution to the answer, and repeat. I handle the sign using XOR and separately handle the INT_MIN / -1 overflow case."

## 9. Key Takeaways
- Repeated subtraction can be optimized using doubling.
- `<< 1` doubles a positive number when no overflow occurs.
- XOR helps determine the final sign.
- `long long` is necessary to handle `INT_MIN`.
- Always handle `INT_MIN / -1` separately.
- Understand the logic instead of memorizing the code.