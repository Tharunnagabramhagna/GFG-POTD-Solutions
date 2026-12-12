## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-height-roots/1)

### Problem Description

**Task:** Given an undirected graph with tree characteristics, consisting of V vertices numbered from 0 to V-1, represented by an adjacency list adj[][], where adj[u] contains all vertices connected to vertex u.Any vertex can be chosen as the root of the tree. Find all the vertices that, when chosen as the root, result in the minimum possible height of the tree.Note: The height of a rooted tree is defined as the maximum number of edges on the path from the root to any leaf node. Return the resulting vertices in any order.Examples: Input: adj[][] = [[2], [2], [0, 1, 3], [2, 4], [3]] Output: [2, 3]

#### Examples

##### Example 1

- **Explanation:** Only vertex 0 as root gives the minimum possible height, which is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 18:05:48
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {
        int V = adj.size();
        
        // Edge Case
        if(V == 1)
            return {0};
        
        int remainingNodes = V;
        // stores the vertices with degree 1 and the ans too
        queue<int> q;
        vector<int>degrees(V);
        
        // step-1 : Find the vertices with degree 1
        for(int i = 0; i < adj.size(); i++) {
            degrees[i] = adj[i].size();
            if(degrees[i] == 1)
                q.push(i);
        }
        
        // step-2 : Place the required vertices into queue
        while(remainingNodes > 2) {
            int sz = q.size();
            // removes the vertices with degree 1 from the count
            remainingNodes -= sz;
            
            // run the loop sz times
            for(int i = 0; i < sz; i++) {
                int u = q.front();
                q.pop();
                
                // visit the neighbors of u
                for(int v : adj[u]) {
                    // reduces the ans vertices degree
                    // eventually pushing them to queue
                    if(--degrees[v] == 1)
                        q.push(v);
                }
            }
        }
        
        // step-3 : Store the ans vertices in ans array
        vector<int> ans;
        
        while(!q.empty()) {
            ans.push_back(q.front());
            q.pop();
        }
        
        // step-4 : Return the Final Result
        return ans;
    }
};
```

*Generated on: 12/12/2026, 6:13:55 PM*