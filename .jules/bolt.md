## 2024-05-27 - Vectorizing Pandas/Numpy Operations
**Learning:** Found an extremely inefficient data processing loop doing iterative row extraction from a dataframe to append to a list (`train_data[x:x+1]`). This creates massive overhead.
**Action:** Replace `for` loop iterative row access with fully vectorized NumPy operations like `np.where(np.array(df) < 150, 0, np.array(df))` to eliminate loop overhead.
