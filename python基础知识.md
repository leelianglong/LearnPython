# Python 基础知识点整理

> 本文整理自驱动开发过程中的若干 Python 基础问题，面向驱动/业务开发场景。
> 涵盖：类型注解、条件表达式、位运算、字节打包、抽象基类、包与子模块导入。

---

## 1. 类型注解（Type Hints）

### 1.1 是什么

```python
def __init__(self, mb: ModbusRtuTcp):
    self.mb = mb
```

- `mb` 是参数名；
- `: ModbusRtuTcp` 是**类型注解**，表示"这个参数期望是 `ModbusRtuTcp` 类型的对象"；
- 它只是**提示/说明**，**运行时 Python 不做强制检查**。

### 1.2 为什么推荐写

1. **可读性/文档化**：一眼看出参数该是什么类型；
2. **IDE 智能提示**：写 `self.mb.` 时能自动补全方法；
3. **静态检查**：配合 mypy / pyright 提前发现类型错误；
4. **依赖注入**：把对象传进来存起来，各方法复用。

### 1.3 常见写法

```python
def __init__(self, mb: ModbusRtuTcp):        # 参数注解
    ...

def rd(self, offset: int) -> int:            # 参数 + 返回值注解
    return self.mb.read_regs(offset, 1)[0]
```

### 1.4 易错点

- 注解是**"约定"不是"约束"**：传错类型不报错（除非用 mypy 等工具检查）；
- 若类定义在**当前文件之后**，直接写会 `NameError`，此时用**字符串注解** `mb: "ModbusRtuTcp"`，或开头加 `from __future__ import annotations`；
- 与 C/C++ 的"形参类型"不同——Python 注解**不参与运行**，只服务人和工具。

### 1.5 泛型：`TypeVar` 与 `Generic[T]`

```python
from dataclasses import dataclass, field
from typing import Generic, Optional, TypeVar

T = TypeVar("T")

@dataclass
class Info:
    """双语提示信息。"""
    cn: str = ""
    en: str = ""

    def to_dict(self) -> dict:
        return {"cn": self.cn, "en": self.en}

@dataclass
class OpResult(Generic[T]):
    ...
```

#### 1.5.1 `T = TypeVar("T")` 在做什么

`TypeVar` 用来声明一个**类型变量（类型占位符）**，`T` 代表"**某种类型，但具体是哪种由使用者决定**"。

```python
T = TypeVar("T")

def first(xs: list[T]) -> T:      # 输入是什么元素类型，返回就是什么类型
    return xs[0]
```

- `T` **不是类、不能被实例化**（`T()` 会报错），它只是给**类型检查器**看的占位符；
- 作用：建立**输入与输出之间的类型关联**。`first([1,2,3])` 推出返回 `int`；`first(["a"])` 推出返回 `str`；
- 字符串 `"T"` 是它的名字（调试/报错里显示），**约定与变量名一致**。

```python
# 约束：T 只能是 int 或 str
T = TypeVar("T", int, str)

# 上界：T 必须是某个类的子类
TNum = TypeVar("TNum", bound=float)   # int/float 都满足
```

#### 1.5.2 `class OpResult(Generic[T])` 是"继承"还是"传参"

**是继承**，不是把类当参数传。

- `class OpResult(Generic[T])` 表示：**`OpResult` 继承自 `Generic[T]`**；
- `[T]` 是**"参数化基类"的写法（subscription）**，告诉 `Generic`：这个类用到了类型变量 `T`；
- `Generic` 是 `typing` 提供的**标记基类（marker base class）**，本身没什么运行逻辑，作用是：
  1. 让 `OpResult` 成为**泛型类**，可以用 `OpResult[int]`、`OpResult[str]` 这种**下标**写法；
  2. 告诉类型检查器 `OpResult` 里的 `T` 可以被具体类型替换。

```python
@dataclass
class OpResult(Generic[T]):
    result: bool = True
    value: Optional[T] = None             # Optional[T] == T | None
    info: Info = field(default_factory=Info)

def read() -> OpResult[int]: ...          # 返回的 value 是 int | None
def name() -> OpResult[str]: ...          # 返回的 value 是 str | None
```

> `OpResult[int]` 里的 `int` 是**替换类型变量**，不是"调用构造函数传参"。真正创建对象还是 `OpResult(result=True, value=123, info=...)`。

#### 1.5.3 运行时的真相

