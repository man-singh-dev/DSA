
# Alternating Segment Operation

## 1. Problem
Given two arrays `a` and `b` of length `n`, determine whether we can transform `a` into `b`.

Allowed operation:
- Choose a segment `[l, r]`.
- If `(i-l)` is even, add `1` to `a[i]`.
- If `(i-l)` is odd, subtract `1` from `a[i]`.

Pattern: `+1, -1, +1, -1, ...`

Return YES if transformation is possible, otherwise NO.

## 2. Solution Methodology

### Step 1: Calculate Difference Array
We need to find how much each element must change.

`d[i] = b[i] - a[i]`

Example:
```text
a = [1, 4, 5, 2]
b = [1, 5, 4, 3]

d = [0, 1, -1, 1]
```

### Step 2: Observe Prefix Sums

`prefix[k] = d[0] + d[1] + ... + d[k]`

Consider one operation:

```text
Operation:  +1  -1  +1  -1  +1
Prefix:      1   0   1   0   1
```

**Important observation:** The prefix sum contribution of one operation is always either `0` or `1`, never negative.

Even after multiple operations, a prefix sum cannot become negative.

Therefore:

`Every prefix sum of (b-a) must be >= 0`

### Step 3: Why is this condition sufficient?

We can independently increase every prefix sum:

1. Operation `[k, k+1]` applies `+1, -1`.
   - Only `prefix[k]` increases by 1.
   - All other prefix sums remain unchanged.

2. Operation `[n, n]` applies only `+1`.
   - Only the last prefix sum increases by 1.

Hence, if all prefix sums are non-negative, we can construct the required difference array.

### Final Condition

```text
If any prefix sum < 0 -> NO
Otherwise             -> YES
```

## 3. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;

    while (t--) {
        int n;
        cin >> n;

        vector<long long> a(n), b(n);

        for (int i = 0; i < n; i++)
            cin >> a[i];

        for (int i = 0; i < n; i++)
            cin >> b[i];

        long long prefix = 0;
        bool possible = true;

        for (int i = 0; i < n; i++) {
            prefix += b[i] - a[i];

            if (prefix < 0) {
                possible = false;
                break;
            }
        }

        cout << (possible ? "YES" : "NO") << '\n';
    }

    return 0;
}
```

## 4. Dry Run

```text
a = [1, 4, 5, 2]
b = [1, 5, 4, 3]

d = [0, 1, -1, 1]
```

| i | d[i] | Prefix calculation | Prefix |
|---|---:|---|---:|
| 0 | 0 | 0 + 0 | 0 |
| 1 | 1 | 0 + 1 | 1 |
| 2 | -1 | 1 - 1 | 0 |
| 3 | 1 | 0 + 1 | 1 |

All prefix sums are non-negative.
Answer: **YES**
Valid operations:
- `[2,3]` gives `[0,+1,-1,0]`.
- `[4,4]` gives `[0,0,0,+1]`.

Together they produce `[0,1,-1,1]`.

## 5. Complexity
- Time: `O(n)` per test case.
- Total time: `O(sum of n)`.
- Auxiliary space: `O(1)` excluding input arrays.
- Use `long long` because prefix sums can exceed the `int` range.
## 6. Compact Revision Notes
```text
1. d[i] = b[i] - a[i]
2. prefix += d[i]
3. If prefix < 0 -> NO
4. Otherwise -> YES
WHY?
One operation: +1, -1, +1, -1...
Prefix contribution: 1, 0, 1, 0...
Therefore, prefix can never be negative.
SUFFICIENCY:
[k, k+1] increases only prefix[k] by 1.
[n, n] increases only prefix[n] by 1.
TIME: O(n)
EXTRA SPACE: O(1)
```

## 7. Interview Explanation

"I first calculate the difference array `d[i] = b[i] - a[i]`, which represents the required change at every position.
Then I calculate its prefix sums.
A single operation has an alternating pattern starting with +1. Its prefix contribution is always either 0 or 1, so no prefix sum can become negative.
This condition is also sufficient because operation `[k,k+1]` increases only the kth prefix sum, while `[n,n]` increases only the last prefix sum.
Therefore, I traverse the array, maintain a running prefix sum, and return NO if it becomes negative; otherwise YES."
