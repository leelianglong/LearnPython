
## 2. 条件表达式（三元表达式）

### 2.1 语法

```python
scale = 1 if width_bit == 1 else 2
```

格式固定为：

```
结果 = 值A if 条件 else 值B
```

读法：**`scale` 等于【1，如果 width_bit==1】；否则等于【2】。**

- 条件成立 → 整个表达式的值 = `1` → `scale = 1`
- 条件不成立 → 值 = `2` → `scale = 2`

### 2.2 为什么"值写在 if 前面"

因为 `A if 条件 else B` 是一个**表达式**（本身要算出一个值），"真值" `A` 写在最前面；`scale =` 只是把这个表达式的结果赋给 `scale`。

它**完全等价于**：

```python
if width_bit == 1:
    scale = 1
else:
    scale = 2
```

三元只是更紧凑。很多人不习惯，就是因为它"先给值、后给条件"。

### 2.3 易错点

- 别和"`if` 语句"混淆：这是**表达式**，可放在赋值、函数参数、return 里；
- 别写成 `scale = if width_bit == 1: 1 else: 2`（那是语法错误）。

---

## 3. 位运算：取某一位

### 3.1 取最低位

```python
width_bit = base.rd(0x00) & 0x1
```

- `& 0x1`：按位与，只保留**最低位 bit[0]**，其它位清零；
- 结果只能是 `0` 或 `1`。

### 3.2 取第 n 位

```python
bit_n = (value >> n) & 0x1        # 取 bit[n]
field = (value >> 5) & 0x7FF      # 取 bit[15:5]（11 位字段）
```

### 3.3 常见用途

- 读寄存器某一位标志（如 `logic_width_res` bit0 表示 8/16bit）；
- 从多字节里解析位域。

---

## 4. 字节打包：`struct.pack`

### 4.1 例

```python
import struct

frame = struct.pack('> B B H H', slave, 0x02, addr, qty)
```

### 4.2 拆解

| 部分 | 含义 |
|---|---|
| `struct.pack` | 把 Python 数值**序列化成二进制字节**（区别于 `hex()` 那种转文本）|
| `'>'` | **大端字节序**（高位字节在前）；Modbus 规定多字节用大端 |
| `'B'` | 无符号 1 字节（0~255）|
| `'H'` | 无符号 2 字节（0~65535）|

> 格式串里的**空格会被忽略**，仅为可读：`'>BBHH'` 等价。

对应 Modbus 请求帧前 6 字节：

| 字段 | 格式符 | 字节数 | 值 |
|---|---|---|---|
| 从站地址 | `B` | 1 | `slave` |
| 功能码 | `B` | 1 | `0x02` |
| 起始地址 | `H` | 2 | `addr` |
| 数量 | `H` | 2 | `qty` |

### 4.3 例（slave=1, addr=0, qty=1）

```
frame = 01 02 00 00 00 01
        │  │  └──┬──┘ └──┬──┘
        │  │   地址=0    数量=1
        │  功能码 0x02
        从站地址 0x01
```

### 4.4 常用格式符

| 符号 | 类型 | 大小 |
|---|---|---|
| `B` / `b` | 无符号/有符号 1 字节 | 1 |
| `H` / `h` | 无符号/有符号 2 字节 | 2 |
| `I` / `i` | 无符号/有符号 4 字节 | 4 |
| `<` / `>` / `!` | 小端 / 大端 / 网络序 | — |

### 4.5 解包用 `struct.unpack`

```python
values = struct.unpack(">2H", b"\x12\x34\xAB\xCD")   # (0x1234, 0xABCD)
```

---

## 5. 抽象基类：`ABC`

### 5.1 是什么

`ABC` = **Abstract Base Class（抽象基类）**，来自标准库 `abc`。

```python
from abc import ABC, abstractmethod

class SerialServerBase(ABC):        # 表示：这是一个"抽象基类"
    @abstractmethod
    def connect(self, **config): ...
```

`SerialServerBase(ABC)` 读作：**`SerialServerBase` 继承自"抽象基类"模板**，从而获得抽象类能力。

### 5.2 `ABC` 干了两件事

1. **不能被直接实例化**：
   ```python
   SerialServerBase()     # TypeError: Can't instantiate abstract class ...
   ```
