# An Introduction to NumPy and a Comparison with MATLAB

## I. Background and Significance of NumPy

### 1.1 Background of NumPy

Early Python lacked array operations. In 1995, MIT graduate student Jim Hugunin developed Numeric, which became the predecessor of NumPy; it was later maintained by Paul Dubois and others, but the code was difficult to extend. The Space Telescope Science Institute released numarray, which was more flexible for large arrays but weaker in small-array performance and C API support. As a result, the community split, and SciPy migration became difficult.

In 2005, Travis Oliphant refactored Numeric as the foundation and absorbed features from numarray to push for unification. The new project was initially named SciPy core; because the name "numerix" was blocked by a trademark, it was eventually named NumPy. NumPy appeared in 2005, is often formally dated to 2006, and SciPy migrated to it accordingly.

It initially had little funding and was mostly developed by graduate students in their spare time. It later became the infrastructure of the scientific Python ecosystem, with about 500,000 open-source projects depending on it, and received support from NumFOCUS and several foundations. In 2024, NumPy 2.0 was released, the first major version since 2006, marking its continued evolution.

### 1.2 Significance of NumPy

NumPy is the foundational library for scientific computing in Python, with `ndarray` and vectorized operations at its core. Learning it improves computational efficiency, builds array-oriented thinking around `shape`, `axis`, broadcasting, views, and copies, and lays the foundation for Pandas, Matplotlib, SciPy, and Scikit-learn, reducing the cost of subsequent learning.

For mathematical modeling contests, NumPy can quickly perform preprocessing such as missing value handling, outlier filtering, normalization, concatenation, and `reshape`; support numerical solving such as matrix multiplication, inversion, and eigenvalues; provide statistical aggregation and random numbers for Monte Carlo simulation, sensitivity analysis, and error evaluation; vectorization and Boolean indexing reduce loop-related errors and improve code reliability; fixing random seeds and saving intermediate arrays facilitate reproducibility; and a unified array interface helps a three-person team split preprocessing, solving, and visualization modules. In short, NumPy is a foundational tool for data processing, model implementation, and result reproduction in modeling contests, leaving more time for model design and paper writing.

## II. Quick Overview of Core NumPy Function Categories

The following categories can serve as a "knowledge map" when consulting the official manual.

### 2.1 Array Creation

Used to create `ndarray` objects from existing data or according to rules.

| Function/Method | Brief Description | Example |
| :--- | :--- | :--- |
| `np.array()` | Create an array from a Python list/tuple | `np.array([1, 2, 3])` |
| `np.arange()` | Generate a sequence by step size, similar to `range` | `np.arange(0, 10, 2)` |
| `np.linspace()` | Generate a specified number of evenly spaced values between start and stop | `np.linspace(1, 10, 4)` |
| `np.zeros()` / `np.ones()` | Generate an all-zero / all-one array | `np.zeros((2, 3))` |
| `np.eye()` | Generate an identity matrix | `np.eye(3)` |
| `np.full()` | Generate an array filled with a specified value | `np.full((2, 2), 7)` |
| `np.logspace()` | Generate a specified number of geometrically spaced values between powers of start and stop | `np.logspace(0, 2, num=2, base=10)` |

Explanation:

- `np.array()` is the most basic creation method.
- In `np.arange(start,stop,step,dtype)`, `step` controls the step size.
- In `np.linspace(start,stop,num,endpoint=True)`, `num` controls the number of elements. The same applies to `np.logspace(start,stop,num,endpoint=True,base)`.

Notes:

- If `np.array()` is used to create a two-dimensional array, it must be written as `np.array([[x,y,z],[a,b,c]])`.
- `np.linspace()` and `np.logspace()` include `stop` unless `endpoint=False` is specified, while `np.arange()` does not include `stop`.
- If `num` is not specified in `np.logspace()` or `np.linspace()`, its default value is 50.

