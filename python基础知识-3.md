## 8. pytest 测试入门

### 8.1 是什么

pytest 是 Python 主流测试框架，核心是**"约定优于配置"**——按命名规范写，自动收集并运行。

### 8.2 自动发现规则

| 层级 | 约定 | 例 |
|---|---|---|
| 文件 | `test_*.py` 或 `*_test.py` | `modbus_rtu_test.py` |
| 类 | `Test` 开头 | `class TestModbusRtu` |
| 方法 | `test_` 开头 | `test_crc16_known_vector` |

### 8.3 怎么运行

```bash
cd <项目根>

pytest test/serial_server/modbus_rtu_test.py -v        # 单个文件
pytest test/serial_server -v                           # 整个目录
pytest test/serial_server/modbus_rtu_test.py::TestModbusRtu::test_crc16_known_vector -v  # 单个用例
pytest test -k "crc16 or parse" -v                     # 按关键字过滤
```

| 参数 | 作用 |
|---|---|
| `-v` | 显示每个用例名与结果 |
| `-x` | 第一个失败就停 |
| `-k "表达式"` | 按名字筛选用例 |
| `--html=报告.html --self-contained-html` | 生成 HTML 报告 |
| `-s` | 显示 print 输出 |

> 测试文件**不需要** `if __name__ == "__main__"`；直接 `python xxx_test.py` **不会**执行测试。

### 8.4 执行流程

```
pytest 启动
  ├─ 收集：扫 test_*.py/*_test.py，找 Test* / test_* 方法
  ├─ 导入：import 测试文件（顶部 import 会真正导入被测模块）
  ├─ 运行：实例化 Test* 类，逐个调用 test_* 方法
  ├─ 判定：assert 通过→PASSED；断言失败/抛异常→FAILED
  └─ 汇总报告
```

### 8.5 断言与异常

```python
# 正常路径：assert 实际 == 期望
def test_crc16(self):
    assert modbus_rtu.crc16(bytes([0x01, 0x03, 0x00, 0x00, 0x00, 0x02])) == b"\xC4\x0B"

# 异常路径：pytest.raises 期望抛异常
def test_bad_crc(self):
    with pytest.raises(ValueError):
        modbus_rtu.parse_response(bad_frame, 0x03)

# 还能拿到异常对象检查字段
with pytest.raises(modbus_rtu.ModbusError) as ctx:
    modbus_rtu.parse_response(frame, 0x03)
assert ctx.value.exception_code == 0x02
```

### 8.6 fixture 与 `conftest.py`（依赖注入）

`conftest.py` 放在目录里，**该目录及子目录的用例自动可用其中的 fixture**，无需 import：

```python
# conftest.py
@pytest.fixture
def ut6804(fake_slave, monkeypatch):
    monkeypatch.setattr(ut6804_module, "TcpClient", lambda *a, **k: _FakeTcpClient(fake_slave))
    driver = ut6804_module.Ut6804(ip="127.0.0.1", port=10010, slave=0x01)
    driver.connect()
    yield driver
    driver.disconnect()
```

```python
# 测试方法参数名 = fixture 名，pytest 自动注入(不是随便写的)
def test_write(self, ut6804, fake_slave):
    assert ut6804.write_holding_register(0x0008, 0x0001).result is True
    assert fake_slave.get_reg(0x0008) == 0x0001
```

- fixture 可 **依赖其他 fixture**（如 `ut6804` 依赖 `fake_slave`），也可 `yield` 做"用完清理"；
- `monkeypatch` 是内置 fixture，用来**临时替换**对象属性/方法（测试后自动还原）；
- 这样能在**不接真实硬件**的情况下测试驱动逻辑。

### 8.7 统一入口（"测试的入口"是多层的）

| 层级 | 文件/命令 | 作用 |
|---|---|---|
| 执行入口 | `pytest` 命令 / 项目脚本 `run_self_test.bat` | 启动测试 |
| 配置入口 | `pytest.ini` / `pyproject.toml` 的 `[tool.pytest.ini_options]` | 统一扫描范围/默认参数 |
| 夹具入口 | `conftest.py`（目录级） | 统一提供 fixture/钩子 |
| 框架入口 | 如 `test/core/test_base.py` | 用例统一基座 |

统一配置示例（写在 `pyproject.toml`）：

```toml
[tool.pytest.ini_options]
testpaths = ["test"]
addopts = "-v --html=test_report.html --self-contained-html"
python_files = ["test_*.py", "*_test.py"]
```

