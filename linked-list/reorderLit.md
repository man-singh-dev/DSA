# LeetCode 143 — Reorder List

**Pattern:** Linked List | Slow & Fast Pointers | Reversal | Merging  
**Difficulty:** Medium

## 1. Problem Understanding
Given a linked list, reorder it in this pattern: first node → last node → second node → second-last node → ...
- Example 1: `1 → 2 → 3 → 4 → 5` → `1 → 5 → 2 → 4 → 3`
- Example 2: `1 → 2 → 3 → 4` → `1 → 4 → 2 → 3`
**Important:** We cannot change node values. We have to change the actual links (`next` pointers).

## 2. Approach — Think Like a Programmer
We can solve this in 3 main operations:
1. Find the middle of the linked list.
2. Reverse the second half.
3. Merge both halves alternately.

### Step 1: Find the Middle
Use slow and fast pointers:
- `slow` moves one step.
- `fast` moves two steps.
- When fast reaches the end, slow reaches the middle.

```cpp
ListNode* slow = head;
ListNode* fast = head;

while(fast->next != NULL && fast->next->next != NULL) {
    slow = slow->next;
    fast = fast->next->next;
}
```
For `1 → 2 → 3 → 4 → 5`, slow stops at `3`.

### Step 2: Separate the Two Halves
The node after slow is the starting point of the second half. Save it, then break the connection.

```cpp
ListNode* second = slow->next;
slow->next = NULL;
```
Now:
- First: `1 → 2 → 3`
- Second: `4 → 5`

### Step 3: Reverse the Second Half
Use the standard linked list reversal technique. We need three pointers:
- `prev`: previous node, initially NULL.
- `curr`: current node.
- `nextNode`: saves the next node before breaking the connection.

```cpp
ListNode* prev = NULL;
ListNode* curr = second;

while(curr != NULL) {
    ListNode* nextNode = curr->next;
    curr->next = prev;
    prev = curr;
    curr = nextNode;
}

second = prev;
```
Now:
- First: `1 → 2 → 3`
- Second: `5 → 4`

**Important:** After reversing, `prev` points to the new head. Therefore, update `second = prev`. Otherwise, we will still be using the old head.

### Step 4: Merge Both Lists Alternately
We have:
- First: `1 → 2 → 3`
- Second: `5 → 4`
- Expected: `1 → 5 → 2 → 4 → 3`

**How to think about merging:**
1. Take one node from the first list.
2. Take one node from the second list.
3. Connect the first node to the second node.
4. Connect the second node to the remaining first list.
5. Move both pointers forward and repeat.

```cpp
ListNode* first = head;

while(second != NULL) {
    ListNode* temp1 = first->next;
    ListNode* temp2 = second->next;

    first->next = second;
    second->next = temp1;

    first = temp1;
    second = temp2;
}
```

**Why temp1 and temp2?**
- `temp1 = first->next` saves the remaining first list.
- `temp2 = second->next` saves the remaining second list.
- We save them BEFORE changing connections; otherwise, we might lose access to the remaining nodes.

**Dry run of merging:**
Initial: `1 → 2 → 3` and `5 → 4`
- Iteration 1: `first = 1`, `second = 5`; save `temp1 = 2`, `temp2 = 4`; connect `1 → 5 → 2`; move pointers to `2` and `4`.
- Iteration 2: `first = 2`, `second = 4`; save `temp1 = 3`, `temp2 = NULL`; connect `2 → 4 → 3`; move pointers.
- `second == NULL`, so stop.

Final: `1 → 5 → 2 → 4 → 3`

## 3. Complete C++ Code

```cpp
class Solution {
public:
    void reorderList(ListNode* head) {
        if(head == NULL || head->next == NULL)
            return;

        // Step 1: Find middle
        ListNode* slow = head;
        ListNode* fast = head;

        while(fast->next != NULL && fast->next->next != NULL) {
            slow = slow->next;
            fast = fast->next->next;
        }

        // Step 2: Separate two halves
        ListNode* second = slow->next;
        slow->next = NULL;

        // Step 3: Reverse second half
        ListNode* prev = NULL;
        ListNode* curr = second;

        while(curr != NULL) {
            ListNode* nextNode = curr->next;
            curr->next = prev;
            prev = curr;
            curr = nextNode;
        }

        second = prev;

        // Step 4: Merge both halves
        ListNode* first = head;

        while(second != NULL) {
            ListNode* temp1 = first->next;
            ListNode* temp2 = second->next;

            first->next = second;
            second->next = temp1;

            first = temp1;
            second = temp2;
        }
    }
};
```

## 4. Important Linked List Code Patterns to Remember

### A. Find Middle (Slow & Fast)
```cpp
ListNode* slow = head;
ListNode* fast = head;

while(fast != NULL && fast->next != NULL) {
    slow = slow->next;
    fast = fast->next->next;
}
```
This version finds the second middle for even-length lists. In Reorder List, we used a slightly different loop condition to make `slow` stop at the first middle.

### B. Reverse a Linked List
```cpp
ListNode* prev = NULL;
ListNode* curr = head;

while(curr != NULL) {
    ListNode* nextNode = curr->next;
    curr->next = prev;
    prev = curr;
    curr = nextNode;
}

head = prev;
```

### C. Merge Two Sorted Linked Lists (LeetCode 21)
```cpp
ListNode dummy(0);
ListNode* tail = &dummy;

while(list1 != NULL && list2 != NULL) {
    if(list1->val <= list2->val) {
        tail->next = list1;
        list1 = list1->next;
    }
    else {
        tail->next = list2;
        list2 = list2->next;
    }
    tail = tail->next;
}

if(list1 != NULL)
    tail->next = list1;
else
    tail->next = list2;

return dummy.next;
```
**Difference:** Sorted merging compares values. Reorder List merges alternately without comparing values.

### D. Split a Linked List
```cpp
ListNode* second = slow->next;
slow->next = NULL;
```
Remember: save the second half first, then break the link.

## 5. Where I Got Stuck
- I understood the approach but struggled to translate it into code.
- I initially wrote `curr = prev` after reversing instead of `second = prev`. The merge loop uses `second`, so its head must be updated.
- I got confused about merging because multiple `next` pointers were changing.
- `temp1` and `temp2` are important because they save the remaining nodes before changing connections.
- `first->next = second` inserts the second-list node after the first-list node.
- `second->next = temp1` reconnects the remaining first list.

**Main lesson:** Before modifying a linked list connection, save the next node if you will need it later.

## 6. Similar LeetCode Questions to Practice

| LeetCode | Problem | What to Practice |
|---|---|---|
| 876 | Middle of the Linked List | Slow & fast pointers |
| 206 | Reverse Linked List | Pointer reversal |
| 92 | Reverse Linked List II | Partial reversal |
| 234 | Palindrome Linked List | Middle + reversal + comparison |
| 21 | Merge Two Sorted Lists | Merging two lists |
| 23 | Merge k Sorted Lists | Advanced merging |
| 143 | Reorder List | Combination of all three patterns |
| 86 | Partition List | Rearranging nodes |
| 328 | Odd Even Linked List | Rearranging links by position |

## 7. Key Takeaways
1. Slow and fast pointers help find the middle in O(n).
2. Reversing a linked list requires `prev`, `curr`, and `nextNode`.
3. Always update the head pointer after reversal: `head = prev`.
4. Save next pointers before changing existing connections.
5. Reorder List is a combination of three independent linked list patterns: middle, reversal, and merging.

**Complexity:** Time = O(n), Auxiliary Space = O(1). No new linked list nodes are created.