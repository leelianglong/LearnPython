# 枚举与 dataclass 进阶

## 13. 枚举（Enum）与 `class X(str, Enum)`

### 13.1 是什么

`Enum` = **枚举**，来自标准库 `enum`。它把一组**固定、有限的常量**组织成一个类型：

```python
from enum import Enum

class MeasurePath(str, Enum):
    EPLD_INTERNAL = "epld_internal"
    FREQUENCY_METER = "meter"
    DIVIDER = "divider"
```

- `MeasurePath` 是枚举类；
- `EPLD_INTERNAL / FREQUENCY_METER / DIVIDER` 是**枚举成员（member）**，值是 `"epld_internal" / "meter" / "divider"`；
- 成员是**单例**，全局唯一、不可重复创建。

### 13.2 为什么继承 `str`（`str, Enum` 混合）

普通 `Enum` 的成员**不是字符串**，不能直接当 str 用，也无法 `json.dumps`。加上 `str` 后：

```python
MeasurePath.EPLD_INTERNAL.value       # 'epld_internal'
MeasurePath.EPLD_INTERNAL == "epld_internal"   # True（因为它是 str 子类）
json.dumps({"path": MeasurePath.DIVIDER})      # '{"path": "divider"}' ✅ 可直接序列化
d = {"meter": 1}
d[MeasurePath.FREQUENCY_METER]        # 1（哈希/相等同普通字符串，可当 dict key）
```

好处：**既享受枚举的类型安全，又能当普通字符串直接用于 JSON、字典、数据库字段**。

> Python 3.11+ 提供了更现代的写法 `class MeasurePath(StrEnum)`（`from enum import StrEnum`），专门表示"值就是字符串"的枚举。老代码用 `(str, Enum)`，本质相同。

### 13.3 特殊之处 / 常用行为

```python
# 1) 取值和名字
MeasurePath.EPLD_INTERNAL.value       # 'epld_internal'
MeasurePath.EPLD_INTERNAL.name        # 'EPLD_INTERNAL'

# 2) 用值反查成员（非法值抛 ValueError）
MeasurePath("divider")                # <MeasurePath.DIVIDER: 'divider'>
MeasurePath("nope")                   # ValueError

# 3) 遍历全部成员
for m in MeasurePath:
    print(m.name, m.value)

# 4) 成员身份判断
isinstance(MeasurePath.DIVIDER, str)  # True（因为继承 str）
isinstance(MeasurePath.DIVIDER, MeasurePath)  # True

# 5) 不能被随意实例化/修改
MeasurePath.EPLD_INTERNAL = "x"       # ❌ 不能改成员
```

### 13.4 解决什么问题（为什么不用裸字符串）

```python
# ❌ 魔法字符串：拼错不报错，IDE 无提示，重构困难
def measure(path: str):
    if path == "epldinternal":   # 拼错了也照样运行
        ...

# ✅ 枚举：拼错/非法值立即暴露，IDE 可补全，类型明确
def measure(path: MeasurePath):
    if path == MeasurePath.EPLD_INTERNAL:
        ...
```

优点总结：**类型安全、可读性、IDE 补全、集中定义、避免魔法字符串、可遍历、可校验**。

### 13.5 进阶：`auto()` / `@unique` / 别名

```python
from enum import Enum, auto, unique

@unique                       # 强制值不重复，重复则报错
class Color(str, Enum):
    RED = auto()              # 自动赋值（此处为 '1'，str 枚举下是字符串化的序号）
    GREEN = auto()
```

**别名**：两个成员值相同，后一个是前一个的别名，**遍历不会重复出现**：

```python
class E(str, Enum):
    A = "x"
    B = "x"      # B 是 A 的别名，list(E) 只有 A
```

### 13.6 易错点

- **`(str, Enum)` 的 `str()` 仍是 `"类名.成员名"`**：`str(MeasurePath.DIVIDER)` 得到 `'MeasurePath.DIVIDER'`，不是 `'divider'`！要取值用 `.value`，或改用 3.11+ 的 `StrEnum`（它的 `str()` 直接返回值）；
- **`Plain Enum` 不能 JSON 序列化**：必须 `(str, Enum)`、`StrEnum`，或手动 `.value`；
- **`==` 比较要注意**：`(str, Enum)` 成员与字符串相等；纯 `Enum` 成员与字符串**不相等**；
- **不要用 `auto()` 又依赖具体值**：自动值不稳定，需要固定值就显式写；
- **枚举成员不能在运行时新增/修改**，适合做固定配置常量。

