# LeetCode 464 – Can I Win
**Topics:** Game Theory | Recursion | DP | Memoization | Bitmasking

## 1. Problem Statement
Two players take turns choosing numbers from `1` to `maxChoosableInteger`. Each number can be selected only once. The selected numbers are added to a running total. The player who makes the total reach or exceed `desiredTotal` first wins. We play first. Return `true` if we can guarantee a win assuming both players play optimally.

## 2. Approach – Game Theory + DP
- We try every available number.
- If choosing a number reaches the target, we immediately win.
- Otherwise, we give the opponent the next turn.
- If the opponent cannot win from that state, our current choice is a winning move.
- If every possible choice allows the opponent to win, we lose.

**Key Game Theory condition:**
`if(!solve(newMask, remaining-i)) return true;`

Why `!solve()`? Because `solve()` represents whether the current player can win. If the opponent cannot win, we have found a winning move.

## 3. Why Bitmasking?
We need to remember which numbers have already been selected. We could use a boolean array, but bitmasking represents all used numbers using one integer.

Each bit represents one number:
- `0` = Not used
- `1` = Already used

Example: `n = 5`, suppose numbers 2 and 4 are used.

`mask = 01010`

Bit positions are zero-based:
- Bit 0 → Number 1
- Bit 1 → Number 2
- Bit 2 → Number 3
- Bit 3 → Number 4
- Bit 4 → Number 5

### Important Bitmask Operations

**A. Check whether number i is used**
```cpp
if(mask & (1 << (i-1)))
    continue;
```
`1 << (i-1)` creates a bit corresponding to number i. AND checks whether that bit is already set.

**B. Mark number i as used**
```cpp
mask | (1 << (i-1))
```
OR sets that bit to 1.

Example:
```text
mask = 00000
i = 2
1 << (2-1) = 00010

  00000
| 00010
-------
  00010
```

**C. Number of possible masks**
For n numbers, each bit has 2 possibilities (0 or 1).

Total masks = `2^n` = `1 << n`.

## 4. DP State
```cpp
bool solve(int mask, int remaining)
```
- `mask` = Numbers already selected.
- `remaining` = Amount still needed to reach the target.
- Returns `true` if the current player can guarantee a win.

**Why only `dp[mask]` and not `dp[mask][remaining]`?**

Because mask uniquely determines which numbers were selected. Their sum determines how much target remains. Therefore, remaining is also determined by mask.

`dp[mask]`:
- `-1` → Not calculated
- `0` → Current player loses
- `1` → Current player wins

## 5. C++ Solution – Recursion + Memoization
```cpp
class Solution {
public:
    vector<int> dp;
    int n;

    bool solve(int mask, int remaining) {

        // Already calculated
        if(dp[mask] != -1)
            return dp[mask];

        // Try every available number
        for(int i = 1; i <= n; i++) {

            // Check whether i is already used
            if((mask & (1 << (i-1))) != 0)
                continue;

            // If choosing i makes us win
            if(i >= remaining)
                return dp[mask] = 1;

            // Let opponent play
            // If opponent loses, we win
            if(!solve(mask | (1 << (i-1)), remaining-i))
                return dp[mask] = 1;
        }

        // No winning choice available
        return dp[mask] = 0;
    }

    bool canIWin(int maxChoosableInteger, int desiredTotal) {

        n = maxChoosableInteger;

        if(desiredTotal <= 0)
            return true;

        int total = n * (n+1) / 2;

        // Impossible to reach target
        if(total < desiredTotal)
            return false;

        dp.resize(1 << n, -1);

        return solve(0, desiredTotal);
    }
};
```

## 6. Dry Run
Example:
```cpp
maxChoosableInteger = 3
desiredTotal = 4
```
Available numbers: `1, 2, 3`

Initial state:
```cpp
solve(000, 4)
```
Current player needs 4.

**Step 1: Choose 1**
- New mask = `001`
- Remaining = `4-1 = 3`
- Opponent's turn: `solve(001, 3)`

**Step 2: Opponent tries 2**
- New mask = `011`
- Remaining = `3-2 = 1`
- Now our turn: `solve(011, 1)`

We can choose 3, which is greater than or equal to remaining 1. So we win.

Therefore:
`solve(011, 1) = true`

Opponent now knows that choosing 2 allows us to win. So opponent tries another number.

**Step 3: Opponent chooses 3 instead**
- New mask = `101`
- Remaining = `3-3 = 0`

Actually, this is already a winning move for the opponent because 3 reaches the remaining target. Thus the opponent can win after our initial choice of 1.

So:
`solve(001, 3) = false` is NOT correct? No. Since opponent can choose 3 and win immediately, the result is `true`.

Therefore, our initial choice of 1 is losing.

**Step 4: Initial player tries 2**
- New mask = `010`
- Remaining = `4-2 = 2`
- Opponent can choose 2? No, it is already used.
- Opponent can choose 3 and win immediately.

So this choice also loses.

**Step 5: Initial player tries 3**
- New mask = `100`
- Remaining = `4-3 = 1`
- Opponent can choose 1 and win immediately.

This choice also loses.

Final answer: `false`.

**Important:** This example demonstrates why we must consider the opponent's best possible move, not just our own best-looking move.

## 7. Time and Space Complexity
Let `n = maxChoosableInteger`.

**Time Complexity:**
- Total possible masks = `2^n`.
- For each mask, we try at most `n` numbers.

Therefore:
`O(n * 2^n)`

**Space Complexity:**
- DP array stores `2^n` states.
- Recursion stack can go at most `O(n)` deep.

Total: `O(2^n)`.

## 8. Important Points to Remember
1. Game Theory: We win if we can find at least one move that makes the opponent lose.
2. `!solve()` is the key condition in this problem.
3. Every recursive call represents the current player's turn; we don't need separate functions for player 1 and player 2.
4. Use bitmasking when we need to represent a subset of used/selected elements.
5. `mask | (1 << (i-1))` marks a number as used.
6. `mask & (1 << (i-1))` checks whether a number is used.
7. `1 << n` creates `2^n` DP states.
8. Always check whether the sum of all available numbers can reach the target.
9. A state is winning if at least one move leads to a losing state for the opponent.

## 9. Similar Problems for Practice

**Bitmasking + DP**
- LeetCode 526 – Beautiful Arrangement
- LeetCode 698 – Partition to K Equal Sum Subsets
- LeetCode 847 – Shortest Path Visiting All Nodes
- LeetCode 1125 – Smallest Sufficient Team

**Game Theory + DP**
- LeetCode 486 – Predict the Winner
- LeetCode 877 – Stone Game
- LeetCode 1140 – Stone Game II
- LeetCode 1406 – Stone Game III
- LeetCode 375 – Guess Number Higher or Lower II

**Practice order:** 486 → 877 → 1140 → 1406 → 526 → 698.