之后直接 `pytest`（不带路径）= 跑全部。

### 8.8 易错点

- 无 `main()` 入口——**pytest 本身就是入口**；
- 断言必须用 `assert`（不要靠 `print` 判断）；
- 类名 `Test*`、方法名 `test_*` 必须领对，否则收集不到；
- 需在装好依赖的环境里跑，否则 `import 被测模块` 会失败。

---

## 9. 附：项目驱动中的 `Result` 返回约定

（工程实践，顺带记录）

驱动对外方法统一返回 `Result`，使用三步走：

```python
res = driver.read_holding_registers(0x0680, 1)
if not res.result:            # 1) 判断成败
    print(res.info.cn)        #    中文错误信息
print(res.value)              # 2) 取数据
```

- `res.result`：操作是否成功（bool）
- `res.value`：返回值（数据）
- `res.info.cn` / `res.info.en`：中文 / 英文信息

---

## 10. 装饰器（Decorator）

### 10.1 一句话原理

装饰器是**"接收一个函数（或类），返回一个新函数（或类）"的可调用对象**。
`@deco` 只是语法糖，等价于 `func = deco(func)`——**在被装饰对象定义的那一刻**就完成了替换。

```python
@deco
def f(): ...

# 完全等价于
def f(): ...
f = deco(f)
```

所以 `f` 这个名字最终指向的**不是原函数**，而是 `deco` 的返回值。

### 10.2 前置知识：函数是"一等公民"

Python 里函数是对象，可以赋值、当参数、当返回值，这是装饰器成立的基础：

```python
def hello():
    print("hi")

g = hello          # 函数可以赋给变量
g()                # 调用它

def call(fn):      # 函数可以当参数
    fn()

def outer():       # 函数可以当返回值
    def inner():
        print("inner")
    return inner

call(hello)
h = outer()
h()
```

配合**闭包**（内部函数记住外层变量），就能在"不修改原函数代码"的前提下增加行为：

```python
def wrap(fn):
    def inner(*args, **kwargs):
        print("before")
        result = fn(*args, **kwargs)   # 闭包捕获 fn
        print("after")
        return result
    return inner
```

### 10.3 最简单的装饰器

```python
import functools

def log(func):
    @functools.wraps(func)             # 保留原函数的名字/文档等元信息
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log
def add(a, b):
    """两数相加"""
    return a + b

add(1, 2)          # 输出：调用 add   → 返回 3
print(add.__name__)  # 'add'（若无 wraps 会变成 'wrapper'）
```

- `*args, **kwargs`：让 wrapper 能接住**任意参数**，通用于任何原函数；
- 必须 `return func(...)`，否则原函数返回值会丢失；
- 必须 `return wrapper`，否则 `@log` 后 `add` 变成 `None`；
- `functools.wraps` 是**最佳实践**：否则 `add.__name__`、`__doc__`、签名都会变成 wrapper 的。

### 10.4 带参数的装饰器（三层）

"装饰器本身要参数"时，需要**再包一层**——外层收参数，中层收函数，内层收调用参数：

```python
import functools

def retry(times=3, delay=0.5):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last = None
            for i in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last = e
            raise last
        return wrapper
    return decorator

@retry(times=5)          # 先调用 retry(times=5) 得到真正的装饰器
def fetch():
    ...
```

记忆口诀：

```
@retry(times=5)  →  fetch = retry(times=5)(fetch)
                     └─ 外层先执行，产出 decorator，再用它装饰 fetch
```

**易错点**：带参装饰器写成 `@retry`（不加括号）会把 `fetch` 当成 `times` 传进去，导致行为错乱。是否加括号取决于装饰器工厂返回的是不是真正的装饰器。

### 10.5 多个装饰器的顺序

**靠近函数的先执行（装饰），但运行时外层先进入。**

```python
@a
@b
def f(): ...

# 等价于 f = a(b(f))
```

- 装饰阶段：先 `b(f)`，再 `a(b(f))`；
- 调用阶段：先进入 `a` 的 wrapper，再进入 `b` 的 wrapper，最后才是原函数；返回时逆序。

### 10.6 类装饰器 / 装饰类

**装饰器也可以是类**（实现 `__call__`），适合需要保存状态的场景：

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.func(*args, **kwargs)

@CountCalls
def run():
    ...

