# Number of Good Pairs

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 20 | Number of Good Pairs | #1512 | Easy | Array / Hash Map / Frequency Counting |

## Problem

Given an array of integers `nums`, return the number of good pairs.

A pair `(i, j)` is called good if:
- `nums[i] == nums[j]`
- `i < j`

**LeetCode:** [1512. Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/)

## Approach 1: Brute Force (Nested Loops)

### Code

```cpp
class Solution {
public:
    int numIdenticalPairs(vector<int>& nums) {
        int ans = 0;

        for(int i = 0; i < nums.size(); i++) {
            for(int j = i + 1; j < nums.size(); j++) {
                if(nums[i] == nums[j])
                    ans++;
            }
        }

        return ans;
    }
};
```

### Explanation

- Use two nested loops to check every possible pair.
- Start the inner loop from `j = i + 1` to ensure `i < j`.
- If both elements are equal, increment `ans`.

### Complexity

- **Time:** O(n²)
- **Space:** O(1)

## Approach 2: Optimised (Using unordered_map)

### Code

```cpp
class Solution {
public:
    int numIdenticalPairs(vector<int>& nums) {
        int ans = 0;
        unordered_map<int,int> m;

        for(int i = 0; i < nums.size(); i++) {
            ans += m[nums[i]];
            m[nums[i]]++;
        }

        return ans;
    }
};
```

### Explanation

Instead of checking every possible pair, maintain the frequency of each number using an `unordered_map`.

- Key = Number in the array.
- Value = Frequency of that number encountered so far.
- Before increasing the frequency, add its previous frequency to `ans`.
- Then increment the frequency of the current number.

### Why does `ans += m[nums[i]]` work?

Every previous occurrence of the current number forms one new good pair with it.

For example, if `1` has already appeared twice, encountering another `1` creates two new good pairs.

### Dry Run

Input:

```cpp
nums = {1, 2, 1, 1, 2};
```

| Current Number | Previous Frequency | New Pairs | Total ans |
|---|---:|---:|---:|
| 1 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 |
| 1 | 2 | 2 | 3 |
| 2 | 1 | 1 | 4 |

**Final Answer: 4**

### Complexity

- **Time:** O(n) average
- **Space:** O(n)

## Useful Notes

1. `unordered_map<int,int> m;` stores integer keys and integer values.
2. `m[nums[i]]` accesses the frequency of the current number.
3. If a key does not exist, accessing it using `m[key]` automatically creates it with value `0`.
4. `m[key]++` increments the frequency.
5. `unordered_map` stores unique keys.
6. It does not maintain elements in sorted order.
7. Frequency counting can often replace repeated searching with nested loops.

## Common Mistakes

### 1. Incorrect Declaration

```cpp
unordered_map<int> m; // Incorrect
```

An unordered_map requires two types: one for the key and one for the value.

```cpp
unordered_map<int,int> m; // Correct
```

### 2. Updating Frequency Before Counting

```cpp
m[nums[i]]++;
ans += m[nums[i]]; // Incorrect
```

This counts the current element itself, creating an invalid self-pair.

**Correct order:**

```cpp
ans += m[nums[i]];
m[nums[i]]++;
```

### 3. Forgetting to Update ans

Simply storing frequencies does not calculate good pairs. Remember to add the previous frequency to `ans`.

### 4. Starting the Inner Loop at i

In brute force, using `j = i` compares an element with itself. Always use `j = i + 1`.

### 5. Confusing Keys with Indexes

In `m[nums[i]]`, `nums[i]` is the actual number used as a key, not an index in the map.

## Key Learning

The main optimisation idea is **Frequency Counting**.

Instead of repeatedly searching for previous equal elements, store their frequencies in an `unordered_map`.

Whenever a number appears again, its previous frequency tells us exactly how many new good pairs it creates.

**Pattern to remember:** When a problem asks you to count pairs involving equal values, consider whether frequency counting can eliminate nested loops.