- **泛型只在"静态类型检查/IDE 提示"层面生效**，运行时**不做类型强制**；
- `OpResult[int]` **不会创建新类**，运行时它只是一个 `typing` 的别名对象（`_GenericAlias`）；
- 实例的 `type()` 始终是 `OpResult`，`OpResult[int]` 不能拿来 `isinstance`。

```python
r = OpResult[int](result=True, value=1, info=Info())   # 能跑，但类型不校验
r = OpResult(result=True, value="字符串也行")            # 运行时也不报错
isinstance(r, OpResult)          # True
isinstance(r, OpResult[int])     # ❌ TypeError，泛型别名不能用于 isinstance
```

#### 1.5.4 为什么 `OpResult` 需要泛型

它表达一种**"结果容器"**的语义：`result` 表示成败，`info` 表示信息，**`value` 的具体类型随业务变化**。

```python
res: OpResult[int] = driver.read_register()    # value: int
res: OpResult[list[dict]] = driver.read_all()  # value: list[dict]
```

如果没有泛型，`value` 只能写成 `Any`，就丢失了"读寄存器返回 int""读全部返回列表"这种类型信息。泛型让**同一个类对不同数据类型都保持类型精确**（配合类型检查器/IDE）。

#### 1.5.5 新语法（Python 3.12+，PEP 695）

```python
# 旧写法：先声明 TypeVar，再 Generic / 注解里引用
T = TypeVar("T")
class OpResult(Generic[T]): ...

def first(xs: list[T]) -> T:
    return xs[0]

# 新写法：在名字后面用 [...] 直接声明类型参数
class OpResult[T]:
    ...

def first[T](xs: list[T]) -> T:
    return xs[0]
```

#### 1.5.5.1 `def first[T](...)` 里的 `[T]` 怎么理解

**`[T]` 是"类型参数列表（type parameter list）"，表示这个函数是泛型的，`T` 是一个类型参数。** 它**不是**列表、索引或运行时传参。

- 在**旧写法**里，这一步靠 `T = TypeVar("T")` 完成——先造一个类型变量，再在注解里用；
- 在**新写法**里，`def first[T](...)` 直接把 `T` 声明在函数名后的 `[...]` 中，**省掉了 `TypeVar`**；
- 两种写法语义等价，都是"`first` 对任意类型 `T` 都适用，`xs` 是 `list[T]`，返回 `T`"。

```python
def first[T](xs: list[T]) -> T:
    return xs[0]

first([1, 2, 3])      # 类型检查器推出 T=int，返回 int
first(["a", "b"])     # 推出 T=str，返回 str
# 调用时不需要写 first[int](...)，T 由参数自动推断
```

关键区分——**同一个 `[T]` 出现在不同位置，含义不同**：

| 位置 | 例子 | 含义 |
|---|---|---|
| **函数名后** | `def first[T](...)` | **声明类型参数**（泛型声明）|
| **类型注解里** | `xs: list[T]` | 引用类型参数（参数化类型）|
| **调用处** | `first([1,2])` | 不写 `[T]`，由实参推断 |

即：**`def first[T]` 中的 `[T]` 是"定义"，`list[T]` 中的 `[T]` 是"使用"**——前者引入 `T`，后者引用 `T`。

`[...]` 里还可以写多个类型参数、上界、约束：

```python
class Pair[K, V]: ...                 # 多个类型参数
def f[T: int](x: T) -> T: ...         # 上界：T 必须是 int 或其子类
def g[T: (int, str)](x: T) -> T: ...  # 约束：T 只能是 int 或 str
type Vec[T] = list[T]                 # 类型别名也能声明类型参数
```

补充说明：

- **这是 3.12+ 的语法**，3.11 及以前会 `SyntaxError`，只能用 `TypeVar`/`Generic`；
- `[T]` 只在**类型检查/声明层面**起作用，函数运行逻辑与它无关，也不会多传一个参数；
- 运行时可通过 `first.__type_params__` 拿到类型参数（新语法设置）；
- 类比：`class OpResult[T]` 里的 `[T]` 也是"类型参数列表"，等价于旧写法的 `class OpResult(Generic[T])`。

#### 1.5.6 易错点

- `T` 是**类型占位符**，不是类，不能 `T()` / `isinstance(x, T)`；
- `Generic[T]` 是**继承 + 参数化基类**，不是"把 T 当参数传给类构造"；
- 泛型**无运行时校验**，要校验得自己写断言或用 pydantic；
- 默认**不变（invariant）**：`OpResult[bool]` 不能当 `OpResult[int]` 用（除非用 `covariant=True` 声明）；
- `OpResult` 裸用（不写 `[...]`）时，类型检查器会把 `T` 当成 `Any`，失去精度。

