# Contains Duplicate

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 12 | Contains Duplicate | #217 | Easy | Array / Hash Set |

## Problem

Given an integer array `nums`, return `true` if any value appears at least twice in the array. Return `false` if every element is distinct.

**LeetCode:** [Contains Duplicate – #217](https://leetcode.com/problems/contains-duplicate/)

**Difficulty:** Easy

**Topic:** Array / Hash Set

## Approach

- Create an `unordered_set` to store the elements we have already visited.
- Insert the first element of the array into the set.
- Traverse the remaining elements starting from index 1.
- Use `find()` to check whether the current element already exists in the set.
- If the element is not present, insert it into the set.
- If the element is already present, return `true` because a duplicate is found.
- If the loop completes without finding any duplicate, return `false`.

## Solution

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
      unordered_set<int>s;
      s.insert(nums[0])  ;
      for(int i=1;i<nums.size();i++){
        if(s.find(nums[i])==s.end()){
            s.insert(nums[i]);
        }
        else{
            return true;
        }
      }
      return false;
    }
};
```

## Why `unordered_set` Instead of `set`?

Both `set` and `unordered_set` store unique elements, but they work differently.

| Feature | set | unordered_set |
|---|---|---|
| Internal implementation | Balanced Binary Search Tree | Hash Table |
| Ordering | Sorted order | No particular order |
| Search | O(log n) | O(1) average |
| Insertion | O(log n) | O(1) average |

### Why did we choose `unordered_set`?

- In this problem, we only need to check whether an element already exists.
- We don't need the elements in sorted order.
- `unordered_set` provides average O(1) search and insertion.
- Therefore, it is more suitable for this problem.

### When should we use `set`?

- When elements need to be stored in sorted order.
- When we need ordered traversal.
- When we need operations such as finding elements within a sorted range.

**Key Point:** Use `unordered_set` when fast lookup is important and ordering is unnecessary. Use `set` when sorted order is required.

## Key Learning

- **`unordered_set`:** Stores unique elements using hashing.
- **`find()`:** Searches for an element in the set. Returns an iterator to the element if found; otherwise, returns `s.end()`.
- **`insert()`:** Adds an element to the set if it is not already present.
- **`s.end()`:** Represents the past-the-end iterator. It is used to check whether an element was not found.

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) average | Searching and inserting each element takes O(1) average time. |
| Space | O(n) | In the worst case, all elements are stored in the set. |

**Note:** The worst-case time complexity of an individual `unordered_set` lookup or insertion can be O(n) due to hash collisions.

## Important Note

- The code inserts the first element before starting the loop.
- It checks each remaining element against the elements already stored.
- It returns `true` immediately when a duplicate is found.
- This implementation assumes the input array is non-empty because it accesses `nums[0]`. An empty array would require an additional check.
