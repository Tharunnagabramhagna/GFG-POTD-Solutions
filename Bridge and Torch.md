## 01. Bridge and Torch

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bridge-and-torch-problem/1)

### Problem Description

**Task:** Given an array times[] of positive distinct integers, where times[i] represents the time taken by the i-th person to cross a bridge. There are n people standing on one side of the bridge. They have only one torch, and the bridge cannot be crossed without it.The bridge can hold at most two people at a time.When two people cross together, they must move at the slower person's pace.Their crossing time is the maximum of their individual crossing times.The torch must be brought back whenever necessary so that the remaining people can cross the bridge. Find the minimum total time required for all people to cross the bridge.Note: A larger crossing time indicates a slower person.Examples:Input: times[] = [1, 2, 5, 8]Output: 15Explanation:First, the persons taking 1 and 2 minutes cross the bridge, taking 2 minutes.
Then, the person taking 1 minute returns with the torch, taking 1 minute.
Next, the persons taking 5 and 8 minutes cross the bridge, taking 8 minutes.
Then, the person taking 2 minutes returns with the torch, taking 2 minutes.
Finally, the persons taking 1 and 2 minutes cross again, taking 2 minutes.
Thus, the minimum total time is 2 + 1 + 8 + 2 + 2 = 15 minutes.Input: times[] = [10, 20, 30]

#### Examples

##### Example 1

- **Output:**
```text
60
```
- **Explanation:** The minimum total time is 20 + 10 + 30 = 60 minutes.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-30 22:55:12
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minTime(vector<int>& times) {
        int n = times.size();
        if (n == 0) return 0;

        sort(times.begin(), times.end());

        // Edge cases where no return trip is even needed
        if (n == 1) return times[0];
        if (n == 2) return times[1];

        long long total = 0;
        int right = n - 1;

        // Peel off the two slowest people each round using whichever shuttle plan is cheaper
        while (right >= 3) {
            long long fastestCarriesSlow = 1LL * times[right] + 2LL * times[0] + times[right - 1];
            long long pairShuttlesTorch = 1LL * times[1] + times[0] + times[right] + times[1];

            total += min(fastestCarriesSlow, pairShuttlesTorch);
            right -= 2;
        }

        // Finish the last 3 people (or just 2 left after the loop)
        if (right == 2) {
            total += 1LL * times[0] + times[1] + times[2];
        } else {
            total += 1LL * times[1];
        }

        return static_cast<int>(total);
    }
};
```

*Generated on: 12/30/2026, 10:55:52 PM*