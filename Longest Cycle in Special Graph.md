## 01. Longest Cycle in Special Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/length-of-longest-cycle-in-a-graph/1)

### Problem Description

**Task:** Given a directed special graph where each vertex has at most one outgoing edge, find the length of the longest cycle in the graph. The graph is given as adjacency list adj[][].Return -1 if the graph contains no cycle.Examples:Input: adj[][] = [[5], [0], [4], [1], [6], [6], [3]]Output: 5

#### Examples

##### Example 1

- **Explanation:** The longest cycle in the graph is: 0 - > 5 - > 6 - > 3 - > 1 - > 0.The cycle contains 5 distinct vertices, so its length is 5.Input: adj[][] = [[1], [2], [3], [0], [1], [4], [2], [6]]Output: 4Explanation: The longest cycle in the graph is: 0 - > 1 - > 2 - > 3 - > 0. Therefore, the longest cycle has length 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 20:49:52
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int longestCycle(vector<vector<int>>& adj) {
        int V = adj.size(), maxLen = -1;
        // directly stores the src node instead of true or false
        vector<int> vis(V, -1);
        vector<int> dist(V, 0);
        
        // traverse through each vertex
        for(int st = 0; st < V; st++) {
            // Skip already visited vertices
            if(vis[st] != -1) continue;
            
            // mark initial values
            int curr = st;
            vis[curr] = st;
            dist[curr] = 0;
            
            // visit the neighbors of curr
            while(!adj[curr].empty()) {
                int nxt = adj[curr][0];
                
                // Update the values for further iterations
                if(vis[nxt] == -1) {
                    vis[nxt] = st;
                    dist[nxt] = dist[curr] + 1;
                    curr = nxt; // for next iterations
                } else {
                    if(vis[nxt] == st) // cycle found case
                        maxLen = max(maxLen, dist[curr] - dist[nxt] + 1);
                    
                    break; // break the loop as we found the cycle
                }
            }
        }
        
        return maxLen; // Final Result
    }
};
```

*Generated on: 12/17/2026, 1:07:12 PM*