# LeetCode 1202 — Smallest String With Swaps

## 1. Problem Statement
We are given a string `s` and pairs of indices. For every pair `[a,b]`, we can swap characters at indices `a` and `b` any number of times. We need to return the lexicographically smallest string possible.

**Example:**
```cpp
s = "dcab";
pairs = {{0,3}, {1,2}};
Output = "bacd";
```

## 2. Approach: DSU + HashMap + Sorting

**Core intuition:** If two indices belong to the same connected component, we can rearrange their characters in any order using the allowed swaps. So:
1. Use DSU to find connected components.
2. Group characters belonging to the same component.
3. Sort characters of each component.
4. Place the smallest available character at the smallest available index of that component.

## 3. Step-by-Step Explanation

### Step 1: Build Connected Components Using DSU
```cpp
parent.resize(n);
for(int i = 0; i < n; i++) {
    parent[i] = i;
}

for(auto& p : pairs) {
    unite(p[0], p[1]);
}
```
**Important:** DSU stores indices, NOT characters.

For `s = "dcab"`:

| Index | Character |
|---|---|
| 0 | d |
| 1 | c |
| 2 | a |
| 3 | b |

Given:
```cpp
pairs = {{0,3}, {1,2}};
```
Components:
- Component 1: indices `{0,3}` → characters `{d,b}`
- Component 2: indices `{1,2}` → characters `{c,a}`

**Key understanding:** Index `0` in DSU represents index `0` of the string. We can use that same index to access its character through `s[0]`.

### Step 2: Group Characters According to Their DSU Root
```cpp
unordered_map<int, vector<char>> groups;

for(int i = 0; i < n; i++) {
    int root = find(i);
    groups[root].push_back(s[i]);
}
```
**Understand each line:**
- `i` = current index of the string.
- `find(i)` = tells us which connected component this index belongs to.
- `s[i]` = character present at that index.
- `groups[root].push_back(s[i])` = put that character into the vector belonging to its component.

**Dry Run:**

| i | find(i) | s[i] | Operation |
|---|---|---|---|
| 0 | 0 | d | groups[0].push_back('d') |
| 1 | 1 | c | groups[1].push_back('c') |
| 2 | 1 | a | groups[1].push_back('a') |
| 3 | 0 | b | groups[0].push_back('b') |

After grouping:
```cpp
groups[0] = {'d','b'};
groups[1] = {'c','a'};
```
**Remember:** DSU connects indices. `s[i]` gives the character at that index. We use the DSU root as the map key and the character as the value.

### Step 3: Sort Every Component
```cpp
for(auto& entry : groups) {
    sort(entry.second.begin(), entry.second.end(), greater<char>());
}
```
**Understand `entry`:**
- `entry.first` = map key (root).
- `entry.second` = vector of characters belonging to that root.

Example:
```cpp
entry.first = 0;
entry.second = {'d','b'};
```
`greater<char>()` sorts in descending order.

After sorting:
```cpp
groups[0] = {'d','b'};
groups[1] = {'c','a'};
```
**Why descending order?** Because we will use `.back()` in the next step. In descending order, the smallest character is at the last position.

Example:
```cpp
{'z','m','a'}
```
- `front()` = 'z' (largest)
- `back()` = 'a' (smallest)

### Step 4: Build the Smallest String
```cpp
string ans = "";

for(int i = 0; i < n; i++) {
    int root = find(i);
    char ch = groups[root].back();
    ans += ch;
    groups[root].pop_back();
}

return ans;
```

**Line-by-line explanation:**

1. `string ans = "";` — Create an empty string to store the answer.
2. `for(int i = 0; i < n; i++)` — Traverse the original string indices in order.
3. `int root = find(i);` — Find the component of the current index.
4. `groups[root]` — Access the vector of characters belonging to that component.
5. `.back()` — Pick the smallest remaining character (because we sorted in descending order).
6. `ans += ch;` — Add that character to the answer.
7. `.pop_back()` — Remove the used character so it cannot be selected again.

**Why `pop_back()`?** Suppose:
```cpp
groups[1] = {'c','a'};
```
First time `.back()` returns `'a'`. After `pop_back()`:
```cpp
groups[1] = {'c'};
```
Next time `.back()` returns `'c'`. Without `pop_back()`, we would keep selecting the same character.

## 4. Complete Dry Run

Initially:
```cpp
groups[0] = {'d','b'};
groups[1] = {'c','a'};
ans = "";
```

| i | root = find(i) | groups[root].back() | ans | After pop_back() |
|---|---|---|---|---|
| 0 | 0 | b | "b" | groups[0] = {'d'} |
| 1 | 1 | a | "ba" | groups[1] = {'c'} |
| 2 | 1 | c | "bac" | groups[1] = {} |
| 3 | 0 | d | "bacd" | groups[0] = {} |

**Final Answer: `"bacd"`**

## 5. Important Doubts I Came Across

**Q1. We create components using pairs, but how do we map them to string characters?**
- DSU stores indices, not characters.
- `find(i)` tells us which component index `i` belongs to.
- `s[i]` gives the character at that same index.
- Combining both: `groups[find(i)].push_back(s[i])`.

