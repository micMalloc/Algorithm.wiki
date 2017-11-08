## Definition
   * Prim's Algorithm is a **Greedy Algorithm** that finds a **Minimum Spanning Tree** 

## Description
   * Use **Queue** Data-Structure
   * Start from a arbitrary node of and **Undirected Connected Graph**
   * Examine **all Adjacent nodes** of the selected node
   * Pick a **Minimum-Weight Edge**
   * **Continue** from the Selected Adjacent Node
   * Continue until **All Nodes** of the graph have been included and **All Edges** have been considered **at least one**

## Complexity
   * **Time Complexity**
     - **Array** : O(V * V)
     - **Binary Heap** : O(ElogV(base 2))

## Implementation
   * **[C](https://github.com/micMalloc/Algorithm/blob/master/Graph/Prim.c)**
   * **C ++**