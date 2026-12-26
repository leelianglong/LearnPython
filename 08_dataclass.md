# `@dataclass`（数据类）

## 14. `@dataclass`（数据类）

### 14.1 是什么

`@dataclass` 是标准库 `dataclasses` 提供的**类装饰器**，根据类里**带类型注解的属性**，**自动生成** `__init__`、`__repr__`、`__eq__` 等"模板方法"。

```python
from dataclasses import dataclass

@dataclass
class Info:
    cn: str | None = None
    en: str | None = None
```

等价于手写一大堆样板代码：

```python
class Info:
    def __init__(self, cn=None, en=None):
        self.cn = cn
        self.en = en

    def __repr__(self):
        return f"Info(cn={self.cn!r}, en={self.en!r})"

    def __eq__(self, other):
        return (self.cn, self.en) == (other.cn, other.en)
```

所以 `@dataclass` 的作用就是：**用最少的代码声明"只是用来装数据的类"**。

### 14.1.1 具体含义：一个可运行例子

一句话：**给类加 `@dataclass`，Python 会读取类里的字段注解，自动生成 `__init__`、`__repr__`、`__eq__`。**

**手写版**（约 20 行）：

```python
class Info:
    def __init__(self, cn="", en=""):
        self.cn = cn
        self.en = en

    def __repr__(self):
        return f"Info(cn={self.cn!r}, en={self.en!r})"

    def __eq__(self, other):
        if not isinstance(other, Info):
            return NotImplemented
        return (self.cn, self.en) == (other.cn, other.en)
```

**`@dataclass` 版**（5 行，效果相同）：

```python
from dataclasses import dataclass

@dataclass
class Info:
    cn: str = ""
    en: str = ""
```

**运行验证**：

```python
from dataclasses import dataclass, asdict, fields
import inspect

@dataclass
class Info:
    cn: str = ""
    en: str = ""

i = Info("错误", "error")
print(i)                    # Info(cn='错误', en='error')   ← __repr__
print(i == Info("错误", "error"))   # True                 ← __eq__
print(asdict(i))            # {'cn': '错误', 'en': 'error'} ← 转 dict
print(inspect.signature(Info))      # (cn: str = '', en: str = '') ← 生成的 __init__

for f in fields(Info):
    print(f.name, f.type, f.default)
# cn <class 'str'> 
# en <class 'str'>
```

拆解：

| 你写的 | dataclass 自动产生 |
|---|---|
| `cn: str = ""` | `__init__` 参数 `cn`，默认 `""`；实例属性 `self.cn` |
| `en: str = ""` | 同上 |
| 整个类 | `__repr__`（打印字段）、`__eq__`（按字段逐值比较）|

注意：**它只生成代码，不做类型校验**——`Info(cn=123)` 也能构造，`cn` 的注解不会被运行时检查。

### 14.1.2 `__repr__` 与 f-string 里的 `!r`

#### `__repr__` 是"用来打印"的吗

不完全是。`__repr__` 是对象的**"官方/开发者视角的字符串表示"**，`repr(obj)` 会调用它。它的用途比"打印"更广：

- **交互式解释器**直接显示对象时用它；
- **调试/日志**里看对象用它；
- **容器打印**时，`list/dict` 里每个元素用的是元素的 `repr`；
- `print(obj)` 用的是 `str(obj)`；**如果没定义 `__str__`，就回退到 `__repr__`**。

```python
class Info:
    def __init__(self, cn, en):
        self.cn, self.en = cn, en
    def __repr__(self):
        return f"Info(cn={self.cn!r}, en={self.en!r})"

i = Info("错误", "error")
print(i)            # print 用 str → 没定义 __str__ → 回退 __repr__
print(repr(i))      # 显式调用 __repr__
print([i])          # 容器内元素用 repr
```

| 对比 | `__repr__` | `__str__` |
|---|---|---|
| 面向 | **开发者**（调试）| **用户**（展示）|
| 触发 | `repr(x)`、容器显示、解释器 | `str(x)`、`print(x)` |
| 目标 | 明确、无歧义，尽量能重建对象 | 人类易读 |
| 回退 | — | 没定义时用 `__repr__` |

#### `!r` 是什么

f-string 里 `{值!r}` 的 `!r` 是**转换标志**，表示"先对这个值调用 `repr()`，再拼进字符串"：

- `!r` → `repr()`（带引号、无歧义）
- `!s` → `str()`（人类可读）
- `!a` → `ascii()`（非 ASCII 转义）

#### 逐段拆解 `f"Info(cn={self.cn!r}, en={self.en!r})"`

```python
self.cn = "错误"
self.en = "error"
```

