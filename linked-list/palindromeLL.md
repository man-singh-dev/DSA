# LeetCode 234 — Palindrome Linked List

**Pattern:** Linked List | Slow & Fast Pointers | Reversal | Comparison  
**Difficulty:** Easy

## 1. Problem Understanding
Given a singly linked list, check whether it is a palindrome (reads the same forward and backward).
- `1 → 2 → 2 → 1` → `true`
- `1 → 2 → 3 → 2 → 1` → `true`
- `1 → 2 → 3` → `false`

**Important:** A singly linked list only has a `next` pointer. We cannot move backward using `prev`.

## 2. Approach — Think Step by Step
We can solve this in 3 steps:
1. Find the middle of the linked list.
2. Reverse the second half.
3. Compare both halves.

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
For `1 → 2 → 2 → 1`, slow stops at the first middle node (second node).

### Step 2: Separate the Two Halves
The node after slow is the starting point of the second half. Save it and break the connection.

```cpp
ListNode* second = slow->next;
slow->next = NULL;
```
For `1 → 2 → 2 → 1`:
- First: `1 → 2`
- Second: `2 → 1`

For an odd-length list, the middle node stays in the first half.

### Step 3: Reverse the Second Half
Use the standard linked list reversal technique.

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
- First: `1 → 2`
- Second: `1 → 2`

**Important:** After reversing, `prev` points to the new head. Therefore, update `second = prev`.

### Step 4: Compare Both Halves
Start one pointer from the first half and another from the reversed second half.
- If values differ, return `false`.
- If all corresponding values match, return `true`.

```cpp
ListNode* first = head;

while(second != NULL) {
    if(first->val != second->val)
        return false;

    first = first->next;
    second = second->next;
}

return true;
```
**Why `while(second != NULL)`?** For an odd-length list, the first half has one extra middle node. We don't need to compare that middle node.

## 3. Complete C++ Code

```cpp
class Solution {
public:
    bool isPalindrome(ListNode* head) {

        if(head == NULL || head->next == NULL)
            return true;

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

        // Step 4: Compare both halves
        ListNode* first = head;

        while(second != NULL) {
            if(first->val != second->val)
                return false;

            first = first->next;
            second = second->next;
        }

        return true;
    }
};
```

## 4. Important Code Patterns to Remember

### A. Find Middle
```cpp
ListNode* slow = head;
ListNode* fast = head;

while(fast->next != NULL && fast->next->next != NULL) {
    slow = slow->next;
    fast = fast->next->next;
}
```

### B. Reverse Linked List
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

### C. Compare Two Linked Lists
```cpp
while(first != NULL && second != NULL) {
    if(first->val != second->val)
        return false;

    first = first->next;
    second = second->next;
}
```

## 5. Why Reverse Instead of Using an Array?
A singly linked list cannot move backward because it only stores a `next` pointer.
- **Array approach:** Store values in a vector and compare from both ends. Time O(n), extra space O(n).
- **Reversal approach:** Reverse the second half and compare both halves. Time O(n), auxiliary space O(1).

Reversal is preferred when we want to solve the problem without extra storage.

## 6. Where I Got Stuck
- I understood the approach but needed help translating it into code.
- I initially wondered why we reverse the second half instead of directly accessing the last node.
- In a singly linked list, we cannot move backward.
- `second = prev` is necessary because `prev` contains the new head after reversal.
- We compare only while `second != NULL` because the second half is never longer than the first.

## 7. Similar LeetCode Questions

| LeetCode | Problem | Technique |
|---|---|---|
| 876 | Middle of the Linked List | Slow & fast |
| 206 | Reverse Linked List | Reversal |
| 143 | Reorder List | Middle + reversal + merging |
| 92 | Reverse Linked List II | Partial reversal |
| 21 | Merge Two Sorted Lists | Merging |
| 234 | Palindrome Linked List | Middle + reversal + comparison |

## 8. Key Takeaways
1. Singly linked lists cannot move backward.
2. Slow and fast pointers help find the middle.
3. Reversing the second half allows forward comparison.
4. Always update the head pointer after reversal.
5. This problem combines three techniques: finding middle, reversing, and comparing.

**Complexity:** Time O(n), Auxiliary Space O(1).