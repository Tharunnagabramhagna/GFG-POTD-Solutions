## 01. Minimum Weight Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)

### Problem Description

**Task:** Given an undirected and weighted graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.Find the minimum weight cycle in the graph and return its total weight.Note: The graph is guaranteed to contain at least one cycle.Examples:Input: adj[][][] = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]Output: 6

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Minimum-weighted cycle is 1 - > 3 - > 4 - > 1 with a total weight of 5(1 + 2 + 2).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E * (V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-10 12:55:23
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    int dijkstra(int src, int dst, int V, 
    ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        // step-1 : Initialize dist array
        int[] dist = new int[V];
        Arrays.fill(dist, Integer.MAX_VALUE);
        
        // step-2 : Initialize min-heap
        PriorityQueue<int []> pq = new 
            PriorityQueue<>((a,b) -> Integer.compare(a[0], b[0]));
        
        // step-3 : Initialzie starting values
        dist[src] = 0;
        pq.offer(new int[]{0, src}); // [wt, node]
        
        // step-4 : Find the min loop wt
        while(!pq.isEmpty()) {
            int[] val = pq.poll();
            
            int wt = val[0];
            int u = val[1];
            
            if(wt > dist[u])
                continue;
              
            // Edge Case - 1
            if(u == dst)
                return wt;
            
            // Visit the neighbors of u
            for(ArrayList<Integer> neigh : adj.get(u)) {
                int v = neigh.get(0);
                int w = neigh.get(1);
                
                // Edge Case - 2
                if((u == src && v == dst) || (u == dst && v == src))
                    continue;
                
                // Edge Relaxation (To find the min wt)
                if(dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    pq.offer(new int[]{dist[v], v});
                }
            }
        }
        
        // step-5 : Return the final min loop wt
        return dist[dst];
    }
    public int findMinCycle(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int min_cycle = Integer.MAX_VALUE, V = adj.size();
        
        // Iterate over the adj list one by one
        for(int u = 0; u < V; u++) {
            for(ArrayList<Integer> edge : adj.get(u)) {
                int v = edge.get(0);
                int w = edge.get(1);
                
                // Skips the repeated vertices
                if(u < v) {
                    // find the shortest path wt
                    int shortest_path = dijkstra(u,v,V, adj);
                    if(shortest_path != Integer.MAX_VALUE)
                        min_cycle = Math.min(min_cycle, shortest_path + w);
                }
            }
        }
        
        return min_cycle; // Final Result
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-09 23:08:42
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int dijkstra(int src, int dst, int V, vector<vector<vector<int>>>& adj) {
        vector<int>dist(V, INT_MAX);
        priority_queue<pair<int,int>, vector<pair<int,int>>,
            greater<pair<int, int>> > pq; // [wt, node]
        
        pq.push({0, src});
        dist[src] = 0;
        
        while(!pq.empty()) {
            int wt = pq.top().first;
            int u = pq.top().second;
            pq.pop();
            
            // Edge Case
            if(wt > dist[u])
                continue;
            
            if(u == dst)
                return wt;
            
            for(auto& neigh : adj[u]) {
                int v = neigh[0];
                int w = neigh[1];
                
                if((u == src && v == dst) || (u == dst && v == src))
                    continue;
                
                // Edge Relaxation
                if(dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    pq.push({dist[v], v});
                }
            }
        }
        
        return dist[dst];
    }
    int findMinCycle(vector<vector<vector<int>>>& adj) {
        int V = adj.size();
        int min_cycle = INT_MAX;
        
        for(int u = 0; u < V; u++) {
            for(auto& edge : adj[u]) {
                int v = edge[0];
                int w = edge[1];
                
                if(u < v) {
                    int shortest_path = dijkstra(u,v,V, adj);
                    if(shortest_path != INT_MAX)
                        min_cycle = min(min_cycle, shortest_path + w);
                }
            }
        }
        
        return min_cycle;
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-12-09 22:35:39
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
  public:
    int dijkstra(int src, int dst, int V, vector<vector<vector<int>>> &adj) {
      // step-1 : Create a dist vector
      vector<int> dist(V, 1e9);
      // step-2 : Create a min-heap
      priority_queue<pair<int, int>, vector<pair<int, int>>,
                     greater<pair<int, int>>>
          pq; // [wt, node]

      // step-3 : Initialize the dist and min-heap
      dist[src] = 0;
      pq.push({0, src});

      // step-4 : Find the minimum weight
      while (!pq.empty()) {
        int wt = pq.top().first;
        int u = pq.top().second;

        pq.pop();

        // Edge Case
        if (wt > dist[u])
          continue;

        // found the loop's ending node so return its weight
        if (u == dst)
          return wt;

        // Iterate through the neighbors of u
        for (auto &edge : adj[u]) {
          int v = edge[0];
          int w = edge[1];

          // Ignore the direct edge b/w src and dest
          if ((u == src && v == dst) || (u == dst && v == src))
            continue;

          // Edge Relaxation (for min weight)
          if (dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            pq.push({dist[v], v});
          }
        }
      }
      // step-5 : Return the minimum loop wt
      return dist[dst];
    }
    int findMinCycle(vector<vector<vector<int>>> &adj) {
      int V = adj.size();
      int min_cycle = 1e9;

      // Iterate over each edge in the list
      for (int u = 0; u < V; u++) {
        for (auto &edge : adj[u]) {
          int v = edge[0];
          int w = edge[1];

          // Processes each undirected edge only once
          if (u < v) {
            int shortest_path = dijkstra(u, v, V, adj);
            // store the minimum loop weight
            if (shortest_path != 1e9)
              min_cycle = min(min_cycle, shortest_path + w);
          }
        }
      }

      return min_cycle;
    }
};
```

*Generated on: 12/10/2026, 5:25:24 PM*