Example:

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.arange(0, 10, 2)
c = np.linspace(1, 10, 4)
d = np.zeros((2, 3))
e = np.eye(3)
f = np.full((2, 2), 7)
g = np.logspace(0, 2, num=2, base=10)
```

---

### 2.2 Array Operations: Shape and Combination

Used to change array structure or concatenate multiple arrays.

| Function/Method | Brief Description | Example |
| :--- | :--- | :--- |
| `.reshape()` | Give a new shape without changing the data | `arr.reshape(2, 3)` |
| `.ravel()` / `.flatten()` | Flatten a multidimensional array to one dimension | `arr.ravel()` |
| `.T` / `.transpose()` | Transpose an array | `arr.T` |
| `np.concatenate()` | Concatenate multiple arrays along a specified axis | `np.concatenate([a, b])` |
| `np.stack()` | Stack arrays along a new axis | `np.stack([a, b])` |
| `np.split()` | Split an array along a specified axis | `np.split(arr, 2)` |
| `np.tile()` | Tile/repeat the entire array | `np.tile(a, (2,3))` |
| `np.tril()` | Extract the lower triangular part of a matrix | `np.tril(np.arange(16).reshape(4,4), -1)` |
| `np.triu()` | Extract the upper triangular part of a matrix | `np.triu(np.arange(16).reshape(4,4), 1)` |
| `np.diag()` | Extract the diagonal or construct a diagonal matrix | `np.diag(np.arange(16).reshape(4,4))` `np.diag(np.arange(4))` |

Explanation:

- `reshape()` is a high-frequency operation and returns a view when possible.
- `ravel()` usually returns a view.
- `flatten()` returns a copy; modifying the copy does not affect the original array.
- `np.diag()` can take `k=n` inside the parentheses to select the parallel diagonal at distance n from the main diagonal. The same applies to the final constant in the parentheses of `np.tril` and `np.triu`.

Notes:

- `np.stack()` can only stack arrays with identical shapes. If the number of columns is the same, use `np.vstack()`; if the number of rows is the same, use `np.hstack()`.
- If `axis` is not specified at the end of `np.split()`, it defaults to 0 (splitting along rows); `axis=1` splits along columns. If the number of rows/columns is not evenly divisible, use `np.array_split()`.
- In `np.diag()`, `np.tril()`, and `np.triu()`, non-square matrices are silently truncated.

Example:

```python
import numpy as np

arr = np.arange(6)
a = arr.reshape(2, 3)
b = arr.ravel()
c = a.T
d = np.concatenate([np.array([1, 2]), np.array([3, 4])])
e = np.stack([np.array([1, 2]), np.array([3, 4])])
f = np.split(np.arange(6), 2)
g = np.tile(a, (2,3))
h = np.tril(np.arange(16).reshape(4,4), -1)
i = np.triu(np.arange(16).reshape(4,4), 1)
j = np.diag(np.arange(16).reshape(4,4))
k = np.diag(np.arange(4))
```

---

### 2.3 Mathematical Operations: Element-wise and ufunc

The core of NumPy's vectorized operations: computes on every element of an array simultaneously.

| Function/Operator | Brief Description | Example |
| :--- | :--- | :--- |
| `+`, `-`, `*`, `/`, `**` | Element-wise arithmetic operations | `a + b`, `a * 2`, `a ** 0.5` |
| `@` | Matrix multiplication | `a @ b` |
| `np.sqrt()` / `np.square()` | Square root / square | `np.sqrt(arr)` |
| `np.exp()` / `np.log()` | Exponential / natural logarithm | `np.exp(arr)` |
| `np.abs()` | Absolute value | `np.abs(arr)` |
| `np.ceil()` / `np.floor()` | Round up / round down | `np.ceil(arr)` |

Explanation:

These universal functions (ufunc) can act directly on an entire array without writing loops, which is key to NumPy's efficient computation.

Example:

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)
print(a * 2)
print(a ** 0.5)
print(a @ b)
print(np.sqrt(a))
print(np.square(a))
print(np.exp(a))
print(np.log(a))
print(np.abs(np.array([-1, 2, -3])))
print(np.ceil(np.array([1.2, 2.7])))
print(np.floor(np.array([1.2, 2.7])))
```

---

### 2.4 Statistics and Aggregation

Perform summary calculations on arrays; the `axis` parameter specifies the direction along which to compute.

| Function/Method | Brief Description | Example |
| :--- | :--- | :--- |
| `.sum()` | Sum | `arr.sum(axis=0)` |
| `.mean()` | Mean | `arr.mean()` |
| `.max()` / `.min()` | Maximum / minimum | `arr.max(axis=1)` |
| `.std()` / `.var()` | Standard deviation / variance | `arr.std()` |
| `.argmax()` / `.argmin()` | Index of the maximum / minimum | `arr.argmax()` |

Explanation:

- `axis=0` usually means aggregation along the vertical direction (across rows).
- `axis=1` usually means aggregation along the horizontal direction (across columns).
- Omitting `axis` computes a scalar result over the entire array.

Notes:

- `.sum()` returns the sum of all elements as a scalar by default; only after adding `axis=1/0` can it sum row by row / column by column.

Example:

```python
import numpy as np

arr = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.sum(axis=0))
print(arr.mean())
print(arr.max(axis=1))
print(arr.std())
print(arr.argmax())
```

---

### 2.5 Indexing, Slicing, and Filtering

Used to select subsets of an array or filter data based on conditions.

| Operation/Function | Brief Description | Example |
| :--- | :--- | :--- |
| Basic slicing `[start:stop:step]` | Select by position | `arr[1:4:2]` |
| Boolean indexing | Filter by condition | `arr[arr > 5]` |
| `np.where()` | Return indices or select values based on a condition | `np.where(arr > 0, arr, 0)` |
| `np.argsort()` | Return indices after sorting | `np.argsort(arr)` |
| `np.unique()` | Return deduplicated elements | `np.unique(arr)` |
| `a[i, j]` | Value at row i, column j of matrix a | `arr[0, 2]` |
| `a[i:j, a:b]` | All values from rows i to j-1 and columns a to b-1 of matrix a | `arr[0:1, 2:6]` |