---


## 14. `@dataclass`（续）

### 14.6 常用选项

```python
@dataclass(frozen=True)      # 不可变，且可哈希（可作 dict key / set 元素）
class Point:
    x: int
    y: int

@dataclass(order=True)       # 额外生成 __lt__/__le__ 等，可按字段排序
@dataclass(slots=True)       # Py3.10+：生成 __slots__，省内存、防误加属性
@dataclass(kw_only=True)     # Py3.10+：只能关键字传参
```

- `frozen=True`：给字段赋值会抛 `FrozenInstanceError`；
- `eq=True`（默认）：生成 `__eq__`；`eq=False` 则不生成（用于需要恒等比较时）。

### 14.7 继承

```python
@dataclass
class Base:
    a: int

@dataclass
class Child(Base):
    b: int
```

子类字段 = 父类字段（在前）+ 自己字段（在后），同样遵守"默认值顺序"规则。

### 14.8 与其他方案对比

| 方案 | 特点 |
|---|---|
| `@dataclass` | 标准库、零依赖、轻量，只生成模板方法，**不做类型校验** |
| `NamedTuple` | 不可变、可解包、有元组特性 |
| `attrs` / `pydantic` | 第三方，支持校验、转换（pydantic 常用于接口/配置）|
| 手写类 | 最灵活，但要自己写样板代码 |

### 14.9 易错点

- **只有带注解的属性才是字段**；`count = 0`（无注解）不会进 `__init__`；
- **可变默认值必须 `default_factory`**，否则实例间共享；
- **默认值顺序**：无默认值字段不能排在带默认值字段后面；
- **`dataclass` 不校验类型**：`Info(cn=123)` 也能构造，要校验用 pydantic；
- **`frozen=True` 不可再赋值**，需要修改时用 `dataclasses.replace()` 生成新对象；
- **`slots=True` 后不能再动态添加属性**。

### 14.10 "只有属性、没有方法"的类：纯数据类 / DTO

```python
@dataclass
class StubProfile:
    connect_ok: bool = True
    meter_value_mhz: float = 100.0
    meter_fail_times: int = 0
    chamber_temps: List[float] = field(default_factory=list)
    board_temps: Dict[int, List[float]] = field(default_factory=dict)
    inject_temp_alarm_at: Optional[int] = None
    chip_online: Dict[Tuple[int, int], bool] = field(default_factory=dict)
    lock_ok: bool = True
    latency_ms: int = 0
```

#### 是的，它（几乎）全是属性，没有手写方法

- 这个类**只有字段**，没有自定义方法；
- 但它**必须带 `@dataclass`**（片段里省略了）才成立：用了 `field(...)` 说明它就是 dataclass；
- 虽然没有"手写方法"，`@dataclass` 会**自动生成** `__init__`、`__repr__`、`__eq__`——所以严格说它"有方法"，只是不用你写。

> 如果没有 `@dataclass`，`field(default_factory=list)` 会变成一个 `Field` 对象直接当类属性，`StubProfile().chamber_temps` 就不是列表，属于常见错误。

#### 这种类用来干什么

一句话：**它是"纯数据容器"，只负责装数据，不负责逻辑。** 常见叫法：**数据类 / DTO（数据传输对象）/ 配置对象 / 值对象 / 测试桩配置**。

在本项目里，`StubProfile` 是**"Stub 驱动的行为配置"**——告诉模拟驱动"怎么表现"：

| 字段 | 作用（模拟行为）|
|---|---|
| `connect_ok` | 模拟连接是否成功 |
| `meter_value_mhz` | 模拟频率计读数 |
| `meter_fail_times` | 前几次故意失败（测重试）|
| `chamber_temps` / `board_temps` | 模拟温箱/板卡温度序列 |
| `inject_temp_alarm_at` | 第几次触发温度告警 |
| `chip_online` | 哪些芯片模拟为在线 |
| `lock_ok` | 模拟锁定是否成功 |
| `latency_ms` | 模拟通信延迟 |

它由 `DriverFactory._profile()` 取出，再传给 `StubFrequencyMeter(...)` / `StubChamber(...)` 等，**决定这些假驱动的行为**。

#### 为什么"只有属性"也值得单独定义成一个类

