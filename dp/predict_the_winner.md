# LeetCode 486 – Predict the Winner

## Problem
Given an array `nums`, two players take turns picking either the first or last element. Both play optimally. Return `true` if Player 1 can win or tie, otherwise `false`.

## Approach – Recursion + Memoization (DP)

We calculate the **maximum score difference between the current player and the opponent**.

- `solve(nums, i, j)` represents the maximum score difference possible when playing with elements from index `i` to `j`.
- Current player has two choices: pick the leftmost or rightmost element.
- If we pick left, our score is `nums[i]`, but then the opponent plays on the remaining array. So difference = `nums[i] - solve(nums, i+1, j)`.
- If we pick right, difference = `nums[j] - solve(nums, i, j-1)`.
- We take `max(left, right)` because the current player wants to maximize their score advantage.
- Base case: If `i == j`, only one element remains, so the current player takes it and returns `nums[i]`.
- Store the result in `dp[i][j]` to avoid recalculating the same subproblem.

## Code (C++)

```cpp
class Solution {
public:
    int dp[501][501];

    int solve(vector<int>& nums, int i, int j) {
        // Only one element remains
        if(i == j)
            return nums[i];

        // Already calculated
        if(dp[i][j] != -1)
            return dp[i][j];

        // Pick left
        int left = nums[i] - solve(nums, i+1, j);

        // Pick right
        int right = nums[j] - solve(nums, i, j-1);

        return dp[i][j] = max(left, right);
    }

    bool predictTheWinner(vector<int>& nums) {
        memset(dp, -1, sizeof(dp));
        int n = nums.size();
        return solve(nums, 0, n-1) >= 0;
    }
};
```

## Understanding the Return Value

`solve()` returns an `int` representing the maximum score difference.

- Positive → Player 1 wins.
- Zero → Both players tie.
- Negative → Player 2 wins.

`predictTheWinner()` returns a `bool`. The condition `solve(...) >= 0` converts the score difference into `true` or `false`.

## Important Interview Takeaways
1. When two players play optimally, think about **minimax / game DP**.
2. Instead of calculating both players' individual scores, calculate their score difference.
3. Use subtraction because the opponent becomes the current player in the remaining subproblem.
4. `max(left, right)` because the current player wants the best possible outcome.
5. State: `dp[i][j]` = maximum score difference for subarray `[i...j]`.
6. Base case: `i == j`.
7. Time Complexity: `O(n²)`.
8. Space Complexity: `O(n²)` for DP + `O(n)` recursion stack.

## Similar Questions to Practice
1. **LeetCode 877 – Stone Game**: Two players pick piles from either end.
2. **LeetCode 375 – Guess Number Higher or Lower II**: Minimax interval DP.
3. **LeetCode 464 – Can I Win**: Game theory + bitmask DP.
4. **LeetCode 486 – Predict the Winner**: Score difference DP.
5. **LeetCode 1406 – Stone Game III**: Game DP with score difference.
6. **LeetCode 1140 – Stone Game II**: Game theory + DP.

**Pattern to remember:** When two players make optimal choices and take turns, try defining `solve(state)` as the maximum advantage the current player can achieve over the opponent.