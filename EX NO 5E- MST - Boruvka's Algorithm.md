
# EX 5E Minimum Spanning Tree -Boruvka's Algorithm
## DATE:
## AIM:
To write a Java program to for given constraints.
Boruvka's Algorithm - Minimum Spanning Tree

Find the MST using Boruvka's Algorithm for a weighted undirected graph.
<img width="292" height="235" alt="image" src="https://github.com/user-attachments/assets/06246b27-37a9-40a8-bd7a-37a1d5187cd1" />

## Algorithm
Read the number of vertices V and edges E.

Initialize each vertex as its own component using Disjoint Set Union (DSU).

While more than one component exists:

Create an array cheapest[] to store the cheapest edge for each component.

For each edge, determine the components of its endpoints using DSU:

If they belong to different components, update the cheapest edge for those components.
For every component, add the cheapest edge to the MST if it does not form a cycle.

Union the components connected by these edges and reduce the component count.

Continue until only one component remains.

Print all selected MST edges and the total weight 

## Program:
```
/*
Program to implement Minimum Spanning Tree
Developed by: HARINI N
Register Number: 212223040057
*/

import java.util.*;

public class BoruvkaMST {
    static int[] parent;
    static int[] rank;

    static int find(int i) {
        if (parent[i] != i)
            parent[i] = find(parent[i]);
        return parent[i];
    }

    static void union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);

        if (rootX == rootY) return;

        if (rank[rootX] < rank[rootY])
            parent[rootX] = rootY;
        else if (rank[rootY] < rank[rootX])
            parent[rootY] = rootX;
        else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }
    }

    static int boruvkaMST(int V, List<Edge> edges) {
        parent = new int[V];
        rank = new int[V];
        int numTrees = V;
        int MSTweight = 0;

        for (int v = 0; v < V; v++) {
            parent[v] = v;
            rank[v] = 0;
        }

        while (numTrees > 1) {
            Edge[] cheapest = new Edge[V];

            for (Edge e : edges) {
                int set1 = find(e.src);
                int set2 = find(e.dest);

                if (set1 == set2) continue;

                if (cheapest[set1] == null || e.weight < cheapest[set1].weight)
                    cheapest[set1] = e;

                if (cheapest[set2] == null || e.weight < cheapest[set2].weight)
                    cheapest[set2] = e;
            }

            for (int i = 0; i < V; i++) {
                Edge e = cheapest[i];
                if (e != null) {
                    int set1 = find(e.src);
                    int set2 = find(e.dest);

                    if (set1 == set2) continue;

                    MSTweight += e.weight;
                    System.out.println("Edge: " + e.src + "-" + e.dest + " Weight: " + e.weight);
                    union(set1, set2);
                    numTrees--;
                }
            }
        }

        return MSTweight;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int V = sc.nextInt();
        int E = sc.nextInt();

        List<Edge> edges = new ArrayList<>();
        for (int i = 0; i < E; i++) {
            edges.add(new Edge(sc.nextInt(), sc.nextInt(), sc.nextInt()));
        }

        int totalWeight = boruvkaMST(V, edges);
        System.out.println("Total Weight of MST: " + totalWeight);

        sc.close();
    }
}

class Edge {
    int src, dest, weight;
    Edge(int s, int d, int w) {
        src = s;
        dest = d;
        weight = w;
    }
}
```

## Output:

<img width="869" height="540" alt="image" src="https://github.com/user-attachments/assets/3f64ff38-8f75-4e98-9573-31dd5ce51e5b" />



## Result:
The program successfully implemented and the expected output is verified.
