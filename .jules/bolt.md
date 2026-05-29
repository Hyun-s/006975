## 2024-05-24 - Vectorize row-by-row data transformation loops
**Learning:** Python loops over pandas DataFrames/NumPy arrays (e.g., using `range(0, len(data))`) are severely inefficient for element-wise or thresholding operations, creating unnecessary list appends and object creations. Vectorized NumPy operations (`np.where`) in the same scenario are ~9x faster.
**Action:** Always scan for explicit loops (`for i in range(len(...))`) iterating over data arrays and replace them with vectorized NumPy/Pandas functions like `np.where` or boolean indexing.
