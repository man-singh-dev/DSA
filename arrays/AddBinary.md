# LeetCode 67 — Add Binary

**Topic:** Strings | Two Pointers | Binary Addition

## 1. Problem
Given two binary strings `a` and `b`, return their sum as a binary string.

**Example:**
```text
Input:  a = "11", b = "1"
Output: "100"

11 + 1 = 100 (binary)
```

## 2. Approach — Add from Right to Left
Just like normal addition, start from the last digit of both strings.

**Variables:**
- `i = a.size()-1` → last index of `a`
- `j = b.size()-1` → last index of `b`
- `carry = 0` → stores carry from previous addition
- `ans = ""` → stores result (initially in reverse order)

**Steps:**
1. Continue while `i >= 0 || j >= 0 || carry`.
2. Initialize `sum = carry`.
3. If `i >= 0`, add `a[i]-'0'` and decrement `i`.
4. If `j >= 0`, add `b[j]-'0'` and decrement `j`.
5. Append `(sum % 2) + '0'` to answer.
6. Update `carry = sum / 2`.
7. Reverse answer and return it.

## 3. C++ Solution
```cpp
class Solution {
public:
    string addBinary(string a, string b) {
        int i = a.size() - 1;
        int j = b.size() - 1;

        int carry = 0;
        string ans = "";

        while (i >= 0 || j >= 0 || carry) {
            int sum = carry;

            if (i >= 0) {
                sum += a[i] - '0';
                i--;
            }

            if (j >= 0) {
                sum += b[j] - '0';
                j--;
            }

            ans += (sum % 2) + '0';
            carry = sum / 2;
        }

        reverse(ans.begin(), ans.end());
        return ans;
    }
};
```

## 4. Important Concepts

### A. Why subtract `'0'`?
String characters are stored as character codes, not integers.

```cpp
a[i] - '0'
```
Converts a digit character into its integer value.

Example: `'1' - '0' = 49 - 48 = 1`.

### B. Why `sum % 2`?
Gives the remainder after dividing by 2.

This is the binary digit to store.

| sum | sum % 2 |
|---|---|
| 0 | 0 |
| 1 | 1 |
| 2 | 0 |
| 3 | 1 |

### C. Why `sum / 2`?
Integer division gives the carry.

| sum | sum / 2 |
|---|---|
| 0 | 0 |
| 1 | 0 |
| 2 | 1 |
| 3 | 1 |

**Remember:**
- `% 2` → digit to store.
- `/ 2` → carry to next position.

Mathematical relationship:

`sum = 2 * carry + digit`

### D. Why `reverse()`?
We calculate from right to left, so digits are appended in reverse order. Reverse the string to get the correct answer.

## 5. Dry Run

Input:
```text
a = "11"
b = "11"
```

| Iteration | sum | Digit (sum % 2) | carry (sum / 2) | ans |
|---|---:|---:|---:|---|
| 1 | 2 | 0 | 1 | "0" |
| 2 | 3 | 1 | 1 | "01" |
| 3 | 1 | 1 | 0 | "011" |

After reversing: **"110"**

## 6. Understanding the Loops

```cpp
while (i >= 0 || j >= 0 || carry)
```
- `while` controls whether another iteration happens.
- `||` means OR: at least one condition must be true.
- `if (i >= 0)` independently checks whether `a` has digits remaining.
- `if (j >= 0)` independently checks whether `b` has digits remaining.
- If one string is exhausted, its `if` is skipped, but the other can continue.
- Even when both strings are exhausted, the loop continues if carry is non-zero.

**Execution order:** while check → sum initialization → first if → second if → append digit → update carry → repeat.

## 7. Complexity
Let `n = a.length()` and `m = b.length()`.

- **Time:** `O(max(n,m))`
- **Space:** `O(max(n,m))` for the result.

## 8. Interview Takeaways
- Never convert the entire binary string into an integer; it may exceed integer limits.
- Use two pointers to traverse strings from right to left.
- Understand character-to-integer conversion using `-'0'`.
- Understand `% 2` and `/ 2` for binary digit and carry.
- Handle unequal string lengths and leftover carry.
