# LeetCode 23 — Merge K Sorted Lists

**Problem:** Given `K` sorted linked lists, merge them into one sorted linked list.

## 1. Approach — Min Heap (Priority Queue)

Instead of comparing all nodes repeatedly, use a **Min Heap** to always get the smallest currently available node.

**Core idea:**
1. Insert the head of every non-empty linked list into the min heap.
2. Extract the smallest node using `top()` and `pop()`.
3. Attach that node to the result list.
4. Insert its `next` node into the heap, if it exists.
5. Repeat until the heap becomes empty.

**Important:** Initially, we insert only K heads, not all N nodes. Every time a node is removed, its successor is inserted.

## 2. C++ Code

```cpp
class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        auto cmp = [](ListNode* a, ListNode* b) {
            return a->val > b->val;
        };

        priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);

        // Insert head of every non-empty list
        for (auto node : lists) {
            if (node != NULL) {
                pq.push(node);
            }
        }

        ListNode* dummy = new ListNode(0);
        ListNode* curr = dummy;

        while (!pq.empty()) {
            ListNode* node = pq.top();
            pq.pop();

            curr->next = node;
            curr = curr->next;

            if (node->next != NULL) {
                pq.push(node->next);
            }
        }

        curr->next = NULL;
        return dummy->next;
    }
};
```

## 3. Dry Run

**Input:**

```text
List 1: 1 → 4 → 5
List 2: 2 → 3 → 6
List 3: 3 → 7 → 8
```

Initially, insert only the three heads:

```text
Min Heap: [1, 2, 3]
Result:   Empty
```

| Step | Extract minimum | Insert successor | Result |
|---|---:|---:|---|
| 1 | 1 | 4 | 1 |
| 2 | 2 | 3 | 1 → 2 |
| 3 | 3 (List 2) | 6 | 1 → 2 → 3 |
| 4 | 3 (List 3) | 7 | 1 → 2 → 3 → 3 |
| 5 | 4 | 5 | 1 → 2 → 3 → 3 → 4 |
| 6 | 5 | None | ... → 5 |
| 7 | 6 | None | ... → 6 |
| 8 | 7 | 8 | ... → 7 |
| 9 | 8 | None | ... → 8 |

**Final Answer:**

```text
1 → 2 → 3 → 3 → 4 → 5 → 6 → 7 → 8
```

## 4. Time and Space Complexity

Let:
- `N` = total number of nodes across all lists.
- `K` = number of linked lists.

| Operation | Complexity |
|---|---|
| Insert K initial heads | O(K log K) |
| Extract and insert nodes | O(N log K) |
| Total time | **O(N log K)** |
| Auxiliary heap space | **O(K)** |

Each node enters and leaves the heap exactly once. The heap contains at most K nodes.

## 5. Important C++ Concepts

| Code | Meaning |
|---|---|
| `pq.top()` | Returns the smallest node without removing it |
| `pq.pop()` | Removes the top node |
| `pq.push(node)` | Inserts a node into the heap |
| `a->val > b->val` | Makes the priority queue a min heap |
| `curr->next = node` | Attaches an existing node to the result |
| `curr = curr->next` | Advances the result pointer |
| `node->next` | Gets the next node in the same linked list |

**Why use a comparator?**

C++ `priority_queue` is a max heap by default. Using `a->val > b->val` reverses the ordering and gives us a min heap.

## 6. Similar Linked List Problems

| LeetCode | Problem | Main Concept |
|---|---|---|
| 21 | Merge Two Sorted Lists | Two pointers + Dummy node |
| 19 | Remove Nth Node From End | Fast and slow pointers |
| 2 | Add Two Numbers | Linked list traversal + Carry |
| 24 | Swap Nodes in Pairs | Pointer manipulation |
| 25 | Reverse Nodes in K-Group | Linked list reversal |
| 141 | Linked List Cycle | Floyd's cycle detection |
| 142 | Linked List Cycle II | Fast and slow pointers |
| 143 | Reorder List | Middle + Reverse + Merge |
| 148 | Sort List | Merge Sort |
| 160 | Intersection of Two Linked Lists | Two pointers |
| 23 | Merge K Sorted Lists | Min Heap |

**Recommended practice order:** 21 → 19 → 141 → 143 → 148 → 23 → 25.

**Interview takeaway:** Whenever multiple sorted sequences need to be merged, consider a Min Heap. It helps select the smallest available element efficiently instead of scanning every sequence each time.