2. **强制子类实现抽象方法**：被 `@abstractmethod` 标记的方法，子类**必须实现**，否则子类也无法实例化。
   ```python
   class Ut6804(SerialServerBase):
       def connect(self, **config): ...   # 必须实现；漏了则 Ut6804() 报 TypeError
   ```

作用：**定义"接口契约"**——规定"必须能 connect/disconnect/read/write…"，逼具体型号去落地。

### 5.3 关键：`ABC` ≠ "任意参数"

`ABC` 和"参数"**毫无关系**，别和下面这些混淆：

| 写法 | 含义 | 和 ABC 的区别 |
|---|---|---|
| `ABC` | 抽象基类 | 决定**能否实例化/是否必须实现方法** |
| `Any`（`typing.Any`）| **任意类型**（注解用）| 只管类型提示，不影响行为 |
| `*args, **kwargs` | **任意个数**参数 | 决定"能收多少参数" |
| `**config`（本项目）| 收任意**关键字参数** | 参数收集，才是"能收任意参数" |

- **`ABC`** 决定"接口/必须实现"；
- **`**config`** 才是"如何接收任意关键字参数"。

---

## 6. 包与子模块的导入

### 6.1 包 vs 子模块

```
serial_server/            ← 包 (package，有 __init__.py)
├── __init__.py
├── modbus_rtu.py         ← 子模块 (submodule)
├── serial_server_base.py ← 子模块
└── ut6804.py             ← 子模块
```

- **包**：含 `__init__.py` 的目录；
- **子模块**：包目录下的每个 `.py` 文件。

### 6.2 子模块名 = 文件名去 `.py`

```python
from common_building_block.driver.serial_server import modbus_rtu
```

- `modbus_rtu` 对应文件 `modbus_rtu.py`，**名字必须一致**（大小写按文件名原样写）；
- **只要 `serial_server/` 下有 `modbus_rtu.py`，它就能被这样导入**，**和 `__init__.py` 有没有暴露它无关**；
- 想换本地名用 `as`：`from ... import modbus_rtu as mrt`。

### 6.3 `from 模块 import 类`

```python
from common_building_block.driver.serial_server.serial_server_base import SerialServerBase
```

拆开看：

```
common_building_block.driver.serial_server . serial_server_base  → 模块(文件 serial_server_base.py)
                                                     ↓ import
                                              SerialServerBase     → 该文件顶层定义的名字(这里是类)
```

- **`import` 前面**是**模块路径**（对应 `.py` 文件）；
- **`import` 后面**是该模块**顶层存在的名字**（类/函数/变量）；
- 名字不存在 → `ImportError: cannot import name 'X' ...`。

### 6.4 `__init__.py` 和 `__all__` 管什么

`__init__.py` 的导入与 `__all__` 只影响**"包的对外门面"**：

| 作用 | 说明 |
|---|---|
| `from 包 import *` | 只导入 `__all__` 里列出的名字 |
| 包直接暴露的属性 | 让 `serial_server.Ut6804` 这类属性可用 |

它**不限制子模块导入**：

```python
from serial_server import modbus_rtu      # ✅ 总能工作(子模块)
from serial_server import *               # 只给 __all__ 里的，不含 modbus_rtu
```

### 6.5 几种等价写法

```python
# 1) 导入子模块对象
from common_building_block.driver.serial_server import modbus_rtu
modbus_rtu.crc16(b"...")

# 2) 直接导入子模块里的成员
from common_building_block.driver.serial_server.modbus_rtu import crc16
crc16(b"...")

# 3) import ... as
import common_building_block.driver.serial_server.modbus_rtu as modbus_rtu
```

### 6.6 易错点

```python
# ❌ 只写到文件名，拿到的是"模块对象"，不是类
from ...serial_server import serial_server_base

# ✅ 要类，就再往里 import
from ...serial_server.serial_server_base import SerialServerBase
```

### 6.7 `from ... import (...)` 加括号和不加括号的区别

**没有语义区别，括号只是"分组 + 续行"的书写形式**，方便把很多名字分行写。

```python
# ① 不加括号
from baseunit.global_config.clock_ic_global_config.metric import ChannelConfig, ChipIdRule, ClockICMetric

# ② 加括号（等价，只是能换行）
from baseunit.global_config.clock_ic_global_config.metric import (
    ChannelConfig,
    ChipIdRule,
    ClockICMetric,
)
```

