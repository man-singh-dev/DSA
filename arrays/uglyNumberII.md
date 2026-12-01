# LeetCode 1201 – Ugly Number III
**Topics:** Binary Search on Answer, GCD, LCM, Inclusion-Exclusion Principle

## 1. Problem Understanding
Given three integers `a`, `b`, `c` and an integer `n`, find the `n-th` positive integer divisible by at least one of `a`, `b`, or `c`.

**Example:**
```cpp
n = 4, a = 2, b = 3, c = 5
```
Ugly number sequence: `2, 3, 4, 5, 6, 8, 9, 10...`
Answer = `5`.

## 2. Intuition – How to Think About the Problem
Generating every number and checking divisibility is inefficient, especially when `n` is large (up to 10^9).

Instead of directly finding the N-th ugly number, change the question:
**How many ugly numbers exist between 1 and X?**

If we can efficiently calculate this count, we can use Binary Search to find the smallest `X` for which `count(X) >= n`.

This gives us two main tasks:
1. Calculate the number of ugly numbers up to X.
2. Binary search for the smallest X that contains at least n ugly numbers.

## 3. Solution Phase 1 – Counting Multiples
Suppose `X = 10`, `a = 2`, `b = 3`, `c = 5`.

- Multiples of 2: 2, 4, 6, 8, 10 → 10/2 = 5
- Multiples of 3: 3, 6, 9 → 10/3 = 3
- Multiples of 5: 5, 10 → 10/5 = 2

Initially:
```cpp
count = x/a + x/b + x/c;
```
But this counts some numbers multiple times:
- 6 is counted by both 2 and 3.
- 10 is counted by both 2 and 5.

We need to remove duplicates.

## 4. Solution Phase 2 – Inclusion-Exclusion Principle
**LCM (Least Common Multiple):** The smallest number divisible by both given numbers.

For example:
- LCM(2,3) = 6
- LCM(2,5) = 10
- LCM(3,5) = 15

Numbers divisible by both `a` and `b` are multiples of `LCM(a,b)`. Their count up to X is:
```cpp
x / lcm(a,b)
```

Therefore, subtract all pairwise duplicates:
```cpp
count = x/a + x/b + x/c;

count -= x/lcm(a,b);
count -= x/lcm(a,c);
count -= x/lcm(b,c);
```

**Why add LCM of all three?**

Numbers divisible by all three were:
- Counted three times initially.
- Subtracted three times during pairwise duplicate removal.

Their net contribution becomes zero, but they should be counted once. So add them back:
```cpp
count += x/lcm(lcm(a,b),c);
```

**Final formula:**
```cpp
count = x/a + x/b + x/c
      - x/lcm(a,b)
      - x/lcm(a,c)
      - x/lcm(b,c)
      + x/lcm(lcm(a,b),c);
```
This is called the Inclusion-Exclusion Principle.

## 5. Solution Phase 3 – GCD and LCM
LCM can be calculated using GCD:
```cpp
LCM(a,b) = (a / GCD(a,b)) * b
```
C++ provides `gcd()` in the `<numeric>` header.

```cpp
long long getLCM(long long a, long long b) {
    return (a / gcd(a,b)) * b;
}
```
We divide before multiplying to reduce the risk of overflow.

## 6. Solution Phase 4 – Binary Search on Answer
We need the smallest X such that:
```cpp
countUgly(X) >= n
```

**Finding the search range:**

```cpp
low = 1;
high = n * min(a,b,c);
```

Why is this a valid upper bound?

The smallest divisor produces multiples most frequently. Its first n multiples are:
```text
d, 2d, 3d, ... nd
```
All are ugly numbers. Therefore, the N-th ugly number cannot exceed `n * d`, where `d = min(a,b,c)`.

**Binary Search conditions:**
```cpp
if (count >= n)
    high = mid;
else
    low = mid + 1;
```
- `count >= n`: Enough ugly numbers exist. Try a smaller X.
- `count < n`: Not enough ugly numbers. Search right.

When `low == high`, we have found the smallest valid X.

