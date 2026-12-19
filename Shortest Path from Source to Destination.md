## 01. Shortest Path from Source to Destination

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1)

### Problem Description

**Task:** Given an undirected weighted graph with V vertices numbered from 1 to V, represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an undirected edge between vertices u and v with weight w.You are also given two vertices src and dest. Find the shortest path from src to dest.If multiple shortest paths exist with the same total weight, return the one whose sequence of vertices is lexicographically smallest.If no path exists between src and dest, return {-1}.Note: The graph contains only positive-weighted edges, and the adjacency list follows 1-based indexing.Examples:Input: adj[][][] = [[[2, 2], [4, 1]], [[1, 2], [5, 5], [3, 4]], [[2, 4], [4, 3], [5, 1]], [[1, 1], [3, 3]], [[2, 5], [3, 1]]], src = 1, dest = 5Output: [1, 4, 3, 5]

#### Examples

##### Example 1

- **Explanation:** Since there is no path between vertices 1 and 5, so return [-1].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-19 13:12:24
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        // step-1 : Initialize distance array and a priority queue
        int V = adj.size();
        vector<int> dist(V+1, INT_MAX);
        priority_queue<pair<int,int>, vector<pair<int,int>>, 
                    greater<pair<int,int>> > pq; // {wt, node}
        
        // step-2 : Mark the initial values (reverse traversal)
        /* Run Dijkstra from dest to calculate the shortest
        distance from every vertex to the destination. */
        dist[dest] = 0;
        pq.push({0, dest});
        
        // step-3 : Find the shortest path from dest to all other vertices
        while(!pq.empty()) {
            int wt = pq.top().first;
            int u = pq.top().second;
            pq.pop();
            
            // Edge Case-1 (stale Entry skipping)
            // lazy Deletion in Dijkstra's Algorithm
            if(wt != dist[u]) continue;
            
            // visit the neighbors of u
            // Vertices are 1-indexed, but adj is 0-indexed.
            // Therefore, access adj[u - 1].
            for(auto& edge : adj[u - 1]) {
                int v = edge[0];
                int w = edge[1];
                
                // Edge Relaxation
                // 1st case --> prevents integer overflow
                //      --> wt + w <= INT_MAX [here, dist[u] == wt]
                // 2nd case --> normal edge relaxation
                if((wt <= INT_MAX - w) && (dist[u] + w < dist[v])) {
                    dist[v] = dist[u] + w;
                    pq.push({dist[v], v});
                }
            }
        }
        
        // Edge Case-2
        if(dist[src] == INT_MAX)
            return {-1};
        
        // step-4 : Find the shortest path's vertices from src to dest
        vector<int> path;
        path.push_back(src); // initial updation
        
        // Finding intermediate vertices in the path
        while(src != dest) {
            int next = INT_MAX;
            
            // visit the neighbors of src
            for(auto& edge : adj[src-1]) {
                int v = edge[0];
                int w = edge[1];
                
                // w is the edge weight from src to v
                // dist[v] is the shortest distance from v to dest
                // dist[src] is the shortest distance from src to dest

                // Maths formula: dist[src] = w + dist[v]
                // Therefore: dist[v] = dist[src] - w
                
                // found a intermediate vertex case
                if((dist[v] != INT_MAX) && (dist[src] - w == dist[v]))
                    next = min(next, v);
            }
            
            // Edge Case-3
            if(next == INT_MAX)
                return {-1};
            
            // update for further instructions
            src = next;
            path.push_back(src);
        }
        
        // step-4 : Find the Final Result
        return path;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-18 21:37:08
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
public:
    vector<int> shortestPath(vector<vector<vector<int>>>& adj,
                             int src, int dest) {
        int n = adj.size();
        vector<int> dist(n + 1, INT_MAX);

        priority_queue<pair<int, int>,
                       vector<pair<int, int>>,
                       greater<pair<int, int>>> pq;

        dist[dest] = 0;
        pq.push({0, dest});

        while (!pq.empty()) {
            int d = pq.top().first;
            int u = pq.top().second;
            pq.pop();

            if (d != dist[u])
                continue;

            for (auto& edge : adj[u - 1]) {
                int v = edge[0];
                int w = edge[1];

                if (d <= INT_MAX - w && d + w < dist[v]) {
                    dist[v] = d + w;
                    pq.push({dist[v], v});
                }
            }
        }

        if (dist[src] == INT_MAX)
            return {-1};

        vector<int> path;
        path.push_back(src);

        while (src != dest) {
            int next = INT_MAX;

            for (auto& edge : adj[src - 1]) {
                int v = edge[0];
                int w = edge[1];

                if (dist[v] != INT_MAX &&
                    dist[src] - w == dist[v]) {
                    next = min(next, v);
                }
            }

            if (next == INT_MAX)
                return {-1};

            src = next;
            path.push_back(src);
        }

        return path;
    }
};
```

*Generated on: 12/19/2026, 2:49:51 PM*