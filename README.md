# LeetCode Solutions in C

My solutions to LeetCode problems, written in C. So far they focus on linked lists.

| # | Problem | Difficulty | Approach | Solution |
|---|---|---|---|---|
| 148 | [Sort List](https://leetcode.com/problems/sort-list/) | Medium | Merge sort: split at the middle with slow/fast pointers, then merge | [0148-sort-list.c](0148-sort-list.c) |
| 160 | [Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) | Easy | Two pointers that switch heads, so both walk the same total length | [0160-intersection-of-two-linked-lists.c](0160-intersection-of-two-linked-lists.c) |
| 237 | [Delete Node in a Linked List](https://leetcode.com/problems/delete-node-in-a-linked-list/) | Medium | Copy the next node's value, then unlink the next node | [0237-delete-node-in-a-linked-list.c](0237-delete-node-in-a-linked-list.c) |
| 725 | [Split Linked List in Parts](https://leetcode.com/problems/split-linked-list-in-parts/) | Medium | Count the nodes, then give the first `n % k` parts one extra node | [0725-split-linked-list-in-parts.c](0725-split-linked-list-in-parts.c) |
| 876 | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | Easy | Slow/fast pointers | [0876-middle-of-the-linked-list.c](0876-middle-of-the-linked-list.c) |
| 2095 | [Delete the Middle Node of a Linked List](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/) | Medium | Slow/fast pointers, keeping the node before the middle | [2095-delete-the-middle-node-of-a-linked-list.c](2095-delete-the-middle-node-of-a-linked-list.c) |
| 2487 | [Remove Nodes From Linked List](https://leetcode.com/problems/remove-nodes-from-linked-list/) | Medium | Reverse, drop nodes smaller than the running maximum, reverse back | [2487-remove-nodes-from-linked-list.c](2487-remove-nodes-from-linked-list.c) |

Each file holds the function(s) submitted to LeetCode, using LeetCode's `struct ListNode` definition.