run(); run()
print(run.count)     # 2
```

**装饰类**（`@deco` 放在 `class` 上）同理——装饰器接收类、返回类（或包装后的类），常用于注册、改写、单例等。

### 10.7 常见用途

| 用途 | 说明 |
|---|---|
| 日志/审计 | 记录调用、参数、耗时 |
| 计时/性能 | `time.perf_counter()` 包住调用 |
| 缓存 | `functools.lru_cache` / `cache` |
| 权限/鉴权 | 调用前检查身份，不满足直接抛异常 |
| 重试 | 失败自动重试若干次（见 10.4）|
| 注册 | 把函数登记到某个表里（如路由、命令表）|
| 参数校验 | 调用前校验输入 |
| pytest fixture | `@pytest.fixture` 本质也是装饰器 |

内置例子：

```python
from functools import lru_cache

@lru_cache(maxsize=None)     # 相同参数只算一次，结果缓存
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

### 10.8 易错点汇总

- **`@deco` 已"绑定"在定义时**：改 `deco` 或原函数的行为要重新定义，不是每次调用都重新装饰；
- **忘 `return wrapper`**：被装饰函数变成 `None`；
- **wrapper 里忘 `return func(...)`**：丢返回值；
- **忘 `functools.wraps`**：函数名/文档/签名丢失，影响调试与依赖签名的框架（如 pytest、FastAPI）；
- **带参与不带参混淆**：`@deco` vs `@deco(args)` 语义不同，看装饰器是否返回函数；
- **wrapper 参数写死**：用 `*args, **kwargs` 才能通用；
- **元信息与签名**：即使有 `wraps`，`inspect.signature` 一般能跟随，但某些需要真实签名的场景要额外处理。

### 10.9 常见 `@xxx` 装饰器分类总览

> 前提：**所有装饰器本质都是 `f = deco(f)`**（10.1），但按"**作用对象 + 用途**"可以分成几大类。判断某个 `@xxx` 属于哪类，先看它**装饰的是函数还是类**，再看它**是"声明身份""生成方法""包装调用"还是"注册到框架"**。

#### 10.9.1 第一类：声明"成员的身份/绑定方式"（内置，作用在方法上）

| 装饰器 | 作用 | 带括号 |
|---|---|---|
| `@staticmethod` | 静态方法：不接收 `self/cls`，逻辑独立 | 否 |
| `@classmethod` | 类方法：首参 `cls`，可访问/创建类 | 否 |
| `@property` | 方法当属性用（getter），访问**不加括号** | 否 |
| `@x.setter` | 给 `property` 加 setter | 否 |
| `@x.deleter` | 给 `property` 加 deleter | 否 |
| `@functools.cached_property` | 首次计算后缓存为实例属性（只算一次）| 否 |

```python
class A:
    @staticmethod
    def f(): ...            # A.f()，无需实例

    @classmethod
    def create(cls): ...    # 常用作"替代构造函数"

    @property
    def v(self): return self._v
```

#### 10.9.1.1 关于 `@staticmethod` 的调用

**是的**——`@staticmethod` 修饰的方法，**不需要实例化，直接用类名就能调用**：

```python
class Math:
    @staticmethod
    def add(a, b):
        return a + b

    @classmethod
    def name(cls):
        return cls.__name__

    def inst(self):
        return "instance method"

Math.add(1, 2)      # ✅ 不用实例
Math().add(1, 2)    # ✅ 有实例也行（效果一样）
Math.name()         # ✅ classmethod 同样无需实例
```

为什么能直接调：**`staticmethod` 不接收隐式的 `self/cls`**，它本质上就是"放在类命名空间里的普通函数"，所以不依赖实例、也不依赖类状态。

三种方法对比：

| 类型 | 定义 | 能否不实例化调用 | 隐式首参 |
|---|---|---|---|
| 实例方法 | `def f(self)` | 直接 `Class.f()` ❌（缺 `self`）| `self` |
| 类方法 `@classmethod` | `def f(cls)` | ✅ `Class.f()` | `cls`（类本身）|
| 静态方法 `@staticmethod` | `def f()` | ✅ `Class.f()` | 无 |

```python
Math.inst          # 只是个函数对象，能取到
Math.inst()        # ❌ TypeError: missing 1 required positional argument: 'self'
Math().inst()      # ✅ 实例化后才能正常调
```

要点与易错点：

