1. Principle
   * N - 1 passes over a list of N keys (Similar to Selection Sort)
   * On i th pass
     - **Compare** the j th key with the j+1 th key
     - **Exchange** the j th key with the j+1 th key ( 1 <= j <= n - (i + 1) )
     - **Percolate up** the largest key among the first n - i keys to the n - (i + 1) th position
         Like Bubble percolate up to the sky

2. Complexity
   * Time Complexity : O(n*n)
   * Space Complexity : O(n) <n is size of a list>