Explanation:

- Boolean indexing is a common method for data filtering.
- `argsort()` returns indices, making it convenient to reorder the original array.
- In `a[i:j, a:b]`, if nothing is placed after the colon, indexing continues to the last row/column.

Notes:

- Matrix indexing starts from 0.

Example:

```python
import numpy as np

arr = np.array([3, 1, 4, 1, 5, 9, 2, 6])

print(arr[1:4:2])
print(arr[arr > 5])
print(np.where(arr > 5, arr, 0))
print(np.argsort(arr))
print(np.unique(arr))
print(arr[0, 2])
print(arr[0:1, 2:6])
```

---

### 2.6 Random Numbers

Located in the `np.random` submodule, used to generate random numbers from various distributions.

| Function | Brief Description | Example |
| :--- | :--- | :--- |
| `np.random.rand()` | Generate uniformly distributed random numbers in `[0, 1)` | `np.random.rand(2, 3)` |
| `np.random.randn()` | Generate standard normal random numbers | `np.random.randn(2, 3)` |
| `np.random.randint()` | Generate random integers in a specified range | `np.random.randint(1, 10, size=5)` |
| `np.random.choice()` | Randomly sample from a given array | `np.random.choice(arr, 3)` |

Example:

```python
import numpy as np

print(np.random.rand(2, 3))
print(np.random.randn(2, 3))
print(np.random.randint(1, 10, size=5))
print(np.random.choice(np.array([10, 20, 30, 40]), 3))
```

## III. Comparison between MATLAB and NumPy

**Conclusion**: MATLAB is a **specialized workbench**, and NumPy is a **pipeline**. They are not substitutes for each other; they are products of different workflows.

### Core Advantages of MATLAB

**1. Built for matrices, with extremely concise syntax**
MATLAB's underlying design revolves around matrix operations. Its array syntax is compact, and linear algebra expressions are close to mathematical notation. For algorithm prototypes centered on matrix derivation, MATLAB's interactive experience remains hard to surpass.

**2. Integrated workflow, ready out of the box**
MATLAB turns "computation → visualization → simulation → deployment" into a continuous interactive environment. Simulink is a de facto industry standard in engineering simulation fields such as control systems, signal processing, automotive, and aerospace, with no direct Python equivalent.

**3. Some low-level computations are still deeply optimized**
After decades of refinement, MATLAB still has advantages in sparse matrix operations and some built-in functions (such as batch matrix multiplication in `pagemtimes`). Under default configurations, some matrix tasks can be up to 5 times faster than NumPy.

**4. Commercial technical support**
Paid licenses include official technical support and a mature documentation system, which has clear value for enterprises and academic institutions that need stable service guarantees.

### Core Advantages of NumPy

**1. Free and open source, with no license barriers**
NumPy and the entire Python scientific computing stack are completely free. A MATLAB base license costs about $940–$2,150/year, with individual toolboxes adding $1,000+/year, so the ongoing cost is explicit.

**2. Breadth of the ecosystem and "end-to-end connectivity"**
NumPy is the array foundation of the Python ecosystem and connects directly upward to libraries such as SciPy, Pandas, Scikit-learn, and PyTorch. From data cleaning and modeling to machine learning, web services, and Docker deployment, the same pipeline can be completed end to end without switching languages.

**3. More flexible memory management and data types**
NumPy slices usually return **views** rather than copies, saving memory; data types can be freely chosen (`float32`, `int16`, etc.), whereas MATLAB stores everything as `float64` by default. When processing large-scale data, this difference significantly affects memory usage and performance.

**4. Dominance in AI/ML and industrial deployment**
Python ranks 2nd in TIOBE, while MATLAB ranks 17th; about 72% of machine learning jobs require Python skills. NumPy is the array foundation layer of this ecosystem, while MATLAB has limited presence in AI/ML.

**5. Native compatibility with modern software engineering**
NumPy code naturally fits into version control, CI/CD, containerized deployment, and microservice architectures. If MATLAB algorithms need to be called by external systems, they often require additional products such as Compiler or Production Server, or high-overhead interface adaptation.

### Quick Scenario Guide

| Scenario | Preferred Choice |
| :--- | :--- |
| Control system simulation, Simulink modeling | **MATLAB** |
| Rapid prototyping and teaching based purely on matrix derivation | **MATLAB** |
| AI/ML modeling, data science | **NumPy + Python** |
| Needs embedding into production systems, API services, edge deployment | **NumPy + Python** |
| Budget-sensitive or needs a long-term reproducible free toolchain | **NumPy + Python** |
| Sparse-matrix-intensive and already deeply tied to MATLAB toolboxes | **MATLAB** |
