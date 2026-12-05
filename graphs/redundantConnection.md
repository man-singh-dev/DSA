# LeetCode 547 – Number of Provinces (DSU / Union Find)

## 1. Problem Understanding
We are given an `n x n` adjacency matrix `isConnected`.
- `isConnected[i][j] = 1` means city `i` and city `j` are directly connected.
- A province is a group of cities connected directly or indirectly.
- We need to count the number of separate groups.

**Example:**
```cpp
isConnected = {
    {1,1,0},
    {1,1,0},
    {0,0,1}
};
Output = 2
```
Cities 0 and 1 belong to one province. City 2 forms another province.

## 2. Core Idea – Disjoint Set Union (DSU)

Think of every city as an individual group initially.

Initially:
```text
{0}  {1}  {2}  {3}
```
Whenever two cities are connected, merge their groups.

For example:
```text
Union(0,1)
{0,1}  {2}  {3}

Union(2,3)
{0,1}  {2,3}
```
Final number of groups = 2.

**Important observation:** Initially, there are `n` separate provinces. Every successful union merges two different groups, so the province count decreases by exactly 1.

Therefore:
`provinces = n - successful unions`

## 3. DSU Implementation

### A. Parent Array
```cpp
vector<int> parent;
```
Stores the parent of every node.
Initially, every node is its own parent:
```cpp
parent[i] = i;
```
This means every city belongs to its own group.

### B. Size Array
```cpp
vector<int> size;
```
Stores the number of nodes in each component's root.

Initially:
```cpp
size.assign(n, 1);
```
Every component contains one city.

### C. Find Function – Path Compression
```cpp
int find(int x){
    if(parent[x] == x)
        return x;
    return parent[x] = find(parent[x]);
}
```
**Purpose:** Find the ultimate root/representative of a component.

- If `parent[x] == x`, x is the root.
- Otherwise, recursively find its root.
- Update `parent[x]` directly to that root.

This is called Path Compression.

Example:
```text
Before:
1 -> 2 -> 3

find(1)

After:
1 -> 3
2 -> 3
3 (root)
```
It makes future find operations faster.

### D. Union Function – Union by Size
```cpp
void unite(int a, int b){
    int rootA = find(a);
    int rootB = find(b);

    if(rootA == rootB) return;

    if(size[rootA] < size[rootB]){
        swap(rootA, rootB);
    }

    parent[rootB] = rootA;
    size[rootA] += size[rootB];
}
```
**Purpose:** Merge two different components.

Steps:
1. Find the roots of both nodes.
2. If roots are equal, they already belong to the same component. Do nothing.
3. Compare their sizes.
4. Attach the smaller component's root below the larger component's root.
5. Update the size of the new root.

This is called Union by Size.

**Why attach smaller to larger?** It keeps the DSU tree relatively shallow, making find operations faster.

## 4. Main Function – How to Think

```cpp
int findCircleNum(vector<vector<int>>& isConnected) {
    int n = isConnected.size();

    parent.resize(n);
    size.assign(n, 1);

    for(int i = 0; i < n; i++){
        parent[i] = i;
    }

    int provinces = n;

    for(int i = 0; i < n; i++){
        for(int j = i + 1; j < n; j++){

            if(isConnected[i][j] == 1){

                int rootA = find(i);
                int rootB = find(j);

                if(rootA != rootB){
                    unite(rootA, rootB);
                    provinces--;
                }
            }
        }
    }

    return provinces;
}
```

### Step-by-step logic

**Step 1: Initialize DSU**
```cpp
parent.resize(n);
size.assign(n, 1);

for(int i = 0; i < n; i++){
    parent[i] = i;
}
```
Every city starts as an independent component.

**Step 2: Initialize province count**
```cpp
int provinces = n;
```
Initially, n cities mean n separate provinces.

**Step 3: Traverse the adjacency matrix**
```cpp
for(int i = 0; i < n; i++){
    for(int j = i + 1; j < n; j++){
```
Why start `j` from `i + 1`?