## 7. Complete C++ Solution (Overflow Protected)
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:

    long long getLCM(long long a, long long b, long long limit) {
        long long g = gcd(a, b);
        long long first = a / g;

        if (first > limit / b)
            return limit;

        return first * b;
    }

    long long countUgly(long long x, int a, int b, int c,
                        long long ab, long long ac,
                        long long bc, long long abc) {

        long long count = x/a + x/b + x/c;

        count -= x/ab;
        count -= x/ac;
        count -= x/bc;

        count += x/abc;

        return count;
    }

    int nthUglyNumber(int n, int a, int b, int c) {

        long long low = 1;
        long long high = 1LL * min(a, min(b,c)) * n;

        long long limit = high + 1;

        long long ab = getLCM(a,b,limit);
        long long ac = getLCM(a,c,limit);
        long long bc = getLCM(b,c,limit);

        long long abc = getLCM(ab,c,limit);

        while (low < high) {

            long long mid = low + (high-low)/2;

            long long count = countUgly(mid,a,b,c,
                                        ab,ac,bc,abc);

            if (count >= n) {
                high = mid;
            }
            else {
                low = mid + 1;
            }
        }

        return low;
    }
};
```

**Overflow protection explanation:**
The actual LCM can exceed the binary search range and overflow `long long`. We cap it at `limit = high + 1`. This is safe because `mid` never exceeds `high`, so `mid / limit` is always zero. We only need to know that the LCM is larger than the search range, not its exact value.

The condition `first > limit / b` checks whether multiplication would exceed the limit before performing it.

## 8. Dry Run
Input:
```cpp
n = 4, a = 2, b = 3, c = 5
```
Search range:
```text
low = 1
high = 2 * 4 = 8
```
The counting function gives:

| X | Ugly numbers up to X | Count |
|---|---|---:|
| 2 | 2 | 1 |
| 3 | 2, 3 | 2 |
| 4 | 2, 3, 4 | 3 |
| 5 | 2, 3, 4, 5 | 4 |
| 6 | 2, 3, 4, 5, 6 | 5 |

Binary Search:
- `mid = 4`: count = 3, less than 4 → `low = 5`.
- `mid = 6`: count = 5, enough → `high = 6`.
- `mid = 5`: count = 4, enough → `high = 5`.
- Now `low == high == 5`.

Answer = **5**.

## 9. Complexity Analysis
Let `H = n * min(a,b,c)`.

- LCM calculations: O(log(max(a,b,c))) using GCD.
- Counting ugly numbers: O(1) after LCM preprocessing.
- Binary Search: O(log H) iterations.

**Overall Time Complexity:** O(log(max(a,b,c)) + log H).

**Space Complexity:** O(1).

## 10. Where I Got Stuck / Important Concepts
- Initially, I thought about generating ugly numbers one by one. The better approach is to count valid numbers up to X.
- `x/a` counts multiples of a up to x using integer division.
- LCM helps find numbers common to two or more divisibility sets.
- Inclusion-Exclusion removes duplicates and adds back the triple intersection.
- `min(a,b,c) * n` gives a guaranteed upper bound because the smallest divisor alone provides at least n ugly numbers.
- `count >= n` means we have enough numbers, but we still search left to find the smallest valid X.
- `1LL` ensures multiplication happens in long long.
- Use overflow protection while calculating LCM.

## 11. Key Takeaways
1. When asked for the N-th number satisfying a condition, consider Binary Search on Answer.
2. Ask: Can I count how many valid numbers exist up to X?
3. For divisibility problems, use integer division to count multiples.
4. For overlapping divisibility conditions, use Inclusion-Exclusion.
5. Use GCD to calculate LCM efficiently.
6. For Binary Search on Answer, find a monotonic condition.
7. Always establish a valid lower and upper bound.

## 12. Similar Problems to Practise

| Problem | Main Concept | Difficulty |
|---|---|---|
| LC 878 – Nth Magical Number | Binary Search + LCM + Inclusion-Exclusion | Hard |
| LC 1011 – Capacity To Ship Packages Within D Days | Binary Search on Answer | Medium |
| LC 875 – Koko Eating Bananas | Binary Search on Answer | Medium |
| LC 1283 – Find the Smallest Divisor Given a Threshold | Binary Search on Answer | Medium |
| LC 1201 – Ugly Number III | Binary Search + Inclusion-Exclusion | Hard |
| LC 204 – Count Primes | Mathematical Counting / Sieve | Medium |
| LC 233 – Number of Digit One | Mathematical Counting | Hard |

**Recommended practice order:** LC 875 → LC 1011 → LC 1283 → LC 878.

The most important next problem is **LC 878 – Nth Magical Number** because it uses almost the same mathematical idea as Ugly Number III.