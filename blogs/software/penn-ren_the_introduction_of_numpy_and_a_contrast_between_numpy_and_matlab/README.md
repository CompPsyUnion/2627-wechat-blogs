# NumPy 简介及其与 MATLAB 的对比

## 一.NumPy的背景及意义

### 1.1 NumPy的背景

Python 早期缺乏数组运算。1995 年，MIT 研究生 Jim Hugunin 开发 Numeric，成为 NumPy 前身；后由 Paul Dubois 等人维护，但代码难以扩展。太空望远镜科学研究所推出 numarray，大数组更灵活，却小数组性能与 C API 较弱，社区因此分裂，SciPy 迁移困难。
2005 年，Travis Oliphant 以 Numeric 为基底重构并吸收 numarray 特性，推动统一。新项目初名 SciPy core，因“numerix”商标受阻，最终定名 NumPy。NumPy 于 2005 年问世、常以 2006 年为正式节点，SciPy 随之迁移。
它最初资金少、多由研究生业余开发，后成为科学 Python 生态基础设施，约 50 万开源项目依赖，并获 NumFOCUS 及多家基金会支持。2024 年 NumPy 2.0 发布，是 2006 年以来首个主版本，标志其持续演进。

### 1.2 NumPy的意义

NumPy 是 Python 科学计算基础库，核心为 `ndarray` 与向量化运算。学习它可提升计算效率，建立 `shape`、`axis`、广播、视图与拷贝等数组思维，并为 Pandas、Matplotlib、SciPy、Scikit-learn 打基础，降低后续学习成本。
对数学建模大赛，NumPy 能快速完成缺失值处理、异常筛选、归一化、拼接与 `reshape` 等预处理；支撑矩阵乘法、求逆、特征值等数值求解；提供统计聚合与随机数，便于蒙特卡洛模拟、敏感性分析和误差评估；向量化与布尔索引可减少循环错误，提高代码可靠性；固定随机种子、保存中间数组便于复现；统一数组接口也利于三人团队拆分预处理、求解与可视化模块。总之，NumPy 是建模竞赛中数据处理、模型实现和结果复现的基础工具，能把时间留给模型设计与论文写作。

## 二.NumPy 核心函数分类速览

以下分类可作为查阅官方手册时的“知识地图”。

### 2.1 数组创建

用于从已有数据或按规则生成 `ndarray`。

| 函数/方法 | 简要说明 | 示例 |
| :--- | :--- | :--- |
| `np.array()` | 从 Python 列表/元组创建数组 | `np.array([1, 2, 3])` |
| `np.arange()` | 类似 `range`，按步长生成序列 | `np.arange(0, 10, 2)` |
| `np.linspace()` | 在起止值之间生成指定数量的等间距数 | `np.linspace(1, 10, 4)` |
| `np.zeros()` / `np.ones()` | 生成全 0 / 全 1 数组 | `np.zeros((2, 3))` |
| `np.eye()` | 生成单位矩阵 | `np.eye(3)` |
| `np.full()` | 生成填充指定值的数组 | `np.full((2, 2), 7)` |
| `np.logspace()` | 在起止值为幂之间生成指定数量的等比数组 | `np.logspace(0, 2, num=2, base=10)` |

说明：

- `np.array()` 是最基础的创建方式。
- `np.arange(start,stop,step,dtype)` step控制步长。
- `np.linspace(start,stop,num,endpoint=True)` num控制元素数量。(`np.logspace(start,stop,num,endpoint=True,base)`同理)

注意：

- `np.array()`若创建一个二维数组，则需写成 `np.array([[x,y,z],[a,b,c]])`
- `np.linspace()` `np.logspace()`包含stop(若没有标明endpoint=False)，`np.arange()`则不包含stop
- `np.logspace()` `np.linspace()` 若num未标注，默认值为50。

示例：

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

### 2.2 数组操作：形状与组合

用于改变数组结构，或将多个数组拼接在一起。

