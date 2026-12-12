# Richest Customer Wealth

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 17 | Richest Customer Wealth | #1672 | Easy | Array / Basics |

## Problem

You are given an `m x n` integer grid `accounts` where `accounts[i][j]` represents the amount of money the `i-th` customer has in the `j-th` bank.

Return the wealth that the richest customer has.

A customer's wealth is the total amount of money they have in all their bank accounts.

**LeetCode:** [1672. Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/)

## Approach: Nested Loops

Since the given input is a 2D vector:

- The outer loop traverses each customer (row).
- The inner loop traverses each bank (column).
- Calculate the total wealth of each customer.
- Compare each customer's wealth with the maximum wealth found so far.
- Return the maximum wealth.

## Code

```cpp
class Solution {
public:
    int maximumWealth(vector<vector<int>>& accounts) {
        int ans=0;
        int maxcount;
        for(int i=0;i<accounts.size();i++){
            maxcount=0;
            for(int j=0;j<accounts[i].size();j++){
                maxcount=maxcount+ accounts[i][j];
            }
            if(maxcount>ans)ans=maxcount;
        }
        return ans;
    }
};
```

## Dry Run

**Input:**

```cpp
accounts = {{1,2,3},{3,2,1},{4,5,6}};
```

| Customer | Bank 1 | Bank 2 | Bank 3 | Total Wealth |
|---|---:|---:|---:|---:|
| Customer 1 | 1 | 2 | 3 | 6 |
| Customer 2 | 3 | 2 | 1 | 6 |
| Customer 3 | 4 | 5 | 6 | 15 |

The maximum wealth is `15`.

**Output:**
```cpp
15
```

## Complexity Analysis

Let:
- `m` = Number of customers (rows).
- `n` = Number of banks (columns).

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(m × n) | Every element is visited exactly once. |
| Space | O(1) | Only two extra variables are used. |

## Important Notes for Revision

### 1. Understanding 2D Vectors

```cpp
accounts.size()
```
Returns the number of rows (customers).

```cpp
accounts[i].size()
```
Returns the number of columns (banks) in row `i`.

### 2. Why use nested loops?

A 2D vector contains rows and columns.

- Outer loop: Selects one customer.
- Inner loop: Visits all banks belonging to that customer.

### 3. Why initialize `maxcount = 0` inside the outer loop?

Each customer has a separate wealth total.

If we initialize it outside the loop, the previous customer's wealth would be included when calculating the next customer's wealth.

### 4. Why is `ans` declared outside both loops?

`ans` stores the maximum wealth found across all customers. It must retain its value while moving to the next customer.

### 5. Useful shorthand

Instead of:

```cpp
maxcount = maxcount + accounts[i][j];
```

We can write:

```cpp
maxcount += accounts[i][j];
```

Both statements perform the same operation.

## Common Mistakes to Avoid

1. **Initializing `maxcount` outside the outer loop:** This causes wealth from different customers to get added together.

2. **Comparing before calculating the complete sum:** Update the maximum only after visiting all banks of the current customer.

3. **Confusing row and column sizes:** Use `accounts.size()` for rows and `accounts[i].size()` for columns.

4. **Returning `maxcount` instead of `ans`:** `maxcount` contains only the last customer's wealth, whereas `ans` stores the richest customer's wealth.

5. **Forgetting to reset the sum:** Always reset the customer's total before starting the next row.

## Key Learning

- Practiced traversing a 2D vector using nested loops.
- Understood how to calculate row-wise sums.
- Learned to maintain a running maximum using a separate variable.
- Reinforced the difference between `vector.size()` and `vector[i].size()`.

**Final Takeaway:** When a problem asks for the maximum or minimum row sum in a 2D vector, calculate each row's sum separately and maintain a running maximum or minimum.
