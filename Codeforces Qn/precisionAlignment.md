# Codeforces 2275D — Precision Alignment

Codeforces Round 1125 (Div. 3) · Rating ≈ 1300 · Tags: binary search, greedy, implementation

> **Note:** Codeforces blocked automated access to the full statement. The operations below come from the statement itself. The **goal** and the **input format** were rebuilt from accepted solutions. Check them against the real statement and samples before you submit.

---

## 1. The problem in plain words

You have **n laboratories**. Each lab has **three instruments** with readings `a`, `b`, `c`. Their order is fixed: first, second, third.

In **one action** you pick a lab and apply **exactly one** of these three adjustments:

| Adjustment | Meaning |
|---|---|
| `c += sgn(a − b)` | `c` moves by +1 if a > b, by −1 if a < b, and stays put if a = b |
| `b += sgn(a − c)` | `b` moves by +1 if a > c, by −1 if a < c, and stays put if a = c |
| `a += sgn(b − c)` | `a` moves by +1 if b > c, by −1 if b < c, and stays put if b = c |

(`sgn(x)` is +1, 0 or −1, depending on whether x is positive, zero or negative.)

You may do **at most k actions in total** across all labs.

**Goal:** make the **smallest lab sum** `a + b + c` (taken over all labs) **as large as possible**, and print that value.

### Assumed input / output
```
t                      (number of test cases)
n k
a1 b1 c1
...
an bn cn
```
Print one number per test case: the best possible minimum sum.

---

## 2. How to think about it in an interview

A good interview answer goes through the same steps you'd use on paper:
**understand → simplify → spot the structure → choose the technique → handle edge cases → code.**

### Step 1: "Maximize the minimum" points to binary search on the answer

Whenever a problem says *maximize the minimum* (or *minimize the maximum*) with a *budget*, ask yourself:

> "If I fix a target `T`, can I check quickly whether every lab can reach sum ≥ T within k actions?"