**Q2. How does `find(i)` identify the component?**
All indices belonging to the same connected component have the same DSU root. So the root acts as the identity of that component.

**Q3. What is `entry.second`?**
In `unordered_map<int, vector<char>>`:
- `entry.first` = root/key.
- `entry.second` = vector of characters.

**Q4. We sorted using `entry.second`. Why do we use `groups[root]` later?**
Both access the same underlying vector.
- `entry.second` accesses the vector through the current map entry.
- `groups[root]` accesses the vector using its root/key.

Sorting modifies the actual vector stored in the map. So later, `groups[root]` gives us the already sorted vector.

**Q5. Why not use `entry.back()`?**
`entry` represents the complete map entry (key + value), not the character vector. The vector is `entry.second`. Also, `entry` is declared inside the sorting loop, so it cannot be accessed outside that loop.

**Q6. Why descending sorting instead of ascending?**
We use `.back()` to pick the smallest character. In descending order, the smallest character is at the end. Alternatively, we could sort ascending and use `.front()`.

**Q7. Why do we need `pop_back()`?**
To remove the character already used. This ensures every character is used exactly once and the next index gets the next smallest available character.

**Q8. Can we independently sort each component?**
Yes. Swaps are possible only within connected components. Characters cannot move between different components, so each component can be optimized independently.

## 6. Complete C++ Solution
```cpp
class Solution {
public:
    vector<int> parent;

    int find(int x) {
        if(parent[x] == x)
            return x;

        return parent[x] = find(parent[x]);
    }

    void unite(int a, int b) {
        int rootA = find(a);
        int rootB = find(b);

        if(rootA != rootB) {
            parent[rootA] = rootB;
        }
    }

    string smallestStringWithSwaps(string s, vector<vector<int>>& pairs) {
        int n = s.size();

        parent.resize(n);
        for(int i = 0; i < n; i++) {
            parent[i] = i;
        }

        // Step 1: Build connected components
        for(auto& p : pairs) {
            unite(p[0], p[1]);
        }

        // Step 2: Group characters by their root
        unordered_map<int, vector<char>> groups;

        for(int i = 0; i < n; i++) {
            int root = find(i);
            groups[root].push_back(s[i]);
        }

        // Step 3: Sort each component in descending order
        for(auto& entry : groups) {
            sort(entry.second.begin(), entry.second.end(), greater<char>());
        }

        // Step 4: Build the smallest string
        string ans = "";

        for(int i = 0; i < n; i++) {
            int root = find(i);
            char ch = groups[root].back();
            ans += ch;
            groups[root].pop_back();
        }

        return ans;
    }
};
```

## 7. Complexity Analysis
Let `n = s.size()` and `m = pairs.size()`.

- DSU initialization: `O(n)`
- Union operations: `O(m * α(n))`
- Grouping characters: `O(n * α(n))` (including DSU finds)
- Sorting all component vectors: `O(n log n)` worst case
- Building the answer: `O(n * α(n))`

**Overall Time Complexity:** `O(n log n + m * α(n))`

**Space Complexity:** `O(n)` for DSU, groups and answer.

## 8. Key Takeaways / Pattern to Remember

Whenever a problem says:
- Some indices/nodes are connected.
- We can perform operations within connected groups.
- We need to rearrange, count, group or process values belonging to connected elements.

Think about this pattern:

1. **DSU:** Find connected components.
2. **HashMap + Vector:** Group values according to their component root.
3. **Process each group:** Sort, count, or select values as required.
4. **Rebuild the answer:** Traverse original indices and use the processed group belonging to each index.

General grouping template:
```cpp
unordered_map<int, vector<int>> groups;

for(int i = 0; i < n; i++) {
    groups[find(i)].push_back(value[i]);
}
```
`value[i]` can be a character, number, or any value associated with index `i`.

**Common mistakes:**
- Grouping by `i` instead of `find(i)`.
- Forgetting DSU stores indices, not characters.
- Sorting the map entry instead of its vector (`entry.second`).
- Using `.back()` with ascending sorting when we need the smallest element.
- Forgetting `pop_back()` and reusing the same character.
- Assuming different components can exchange characters.

## 9. Similar LeetCode Questions to Practise

**DSU Basics:**
1. LC 547 — Number of Provinces
2. LC 684 — Redundant Connection
3. LC 990 — Satisfiability of Equality Equations
4. LC 1319 — Number of Operations to Make Network Connected

**DSU + Grouping / Connected Components:**
5. LC 721 — Accounts Merge
6. LC 839 — Similar String Groups
7. LC 947 — Most Stones Removed with Same Row or Column

**Recommended practice order:** `547 → 684 → 990 → 721 → 1202 → 839 → 947`

## 10. Before Solving Similar Questions, Ask Yourself
1. What are the DSU elements: indices, values, or nodes?
2. What makes two elements connected?
3. What does being in the same component allow us to do?
4. What information should I store for each component?
5. Do I need sorting, frequency counting, or some other processing?
6. How will I map the processed group back to the original indices?

**One-line memory hook:** DSU connects indices → Map groups their values by root → Sort each component → Traverse original indices and consume the smallest remaining value.