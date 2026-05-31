## 2024-05-31 - [Numpy Vectorization in Notebooks]
**Learning:** Found a loop replacing elements in a Pandas dataframe sequentially and manually flattening it using numpy tools row by row `for x in range(0,len(train_data))`. This is O(n^2) or highly inefficient due to Python loop overhead when handling pandas/numpy arrays.
**Action:** Replace pandas/numpy row-level iteration with fully vectorized numpy operations like `np.where(tmp_array < 150, 0, tmp_array)`.