要点：

- **两者导入的东西完全一样**：都是"从模块里导入这几个顶层名字"，括号**不是元组、不是函数调用**；
- **括号的唯一作用**：允许导入列表**跨多行**，避免一行太长（PEP 8 推荐这种写法；Black/isort 等格式化工具在名字多时也会自动加括号）；
- **括号内允许尾随逗号**，方便增删条目；
- 不用括号想换行，只能用反斜杠续行，可读性差：
  ```python
  from m import a, b, \
      c
  ```
- 这条规则**只适用于 `from ... import (...)`**：
  ```python
  import (os, sys)        # ❌ 语法错误，import 后面不能加括号
  from m import *         # ❌ 星号导入不能加括号
  ```

**方向别搞反了**：

- **加括号不要求必须换行**——写成一行也完全合法：
  ```python
  from m import (a, b, c)      # ✅ 合法，括号 + 单行
  ```
- 准确关系是：**"想换行时"才需要括号（或反斜杠）**，括号是"允许换行"的手段，不是"强制换行"。
- 括号内单行、多行、带尾随逗号都可以：
  ```python
  from m import (a, b, c,)     # 单行 + 尾随逗号，合法
  ```

一句话：**括号只影响"怎么写/能不能换行"，不影响"导入什么"；换行才依赖括号，括号不依赖换行。**

---

## 7. 属性（property）与 `@property`

### 7.1 是什么

`@property` 让一个**方法**以**属性的形式**对外提供——访问时**不加括号**：

```python
class ClockIcBoard:
    def _build(self):
        self._epld = Epld(self._server)

    @property
    def epld(self) -> "Epld":        # 以属性形式暴露子对象
        return self._epld
```

用法：

```python
board.epld                 # ✅ 属性访问，不加括号，直接拿到 Epld 对象
board.epld.iic.set_prescale(100_000)   # 拿到子对象后继续调它的方法
```

### 7.2 属性 vs 方法

| | 属性（property）| 方法（method）|
|---|---|---|
| 写法 | `board.epld` | `board.get_logic_info()` |
| 要不要括号 | **不要** | **要** |
| 含义 | 直接拿到一个"东西"（对象/值）| 执行一个动作、返回结果 |

```python
board.epld                    # 属性：取"子对象"
board.get_logic_info()        # 方法：执行"查询"
board.get_logic_info          # ❌ 不加括号只是"方法对象"，不是结果
```

### 7.3 为什么用 `@property`

1. **接口更自然**：对外暴露"子对象/派生值"，读起来像数据成员，语法简洁；
2. **可在内部加逻辑**：惰性计算、合法性校验、只读保护、缓存等；
3. **只读**：只定义 getter、不给 setter，该属性就**不可赋值**（赋值会报错）。

### 7.4 还能定义 setter / deleter

```python
class Circle:
    def __init__(self, r):
        self._r = r

    @property
    def r(self):            # getter
        return self._r

    @r.setter
    def r(self, value):     # setter
        if value <= 0:
            raise ValueError("半径必须为正")
        self._r = value

    @r.deleter
    def r(self):            # deleter
        del self._r
```

### 7.4.1 澄清：`@x.setter` 不是"调用 `属性.setter(xxx)`"

**不是的。** 定义好 `@r.setter` 后，使用方**根本不会调用 `.setter(...)`**，而是像普通属性一样**直接赋值**：

```python
class Circle:
    def __init__(self, r):
        self._r = r

    @property
    def r(self):                 # getter
        return self._r

    @r.setter
    def r(self, value):          # setter：赋值时自动调用
        if value <= 0:
            raise ValueError("半径必须为正")
        self._r = value

c = Circle(1)
c.r = 5              # ✅ 触发 setter（普通赋值语法）
print(c.r)           # ✅ 触发 getter → 5

c.r = -1             # ❌ setter 里抛 ValueError
c.r.setter(5)        # ❌ 错！c.r 是 getter 的返回值（数字），没有 setter 方法
```

#### 它真正的目的

**核心不是"少写一个 setter 函数"，而是"保留属性式语法（`obj.r = v`）的同时，插入自定义逻辑"**。

- 没有 property 时，想在赋值时做校验，只能改成方法：`c.set_r(5)`，**调用方式变了**；
- 有了 `@r.setter`，对外仍是 `c.r = 5`，但内部可以：校验、类型转换、联动更新、打日志、触发回调……

