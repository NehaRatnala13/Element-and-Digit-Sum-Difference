# 2535. Element and Digit Sum Difference

**Difficulty:** Easy  
**Problem Link:** [LeetCode 2535](https://leetcode.com/problems/difference-between-element-sum-and-digit-sum-of-an-array/)

---

## Problem Summary

Given an array `nums` filled with positive integers, find the absolute difference between two totals:
1. **Element Sum:** The total obtained by adding every number in the array together.
2. **Digit Sum:** The total obtained by breaking every number into individual digits and adding all those digits together.

Return `|elementSum - digitSum|`.

---

## Examples

### Example 1
* **Input:** `nums = [1, 15, 6, 3]`
* **Output:** `9`
* **Walkthrough:** 
  * Element sum = `1 + 15 + 6 + 3 = 25`
  * Digit sum = `1 + 1 + 5 + 6 + 3 = 16`
  * Difference = `|25 - 16| = 9`

### Example 2
* **Input:** `nums = [1, 2, 3, 4]`
* **Output:** `0`
* **Walkthrough:** Every value is a single digit, so both sums equal `10`, giving a difference of `0`.

---

## Constraints

* Array size: `1 <= nums.length <= 2000`
* Element values: `1 <= nums[i] <= 2000`

---

## Approach & Complexity

Loop through the array once while tracking two running totals:
* Add each full value directly to `totalElements`.
* Extract each digit of that value using modulo (`% 10`) and integer division (`/ 10`), adding each digit to `totalDigits`.
* Since a number is always greater than or equal to the sum of its digits, `totalElements - totalDigits` will never be negative.

### Complexity Analysis
* **Time Complexity:** \(\mathcal{O}(n \cdot \log_{10} M)\), where n is the array length and M is the largest number in `nums` (at most 4 digits given the constraints).
* **Space Complexity:** \(\mathcal{O}(1)\), using only a few integer variables.

---

## Sample Solution (Python)

```python
class Solution:
    def differenceOfSum(self, nums: list[int]) -> int:
        total_elem, total_dig = 0, 0
        for val in nums:
            total_elem += val
            while val > 0:
                total_dig += val % 10
                val //= 10
        return total_elem - total_dig
```
