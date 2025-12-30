# NumPy Arrays in Python

## What is NumPy?

* NumPy arrays store **same data type only**
* Vector operations are **easy and fast**
* Much faster than Python lists
* Widely used in Data Science, ML, and scientific computing

```python
import numpy as np
```

---

## Basic Array Creation

### Creating a NumPy Array

```python
arr = np.array([1, 2, 3, 4, 5])
arr
```

Output:

```
array([1, 2, 3, 4, 5])
```

---

### Mixed Data Types in List

```python
a = [1, 2.3, 4, "Hello"]
np.array(a)
```

Output:

```
array(['1', '2.3', '4', 'Hello'], dtype='<U32')
```

📌 NumPy converts all elements to a **single common data type**.

---

## Vectors and Matrices

* **Vector** → 1D array
* **Matrix** → Multi-dimensional array

```python
l = [[1, 2, 3], [2, 4, 4]]
np.array(l)
```

Output:

```
array([[1, 2, 3],
       [2, 4, 4]])
```

---

## Array Generation Functions

### `arange()` (Range of Values)

```python
arr = np.arange(1, 10)  # 10 is not included
arr
```

Output:

```
array([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

---

### `zeros()`

```python
np.zeros(6)
```

```python
np.zeros((4, 8))
```

---

### `ones()`

```python
np.ones(6)
```

```python
np.ones((4, 5))
```

---

### `linspace()`

```python
arr = np.linspace(1, 5, 3)
arr
```

Output:

```
array([1., 3., 5.])
```

---

## Random Number Generation

### `rand()` – Normalized Values (0 to 1)

```python
arr = np.random.rand(10)
arr
```

---

### `randn()` – Standardized Values (Mean = 0)

```python
arr = np.random.randn(10)
arr
```

---

### `randint()` – Random Integers

```python
arr = np.random.randint(10, 20, 10)
arr
```

Output:

```
array([18, 15, 18, 16, 13, 13, 18, 18, 17, 12])
```

---

## Array Attributes

⚠️ **No parentheses for attributes**

```python
arr = np.array([[1,2,3],[4,5,6],[7,8,9]])
```

| Attribute   | Description              |
| ----------- | ------------------------ |
| `arr.shape` | Dimensions of array      |
| `arr.size`  | Total number of elements |
| `arr.dtype` | Data type of elements    |

```python
arr.shape
arr.size
arr.dtype
```

---

## Array Methods

```python
arr.max()
arr.min()
arr.sum()
arr.mean()
arr.std()
```

---

### Axis Operations

* `axis = 0` → column-wise
* `axis = 1` → row-wise

```python
np.sum(arr, axis=1)
```

Output:

```
array([ 6, 15, 24])
```

---

### Index of Elements

```python
arr.argmax()  # index of maximum element
arr.argmin()  # index of minimum element
```

---

## Reshaping Arrays

### `reshape()`

```python
arr = np.arange(1, 31)
arr = arr.reshape(6, 5)
arr
```

Output:

```
array([[ 1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10],
       [11, 12, 13, 14, 15],
       [16, 17, 18, 19, 20],
       [21, 22, 23, 24, 25],
       [26, 27, 28, 29, 30]])
```

---

## Key Takeaways

* NumPy arrays store **same data type**
* Faster and memory efficient than lists
* Vectorized operations improve performance
* `axis` controls row/column operations
* Backbone of Data Science & ML