### 1.6 `Optional[T]` 到底是什么"类型"

先给结论：**`Optional[T]` 不是运行时的一个类，而是 typing 里的一个"类型表达式"，表示"`T` 或 `None`"。**

```python
from typing import Optional, Union

Optional[int]          # 就是 Union[int, None]
Union[int, None]       # 与上面完全等价
int | None             # Python 3.10+ 的新写法，也等价
```

#### 1.6.1 它等价于 `Union[T, None]`

- `Optional[T]` **不是**"可选参数（可以不传）"的意思，而是"**这个值可能是 T，也可能是 None**"；
- `Optional[str]` = `str | None`；`Optional[list[int]]` = `list[int] | None`；
- 是否"可以不传"由**有没有默认值**决定，和 `Optional` 无关：

```python
def f(x: Optional[int]): ...        # 参数仍需传，只是允许传 None
def g(x: Optional[int] = None): ... # 这个才是"可以不传，默认 None"
```

#### 1.6.2 运行时它是什么对象

`Optional[int]` 在运行时是一个 **`typing` 的联合别名对象**（`_UnionGenericAlias`），**不是类**：

```python
import typing

t = Optional[int]
type(t)                       # <class 'typing._UnionGenericAlias'>（随版本略有差异）
typing.get_origin(t)          # typing.Union
typing.get_args(t)            # (int, NoneType)

isinstance(t, type)           # False —— 它不是类
isinstance(1, Optional[int])  # ❌ TypeError：不能用泛型别名做 isinstance
Optional[int]()               # ❌ TypeError：不能实例化
```

要做运行时判断，只能用真实的类/元组：

```python
isinstance(x, (int, type(None)))   # ✅ 等价于"x 是 int 或 None"
```

#### 1.6.3 为什么它"看起来像类型"

因为它参与**类型注解**，是给 **IDE / mypy / pyright** 读的：

```python
def read() -> Optional[int]:   # 类型检查器理解：返回 int 或 None
    ...
```

- 类型检查器据此做检查、补全；
- **运行时不做任何强制**，注解本身不改变行为。

#### 1.6.4 常见性质

```python
Optional[Optional[int]]   # 自动合并为 Optional[int]（Union 会去重）
Optional[None]            # None
Union[int, str, None]     # Optional[Union[int, str]]
```

- `None` 的类型是 `NoneType`，`Optional[T]` 里加的就是 `NoneType`；
- `Optional` 通常**只包一层**，多个类型用 `Union`：`Optional[Union[int, str]]` 或 `int | str | None`。

#### 1.6.5 易错点

- **误以为 `Optional` = 参数可省略**：它只表示"可以是 None"，默认值另说；
- **拿它做 `isinstance` / 实例化**：报 `TypeError`，它不是运行时的类；
- **运行时没有校验**：`f("字符串")` 在 `def f(x: Optional[int])` 下也能跑；
- **注解里用 `int | None`** 需要 Python 3.10+；低版本或需字符串注解时用 `Optional[int]`。

#### 1.6.6 `Optional` 不是"数据格式"，也不是"可选项"

你的方向对了一半：**它确实不是 list/dict 这种数据结构**。但说成"可选项"容易误导，更准确的说法是：

> `Optional[T]` 是**类型层面的"或"**：这个位置的值**要么是 `T`，要么是 `None`**。

对比几类注解的"性质"：

| 注解 | 描述的是什么 | 是不是数据容器 |
|---|---|---|
| `list[int]` | 一个**列表**，元素是 int | 是（容器）|
| `dict[str, int]` | 一个**字典**，键 str、值 int | 是（容器）|
| `Optional[int]` | 值可能是 int 或 None | **不是容器**，只是"类型联合" |
| `Union[int, str]` | 值是 int 或 str 中的一种 | 不是容器 |

要点：

- `Optional` **不包装数据、不持有值**，运行时它不是对象实例，只是给检查器看的"类型说明"；
- 它**内存/结构上不产生任何东西**：`Optional[int]` 不像 `list` 那样有元素、能 `append`、能 `len()`；
- 说它"可选"，正确含义是"**允许为 None**"，**不是**"这个参数可以不传"（那是默认值决定的）。

```python
value: Optional[int] = None
# 含义：value 这个字段，类型上允许 int 或 None；当前默认值是 None
# 序列化成 JSON 时：可能是 123，也可能是 null —— 都不是 list/dict
```

所以：**`Optional[T]` 是"类型上的二选一（T 或 None）"，不是一种数据格式，也不是"随便可选的选项"。**