1. `f"..."`：f-string，`{}` 里的内容会被求值后嵌入；
2. `{self.cn!r}`：取出属性 `self.cn`，对它调用 `repr()`，结果嵌进去；
   - `repr("错误")` → `'错误'`（**带引号**）
   - 所以得到 `cn='错误'`
3. `{self.en!r}`：同理 → `en='error'`
4. 外层 `Info(...)` 只是普通文本，最终：

```python
Info(cn='错误', en='error')
```

**为什么用 `!r`**：字符串会带上引号，类型一目了然，避免歧义：

```python
cn = "123"      # 字符串
cn = 123        # 整数
f"cn={cn}"      # 两者都显示 cn=123，分不清
f"cn={cn!r}"    # 分别显示 cn='123' 与 cn=123 ✅
```

其他例子：`repr(None) → None`、`repr([1,2]) → [1, 2]`、`repr(True) → True`。

#### 注意点

- `__repr__` **必须返回 `str`**，只做"描述"，不要有副作用（别在里面改状态、发请求）；
- `@dataclass` **自动生成** `__repr__`，风格就是"字段名=值，字符串带引号"（等价于用了 `!r`）；
- dataclass 字段 `field(repr=False)` 可让该字段**不出现在**自动生成的 `__repr__` 里；
- `print(obj)` 走的是 `str`，若你想控制 `print` 的输出，应该定义 `__str__`。

### 14.2 最直接的收益

```python
i = Info(cn="错误", en="error")   # 自动生成 __init__，可传参
print(i)                          # 自动 __repr__：Info(cn='错误', en='error')
print(i == Info("错误", "error")) # 自动 __eq__：True（按字段逐值比较）
```

- **自动 `__init__`**：按注解顺序生成参数；
- **自动 `__repr__`**：直接打印出字段内容，调试方便；
- **自动 `__eq__`**：按所有字段比较相等（默认不生成 `__lt__` 等）。

### 14.3 关键规则

| 规则 | 说明 |
|---|---|
| **字段必须有类型注解** | `cn: str` 才算字段；`x = 1`（无注解）不是字段 |
| **注解不参与校验** | 和类型注解一样，运行时**不检查类型**（只影响 `__init__` 签名/文档）|
| **默认值顺序** | 有默认值的字段必须排在无默认值字段**之后**，否则 `TypeError` |
| **可变默认值要 `default_factory`** | 列表/字典不能直接 `= []`，否则所有实例共享同一对象 |

```python
from dataclasses import dataclass, field

@dataclass
class Bad:
    tags: list = []          # ❌ 所有实例共享同一个 list

@dataclass
class Good:
    tags: list = field(default_factory=list)   # ✅ 每个实例独立
```

### 14.3.1 字段写法 `value: Optional[T] = None` 怎么读

你的理解**基本正确**，但要点在于：在 `@dataclass` 里，`= None` 不是"给类属性当前赋个值"，而是**"该字段的默认值"**。

```python
@dataclass
class OpResult(Generic[T]):
    result: bool = True
    value: Optional[T] = None          # ← 这一行
    info: Info = field(default_factory=Info)
```

拆成三部分：

| 部分 | 含义 |
|---|---|
| `value` | **字段名**（生成的 `__init__` 参数名、实例属性名）|
| `: Optional[T]` | **类型注解**：`T` 或 `None`（等价 `Union[T, None]`，3.10+ 可写 `T | None`）|
| `= None` | **默认值**：不传参时该字段取 `None` |

`@dataclass` 据此生成：

```python
def __init__(self, result: bool = True,
             value: Optional[T] = None,
             info: Info = <工厂>):
    self.result = result
    self.value = value
    ...
```

所以：

```python
OpResult()                  # value 是 None
OpResult(value=5)           # value 是 5
OpResult().value is None    # True
```

### 关键澄清

- **"当前赋值为 None"**：指**实例化且不传该参数时**，实例属性 `value` 的值是 `None`；类定义时那句会被 dataclass 转成"默认值"处理，而不是让类属性长期等于 `None`；
- **`Optional[T]` 只是静态类型**，运行时不校验：`OpResult(value="字符串")` 照样能跑；
- 对 `OpResult[int]` 来说，`value` 的类型就是 `int | None`，这正表达了"**成功时有值、失败时为 None**"的语义；
- 类型允许 `None` 才写 `= None`；若写 `value: int = None`，运行时能跑但类型检查器会警告；
- 在 dataclass 中，**带默认值的字段要排在没有默认值的字段之后**（`OpResult` 三个字段都有默认值，没问题）。

### 14.4 `field()` 常用参数

