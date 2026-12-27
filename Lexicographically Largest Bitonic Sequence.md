## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lexicographically-largest-bitonic-sequence--104046/1)

### Problem Description

**Task:** Given three integers n, l and r, construct the lexicographically largest bitonic sequence of length n such that every element lies within the range [l, r] (inclusive). A bitonic sequence is a sequence that first strictly increases and then strictly decreases, with exactly one peak element.Both the strictly increasing and strictly decreasing parts must contain at least two elements each, including the common peak element. If no such sequence can be constructed, return [-1].Examples:Input: n = 5, l = 3, r = 10Output: [9, 10, 9, 8, 7]Explanation: The sequence strictly increases from 9 to 10 and then strictly decreases from 10 to 7. It is the lexicographically largest valid bitonic sequence of length 5 within the given range.Input: n = 7, l = 2, r = 5Output: [2, 3, 4, 5, 4, 3, 2]Explanation: The sequence strictly increases from 2 to 5 and then strictly decreases from 5 to 2.Input: n = 6, l = 1, r = 3Output: [-1]Explanation: The maximum possible length of a bitonic sequence is 5. Therefore, constructing a sequence of length 6 is not possible.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 21:56:47
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> bitonicArray(int n, int l, int r) {
        long long rangeLen = 1LL * r - l + 1;

        // Need n >= 3 (at least 2 elements on both sides of peak)
        // and n <= 2 * (r - l) + 1 (max distinct elements in strictly increasing + decreasing halves)
        if (n < 3 || n > 2 * rangeLen - 1) {
            return {-1};
        }

        // Place peak r as early as possible (at least index 1) while leaving enough
        // room after peak for (n - 1 - peakIdx) strictly decreasing values >= l.
        int peakIdx = max(1, (int)(n - rangeLen));

        vector<int> ans;
        ans.reserve(n);

        // Strictly increasing part ending at r - 1, followed by peak r
        int startVal = r - peakIdx;
        for (int val = startVal; val <= r; val++) {
            ans.push_back(val);
        }

        // Strictly decreasing part starting at r - 1
        int remaining = n - 1 - peakIdx;
        for (int step = 1; step <= remaining; step++) {
            ans.push_back(r - step);
        }

        return ans;
    }
};
```

*Generated on: 12/27/2026, 10:02:45 PM*
