## 01. Longest Common Substring

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)

### Problem Description

**Task:** Given two strings s1 and s2, find the length of the longest substring that appears in both strings.Note: The comparison is case-sensitive, meaning uppercase and lowercase characters are considered different (e.g., 'A' ≠ 'a').Examples:Input: s1 = "acbc", s2 = "abc"Output: 2Explanation: The longest common substring is "bc", which has a length of 2.Input: s1 = "YZ", s2 = "yz"

#### Examples

##### Example 1

- **Output:**
```text
0Explanation: Comparison is case-sensitive, so 'Y' ≠ 'y' and 'Z' ≠ 'z'. Hence, no common substring exists.Input: s1 = "abc", s2 = ""Output: 0Explanation: Since the second string is empty, no common substring exists.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 00:03:46
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int longCommSubstr(String s1, String s2) {
        int n = s1.length(), m = s2.length();
        
        // Edge Case
        if(n == 0 || m == 0) return 0;
        
        // step-1 : Initialize the dp array and maxlen
        int[] dp = new int[m+1];
        Arrays.fill(dp, 0);
        int maxLen = 0;
        
        // step-2 : Find the longest subarray string length
        for(int i = 1; i <= n; i++) {
            for(int j = m; j >= 1; j--) {
                // check the matching case
                if(s1.charAt(i-1) == s2.charAt(j-1)) {
                    // update occurence of each substring
                    dp[j] = 1 + dp[j-1]; 
                    // update the suba-string length
                    maxLen = Math.max(maxLen, dp[j]);
                } else
                    dp[j] = 0; // mis-match case - mark it as 0
            }
        }
        
        // step-3 : Return the max length of a longest subarray string
        return maxLen;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-20 23:28:25
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        // Contiguous sub-sring DP
        int n = s1.size(), m = s2.size();
        
        // Edge Case
        if(n == 0 || m == 0) return 0;
        
        // step-1 : Initilaize a dp vector for se
        // It stores the occurences of each character that matches with s1
        vector<int> dp(m+1, 0);
        int maxLen = 0;
        
        // step-2 : Calculate the longest substring length
        for(int i = 1; i <= n; i++) {
            for(int j = m; j >= 1; j--) {
                // compare s1 and s2 characters
                if(s1[i-1] == s2[j-1]) {
                    // store their count w.r.t previous occurences
                    dp[j] = 1 + dp[j-1];
                    // upate the maxLen each time
                    maxLen = max(maxLen, dp[j]);
                } else
                    dp[j] = 0; // in mis-match case just store '0'
            }
        }
        
        // step-3 : Return the length of the same longest sub-string of s1 & s2
        return maxLen;
    }
};
```

*Generated on: 12/22/2026, 12:04:19 AM*