### 1.7 `@typing.overload`（重载声明）

#### 1.7.1 是什么，运行时发生什么

`@typing.overload` 用来给**同一个函数**声明**多组类型签名**，但它**只在静态类型检查层面生效**，**运行时不做任何分派**。

```python
from typing import overload

@overload
def parse(data: str) -> str: ...
@overload
def parse(data: bytes) -> bytes: ...
def parse(data):            # ← 真正被执行的实现
    if isinstance(data, bytes):
        return data.upper()
    return data.upper()
```

运行时真相：

- 上面两个 `@overload` 函数**定义完就被后面的实现覆盖了**，根本不会被调用；
- 你调用 `parse(...)` 时，执行的是**最后一个没有 `@overload` 的实现**；
- 因此 `@overload` **不改变运行时行为，也不做类型分派**，传错类型不会自动选分支。

#### 1.7.2 什么场景"必须"用它

核心判断：**当一个 `Union`/`TypeVar` 无法表达"输入类型 ↔ 输出类型"的对应关系时**，就需要 overload。否则可以不用。

| 场景 | 为什么必须 overload |
|---|---|
| **返回类型依赖参数类型** | `str → str`、`bytes → bytes`，写 `-> str \| bytes` 就丢了"对应关系" |
| **`Literal` 开关决定返回类型** | `binary=True → 二进制对象`，`False → 文本对象` |
| **重载 `__getitem__`** | `int → 元素`，`slice → 子列表`，返回类型不同 |
| **不同参数组合有不同必填项** | 单签名写不出"传 A 则 B 可选"等约束 |
| **同一个函数接受多种"形态"** | 避免退化成 `Any`，保留每种形态的精确定义 |

**不需要**的场景：返回类型与输入无关、`Union` 已能准确表达时，直接注解即可，overload 反而啰嗦。

#### 1.7.3 经典例子

**例 1：输入类型决定输出类型**

```python
@overload
def head(xs: list[int]) -> int: ...
@overload
def head(xs: list[str]) -> str: ...
def head(xs):
    return xs[0]

a: int = head([1, 2])        # 检查器知道是 int
b: str = head(["a"])         # 检查器知道是 str
```

> 其实这种情况 TypeVar 也能写（`def head(xs: list[T]) -> T`）。所以它**不是必须**用 overload 的典型。

**例 2：`__getitem__` 的 int / slice 重载（很典型）**

```python
class Vec:
    @overload
    def __getitem__(self, index: int) -> float: ...
    @overload
    def __getitem__(self, index: slice) -> list[float]: ...
    def __getitem__(self, index):
        ...
```

单个签名无法表达"传 `int` 返回 `float`、传 `slice` 返回 `list[float]`"，这是 overload 的强需求场景。

**例 3：`Literal` 开关决定返回类型**

```python
from typing import Literal

@overload
def connect(binary: Literal[True]) -> "BinaryIO": ...
@overload
def connect(binary: Literal[False] = False) -> "TextIO": ...
def connect(binary=False):
    ...
```

调用方写 `connect(binary=True)`，检查器就能推出返回 `BinaryIO`。

**例 4：不同参数组合**

```python
@overload
def make(*, name: str) -> "User": ...
@overload
def make(*, uid: int) -> "User": ...
def make(*, name=None, uid=None):
    ...
```

#### 1.7.4 使用规则

1. **至少两个** `@overload` 声明，**最后必须跟一个真实实现**（不带 `@overload`）；
2. 各重载**签名要能被区分**（参数类型/数量/`Literal` 不同）；
3. 重载函数的函数体通常写 `...` 或 `pass`，**不会执行**；
4. 实现函数的签名**对检查器不可见**，对外呈现的是各 overload；
5. `@overload` 之间应当**相邻摆放**，中间不要插入其他定义；
6. 运行时的 `parse` 只有实现那一个；Python 3.11+ 可用 `typing.get_overloads(parse)` 取回重载列表。

#### 1.7.5 与 `functools.singledispatch` 的区别

| | `@overload` | `@singledispatch` |
|---|---|---|
| 作用层面 | **静态类型检查** | **运行时**按首参类型分派 |
| 是否改变行为 | ❌ 不改 | ✅ 会选不同实现 |
| 用途 | 让类型检查器/IDE 精确 | 让程序运行时走不同逻辑 |

需要**运行时**按类型执行不同代码 → 用 `singledispatch`；只需要**类型提示精确** → 用 `overload`（两者也可并存）。

#### 1.7.6 易错点