**`field()` 不是方法，是 `dataclasses` 模块里的一个普通函数**（`dataclasses.field`），通过 `from dataclasses import field` 导入：

- 它**没有 `self`/`cls`**，不是某个类或实例的方法；
- 它**不是装饰器**（不能写 `@field`）；
- 它返回一个 **`dataclasses.Field` 对象**（一个"字段描述/标记"），交给 `@dataclass` 去解析；
- 它只在 **dataclass 的类体里**用；在非 dataclass 类里写它，只会剩下一个 `Field` 对象当类属性，没意义。

大致签名（参数基本都是**关键字参数**）：

```python
field(*, default=..., default_factory=..., init=True, repr=True,
      compare=True, hash=None, metadata=None, kw_only=...)
```

```python
from dataclasses import dataclass, field

@dataclass
class User:
    name: str
    age: int = 0
    tags: list[str] = field(default_factory=list)
    password: str = field(default="", repr=False)   # repr 中隐藏
    _id: int = field(default=0, compare=False)      # 不参与 == 比较
```

| 参数 | 作用 |
|---|---|
| `default` | 默认值 |
| `default_factory` | 默认值工厂（可变类型用这个）|
| `repr=False` | 不在 `__repr__` 中显示 |
| `compare=False` | 不参与 `__eq__` 比较 |
| `init=False` | 不出现在 `__init__` 参数里 |

### 14.4.1 `default_factory` 详解

`default_factory` 是 `field()` 的一个参数，接收一个**无参可调用对象**（函数/类/`lambda`），**每创建一个实例就调用一次**来生成默认值。

```python
from dataclasses import dataclass, field

@dataclass
class A:
    tags: list = field(default_factory=list)   # 每个实例各自新建一个 list

a1, a2 = A(), A()
a1.tags.append("x")
print(a2.tags)      # [] —— a2 没有被污染
```

**为什么需要它**：`default=[]` 只在**类定义时求值一次**，所有实例会共享同一个列表对象：

```python
@dataclass
class Bad:
    tags: list = []        # ❌ 类级别求值一次

b1, b2 = Bad(), Bad()
b1.tags.append("x")
print(b2.tags)             # ['x'] —— 被 b1 影响了
```

用 `default_factory` 则是**每次 `__init__` 时调用一次工厂**，得到的都是新对象，天然隔离。

**任意无参可调用对象都可以当工厂**：

```python
field(default_factory=dict)                  # 新字典
field(default_factory=set)                   # 新集合
field(default_factory=lambda: [0] * 3)       # 自定义
field(default_factory=Info)                  # 每个实例一个新的 Info
field(default_factory=list)                  # 本项目 OpResult.info 就是这种思路
```

对应上一节的例子：

```python
@dataclass
class OpResult(Generic[T]):
    result: bool = True
    value: Optional[T] = None
    info: Info = field(default_factory=Info)
```

**`field(default_factory=Info)` 怎么理解：**

- `field(...)` 是 dataclass 的字段声明；
- `default_factory` 接收一个**无参可调用对象**；
- `Info` 是**类**，而**类本身可调用**（`Info()` 就是创建实例），所以 `Info` 可以当"工厂函数"用；
- dataclass 在**每次 `__init__` 时**执行 `self.info = Info()`，于是**每个 `OpResult` 实例都拿到一个全新的、独立的 `Info`**。

等价于手写：

```python
@dataclass
class OpResult(Generic[T]):
    result: bool = True
    value: Optional[T] = None

    def __init__(self, result=True, value=None):
        self.result = result
        self.value = value
        self.info = Info()        # ← default_factory 干的就是这件事
```

**三种写法对比（很关键）：**

```python
info: Info = field(default_factory=Info)   # ✅ 每个实例 new 一个 Info()
info: Info = field(default_factory=Info()) # ❌ 传进去的是实例，不可调用；实例化时报 TypeError
info: Info = Info()                        # ❌ 类定义时只创建一次，所有实例共享同一个 Info
```

- `default_factory=Info`：**不加括号**，传"能创建对象的工厂"；
- `default_factory=Info()`：加了括号 → 传的是**对象**，dataclass 之后再 `()` 调用它就报错；
- `= Info()`：这是普通默认值，**只在类定义时求值一次**，所有实例共享（和 `=[]` 同理）。

**前提**：`Info()` 必须能**无参构造**（本例 `Info` 的 `cn`、`en` 都有默认值），否则 `default_factory=Info` 会在创建 `OpResult` 时因缺参报错。

所以这行的含义就是：**"`info` 字段的默认值，由 `Info` 这个类在每次实例化时现场创建一个新对象"**——每个 `OpResult` 各持有一个独立的 `Info`，而不是共享同一个。