- **"不用实例化"不等于"与类无关"**：staticmethod 仍通过 `Class.method()` 访问，只是它**拿不到 `self/cls`**，因此不能直接读写实例/类属性，要用就显式写类名；
- **`@classmethod` 也能不实例化调用**，区别是它**会收到 `cls`**，适合"替代构造函数"、访问类属性、支持继承多态；
- **继承可用**：子类同样能调父类静态方法 `Child.add()`；
- **常用场景**：与类相关但**不需要实例状态**的工具函数（校验、转换、纯计算），避免为了一个函数硬造实例。

#### 10.9.1.2 `@staticmethod` 的应用场景与"为什么要有它"

先说实话：**从纯功能角度，它并非"非有不可"**——完全可以用模块级普通函数代替。它存在的价值主要是**组织方式与面向对象语义**，而不是"别的写法做不到"。真正不可替代的点集中在下面几条。

**1）把"与类相关但不依赖状态"的工具函数归到类名下（命名空间/可发现性）**

```python
class User:
    @staticmethod
    def is_valid_email(s: str) -> bool:
        return "@" in s and "." in s.split("@")[-1]

User.is_valid_email("a@b.com")   # 语义清晰：这是 User 相关的能力
```

比散落的全局函数 `is_valid_email()` 更容易被发现、避免全局命名污染，也表明"归属"关系。

**2）允许子类"覆盖"这个工具函数（这是模块级函数做不到的）**

```python
class Base:
    @staticmethod
    def parse(s):
        return s.split(",")

class CsvWithHeader(Base):
    @staticmethod
    def parse(s):
        return s.split(",")[1:]      # 子类改行为

def load(cls, s):
    return cls.parse(s)              # 多态：按传入的类选择实现

load(CsvWithHeader, "h,a,b")         # ['a', 'b']
```

静态方法参与**继承/方法解析**，可被子类重写；模块级函数没有这种多态能力。这是它"必须存在"的核心原因之一。

**3）作为接口契约的一部分（配合抽象基类/协议）**

```python
from abc import ABC, abstractmethod

class Codec(ABC):
    @staticmethod
    @abstractmethod
    def encode(data: bytes) -> bytes: ...

class Base64(Codec):
    @staticmethod
    def encode(data): return base64.b64encode(data)
```

基类规定"实现方必须提供这个静态能力"，子类各自落地。

**4）明确表达"我不需要 self/cls"的意图，防止误用状态**

用 `@classmethod` 也能不实例化调用，但它总带着 `cls`；用 `@staticmethod` 是**主动声明"此函数与实例/类状态无关"**，读代码的人一眼知道它不碰 `self`，也不会误访问类属性。

**5）把函数当作"无绑定的可调用对象"使用**

静态方法访问时是**普通函数**（不会像实例方法那样被绑定），可以直接当回调传递：

```python
class Handlers:
    @staticmethod
    def on_click(event):
        ...

button.connect(Handlers.on_click)     # 不会多传 self
```

**6）纯计算/转换工具，避免为它强行造实例**

```python
class Temperature:
    @staticmethod
    def c_to_f(c): return c * 9 / 5 + 32

Temperature.c_to_f(100)      # 无需 Temperature() 实例
```

**标准库里的真实例子**

| 例子 | 类型 | 说明 |
|---|---|---|
| `str.maketrans(...)` | staticmethod | 构造翻译表，与实例无关 |
| `datetime.datetime.now()` | classmethod | 需要 `cls`，走类 |
| `int.from_bytes(...)` | classmethod | 替代构造函数 |
| `os.path.join(...)`（模块函数）| 普通函数 | 放模块里，不挂类 |

**什么时候不该用**

- 只是恰好放在类里的**纯工具函数**，且无继承/多态需求 → 直接写模块级函数更简单；
- 需要访问类属性或用 `cls` 构造实例 → 用 `@classmethod`；
- 需要读写实例状态 → 用普通实例方法。

> 结论：`@staticmethod` **不是语法必需，而是设计工具**——它的独特价值在于：**归属清晰 + 可被继承重写 + 显式声明无状态 + 可作为无绑定回调**。这几点是模块级函数无法同时提供的。

#### 10.9.1.3 `self` 和 `cls` 到底是什么

先纠正一个说法：**`self` 只是"实例对象"，不是类**。`cls` 才是"类本身"。