- **误以为运行时按类型自动选函数**：不会，只有最后的实现生效；
- **忘了写真实实现**：只写 `@overload` 而不写实现，调用时是 `None`/报错；
- **重载签名无法区分**：检查器会报错或忽略；
- **在实现里用 `@overload`**：实现**必须不带** `@overload`；
- **普通同名函数覆盖**：多个普通 `def` 同名，最后定义的生效，前面的 `@overload` 只是给检查器看的"声明"；
- **运行时开销**：多个 overload 定义会被覆盖，基本无影响，但别把它当运行时重载机制。

### 1.8 `Any` 与运行时类型判断 `isinstance`

```python
from typing import Any

@staticmethod
def _normalize(raw: Any) -> dict:
    if raw is None:
        return {}
    if isinstance(raw, dict):
        ...
        return raw           # ← raw 此时已确定是 dict
    if isinstance(raw, list):
        ...
        return result
    return {}
```

#### 1.8.1 `Any` 是什么

`Any`（来自 `typing`）表示"**任意类型，放弃静态类型检查**"：

- `raw: Any` 意思是"**这个参数可以是任何类型**"，类型检查器**不会**因为它被赋成 `int`/`list`/`dict` 而报错；
- `Any` 是"万能兼容"的：可以赋给任何类型，也可以接收任何类型，**双向不报错**；
- 它**不是运行时的类**：`isinstance(x, Any)` 会 `TypeError`，`Any()` 也不行；
- 本质是**类型系统里的"逃生舱"**：用于 JSON、外部输入、动态数据等**类型事先不确定**的场景。

```python
from typing import Any

def f(x: Any) -> Any: ...
f(1); f("a"); f([1]); f(None)     # 检查器都接受

x: Any = 123
y: str = x                        # ✅ 检查器不报错（Any 可赋给 str，但有风险）
```

**权衡**：`Any` 方便，但**会丢失类型安全**（等于关掉这一处的检查）。能用 `Union`、`Protocol`、`TypeVar`、`object` 表达时尽量别用 `Any`。

> `Any` 与 `object` 不同：`object` 也接受一切，但检查器仍只允许你用 `object` 的公共方法；`Any` 则**彻底放行**，随便调什么方法都行。

#### 1.8.2 `isinstance(xx, yy)` 是判断类型吗

**是的**：`isinstance(obj, cls)` 返回 `bool`，判断 `obj` **是不是 `cls`（或其子类）的实例**。

```python
isinstance(1, int)              # True
isinstance(True, int)           # True（bool 是 int 的子类）
isinstance(1, str)              # False
isinstance([], dict)            # False

# 第二个参数可以是"类型元组"，满足其一即可
isinstance(x, (int, float))     # x 是 int 或 float

# 支持继承：子类实例也算父类实例
class A: ...
class B(A): ...
isinstance(B(), A)              # True
```

与 `type()` 的区别：

| 写法 | 含义 |
|---|---|
| `type(x) is dict` | **精确类型**必须是 `dict`，子类不算 |
| `isinstance(x, dict)` | **是 dict 或其子类**就算 |

```python
class MyDict(dict): ...
type(MyDict()) is dict          # False
isinstance(MyDict(), dict)      # True
```

要点：

- `isinstance` 是**运行时**判断，与 `Any`（静态注解）不是一回事，**不能**写成 `isinstance(x, Any)`；
- 第二个参数必须是**类型**或**类型元组**，否则 `TypeError`；
- 对 `collections.abc` 等抽象基类也有效（如 `isinstance(x, Mapping)`）；
- 判断"类是否是另一个类的子类"用 `issubclass(B, A)`。

#### 1.8.3 为什么写 `-> dict`，却又 `return raw`

**注解 `-> dict` 是"契约/期望"，不是运行时的强制约束。** 它表示"**这个函数的所有返回路径都应该产出 dict**"，并不要求你只能写 `return result`。

看这个函数的返回路径：

| 分支 | 返回 | 运行时类型 |
|---|---|---|
| `raw is None` | `{}` | dict ✅ |
| `raw` 是 dict 且 `params` 是 list | `result`（`dict(raw)` 的副本）| dict ✅ |
| `raw` 是 dict 但无 `params` list | `raw` | dict ✅（**已由 `isinstance(raw, dict)` 保证**）|
| `raw` 是 list | `result` | dict ✅ |
| 其它 | `{}` | dict ✅ |