If the answer is yes, and reaching `T` also means you can reach anything smaller (that's **monotonicity**), then you can **binary search on T**.

So the real question shifts to: **what does it cost to raise one lab's sum to T?**

### Step 2: Ignore the other labs and study one lab

Labs don't affect each other. They only share the budget `k`. So work out the cost for a single lab first.

Each action changes the sum `s = a + b + c` by **−1, 0 or +1**, so you can never gain more than 1 per action.
That means the cost is **at least `T − s`**. The question is when you pay exactly that, and when you pay more.

### Step 3: When does an action raise the sum?

Look at each adjustment and ask when it gives **+1**:

- `c += 1` when **a > b**
- `b += 1` when **a > c**
- `a += 1` when **b > c**

### Step 4: The key point (*"once it's good, it stays good"*)

Suppose `a > b`. Apply `c += 1`. Does `a > b` still hold? Yes, because `a` and `b` didn't change.
So you can apply `c += 1` **again and again, forever**, and each action adds exactly 1.

The same reasoning works for the other two:
- `a > c`: `b += 1` repeatedly (a and c never change)
- `b > c`: `a += 1` repeatedly (b and c never change)

**So as soon as any of the three conditions is true, every action adds +1.** Cost = `T − s`. That's the best possible.

### Step 5: When are none of them true?

None of `a > b`, `a > c`, `b > c` holds exactly when

```
a ≤ b ≤ c      (the triple is already sorted, non-decreasing)
```

There are two sub-cases.

**(a) `a = b = c`:** every sgn is 0, so **no action changes anything**. The lab is **locked**.
If its sum is below `T`, the target is impossible.

**(b) Sorted but not all equal:** the only moves available **lower** the sum. You have to "spend" some actions to break the sorted order. There are two ways:

| Way | Move used | Repeat until | Actions |
|---|---|---|---|
| Push `b` below `a` | `b += sgn(a−c) = −1` (since a < c) | b < a, which makes **a > b** true | `b − a + 1` |
| Push `c` below `b` | `c += sgn(a−b) = −1` (needs a < b) | c < b, which makes **b > c** true | `c − b + 1` |

(Lowering `a` never helps, because we want `a` to be large.)

Take the cheaper way: `m = min(b − a, c − b) + 1`.

Those `m` actions **remove m** from the sum, and you then need **m more** to win it back.
So this lab pays an **overhead of `2m`** on top of `T − s`.

> Edge check: if `a = b`, the "push c" move does nothing (sgn = 0). But then `b − a = 0`, so `min` already picks the "push b" way with 1 action. ✔
> If `b = c`, "push c" costs 1 action, and `min` picks it. ✔

### Step 6: Cost formula for one lab

```
if s ≥ T:                 cost = 0
else if a == b == c:      impossible
else if a ≤ b ≤ c:        cost = (T − s) + 2·(min(b−a, c−b) + 1)
else:                     cost = (T − s)
```

The overhead is paid **only if the lab actually needs raising** (s < T). That's why we don't just add it to every lab up front.

### Step 7: Put it together

- `check(T)`: add up the cost over all labs, and stop early if it goes over `k` or a locked lab needs raising.
- **Monotone:** if T is reachable, so is T−1, because every cost only gets smaller.
- **Search range:**
  - `low = min(s_i)` is always reachable at cost 0.
  - `high = low + k + 1` is never reachable, because the weakest lab gains at most 1 per action.

Binary search for the largest reachable T.

---

## 3. Worked example

```
n = 3, k = 5
Lab 1: (1, 2, 3)   s = 6   sorted, not equal → m = min(1,1)+1 = 2 → overhead 4
Lab 2: (2, 1, 1)   s = 4   a > b → overhead 0
Lab 3: (4, 4, 4)   s = 12  locked
```

| T | Lab 1 cost | Lab 2 cost | Lab 3 | Total | ≤ 5? |
|---|---|---|---|---|---|
| 5 | 0 | 1 | 0 | 1 | ✔ |
| 6 | 0 | 2 | 0 | 2 | ✔ |
| 7 | 1 + 4 = 5 | 3 | 0 | 8 | ✘ |

**Answer = 6.** Look at T = 7: lab 1 gets more expensive because it suddenly needs raising and has to pay its overhead.

---

## 4. What to say out loud in the interview (short version)

1. "It's max-min with a budget, so I'll binary search the answer and write a feasibility check."
2. "Labs are independent apart from the budget, so I need the cost to raise one lab to T."
3. "Each action changes the sum by at most 1, so the cost is at least T − s."
4. "An action gives +1 when a>b, a>c or b>c, and that condition never breaks, so after that every move is +1."
5. "The bad case is a ≤ b ≤ c. All equal means locked. Otherwise I pay 2·(min(b−a, c−b)+1) extra to break the order."
6. "Check is O(n), binary search over a range of size k, total O(n log k). Use 64-bit ints."

---

## 5. Code (GNU G++20)

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while (t--) {
        int n;
        ll k;
        cin >> n >> k;

        vector<ll> s(n), extra(n, 0);
        vector<char> locked(n, 0);
        ll lo = LLONG_MAX;

        for (int i = 0; i < n; i++) {
            ll a, b, c;
            cin >> a >> b >> c;
            s[i] = a + b + c;
            if (a == b && b == c)
                locked[i] = 1;                          // stuck forever
            else if (a <= b && b <= c)
                extra[i] = 2 * (min(b - a, c - b) + 1); // cost of breaking the order
            lo = min(lo, s[i]);
        }

        auto ok = [&](ll T) -> bool {
            ll used = 0;
            for (int i = 0; i < n; i++) {
                if (s[i] >= T) continue;
                if (locked[i]) return false;
                used += T - s[i] + extra[i];
                if (used > k) return false;             // early exit avoids overflow
            }
            return true;
        };

        ll hi = lo + k + 1;  // lo always reachable, hi never
        while (hi - lo > 1) {
            ll mid = midpoint(lo, hi);  // C++20, overflow-safe
            if (ok(mid)) lo = mid;
            else hi = mid;
        }
        cout << lo << '\n';
    }
}
```

**Complexity:** O(n log k) time, O(n) memory per test case.

---

## 6. Common mistakes

- **Adding the overhead to every sorted lab.** Pay it only when that lab's sum is below T.
- **Forgetting locked labs** (`a = b = c`). Their sum can never change.
- **Treating any sorted triple as hopeless.** Only the all-equal one is. The others can escape at a cost.
- **Using `int`.** Sums and costs can go past 2³¹, so use `long long`.
- **Not stopping early in `check`.** Adding up a huge total can overflow. Return as soon as `used > k`.
- **Wrong search bounds.** `min(s)` is always reachable, and `min(s) + k + 1` never is.

---

## 7. Optional: without binary search

Sort the labs by sum and raise the weakest ones together, like filling water levels. Each newly included lab adds its overhead once. This also runs in O(n log n), but it has more edge cases. In an interview, binary search on the answer is the safer choice: it's easier to explain and harder to get wrong.