| 函数/方法 | 简要说明 | 示例 |
| :--- | :--- | :--- |
| `.reshape()` | 在不改变数据的情况下赋予新形状 | `arr.reshape(2, 3)` |
| `.ravel()` / `.flatten()` | 将多维数组展平为一维 | `arr.ravel()` |
| `.T` / `.transpose()` | 转置数组 | `arr.T` |
| `np.concatenate()` | 沿指定轴连接多个数组 | `np.concatenate([a, b])` |
| `np.stack()` | 沿新轴堆叠数组 | `np.stack([a, b])` |
| `np.split()` | 沿指定轴分割数组 | `np.split(arr, 2)` |
| `np.tile()` | 把整个数组复制 | `np.tile(a, (2,3))` |
| `np.tril()` | 截取矩阵下三角部分 | `np.tril(np.arange(16).reshape(4,4), -1)` |
| `np.triu()` | 截取矩阵上三角部分 | `np.triu(np.arange(16).reshape(4,4), 1)` |
| `np.diag()` | 提取对角线或构造对角矩阵 | `np.diag(np.arange(16).reshape(4,4))` `np.diag(np.arange(4))` |

说明：

- `reshape()` 是高频操作，若可能则返回视图。
- `ravel()` 通常返回视图。
- `flatten()` 返回拷贝，修改拷贝不会影响原数组。
- `np.diag()`可通过在括号中加k=n去取到与对角线距离为n的平行线。(`np.tril` `np.triu`括号中的最后的常数同理)

注意：

- `np.stack()`尽可堆叠shape一致的数组，若单列数一致，可用`np.vstack()`;若单行数一致，可用`np.hstack()`
- `np.split()`若不在最后确定axis，则默认为0(沿行方向切)，axis=1则沿列方向切。若行/列数不可被整除，可用`np.array_split()`
- `np.diag()` `np.tril()` `np.triu()`中非方阵都会静默折断。

示例：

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

### 2.3 数学运算：逐元素与 ufunc

NumPy 的向量化运算核心，对数组中的每个元素同时进行计算。

| 函数/运算符 | 简要说明 | 示例 |
| :--- | :--- | :--- |
| `+`, `-`, `*`, `/`, `**` | 逐元素算术运算 | `a + b`, `a * 2`, `a ** 0.5` |
| `@` | 矩阵的乘法 | `a @ b` |
| `np.sqrt()` / `np.square()` | 平方根 / 平方 | `np.sqrt(arr)` |
| `np.exp()` / `np.log()` | 指数 / 自然对数 | `np.exp(arr)` |
| `np.abs()` | 绝对值 | `np.abs(arr)` |
| `np.ceil()` / `np.floor()` | 向上/向下取整 | `np.ceil(arr)` |

说明：

这些通用函数（ufunc）可以直接作用于整个数组，无需编写循环，是 NumPy 高效计算的关键。

示例：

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

### 2.4 统计与聚合

对数组进行汇总计算，可通过 `axis` 参数指定沿哪个轴进行。

| 函数/方法 | 简要说明 | 示例 |
| :--- | :--- | :--- |
| `.sum()` | 求和 | `arr.sum(axis=0)` |
| `.mean()` | 平均值 | `arr.mean()` |
| `.max()` / `.min()` | 最大值 / 最小值 | `arr.max(axis=1)` |
| `.std()` / `.var()` | 标准差 / 方差 | `arr.std()` |
| `.argmax()` / `.argmin()` | 最大值 / 最小值的索引 | `arr.argmax()` |

说明：

- `axis=0` 通常表示沿垂直方向（跨行）聚合。
- `axis=1` 通常表示沿水平方向（跨列）聚合。
- 省略 `axis` 则对整个数组计算一个标量结果。

注意：

- `.sum()`默认返回全部元素的和，为数值；只有加入axis=1/0后，才能逐行/列求和

示例：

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

### 2.5 索引、切片与筛选

用于选取数组的子集或根据条件过滤数据。

| 操作/函数 | 简要说明 | 示例 |
| :--- | :--- | :--- |
| 基本切片 `[start:stop:step]` | 按位置选取 | `arr[1:4:2]` |
| 布尔索引 | 根据条件筛选 | `arr[arr > 5]` |
| `np.where()` | 根据条件返回索引或选取值 | `np.where(arr > 0, arr, 0)` |
| `np.argsort()` | 返回排序后的索引 | `np.argsort(arr)` |
| `np.unique()` | 返回去重后的元素 | `np.unique(arr)` |
| `a[i, j]` | 矩阵a里第i行第j列的值 | `arr[0, 2]` |
| `a[i:j, a:b]` | 矩阵a里第i到j-1行和第a到b-1列的所有值 | `arr[0:1, 2:6]` |