- `return raw` 所在的分支外面是 `if isinstance(raw, dict):`，所以**走到这里时 `raw` 一定是 dict**，返回它完全符合 `-> dict`；
- `result = dict(raw)` 是**浅拷贝**，避免直接修改调用方传进来的 dict；`return raw` 是"无需展开参数时原样返回"；
- 所以 `return result` 和 `return raw` **返回的都是 dict**，只是**是不是副本、是否需要展开**不同，二者不矛盾。

```python
# 概念上：类型检查器会做"类型收窄"(type narrowing)
if isinstance(raw, dict):
    # 这个分支内，raw 的类型被认为是 dict
    return raw          # → 返回类型 dict，合法
```

**易错点**：

- 把 `-> dict` 当成"运行时校验"——它**不会**阻止你 `return 123`，只是类型检查器会报警；
- 以为 `return raw` 返回的是"原始输入"，就一定不是 dict——在 `isinstance(raw, dict)` 分支里它就是 dict；
- `Any` 参数让内部需要 `isinstance` 做**运行时类型收窄**，这也是该函数要一路判断 `dict/list/None` 的原因。

#### 1.8.4 `dict(raw)` 与"浅拷贝"到底做了什么

**先澄清：`result = dict(raw)` 不是"把指针赋过去"那种引用赋值。**

```python
result = raw          # 这才是"引用/指针赋值"：result 和 raw 是同一个对象
result is raw         # True

result = dict(raw)    # 这是"新建一个 dict，把键值复制进来"
result is raw         # False —— 两个不同的对象
result == raw         # True  —— 内容相等
```

用 C++ 类比：

- `result = raw` ≈ **两个指针指向同一个对象**（`result` 和 `raw` 是同一块内存）；
- `dict(raw)` ≈ **新建一个 `std::map`，逐个插入相同的键值对**（新对象，但值如果是对象，仍指向同一份）。

#### `dict(raw)` 这个写法是什么

`dict(...)` 是**字典构造函数**，常见几种用法：

```python
dict()                        # 空字典 {}
dict(a=1, b=2)                # 关键字构造 {'a': 1, 'b': 2}
dict([("a", 1), ("b", 2)])    # 由"键值对序列"构造
dict({"a": 1, "b": 2})        # 由另一个映射/字典复制（本项目用的这种）
dict({"a": 1}, b=2)           # 复制 + 追加/覆盖：{'a': 1, 'b': 2}
```

- 传入**映射（mapping，如 dict）**时：`dict(raw)` 会遍历它的键值对，**生成一个新 dict**；
- 传入**键值对的可迭代对象**时：按 `(key, value)` 组装；
- 这里 `raw` 已经确定是 dict，所以 `dict(raw)` = **复制出一个普通 dict**。

#### "浅拷贝"具体浅在哪

**只复制"第一层"的键值对；值如果是可变对象，仍共享同一份。**

```python
raw = {"a": 1, "b": [1, 2, 3]}
result = dict(raw)

result["a"] = 100          # 改第一层的值 → result 变，raw 不变
print(raw["a"])            # 1

result["b"].append(4)      # 改"值"指向的列表（第二层）→ 两者共享
print(raw["b"])            # [1, 2, 3, 4]  ← raw 也被改了！
```

图示：

```
raw      ──► { "a": 1,  "b": ─┐ }
                              │
result   ──► { "a": 1,  "b": ─┘ }   ← "b" 指向同一个 list
```

- 第一层（字典本身、键）**独立**：增删改 key 互不影响；
- 第二层及更深（值里的 list/dict/对象）**共享**：改其中一个，另一个也看得到。

#### 想要"深拷贝"怎么办

```python
import copy

shallow = dict(raw)        # 浅拷贝
shallow = raw.copy()       # 同样浅拷贝
shallow = {**raw}          # 同样浅拷贝（解包构造）

deep = copy.deepcopy(raw)  # 深拷贝：嵌套对象也复制一份，互不影响
```

#### 这个函数为什么用浅拷贝

```python
result = dict(raw)         # 复制一份，避免直接改调用方的 raw
for item in params:
    result[item["parameter_name"]] = item.get("parameter_value")
return result              # 在副本上加"展开后的参数"，原 raw 不受影响
```

- 目的：**在副本上新增/覆盖键**，而不污染调用方传进来的原字典；
- 用浅拷贝足够，因为这里只改"第一层"的键值；**没必要**深拷贝（更贵、还会切断原本希望共享的嵌套对象）。

#### 易错点

