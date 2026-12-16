# Sign of the Product of an Array

**Date:** 17-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 39 | Sign of the Product of an Array | #1822 | Easy | Array / Traversal / Checking Array Properties |

## 1. Problem in Short

Find the sign of the product of all array elements.

- Positive product → `1`
- Negative product → `-1`
- If any element is zero → `0`

## 2. Approach – Count Negative Numbers

1. Initialize `neg = 0`.
2. Traverse the array.
3. If an element is `0`, immediately return `0`.
4. If an element is negative, increment `neg`.
5. Check the parity of negative numbers:
   - Even → Return `1`.
   - Odd → Return `-1`.

**Key Idea:** The product's sign depends only on the number of negative elements, not their actual values.

## 3. Code

```cpp
class Solution {
public:
    int arraySign(vector<int>& nums) {
        int neg = 0;

        for(int i = 0; i < nums.size(); i++) {
            if(nums[i] == 0) return 0;
            if(nums[i] < 0) neg++;
        }

        if(neg % 2 == 0) return 1;
        else return -1;
    }
};
```

## 4. Important Notes / Mistakes

- Never calculate the actual product; it may cause integer overflow.
- Check for zero because even one zero makes the entire product zero.
- Two negative numbers produce a positive sign.
- Three negative numbers produce a negative sign.
- Only the parity (even or odd) of negative numbers matters.

## 5. Complexity

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Single traversal |
| Space | O(1) | Only one counter variable |

## 6. Triggering Points to Remember

- Product sign question → Think about negative count.
- Any zero → Immediately return `0`.
- Even negatives → Positive product.
- Odd negatives → Negative product.
- Avoid multiplication when only the sign is required.

**Remember:** Zero check → Count negatives → Check even/odd.