说明：

- 布尔索引是数据筛选的常用手段。
- `argsort()` 返回的是索引，便于对原数组进行重排。
- `a[i:j, a:b]`若冒号后不加东西，则一直索引到最后一行/列

注意：

- 矩阵的索引由 0 开始

示例：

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

### 2.6 随机数

位于 `np.random` 子模块中，用于生成各种分布的随机数。

| 函数 | 简要说明 | 示例 |
| :--- | :--- | :--- |
| `np.random.rand()` | 生成 `[0, 1)` 均匀分布随机数 | `np.random.rand(2, 3)` |
| `np.random.randn()` | 生成标准正态分布随机数 | `np.random.randn(2, 3)` |
| `np.random.randint()` | 生成指定范围的随机整数 | `np.random.randint(1, 10, size=5)` |
| `np.random.choice()` | 从给定数组中随机抽样 | `np.random.choice(arr, 3)` |

示例：

```python
import numpy as np

print(np.random.rand(2, 3))
print(np.random.randn(2, 3))
print(np.random.randint(1, 10, size=5))
print(np.random.choice(np.array([10, 20, 30, 40]), 3))
```

## 三. Matlab与NumPy的对比

**结论**：MATLAB 是**专精台**，NumPy 是**流水线**。二者不是替代关系，而是不同工作流的产物。

### MATLAB 的核心优势

**1. 为矩阵而生，语法极简**
MATLAB 的底层设计围绕矩阵运算展开，数组操作语法紧凑，线性代数表达接近数学书写。对于以矩阵推导为主的算法原型，MATLAB 的交互体验至今难以超越。

**2. 集成工作流，开箱即用**
MATLAB 把“计算 → 可视化 → 仿真 → 部署”做成了一个连续的交互环境。Simulink 在控制系统、信号处理、汽车/航空等工程仿真领域是事实上的行业标准，没有直接的 Python 等价物。

**3. 部分底层计算仍有深度优化**
MATLAB 经过数十年打磨，在稀疏矩阵运算、部分内置函数（如 `pagemtimes` 的批量矩阵乘法）上仍有优势，默认配置下某些矩阵任务速度可达 NumPy 的 5 倍。

**4. 商业技术支持**
付费许可证附带官方技术支持和成熟的文档体系，对需要稳定服务保障的企业和学术机构有明确价值。

### NumPy 的核心优势

**1. 免费且开源，无许可壁垒**
NumPy 及整个 Python 科学计算栈完全免费。MATLAB 基础许可证约 $940–$2,150/年，单个工具箱另加 $1,000+/年，持续使用成本是显性的。

**2. 生态的广度与“链路贯通”**
NumPy 是 Python 生态的数组基础，向上直接连接 SciPy、Pandas、Scikit-learn、PyTorch 等库。从数据清洗、建模到机器学习、Web 服务、Docker 部署，同一条链路可以贯通完成，无需跨语言切换。

**3. 内存管理与数据类型更灵活**
NumPy 切片通常返回**视图**而非拷贝，节省内存；数据类型可自由选择（`float32`、`int16` 等），而 MATLAB 默认以 `float64` 存储一切。处理大规模数据时，这一差异会显著影响内存占用和性能。

**4. AI/ML 与工业部署的主导地位**
Python 在 TIOBE 排名第 2，MATLAB 第 17；约 72% 的机器学习岗位要求 Python 技能。NumPy 是这一生态的数组基础层，而 MATLAB 在 AI/ML 领域的存在感有限。

**5. 与现代软件工程原生兼容**
NumPy 代码天然可以进入版本控制、CI/CD、容器化部署和微服务架构。MATLAB 算法若要被外部系统调用，往往需要 Compiler、Production Server 等额外产品或高开销的接口适配。

### 适用场景速判

| 场景 | 更优先的选择 |
| :--- | :--- |
| 控制系统仿真、Simulink 建模 | **MATLAB** |
| 纯矩阵推导的快速原型、教学 | **MATLAB** |
| AI/ML 建模、数据科学 | **NumPy + Python** |
| 需要嵌入生产系统、API 服务、边缘部署 | **NumPy + Python** |
| 预算敏感或需要长期可复现的免费工具链 | **NumPy + Python** |
| 稀疏矩阵密集型、且已深度绑定 MATLAB 工具箱 | **MATLAB** |