要点：

- `default_factory` 里的对象**不能带参数**（不能写 `default_factory=list("abc")`），要带参数就用 `lambda`；
- `default` 与 `default_factory` **不能同时指定**；
- **可变类型（list/dict/set/自定义对象）一律用 `default_factory`**；不可变类型（int/str/None/tuple）可用 `default=`；
- 工厂是在**实例化时**调用，不是在类定义时。

### 14.5 `__post_init__`：派生字段

需要在初始化后做额外处理时，定义 `__post_init__`（`__init__` 末尾自动调用）：

```python
@dataclass
class Rect:
    w: int
    h: int
    area: int = field(init=False)

    def __post_init__(self):
        self.area = self.w * self.h
```

---

### 14.6 常见误解：`@dataclass` 的 `__init__` 没有参数？属性多就不能用？

两个都**不对**，正好相反。`@dataclass` 恰恰是**为“多个属性的数据类”自动生成带参数的 `__init__`**。

#### `__init__` 是会带参数的

`@dataclass` 会**按字段声明顺序**自动生成这样的 `__init__`：

```python
@dataclass
class Parameter:
    index: int
    name: str
    fmt: str
    low: Optional[float]
    high: Optional[float]
    unit: str
```

等价于手写：

```python
class Parameter:
    def __init__(self, index, name, fmt, low, high, unit):
        self.index = index
        self.name = name
        self.fmt = fmt
        self.low = low
        self.high = high
        self.unit = unit
```

所以调用时要传这些字段：

```python
p = Parameter(1, "孔位", "0.0", 0.0, 0.0, "")   # 位置参数
p = Parameter(index=1, name="孔位", fmt="0.0", low=0.0, high=0.0, unit="")  # 关键字
```

> 易混点：一个**没有任何 `__init__`** 的裸类用的是 `object.__init__`，确实不收参数、也不赋属性。`@dataclass` 就是为了省掉手写上面那段 `__init__`。

#### 多个属性正是 dataclass 的用武之地

`@dataclass` 天生就是给“一堆属性”的类用的，会自动生成 `__init__`（带全部字段）、`__repr__`、`__eq__`。项目里的 `DatalogDocument`（4 个属性）、`Parameter`（6 个属性）都用 `@dataclass`，正说明**属性多才更该用**。

#### 配套规则

1. **有默认值的字段必须排在无默认值字段后面**：
   ```python
   @dataclass
   class A:
       x: int = 0
       y: int          # ❌ TypeError: non-default argument 'y' follows default
   ```
2. **可变默认值必须用 `field(default_factory=...)`**，不能直接 `= []`：
   ```python
   @dataclass
   class Dut:
       sub_units: List[SubUnit] = field(default_factory=list)  # ✅
   ```
3. 想关掉自动生成可写 `@dataclass(init=False, repr=False)`，但**默认是生成**的。
4. `@dataclass` 生成的 `__init__` **参数就是字段本身**，不是“无参”。

一句话：`@dataclass` = 自动写好“带全部字段参数的 `__init__` + repr + eq”，**属性越多越该用**。

---

### 14.7 手写 `__repr__`：不是“原样打印”，是模板填空

```python
def __repr__(self):
    return f"Parameter({self.name}, fmt={self.fmt_str}, unit={self.unit}, low={self.low}, high={self.high})"
```

它**不是**把源码原样打出来，而是“**固定文字 + 属性值填空**”拼成一个字符串返回：

- **字面部分原样保留**：`Parameter(`、`, fmt=`、`, unit=`、`, low=`、`, high=`、`)` 是固定文本；
- **花括号 `{...}` 会被替换**：`{self.name}`、`{self.fmt_str}`、`{self.unit}`、`{self.low}`、`{self.high}` 在调用时换成对象当时的属性值。

例如 `name="孔位"、fmt_str="0.0"、unit=""、low=0.0、high=0.0` 时：

```python
print(p)          # 或 repr(p)，或交互环境里直接敲 p
# 输出：Parameter(孔位, fmt=0.0, unit=, low=0.0, high=0.0)
```

要点：

1. `__repr__` 只是**返回字符串**，本身不打印；触发它的是 `print(obj)`、`repr(obj)`、`f"{obj!r}"` 以及交互式环境显示对象时。
2. 与 `@dataclass` 自动生成的 repr **不同**：自动版带引号、带字段名（`Parameter(name='孔位', ...)`）；这个手写版**字符串不加引号**，`name` 也没有 `name=` 前缀，只是裸放 `{self.name}`。
3. 所以“原样打印”只在**字面骨架**层面成立；括号里的**具体值会随对象变化**。

---