| 参数 | 指向什么 | 出现在哪 | 谁自动传入 |
|---|---|---|---|
| `self` | **实例对象**（`a = A()` 里的 `a`）| 普通实例方法 | 通过实例调用时，Python 自动把实例传入 |
| `cls` | **类对象本身**（`A` 这个类）| `@classmethod` 方法 | 通过类或实例调用时，自动把类传入 |
| 无 | 静态方法 | `@staticmethod` | 不传 |

```python
class A:
    def m(self):
        print("self =", self, "类型:", type(self))

    @classmethod
    def c(cls):
        print("cls  =", cls, "类型:", type(cls))

    @staticmethod
    def s():
        print("无隐式参数")

a = A()
a.m()        # self 是 a（A 的实例）
A.m(a)       # 与上面等价，手动把实例当 self 传
A.c()        # cls 是 A（类对象）
a.c()        # 通过实例调用，cls 依然是 A，不是 a！
A.s()        # 什么都不传
```

**关键区别**

- `self` 是**实例**：`self.name = x` 改的是某个具体对象的数据；
- `cls` 是**类**：`cls.count += 1` 改的是类级属性；`cls(...)` 是**创建实例**（相当于调用构造函数）；
- 通过**实例**调用 classmethod，传进去的仍是**类**，不是实例。

**`cls` 最典型的用途：替代构造函数（工厂方法）+ 继承多态**

```python
class Person:
    def __init__(self, name):
        self.name = name

    @classmethod
    def from_string(cls, s):
        return cls(s.strip())        # cls 是"当前这个类"，会随子类变化

class Student(Person):
    pass

Person.from_string(" Tom ")          # cls = Person，返回 Person 实例
Student.from_string(" Ann ")         # cls = Student，返回 Student 实例 ✅
```

正因 `cls` 会随**调用它的类**变化，classmethod 才能写出"对子类也正确"的工厂方法，这是 `@staticmethod` 做不到的。

**易错点**

- `self` / `cls` **不是关键字**，只是约定俗成的名字（可以叫别的，但**千万别**）；
- 它们必须是**第一个位置参数**，Python 靠位置自动传入，不靠名字；
- 普通方法写成 `@classmethod` 却仍用 `self`，`self` 实际会收到类而非实例，容易出错；
- 静态方法**既没有 `self` 也没有 `cls`**，要访问类只能显式写类名。

#### 10.9.2 第二类：声明"抽象/契约/类型"

| 装饰器 | 作用 | 带括号 |
|---|---|---|
| `@abc.abstractmethod` | 抽象方法：子类**必须实现**，否则不能实例化 | 否 |
| `@abc.abstractclassmethod` | 抽象类方法（旧，少用）| 否 |
| `@abc.abstractstaticmethod` | 抽象静态方法（旧，少用）| 否 |
| `@typing.overload` | 声明同名函数的多组签名（**仅类型检查**，运行时只保留最后一个）| 否 |
| `@typing.final` | 方法不可被子类覆盖 / 类不可被继承 | 否 |
| `@typing.no_type_check` | 让类型检查器跳过该函数/类 | 否 |
| `@typing.runtime_checkable` | 让 `Protocol` 类可被 `isinstance` 运行时检查 | 否 |
| `@typing.deprecated` (3.13+) | 标记已弃用 | 否/可带参 |

```python
from abc import ABC, abstractmethod

class Base(ABC):
    @abstractmethod
    def read(self): ...     # 子类必须实现
```

#### 10.9.3 第三类：自动生成 / 补全类的方法（**类装饰器**）

| 装饰器 | 作用 | 带括号 |
|---|---|---|
| `@dataclasses.dataclass` | 按注解生成 `__init__/__repr__/__eq__` | 否（可配选项）|
| `@dataclass(frozen=True, order=True, slots=True)` | 不可变 / 可排序 / 省内存 | 是 |
| `@functools.total_ordering` | 只定义 `__eq__` + 一个比较方法，自动补全其余比较方法 | 否 |
| `@enum.unique` | 枚举值必须唯一（重复报错）| 否 |
| `@enum.verify` | 额外校验枚举约束 | 是 |
| `@typing.final` | 类不可被继承 | 否 |

```python
from dataclasses import dataclass

@dataclass
class Info:
    cn: str = ""
    en: str = ""
```

> 这类装饰器**接收类、返回（可能被改造过的）类**，不是包装函数。

#### 10.9.4 第四类：包装调用行为（函数装饰器，`f = deco(f)`）