- 把 `dict(raw)` 当成"引用赋值"——**它是新对象**，`is` 为 `False`；
- 以为浅拷贝就"完全独立"——**嵌套的可变值仍共享**，改嵌套内容会互相影响；
- `dict(raw)` 要求 `raw` 是映射或键值对序列，传普通列表 `[1,2,3]` 会 `ValueError/TypeError`；
- `raw.copy()`、`{**raw}`、`dict(raw)` 都是**浅拷贝**，只有 `copy.deepcopy` 才是深拷贝；
- 对 dict 子类调用 `dict(raw)` 会得到**普通 dict**，丢失子类类型（需要保留用 `copy.copy`）。

### 1.9 函数"返回一个 class"到底返回什么

```python
def load_all(self, payload: dict) -> OpResult:
    ret = self.load_hardware(payload)
    if not ret.result:
        return ret
    ret = self.load_software(payload)
    if not ret.result:
        return ret
    return self.load_register_config(self.metric)
```

**关键：`-> OpResult` 表示"返回一个 `OpResult` 的实例（对象）"，不是返回 `OpResult` 这个类本身。**

#### 1.9.1 两种完全不同的"返回类"

```python
class OpResult:
    def __init__(self, result): self.result = result

# A. 返回"实例"（绝大多数情况）
def make() -> OpResult:
    return OpResult(result=True)      # ← 调用构造，得到对象

# B. 返回"类对象"本身（少见，工厂/注册用）
def get_class() -> type[OpResult]:
    return OpResult                   # ← 不加括号，返回类
```

| 写法 | 返回什么 | 用起来 |
|---|---|---|
| `return OpResult(...)` | **实例对象** | `obj.result` ✅ |
| `return OpResult` | **类对象** | `obj.result` ❌（类上没有实例属性）|

```python
r = make()
isinstance(r, OpResult)      # True
r is OpResult                # False（实例 ≠ 类）

cls = get_class()
isinstance(cls, type)        # True
cls is OpResult              # True
```

**本函数属于 A 类**：`load_hardware/load_software/load_register_config` 返回的都是 `OpResult` 的实例，`ret` 拿到的就是对象，所以能 `ret.result`；`return ret` 返回的也是那个**实例对象**。

#### 1.9.2 返回实例时，"返回"的到底是什么

1. **一个对象引用**：`return ret` 把 `ret` 指向的对象交给调用方；Python **不复制**对象，调用方和 `ret` 指向**同一个对象**；
2. 该对象由 `OpResult(...)` 构造产生，带有 `result / value / info` 等属性；
3. 返回类型注解 `-> OpResult` 只是"声明它会返回这种类型"，**不负责创建对象**（对象是方法内部创建/返回的）。

```python
def load_all(...) -> OpResult:
    ret = self.load_hardware(payload)   # ret: OpResult 实例
    if not ret.result:                  # 访问实例属性
        return ret                      # 原样返回该实例
    ...
    return self.load_register_config(self.metric)   # 也是返回实例
```

调用方拿到后同样能：

```python
res = driver.load_all(payload)
if not res.result:
    print(res.info.cn)
```

#### 1.9.3 关于 `OpResult` 是泛型

`OpResult` 是 `Generic[T]`（见 1.5）：

- `-> OpResult` 是**省略类型参数**的写法，等价 `OpResult[Any]`，即 `value` 类型不做精确要求；
- 想更精确可写 `-> OpResult[dict]`、`-> OpResult[list]` 等；
- 无论写不写 `[T]`，运行时返回的都是 `OpResult` 实例。

#### 1.9.4 易错点

- **把 `-> OpResult` 理解为"返回类"**：公告的意思是"返回 `OpResult` 类型的对象（实例）"；
- **`return OpResult`（漏括号）**：返回类对象，调用方 `res.result` 会 `AttributeError`；
- **以为返回时会复制对象**：返回的是引用，同一对象被多方持有，改一处会影响其他持有者；
- **注解不等于构造**：`-> OpResult` 不会自动创建实例，必须函数体里真的 `return` 实例；
- 若确实要"返回类"，类型注解应写成 `-> type[OpResult]`，语义才准确。

### 1.10 `boards: List[BoardConfig] = []` 怎么理解

```python
from typing import List

boards: List[BoardConfig] = []
```

#### 1.10.1 这行在说什么

- `boards`：**变量/字段名**；
- `: List[BoardConfig]`：**类型注解**——"这是一个列表，元素类型是 `BoardConfig`"；
- `= []`：**默认值**，一个空列表。

合起来：**声明了一个 `boards`，期望它装"若干个 `BoardConfig` 对象"，默认是空列表。**

#### 1.10.2 `List[BoardConfig]` 的含义