```python
@r.setter
def r(self, value):
    self._diameter = value * 2      # 赋值时联动更新其他字段
```

#### 机制要点

- `@r.setter` 里的 `r` 必须是**上面用 `@property` 定义过的那个属性名**，所以 getter 必须**先定义**；
- `Circle.r` 在类层面是一个 `property` 对象；`Circle.r.fset` 才是 setter 函数；
- 但通过**实例**访问 `c.r` 得到的是 **getter 的返回值**，不是 property 对象，所以 `c.r.setter` 不存在；
- setter **必须有且仅有两个参数**（`self, value`），且**返回值会被忽略**（赋值表达式的结果永远是被赋的值）：
  ```python
  c.r = 5      # 整个赋值表达式的值就是 5，与 setter 返回什么无关
  ```
- 不写 `@r.setter` → 该属性**只读**，赋值会抛 `AttributeError`；
- 同理 `@r.deleter` 让 `del c.r` 触发自定义删除逻辑。

#### 一句话总结

| 你以为的 | 实际是 |
|---|---|
| `c.r.setter(5)` 调用 setter | `c.r = 5` 自动触发 setter |
| 目的是省一个 setter 方法 | 目的是**保持属性语法 + 加校验/联动等逻辑** |
| setter 是个可单独调用的接口 | setter 是 property 的"写入口"，由赋值语法触发 |

### 7.4.2 `@property` 与 `@x.setter` 的关系（三个疑问）

**疑问 1：没有 `@getter`，是被 `@property` 代替了吗？**

是的。**`@property` 本身就是"getter 装饰器"**，Python 里**没有**一个裸的 `@getter` 这种东西：

```python
@property
def r(self):          # 这个函数就是 getter（fget）
    return self._r
```

- `@property` 把方法 `r` 变成一个 `property` 对象，该方法成为它的 **`fget`**；
- 另有 `@r.getter` 形式，但它**不是独立 getter**，而是"在已有 property 上替换/补一个 getter"，很少用；
- 所以日常只需要记住：**`@property` = 定义 getter**。

**疑问 2：`@setter` 必须跟 `@property` 一起用吗？**

是的，**必须有 `@property` 打底**。原因：`@x.setter` 里的 `x` 必须是一个**已存在的 property 对象**。

```python
class C:
    @property
    def r(self): return self._r     # ① 先有 property 对象 r

    @r.setter                        # ② 再基于 r 加 setter
    def r(self, v): self._r = v
```

如果直接写 `@r.setter` 而没有上面的 `@property`：

```python
class Bad:
    @r.setter          # ❌ NameError: name 'r' is not defined
    def r(self, v): ...
```

**疑问 3：property 定义了 `r`，setter 才能用 `r` 吗？**

对。`@r.setter` 是"**拿到名为 `r` 的 property 对象，调用它的 `.setter(...)` 方法**"，所以：

- 名字**必须完全一致**（property 叫 `r`，setter 也得用 `@r.setter`、函数名也写 `r`）；
- 顺序**必须是 getter 在前、setter 在后**；
- 同理 `@r.deleter` 也依附于同一个 `r`。

```python
class C:
    @property
    def x(self): return self._x

    @x.setter
    def x(self, v): self._x = v

    @x.deleter
    def x(self): del self._x
```

**等价的老式写法**（不依赖 `@` 顺序，一次给全）：

```python
def get_r(self): return self._r
def set_r(self, v): self._r = v

class C:
    r = property(get_r, set_r)     # r = property(fget, fset, fdel, doc)
```

**补充**

- 只写 `@property` 不写 `@r.setter`：**只读**，赋值抛 `AttributeError`；
- 只想要 setter 不要 getter 的极端情况，可用 `property(None, set_r)`，但读会失败，极少用；
- 名字不一致是高频错误：`@s.setter` 却定义 `def s2(...)` 不会报"名字错误"，但访问 `obj.s` 仍走不到新逻辑，务必保持**装饰器名、函数名、property 名三者一致**。

### 7.5 易错点

- **调用时不带括号**：`board.epld` 是取值；写成 `board.epld()` 是"调用返回的对象"，通常报错；
- **别在 getter 里做重操作/副作用**：它看起来像"读属性"，若内部耗时或改状态，会误导使用方；
- `@property` 必须配合 `@x.setter` / `@x.deleter` 才能写/删，否则默认只读。

