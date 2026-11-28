# LeetCode 19 — Remove Nth Node From End of List

## 1. Problem
Given the head of a linked list, remove the Nth node from the end and return the updated head.

**Example:**
```text
Input:  1 -> 2 -> 3 -> 4 -> 5, n = 2
Output: 1 -> 2 -> 3 -> 5
```
We remove `4` because it is the 2nd node from the end.

## 2. Approach — Two Pointers (Fast & Slow)

**Intuition:** Maintain a gap of exactly `n` nodes between fast and slow. When fast reaches the last node, slow will be just before the node to delete.

**Steps:**
1. Create a dummy node and connect it to head.
2. Initialize `slow` and `fast` at dummy.
3. Move `fast` exactly `n` steps ahead.
4. Move both pointers one step at a time until `fast.next == null`.
5. Delete the required node using `slow.next = slow.next.next`.
6. Return `dummy.next`.

## 3. Dry Run

Input: `1 -> 2 -> 3 -> 4 -> 5`, `n = 2`

Initially:
```text
dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> null
  ↑
slow, fast
```

Move fast 2 steps:
```text
dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> null
  ↑              ↑
 slow            fast
```

Move both together until `fast.next == null`:
```text
dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> null
                   ↑              ↑
                  slow           fast
```

Now `slow` is at node 3, just before node 4.

Delete node 4:
```cpp
slow->next = slow->next->next;
```

Result:
```text
1 -> 2 -> 3 -> 5 -> null
```

## 4. C++ Solution

```cpp
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {

        ListNode* dummy = new ListNode(0);
        dummy->next = head;

        ListNode* slow = dummy;
        ListNode* fast = dummy;

        // move fast n steps ahead
        for(int i = 0; i < n; i++) {
            fast = fast->next;
        }

        // move both pointers together
        while(fast->next != NULL) {
            slow = slow->next;
            fast = fast->next;
        }

        // delete nth node from end
        ListNode* temp = slow->next;
        slow->next = slow->next->next;
        delete temp;

        return dummy->next;
    }
};
```

## 5. Java Solution

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {

        ListNode dummy = new ListNode(0);
        dummy.next = head;

        ListNode slow = dummy;
        ListNode fast = dummy;

        // move fast n steps ahead
        for(int i = 0; i < n; i++) {
            fast = fast.next;
        }

        // move both pointers together
        while(fast.next != null) {
            slow = slow.next;
            fast = fast.next;
        }

        // delete nth node from end
        slow.next = slow.next.next;

        return dummy.next;
    }
}
```

## 6. Important Doubts Cleared

### Q1. Why do we use a dummy node?
A dummy node is added before the original head:
```text
dummy -> 1 -> 2 -> 3 -> 4 -> 5
```
It handles head deletion without writing a separate condition.

For example, if `n = 5`, we need to delete the original head (node 1). Now `slow` stops at dummy, and the same deletion operation works.

### Q2. Why return `dummy.next` instead of `head`?
Because the original head might have been deleted.

Example:
```text
Before: dummy -> 1 -> 2 -> 3
After:  dummy -> 2 -> 3
```
`head` still refers to the original node 1, but `dummy.next` now points to node 2.

**Rule:** When using a dummy node before head and modifying the list, return `dummy.next` to get the updated head.

### Q3. Why does `slow.next = slow.next.next` delete a node?

Suppose:
```text
slow -> 3 -> 4 -> 5
```
Here:
- `slow.next` refers to node 4.
- `slow.next.next` refers to node 5.

Therefore:
```java
slow.next = slow.next.next;
```
is equivalent to:
```text
3.next = 5
```

Result:
```text
3 -> 5
```

Node 4 is disconnected from the linked list.

**Java:** No manual deletion is required. If no references to node 4 remain, it becomes eligible for Garbage Collection.

**C++:** We generally use a temporary pointer and `delete` to free the removed node's memory.

### Q4. Why don't we need a separate condition when deleting the head?
Because dummy is before head. Even when the original head is deleted, we simply update `dummy.next`.

## 7. How to Recognize Fast & Slow Pointer Questions?

| Question pattern | Technique |
|---|---|
| Find middle of linked list | Fast moves 2, slow moves 1 |
| Detect a cycle | Fast moves 2, slow moves 1 |
| Find starting point of cycle | Floyd's cycle detection |
| Find Nth node from end | Maintain fixed gap of N |
| Check palindrome | Find middle + reverse second half |

**Two important Fast & Slow patterns:**
- Different speeds: Fast moves 2 steps, slow moves 1 step.
- Fixed gap: Move fast N steps ahead, then move both together.

## 8. Complexity

| Complexity | Value | Reason |
|---|---|---|
| Time | O(L) | Each pointer traverses at most the list |
| Auxiliary Space | O(1) | Only a constant number of pointers |

`L = length of linked list`

**Interview takeaway:** Dummy node + fixed-gap two pointers is the optimal approach for Remove Nth Node From End.