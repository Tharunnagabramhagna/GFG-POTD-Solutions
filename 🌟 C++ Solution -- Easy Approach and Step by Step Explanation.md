## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diameter-of-a-graph/1)

### Problem Description

**Task:** Given an undirected connected graph with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly connected to vertex u.Find the diameter of the graph. Diameter of a graph is the number of edges in the longest path between any two vertices in the graph.Note: The graph does not contain any cycles.Examples:Input: adj[][] = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] Output: 4

#### Examples

##### Example 1

- **Explanation:** The longest path in the graph is from vertices 4 to vertices 5 (4 - > 0 - > 1 - > 2 - > 5).Input: adj[][] = [[2, 4, 3], [3, 6], [0], [0, 1, 5], [0], [3], [1]] Output: 4Explanation: The longest path in the graph is from vertices 2 to vertices 6 (2 - > 0 - > 3 - > 1 - > 6).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 14:06:44
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    pair<int,int> bfs(int src, vector<vector<int>>& adj) {
        // step-1 : Create a distance vector and a queue
        vector<int> dist(adj.size(), -1);
        queue<int> q;
        int maxDist = 0, node = src;
        
        // step-2 : Mark the initial values for src
        dist[src] = 0;
        q.push(src);
        
        // step-3 : Find the max dist and farthest node
        while(!q.empty()) {
            int u = q.front();
            q.pop();
            
            // visit the neighbors of u
            for(int v : adj[u]) {
                // update for further iterations
                if(dist[v] == -1) {
                    dist[v] = dist[u] + 1;
                    q.push(v);
                    // update the maximum values
                    if(dist[v] > maxDist) {
                        maxDist = dist[v];
                        node = v;
                    }
                }
            }
        }
        
        return {node, maxDist}; // [furthestNode, maxDist]
    }
    int diameter(vector<vector<int>>& adj) {
        /* pass-1 : Compute dist from src to all other vertices 
                  in order to find the farthest node from src */
        pair<int,int> p1 = bfs(0, adj);
        
        /* pass-2 : Compute the dist from farthest node to all 
                other vertices to find the max diameter in graph
        */
        pair<int,int> p2 = bfs(p1.first, adj);
        
        return p2.second; // Final Result
    }
};
```

*Generated on: 12/11/2026, 2:07:40 PM*