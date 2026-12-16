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

