# Maximum Product of Three Numbers

**Date:** 25-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 40 | Maximum Product of Three Numbers | #628 | Easy | Array / Sorting / Checking Array Properties |

## 1. Problem in Short

Given an integer array `nums`, find three numbers whose product is maximum and return that maximum product.

## 2. My Approach 1 – Five Traversals (Maximum and Minimum Tracking)

1. Find the largest element and store its index.
2. Find the second largest element, excluding the first largest element's index.
3. Find the third largest element, excluding the first two largest indices.
4. Find the smallest element and store its index.
5. Find the second smallest element, excluding the smallest element's index.
6. Calculate both possible products and return the maximum.

**Key idea:** The maximum product can be formed using either:
- Three largest elements.
- Two smallest elements and the largest element.

## 3. Code – Approach 1

```cpp
class Solution {
public:
    int maximumProduct(vector<int>& nums) {
        int maxi1=INT_MIN;
        int maxi2=INT_MIN;
        int maxi3=INT_MIN;
        int mini1=INT_MAX;
        int mini2=INT_MAX;
        int ind1=0;
        int ind2=0;
        int ind3=0;

        for(int i=0;i<nums.size();i++){
            if(nums[i]>maxi1){
                maxi1=nums[i];
                ind1=i;
            }
        }

        for(int i=0;i<nums.size();i++){
            if(nums[i]>maxi2 && i!=ind1){
                maxi2=nums[i];
                ind2=i;
            }
        }

        for(int i=0;i<nums.size();i++){
            if(nums[i]>maxi3 && i!=ind1 && i!=ind2){
                maxi3=nums[i];
            }
        }

        for(int i=0;i<nums.size();i++){
            if(nums[i]<mini1){
                mini1=nums[i];
                ind3=i;
            }
        }

        for(int i=0;i<nums.size();i++){
            if(nums[i]<mini2 && i!=ind3){
                mini2=nums[i];
            }
        }

        return max(maxi1*maxi2*maxi3,
                   maxi1*mini1*mini2);
    }
};
```

## 4. My Approach 2 – Sorting

1. Sort the array in ascending order using `sort()`.
2. Calculate the product of the three largest elements.
3. Calculate the product of the two smallest elements and the largest element.
4. Return the maximum of these two products.

**Key idea:** Sorting makes it easy to access the three largest and two smallest elements.

### Code – Approach 2

```cpp
class Solution {
public:
    int maximumProduct(vector<int>& nums) {
        sort(nums.begin(),nums.end());

        return max(
            nums[nums.size()-1] * nums[nums.size()-2] * nums[nums.size()-3],
            nums[nums.size()-1] * nums[0] * nums[1]
        );
    }
};
```

## 5. Important Things to Remember

- `INT_MIN` is used to initialize maximum values.
- `INT_MAX` is used to initialize minimum values.
- Indices help avoid selecting the same element more than once.
- Duplicate values are allowed, but they must come from different indices.
- Two negative numbers multiplied together produce a positive result.
- `sort()` arranges elements in ascending order.
- `abs()` is not needed for this problem.

## 6. Possible Mistakes

| Mistake | Why it fails |
|---|---|
| Finding only three largest elements | May miss the product involving two smallest negative numbers. |
| Comparing absolute values but storing original values | Can lead to incorrect maximum tracking. |
| Updating an index outside the `if` condition | The index changes even when the maximum/minimum isn't updated. |
| Not excluding previously selected indices | Can select the same element more than once. |
| Considering only positive numbers | Negative values can produce the maximum product. |

**Important edge cases:**

- `[1, 2, 3]` → 6
- `[1, 2, 3, 4]` → 24
- `[-1, -2, -3]` → -6
- `[-100, -98, -1, 2, 3, 4]` → 39200
- `[1, 2, 3, 3]` → 18

## 7. Complexity Analysis

| Approach | Time Complexity | Extra Space |
|---|---|---|
| Five traversals | O(n) | O(1) |
| Sorting | O(n log n) | O(log n) auxiliary (typically) |

**Important:** Five traversals still result in O(n) time complexity because constant factors are ignored in Big-O notation.

## 8. Pattern / Triggering Points

**Recognize this pattern when:**
- Finding the maximum product of a fixed number of elements.
- Negative numbers can affect the maximum product.
- Both the largest and smallest elements matter.

**Remember:**

Three Maximums + Two Minimums → Compare Two Products.

Alternative: Sort → Access Three Largest and Two Smallest.

## 9. Key Learning

- The maximum product is not always formed by the three largest elements.
- Two negative numbers can produce a large positive product.
- Tracking maximum and minimum values can avoid sorting.
- Sorting is simpler to implement, while the five-traversal approach achieves linear time complexity.

**Final takeaway:** Both approaches are valid. The five-traversal solution is more efficient asymptotically, while the sorting solution is shorter and easier to understand.