| 装饰器 | 作用 | 带括号 |
|---|---|---|
| `@functools.wraps` | 保留被装饰函数的 `__name__/__doc__/签名`（写在 wrapper 内）| 否 |
| `@functools.lru_cache` / `@functools.cache` | 缓存函数结果（相同参数只算一次）| 可带参 |
| `@functools.singledispatch` | 按**第一个参数类型**分派到不同实现 | 否 |
| `@contextlib.contextmanager` | 把生成器函数变成 `with` 上下文管理器 | 否 |
| `@contextlib.asynccontextmanager` | 异步版上下文管理器 | 否 |
| `@retry`（tenacity 等）| 失败自动重试 | 是 |
| `@torch.no_grad()` | 禁用梯度计算 | 是 |
| `@warnings.deprecated` / `@typing.deprecated` | 标记弃用，调用时告警 | 可带参 |

```python
import functools

@functools.lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)

@contextlib.contextmanager
def timer():
    t = time.perf_counter()
    yield
    print(time.perf_counter() - t)
```

#### 10.9.5 第五类：框架 / 库的"注册"类（Web、测试、CLI）

**Flask / Flask-RESTX**

| 装饰器 | 作用 |
|---|---|
| `@app.route(...)` / `@app.get/post/...` | 注册 URL 路由 |
| `@app.before_request` / `@app.after_request` | 请求前/后钩子 |
| `@app.teardown_request` / `@app.teardown_appcontext` | 清理钩子 |
| `@app.errorhandler(code/Exc)` | 注册错误处理 |
| `@app.context_processor` | 注入模板上下文 |
| `@setupmethod`（框架内部）| 限制 setup 方法只能在首请求前调用 |
| `@ns.route(...)` | RESTX 命名空间路由 |
| `@ns.expect(model)` | 声明请求模型 |
| `@ns.marshal_with(model)` | 按模型序列化响应 |

**FastAPI**

| 装饰器 | 作用 |
|---|---|
| `@app.get/post/put/delete(...)` | 路由 |
| `@app.middleware("http")` | 中间件 |
| `@router.get(...)` | 子路由 |

**Django**

| 装饰器 | 作用 |
|---|---|
| `@login_required` | 登录校验 |
| `@require_http_methods([...])` | 限制 HTTP 方法 |
| `@csrf_exempt` | 免除 CSRF 校验 |
| `@permission_required` | 权限校验 |

**pytest**

| 装饰器 | 作用 |
|---|---|
| `@pytest.fixture` | 定义夹具（依赖注入）|
| `@pytest.mark.parametrize(...)` | 参数化用例 |
| `@pytest.mark.skip` / `skipif` / `xfail` | 跳过 / 条件跳过 / 预期失败 |
| `@pytest.mark.usefixtures(...)` | 间接使用夹具 |

**unittest / mock**

| 装饰器 | 作用 |
|---|---|
| `@unittest.skip` / `@unittest.skipIf(...)` | 跳过用例 |
| `@unittest.expectedFailure` | 预期失败 |
| `@unittest.mock.patch(...)` | 临时替换对象（测试后还原）|

**click / typer**

| 装饰器 | 作用 |
|---|---|
| `@click.command()` | 声明命令 |
| `@click.option(...)` / `@click.argument(...)` | 声明参数 |

#### 10.9.6 快速判断口诀

1. **只声明"这个成员是谁"**（无包装逻辑）→ `staticmethod / classmethod / property / abstractmethod / overload / final`；
2. **自动生成或补全方法**（装饰在 `class` 上）→ `dataclass / total_ordering / unique`；
3. **在调用前后加逻辑**（装饰函数）→ `wraps / lru_cache / contextmanager / singledispatch / retry`；
4. **把函数登记进某个框架**→ `route / before_request / fixture / command / patch`；
5. **自己写的** → 归入上面任一类的写法，核心都是"接收函数、返回新函数"。

#### 10.9.7 叠加顺序与"是不是装饰器"

- 多个装饰器叠加：`@a @b` = `a(b(f))`，**靠近函数的先装饰，调用时外层先进入**（10.5）；
- **带括号 vs 不带**：`@deco` 与 `@deco(...)` 语义不同，取决于该装饰器**是直接接收函数，还是先接收参数再返回装饰器**；
- **别把普通函数误当装饰器**：如 `dataclasses.field(...)`、`fastapi.Depends(...)` 是**普通函数/标记**，不是装饰器；只有以 `@` 用在函数/类上方、且返回可调用对象的才是装饰器。

---