- `List` 是 `typing` 里的**列表类型**（等价于内置 `list`）；
- `[BoardConfig]` 是**元素类型参数**：列表里每个元素应是一个 **`BoardConfig` 的实例**；
- 它是**泛型容器类型**："外层是 list，内层元素是 BoardConfig"。

```python
boards: List[BoardConfig] = [
    BoardConfig(...),      # 元素是 BoardConfig 实例
    BoardConfig(...),
]
boards.append(BoardConfig(...))   # 继续加实例
```

注意：

- **元素是"实例"，不是类本身**。若真想装类对象，注解应写 `list[type[BoardConfig]]`；
- 和 `list[int]`、`dict[str, int]` 一样，只是"容器 + 元素类型"的描述；
- **运行时只是 `list`，不校验元素类型**：`boards.append("字符串")` 也能跑，类型检查器才会报错。

#### 1.10.3 `List` vs `list`

| 写法 | 说明 |
|---|---|
| `typing.List[BoardConfig]` | 老写法（3.5+ 需要），从 `typing` 导入 |
| `list[BoardConfig]` | 新写法（**3.9+** 内置泛型），更推荐 |

```python
from typing import List
boards: List[BoardConfig] = []      # 旧
boards: list[BoardConfig] = []      # 新（3.9+）
```

运行时要判断类型，用真实的类：`isinstance(boards, list)`，不要用 `List[...]`。

#### 1.10.4 它是"数组"吗

Python 没有 C 那种固定长度数组，`list` 是**动态列表**，可随意 `append/insert/remove`，会自动扩容。需要真正的数值数组时才用 `array` 模块或 `numpy.ndarray`；一般业务里说的"数组"就是 `list`。

#### 1.10.5 重要陷阱：`= []` 是可变的默认值

如果这行在 **dataclass** 或**类属性**里，`= []` 会让**多个实例共享同一个列表**：

```python
@dataclass
class Config:
    boards: List[BoardConfig] = []      # ❌ 所有 Config 实例共用同一个 list

a, b = Config(), Config()
a.boards.append(x)
print(b.boards)                         # 也有 x！
```

正确写法（dataclass）：

```python
from dataclasses import dataclass, field

@dataclass
class Config:
    boards: List[BoardConfig] = field(default_factory=list)   # ✅ 每个实例独立
```

详见 14.4.1。普通类同理，建议在 `__init__` 里 `self.boards = []`。

#### 1.10.6 常见嵌套写法

```python
List[List[int]]                     # 二维列表
Dict[str, List[BoardConfig]]        # 字符串 → BoardConfig 列表
Optional[List[BoardConfig]]         # 列表或 None
list[BoardConfig] | None            # 同上（3.10+）
```

#### 1.10.7 易错点

- **以为注解会创建/校验列表**：它只描述类型，`= []` 才是真正创建空列表；
- **以为 `List` 能 `isinstance`**：运行时用 `list`；
- **`= []` 共享可变默认值**：dataclass/类属性用 `field(default_factory=list)` 或 `__init__` 里新建；
- **元素类型不强制**：列表里混入别的类型运行时也不报错；
- 元素是**实例**不是类，别把 `BoardConfig` 类对象塞进去还当实例用。

#### 1.6.7 例：`Optional[StubProfile]` 是什么类型

```python
stub_profile: Optional[StubProfile] = None
```

**它就是"`StubProfile 实例` 或 `None`"二选一的类型表达式**：

```python
Optional[StubProfile] == Union[StubProfile, None] == StubProfile | None
```

- 类型含义：这个位置的值，**要么是一个 `StubProfile` 对象，要么是 `None`**；
- 它是 `typing` 的**联合别名对象**，**不是类**：

```python
import typing
typing.get_origin(Optional[StubProfile])   # typing.Union
typing.get_args(Optional[StubProfile])     # (StubProfile, NoneType)

isinstance(x, Optional[StubProfile])   # ❌ TypeError
Optional[StubProfile]()                # ❌ TypeError
```

运行时判断只能这样写：

```python
if x is None: ...
if isinstance(x, StubProfile): ...
isinstance(x, (StubProfile, type(None)))   # 等价于"StubProfile 实例或 None"
```

- 它**不表示"可选参数可省略"**，只表示"允许是 None"；
- 是否有默认值由 `= None` 决定，`Optional` 本身不管；
- 运行时**不校验**：`stub_profile = "字符串"` 也能赋，类型检查器才会报错；
- 所以 `Optional[StubProfile] = None` 是"**字段类型允许 StubProfile 或 None，初始默认 None**"。

---
