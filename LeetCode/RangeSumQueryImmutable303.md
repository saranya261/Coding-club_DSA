# Range Sum Query - Immutable

**Date:** 29-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 47 | Range Sum Query - Immutable | #303 | Easy | Array / Prefix Sum / Class Design |

## Problem

Given an integer array `nums`, handle multiple queries to calculate the sum of elements between indices `left` and `right` (inclusive).

Implement the `NumArray` class:

- `NumArray(vector<int>& nums)`: Initializes the object with the given array.
- `sumRange(int left, int right)`: Returns the sum of elements from index `left` to `right`, inclusive.

**LeetCode:** [Range Sum Query - Immutable – #303](https://leetcode.com/problems/range-sum-query-immutable/)

**Difficulty:** Easy

**Topic:** Array / Prefix Sum / Class Design

## Approach 1: Brute Force (My Solution)

- Declare a class-level vector `arr` to store the input array.
- Use the constructor to copy the given `nums` array into `arr`.
- In `sumRange()`, initialize `sum = 0`.
- Traverse the array from index `left` to `right` (inclusive).
- Add each element to `sum`.
- Return the calculated sum.

## Solution (My Accepted Approach)

```cpp
class NumArray {
public:
    vector<int> arr;

    NumArray(vector<int>& nums) {
        arr = nums;
    }

    int sumRange(int left, int right) {
        int sum = 0;
        for(int i = left; i <= right; i++) {
            sum = sum + arr[i];
        }
        return sum;
    }
};
```

## Understanding Class-Based Problems

Unlike normal LeetCode problems where we implement a function inside the `Solution` class, this problem requires implementing a custom class called `NumArray`.

### 1. Constructor

```cpp
NumArray(vector<int>& nums) {
    arr = nums;
}
```

- A constructor is a special member function.
- Its name must be the same as the class name.
- It is automatically called when an object is created.
- It initializes the class-level variables.
- It does not have a return type, not even `void`.

Example:

```cpp
vector<int> nums = {-2, 0, 3, -5, 2, -1};
NumArray* obj = new NumArray(nums);
```

When the object is created, the constructor receives `nums` and copies it into `arr`.

### 2. sumRange() Function

```cpp
int sumRange(int left, int right)
```

- This function calculates the sum between the given indices.
- It can be called multiple times using the same object.
- It returns an integer containing the range sum.

Example:

```cpp
obj->sumRange(0, 2);  // Returns 1
obj->sumRange(2, 5);  // Returns -1
obj->sumRange(0, 5);  // Returns -3
```

### 3. Why Don't We Need main()?

- LeetCode provides the driver code internally.
- It creates the object using the constructor.
- It calls `sumRange()` whenever a query is given.
- We only need to implement the required class and functions.

## Dry Run

**Input:**

```cpp
nums = {-2, 0, 3, -5, 2, -1}
left = 0
right = 2
```

| Iteration | i | arr[i] | sum |
|---|---:|---:|---:|
| 1 | 0 | -2 | -2 |
| 2 | 1 | 0 | -2 |
| 3 | 2 | 3 | 1 |

**Output:** `1`

Explanation:

`nums[0] + nums[1] + nums[2] = -2 + 0 + 3 = 1`

## Important C++ Concepts / STL to Revisit

| Concept | Explanation |
|---|---|
| Class | A blueprint that contains variables and functions. |
| Object | An instance of a class. |
| Constructor | Automatically executes when an object is created. |
| Class Member Variable | A variable declared inside a class and accessible to its member functions. |
| `vector<int>` | Dynamic array used to store integers. |
| `arr = nums` | Copies the contents of one vector into another. |
| `this` pointer | Refers to the current object. |
| `obj->sumRange()` | Calls a member function using an object pointer. |

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Constructor Time | O(n) | Copies the input array into `arr`. |
| sumRange() Time | O(right - left + 1) | Traverses the requested range. |
| Worst-case Query Time | O(n) | When the query covers the entire array. |
| Space | O(n) | Stores a copy of the input array. |

## Approach 2: Prefix Sum (Optimized Approach to Learn)

**Idea:** Instead of calculating the sum from scratch for every query, preprocess the array and store cumulative sums.

For example:

```cpp
nums = {-2, 0, 3, -5, 2, -1}
```

Prefix sum:

```cpp
prefix = {-2, -2, 1, -4, -2, -3}
```

Formula:

- If `left == 0`, return `prefix[right]`.
- Otherwise, return:

```cpp
prefix[right] - prefix[left - 1]
```

Example:

For `left = 2`, `right = 5`:

`prefix[5] - prefix[1]`

`= -3 - (-2)`

`= -1`

### Complexity of Prefix Sum

| Complexity | Value |
|---|---|
| Preprocessing Time | O(n) |
| Each Query | O(1) |
| Extra Space | O(n) |

**Important:** Prefix Sum is especially useful when an array has multiple range-sum queries.

## Key Learning

- Understood how class-based LeetCode problems work.
- Learned that constructors initialize objects and do not return values.
- Understood that a class-level vector can retain data between function calls.
- Learned that `main()` is not required in LeetCode submissions.
- Practised inclusive range traversal using `i <= right`.
- Understood why brute force becomes inefficient for multiple queries.
- Introduced the Prefix Sum optimization technique.

## Important Points to Remember

1. Always use `i <= right` because the right index is inclusive.
2. The constructor is called only once when the object is created.
3. `sumRange()` can be called multiple times on the same object.
4. Return the answer using `return sum`, not `cout`.
5. Brute force recalculates the sum for every query.
6. Prefix Sum avoids repeated traversal by storing cumulative sums.
7. Do not write `main()` for this LeetCode class-based problem.

**Revision Trigger:** Whenever a problem asks for multiple range-sum queries on an unchanged array, think about Prefix Sum.