1. **类型明确、可读**：`profile.meter_fail_times` 比 `cfg["meter_fail_times"]` 清楚；
2. **IDE 补全 / 静态检查**：字段有名字和类型，拼错会被发现；
3. **默认值集中**：构造时只传要改的字段，其余用默认：
   ```python
   p = StubProfile(connect_ok=False, latency_ms=200)
   ```
4. **每个实例独立**：`default_factory` 保证 list/dict 不共享；
5. **可比较 / 可打印**：`__repr__`、`__eq__` 自动生成，调试方便；
6. **便于整体传递**：把一组参数打包传给驱动，比传一堆散参更清晰；
7. **可转换**：`dataclasses.asdict(p)` 直接转 dict，方便序列化。

#### 和"普通 dict"对比

| | `StubProfile`（dataclass）| 普通 `dict` |
|---|---|---|
| 字段名检查 | ✅ 拼错报错 | ❌ 拼错静默 |
| 默认值 | ✅ 声明式 | 需手写 `.get(k, default)` |
| IDE 补全 | ✅ | ❌ |
| 类型提示 | ✅ | 弱 |
| 灵活性 | 字段固定 | 任意增删 |

#### 什么时候需要给它加方法

纯数据类**默认不需要方法**，但以下情况可以加：

- 需要**校验**（`__post_init__` 里检查范围）；
- 需要**派生值**（`@property` / `@cached_property`）；
- 需要**复制/修改**（`replace()` 已内置）；
- 需要**转 JSON**（加 `to_dict()`）。

否则就保持"只装数据"，逻辑放到使用它的地方（关注点分离）。

#### 易错点

- **忘了 `@dataclass`**：`field(...)` 不会生效；
- **可变默认值没用 `default_factory`**：list/dict 会共享；
- **把业务逻辑硬塞进数据类**：纯数据类就该轻，逻辑放别处；
- **字段顺序**：有默认值的字段不能排在无默认值字段前面。

---

## 15. `IntEnum`：为什么继承 `enum.IntEnum`

```python
class StdfField(enum.IntEnum):
    WCR_WAFR_SIZ = 0
    MIR_LOT_ID = 208
    SDR_EXTR_ID = 519
    ...
```

### 15.1 一句话

继承 `enum.IntEnum` 就是为了让枚举成员**“同时是整数”**：既能当命名常量用，又能像 `int` 一样比较/运算/传参。

### 15.2 `Enum` vs `IntEnum`

- `class X(enum.Enum)`：普通枚举，成员是 `X.A` 这种对象，**不能当整数用**，也不能和 int 比较相等。
- `class X(enum.IntEnum)`：成员**同时是 `int` 的实例**，可以当整数用、能和整数比较/运算。

```python
import enum

class Color(enum.Enum):
    RED = 1

class Status(enum.IntEnum):
    OK = 0
    FAIL = 1

Status.OK == 0          # True   ← 能和 int 比
Status.OK + 1           # 1      ← 能当整数运算（IntEnum 是 int 子类）
int(Status.FAIL)        # 1
"值=%d" % Status.OK     # "值=0"

Color.RED == 1          # False  ← 普通 Enum 不等于 1
Color.RED.value         # 1，但要 .value 才拿到数字
```

### 15.3 这里为什么用 `IntEnum`

`StdfField` 的数值是**要和外部对齐的 STDF 字段码**（0/100/200/508…，与 `Datalog.h`、数据库列一一对应）。用 `IntEnum` 的好处：

1. **语义清晰**：`StdfField.MIR_LOT_ID` 比裸数字 `208` 可读，IDE 能补全。
2. **能当整数传递/比较**：和 pyodbc、底层库、`Datalog.h` 的 int 常量直接互通，无需 `.value` 转换；`StdfField.MIR_LOT_ID == 208` 成立。
3. **可哈希、可作键**：表现得像 int，能直接放进以 int 为键的映射/字典。
4. **仍是枚举**：保留 `.name`、`.value`、可迭代、`StdfField(208)` 反查等特性。

### 15.4 易错点

- `IntEnum` 成员与普通 int **可互相判等**（`Status.OK == 0` 为 True），方便但要注意别把枚举和无关 int 混比造成误判；
- 需要**位组合**（按位或）时用 `enum.IntFlag` 更合适，而不是 `IntEnum`；
- 普通 `Enum` 要拿数字必须写 `.value`，别直接当 int 用。

一句话：**`Enum` 只是“一组命名常量”；`IntEnum` 额外保证“成员就是 int”**。这里因为字段码本质是整数且要和 C/数据库对齐，所以选 `IntEnum`。

---
