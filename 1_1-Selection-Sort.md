1. Principle
   * N - 1 passes over a list of N keys
   * On the i th pass
       1. **Select** the smallest key among the i + 1 to N keys
       2. **Exchange** the smallest key with the i th key

2. Complexity (Big O notation)
   * Time Complexity : O(n*n)
   * Space Complexity : O(n)