Because the adjacency matrix is symmetric:
```text
isConnected[0][1] = isConnected[1][0]
```
We only need to check each connection once. We also skip the diagonal because a city is connected to itself.

**Step 4: Check whether cities are connected**
```cpp
if(isConnected[i][j] == 1)
```
If connected, check their component roots.

**Step 5: Check whether they belong to different groups**
```cpp
int rootA = find(i);
int rootB = find(j);

if(rootA != rootB){
    unite(rootA, rootB);
    provinces--;
}
```
If roots are different, merging them reduces the number of provinces by one.

If roots are already equal, they belong to the same province. No decrease is needed.

**Step 6: Return answer**
```cpp
return provinces;
```

## 5. Dry Run

Input:
```text
isConnected =
[
 [1,1,0],
 [1,1,0],
 [0,0,1]
]
```

Initially:
```text
parent = [0,1,2]
size   = [1,1,1]
provinces = 3
```

| Connection | Roots | Action | Provinces |
|---|---|---|---|
| (0,1) | 0,1 | Union(0,1) | 2 |
| (0,2) | 0,2 | No connection | 2 |
| (1,2) | 0,2 | No connection | 2 |

Final:
```text
parent = [0,0,2]
size   = [2,1,1]
provinces = 2
```
Answer = **2**

## 6. Important Observation About Your Code

You wrote:
```cpp
int rootA = find(i);
int rootB = find(j);

if(rootA != rootB){
    unite(rootA, rootB);
    provinces--;
}
```

You could also simply write:
```cpp
if(isConnected[i][j] == 1){
    if(find(i) != find(j)){
        unite(i, j);
        provinces--;
    }
}
```

Why does this work?

Because `unite()` itself calls `find()` to obtain the roots. Passing the original nodes is sufficient.

Both approaches are correct.

## 7. Time and Space Complexity

Let n = number of cities.

- DSU initialization: O(n)
- Matrix traversal: O(n²)
- Find/Union: Nearly O(1) amortized per operation, more precisely O(α(n)).
- Overall: **O(n² × α(n))**, commonly treated as O(n²).
- Space: **O(n)** for parent and size arrays.

α(n) = Inverse Ackermann function, which grows extremely slowly.

## 8. Key Takeaways

1. DSU is used to maintain and merge connected components.
2. `find(x)` gives the ultimate parent/root of x.
3. Path Compression flattens the tree during find.
4. Union by Size attaches the smaller tree below the larger tree.
5. Only merge when roots are different.
6. Every successful union reduces the number of components by exactly one.
7. For an undirected adjacency matrix, check only `j = i + 1` to avoid duplicate edges.
8. Number of components = Initial components − Successful unions.
9. DSU is particularly useful when we need to repeatedly merge groups and check whether two elements belong to the same group.

## 9. Related LeetCode Questions to Practice

### Beginner – Build DSU Fundamentals
- [1971. Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) – Connectivity using DSU.
- [323. Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) – Count components.
- [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/) – Current problem.

### Intermediate – Apply DSU
- [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) – Detect cycles using DSU.
- [1319. Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) – Count components and extra edges.
- [721. Accounts Merge](https://leetcode.com/problems/accounts-merge/) – Merge related groups.
- [990. Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) – Equality constraints using DSU.

### Advanced – Strengthen DSU
- [947. Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)
- [1579. Remove Max Number of Edges to Keep Graph Fully Traversable](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/)
- [1202. Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/)
- [1697. Checking Existence of Edge Length Limited Paths](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/)

## 10. Practice Order

1. Number of Provinces (547) – Understand basic DSU.
2. Find if Path Exists (1971) – Connectivity.
3. Number of Connected Components (323) – Component counting.
4. Redundant Connection (684) – Cycle detection.
5. Number of Operations to Make Network Connected (1319) – Component merging.
6. Accounts Merge (721) – Real application of DSU.
7. Most Stones Removed (947) – More advanced DSU thinking.

**Final concept to remember:** DSU does not directly count provinces. It maintains groups. We count how many groups remain after processing all connections.