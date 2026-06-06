## 2024-05-24 - NumPy Array Initialization Anti-Pattern
**Learning:** Initializing large arrays with `np.zeros` without specifying `dtype='float32'` defaults to `float64`, wasting memory and allocation time. Vectorizing encoding with `results[np.arange(len(labels)), labels] = 1.` provides significant speedups.
**Action:** Replace `np.zeros((...))` with `np.zeros((...), dtype='float32')` and use vectorized indexing instead of loops where applicable.
