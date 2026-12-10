## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-cycle/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V-1, represented by a 2D adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i.Find the length of the shortest cycle in the graph. If the graph does not contain any cycle, return -1. Note: A cycle is a path that starts and ends at the same vertex without repeating any edge or vertex (except the start/end vertex). The shortest cycle is the one with the minimum number of edges.Examples:Input: adj[][] = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]]Output: 4

#### Examples

##### Example 1

- **Explanation:** Possible cycles include:1 - > 2 - > 6 - > 1 (length = 3)1 - > 2 - > 3 - > 4 - > 1 (length = 4)0 - > 5 - > 1 - > 6 - > 0 (length = 4)The smallest one is 1 - > 2 - > 6 - > 1, with length 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V  * (V + E))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-10 19:38:03
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int shortCycle(vector<vector<int>>& adj) {
        int V = adj.size();
        int minLen = INT_MAX;
        
        // Iterate over every single vertex
        for(int s = 0; s < V; s++) {
            // distance from src to remaining vertices
            vector<int> dist(V, -1); 
            // parent of each vertices
            vector<int> par(V, -1);
            queue<int> q; // maintains the BFS order
            
            // Initialize the values
            dist[s] = 0; 
            q.push(s);
            
            // Find the minimum length of loop
            while(!q.empty()) {
                int u = q.front();
                q.pop();
                
                // Visit the neighbors of u
                for(int v : adj[u]) {
                    // updation for next iterations
                    if(dist[v] == -1) {
                        // update the dist from u to v
                        dist[v] = dist[u] + 1; 
                        par[v] = u; // mark the parent of v
                        q.push(v); // push to queue
                    } else if(v != par[u]) // cycle found case
                        minLen = min(minLen, dist[u] + dist[v] + 1);
                    // formula is the sum of distances of u and v + 1
                    // +1 --> as we start the list from index 0
                }
            }
        }
        
        // Final Result
        return minLen == INT_MAX ? -1 : minLen;
    }
};
```

*Generated on: 12/10/2026, 7:39:13 PM*