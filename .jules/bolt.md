## 2024-06-12 - Vectorizing nested loops using numpy
**Learning:** Found a nested loop computation for computing the average history (`np.mean([x[i] for x in histories]) for i in range(num_epochs)`). It was taking ~6.7 seconds on large iterations, whereas `np.mean(histories, axis=0)` takes ~0.15 seconds (a 40-50x speedup).
**Action:** When calculating statistics across epochs or folds in Jupyter notebooks, always use vectorized numpy operations (`axis=0`) instead of Python-level list comprehensions.
