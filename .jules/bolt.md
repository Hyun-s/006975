## 2024-05-24 - NumPy Array Initialization
**Learning:** Initializing large arrays with `np.zeros` without specifying `dtype='float32'` defaults to `float64`, wasting memory and allocation time. Vectorizing encoding logic with NumPy (e.g. `results[np.arange(len(labels)), labels] = 1.`) is much faster than explicit loops.
**Action:** When working with machine learning notebooks, always specify dtype during initialization and vectorize operations.
