## 2024-05-27 - Vectorized Data Generators
**Learning:** Python loops inside Keras/data generators for time series data can be a massive bottleneck, especially when constructing `samples` matrices row by row using `np.zeros` and `range`. This pattern exists in multiple notebooks here.
**Action:** Always replace Python loop-based row allocations in NumPy data generation with advanced indexing (e.g., `rows[:, None] + offsets`) for substantial speedups without sacrificing memory guarantees.