### 7.6 在本项目驱动里

`ClockIcBoard.epld`、`ClockIcBoard.au5325` 都是 **property**，作为业务访问 EPLD 与 Au5325 的入口：

```python
board.epld.iic.set_prescale(100_000)     # 经属性 epld 进入 EPLD 模块
board.epld.misc.read_temperature(0)
board.au5325.write_reg(0x00, 0xA5)       # 经属性 au5325 进入频率合成器
```

### 7.7 `@functools.cached_property`

#### 7.7.1 是什么

`@functools.cached_property`（Python 3.8+）是 `@property` 的"**带缓存版**"：

- 第一次访问时**执行计算**，把结果存进**实例的 `__dict__`**；
- 之后**再访问直接返回缓存**，不再执行函数体；
- 是**非数据描述符**（non-data descriptor），所以缓存值一旦写入 `__dict__`，就会**覆盖**它。

```python
import functools

class Circle:
    def __init__(self, r):
        self.r = r

    @functools.cached_property
    def area(self):
        print("计算一次")
        return 3.14159 * self.r ** 2

c = Circle(2)
c.area      # 打印"计算一次"，得到 12.566
c.area      # 不再打印，直接返回缓存
```

#### 7.7.2 典型应用场景

| 场景 | 说明 |
|---|---|
| **昂贵但只用算一次的值** | 解析大文件、正则编译、复杂统计、聚合计算 |
| **由固定字段派生的属性** | `full_name`、`area`、`total`、`hash` 等（字段初始化后不再变）|
| **惰性初始化（lazy init）** | 第一次用到时才建连接/加载配置/读目录，避免 `__init__` 太重 |
| **反复用到的中间结果** | 建索引表、映射表、缓存反射出来的元数据 |
| **ORM/业务对象** | 某属性需要查库/远程调用，算一次存起来，避免重复请求 |
| **避免重复计算的高频访问** | 例如被循环里多次读取的派生值 |

```python
class Report:
    def __init__(self, path):
        self.path = path

    @functools.cached_property
    def data(self):                 # 第一次访问才读文件
        with open(self.path) as f:
            return f.read()

    @functools.cached_property
    def lines(self):                # 基于 data 再算一次，之后复用
        return self.data.splitlines()
```

#### 7.7.3 和 `@property`、`lru_cache` 的区别

| | `@property` | `@cached_property` | `@lru_cache` |
|---|---|---|---|
| 每次访问都计算 | ✅ 是 | ❌ 只算一次 | 按参数缓存 |
| 缓存位置 | 无 | 实例 `__dict__` | 函数级（跨实例）|
| 有无参数 | 无 | 无（只能 `self`）| 可有参数 |
| 内存风险 | 无 | 随实例，实例销毁即释放 | 会**持有参数（含 `self`）**，可能泄漏 |
| 适合 | 轻量、需实时 | 昂贵、实例内复用 | 纯函数/多参数 |

> 对**方法**用 `@lru_cache` 要小心：`self` 会成为缓存 key 的一部分，**实例无法被回收**，还要求 `self` 可哈希。

#### 7.7.4 重要注意事项

- **不自动失效**：它只是"第一次算完就存起来"。如果它依赖的字段之后被修改，缓存**不会更新**，会读到旧值；
- **手动清除**：`del obj.__dict__["area"]` 可删掉缓存，下次访问重算；
- **需要 `__dict__`**：带 `__slots__` 且没 `__dict__` 的类**不能用**（会找不到存放位置）；
- **只能用于实例**：`Circle.area` 拿到的是描述符，不是值，必须 `c.area`；
- **线程安全**：Python 3.12+ 加了锁，首次并发访问不会重复计算；旧版本可能重复算（结果仍一致）；
- **不适合依赖可变状态的值**：字段会变就用 `@property` 现算，或在修改处主动清缓存；
- **dataclass 不把它当字段**：`cached_property` 不会进入 `__init__`/`__eq__`。

#### 7.7.5 一句话总结

**`@cached_property` = "惰性计算 + 实例级缓存"**：适合"**算起来贵、但同一个对象上只需算一次**"的派生属性；一旦底层数据会变，就要么改回 `@property`，要么手动清缓存。

---
