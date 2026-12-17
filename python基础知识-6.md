### 19.2 `{}` 和 `[]` 的区别

| 括号 | 类型 | 结构 | 访问方式 | 元素 |
|---|---|---|---|---|
| `{}` | **dict（字典）** | 键 → 值 的映射 | `d[key]` | **键值对**，键必须可哈希且唯一 |
| `[]` | **list（列表）** | 有序序列 | `lst[i]` | 任意对象，可重复、可增删 |

```python
d = {"a": 1, "b": 2}     # dict：用键访问
d["a"]                   # 1

lst = [10, 20, 30]       # list：用下标访问
lst[1]                   # 20
lst.append(40)           # 列表可追加
```

对照本例：

```python
body                             # dict
body["notification"]             # dict（因为值是 {...}）
body["notification"]["controllers"]   # list（因为值是 [...]）
body["notification"]["controllers"][0]        # dict（取列表第 0 个）
["..."][0] / [...]               # list 用整数下标
{"k": v}["k"]                    # dict 用键
```

要点：

- **`{}` 里是 `"键": 值` 的形式**，用**键**取值；**`[]` 里是一串元素**，用**下标**取值；
- 两者可以任意互相嵌套：dict 的值可以是 list，list 的元素可以是 dict（本例就是这样）；
- 空值写法：空字典 `{}`、空列表 `[]`（注意：空集合不是 `{}`，而是 `set()`；`{1,2}` 是集合）；
- 字典的**键必须可哈希**（str/int/tuple 等），列表不能当键；
- 字面量里的**尾随逗号**允许：`{"a": 1,}`、`[1, 2,]`。

### 19.3 易错点

- **`{}` 不是"空集合"**：空字典是 `{}`，空集合要 `set()`；`{1,2}` 是集合，`{"a":1}` 是字典；
- **`[]` 和 `{}` 都是"可变对象"**：赋给多个变量/当默认参数时会共享（见 1.10.5 / 14.4.1）；
- **字面量里放的是变量的当前值**，不是"引用变量名"；之后改变量不会自动更新已建好的 dict；
- **结构写错层级**（少一层 `[]` 或多一层 `{}`）会导致接口报错，按目标 JSON 结构对齐；
- **键写错/大小写不一致**，运行时不会报错，取不到就是 `KeyError`（读取时可用 `.get`）。

---

## 20. 类的实例化与 `__init__` / `self`

```python
class DeviceManager:
    def __init__(self, config_loader, factory=DriverFactory):
        ...

# 调用方
self.device_manager = DeviceManager(self.config_loader)
```

### 20.1 `__init__` 里的 `self` 是对象吗，为什么必须有

**是的，`self` 就是"正在被创建/操作的 `DeviceManager` 实例"。**

当你写 `DeviceManager(self.config_loader)` 时，实际发生：

1. Python 先**创建一个新的 `DeviceManager` 实例**；
2. 再自动调用 `__init__`，并把**这个新实例作为第一个参数**传进去，绑定到 `self`；
3. `__init__` 里 `self.xxx = ...` 就是往这个新实例上挂属性。

```python
mgr = DeviceManager(cfg)
# 概念上等价于：
mgr = DeviceManager.__new__(DeviceManager)   # 1. 创建实例
DeviceManager.__init__(mgr, cfg)             # 2. 用实例当 self 调用初始化
```

**为什么必须有 `self`**：`__init__` 是**实例方法**，Python 靠"第一个位置参数"接收实例。若省掉：

```python
class Bad:
    def __init__(config_loader):    # 没有 self
        ...

Bad(cfg)
# ❌ TypeError: __init__() takes 1 positional argument but 2 were given
# （实例被当成 config_loader 传进去，多出一个参数）
```

**`self` 不需要调用方传**：

- 调用方只写 `DeviceManager(self.config_loader)`，**不写 self**；
- Python 自动把实例塞进第一个参数；
- `self` 只是**约定俗成的名字**（理论上能改名，但绝不建议）；
- 手动显式调用也可以：`DeviceManager.__init__(mgr, cfg)`，这时才自己传实例。

### 20.2 `DeviceManager(self.config_loader)` 是实例化吗，为什么只传 1 个参数

**是的，这就是实例化**（创建 `DeviceManager` 对象），返回值就是该实例，被存进 `self.device_manager`。

```python
def __init__(self, config_loader, factory=DriverFactory):
```

- `config_loader`：**无默认值**，必须传；
- `factory=DriverFactory`：**有默认值**，不传就用 `DriverFactory` 这个类作为工厂；
- 所以 `DeviceManager(self.config_loader)` 只传了 1 个实参，`factory` 自动取默认值 `DriverFactory`；
- 想换工厂时可以显式传：`DeviceManager(cfg, MyFactory)`。

> 默认参数在**函数/类定义时**求值（`DriverFactory` 是类对象，没问题；但像 `=[]`/`={}` 这种可变默认值要小心，见 14.4.1）。

### 20.3 两个 `self` 不要混淆

```python
class Outer:
    def build(self):
        self.device_manager = DeviceManager(self.config_loader)
        #    ↑ 这里是 Outer 的实例
        #                              ↑ 这里传给 DeviceManager 的是 Outer 实例的属性
```

- 赋值语句左边的 `self` 属于**调用方（外层类）**；
- `DeviceManager.__init__` 里的 `self` 属于**新建的 DeviceManager 实例**；
- 两者是**不同的对象**，只是同名（都叫 self）。

### 20.4 `__init__` 的返回值

- `__init__` **必须返回 `None`**，它只负责"初始化实例"；
- 实例化表达式 `DeviceManager(...)` 得到的**是实例本身**，不是 `__init__` 的返回值；
- 所以别在 `__init__` 里 `return 某物`。

### 20.5 易错点

- **`self` 必须是第一个参数**，否则实参错位或 `TypeError`；
- **调用时不要手动传 `self`**；
- **默认参数在定义时求值**：`factory=DriverFactory` 安全，可变默认值不安全；
- **外层 `self` ≠ 被实例化类的 `self`**，只是同名；
- **`__init__` 不创建对象**（创建对象的是 `__new__`/类调用），它只初始化；
- 想"省略必填参数"不能靠 `self`，只能给参数默认值，或用关键字参数。

### 20.6 方法第一个参数是 `cls` 是什么意思

```python
@classmethod
def create_frequency_meter(cls, config: ClockICDeviceInfo):
    ...
```

**`cls` 表示"类本身"**，它出现的前提是这个方法被 `@classmethod` 装饰：

- **有 `@classmethod`**：Python 自动把**类对象**作为第一个参数传给 `cls`（调用方不用传）；
- **没有 `@classmethod`**：那它就是一个普通实例方法，`cls` 只是"名字叫 cls 的第一个参数"，实际收到的仍是**实例**（容易误导）；
- `cls` 和 `self` 只是约定名：`self` = 实例，`cls` = 类。

```python
class ClockIC:
    @classmethod
    def create_frequency_meter(cls, config):
        print(cls)              # <class '__main__.ClockIC'>
        return cls(config)      # cls(...) = 创建本类（或子类）的实例

# 两种调用都行，cls 都会自动收到"类"
ClockIC.create_frequency_meter(cfg)     # 推荐
ClockIC().create_frequency_meter(cfg)   # 也行，cls 仍是 ClockIC
```

**典型用途：类方法作"替代构造函数 / 工厂方法"**

```python
class ClockIC:
    def __init__(self, config):
        self.config = config

    @classmethod
    def create_frequency_meter(cls, config: ClockICDeviceInfo):
        # 可能在这里做参数转换、校验、选择子类……
        return cls(config)      # 返回一个 ClockIC 实例

class SpecialClockIC(ClockIC):
    pass

SpecialClockIC.create_frequency_meter(cfg)   # cls=SpecialClockIC → 返回 SpecialClockIC 实例 ✅
```

因为 `cls` 会随**调用它的类**变化，工厂方法对**子类也正确**——这是用 `cls` 而不是写死 `ClockIC(...)` 的意义。

要点：

- `cls` **必须是第一个位置参数**，由 Python 自动传入，调用方**不要传**；
- `cls` 是**类对象**，可以 `cls(...)` 创建实例、`cls.attr` 访问类属性、`cls.__name__` 取类名；
- 通过**实例**调用 classmethod，传进去的仍是**类**，不是实例；
- 如果看到 `def f(cls, ...)` 却**没有** `@classmethod`，要么是写错了，要么 `cls` 只是普通参数名（此时它收到的是实例）。

### 20.7 "类"和"实例"的区别

一句话：**类（class）是模板/类型，实例（instance）是按这个模板创建出来的具体对象。**

```python
class Dog:                     # Dog 是"类"
    species = "Canis"          # 类属性：所有实例共享

    def __init__(self, name):
        self.name = name       # 实例属性：每个实例各自一份

    def bark(self):
        return f"{self.name} 汪"

d1 = Dog("阿黄")               # d1、d2 是"实例"
d2 = Dog("小黑")
```

| 对比 | 类（`Dog`）| 实例（`d1` / `d2`）|
|---|---|---|
| 是什么 | **模板 / 类型** | 按类创建出的**具体对象** |
| 怎么来 | `class Dog:` 定义 | `Dog("阿黄")` 实例化 |
| 数量 | 一个类对象 | 可以创建很多个 |
| `type(...)` | `type(Dog)` → `type` | `type(d1)` → `Dog` |
| 属性 | 类属性**共享**一份 | 实例属性**各自独立** |
| 方法中的首参 | `cls`（classmethod）| `self`（实例方法）|
| 数据存放 | 类自身的命名空间 | 每个实例自己的 `__dict__` |
| 身份比较 | `Dog is d1` → `False` | `d1 is d2` → `False` |

```python
isinstance(d1, Dog)     # True：d1 是 Dog 的实例
type(d1) is Dog         # True：精确类型是 Dog
isinstance(Dog, type)   # True：类本身也是一个对象（type 的实例）
d1 is Dog               # False：实例 ≠ 类
d1 is d2                # False：两个不同对象
d1 == d2                # 默认 False；dataclass 才会按字段比较
```

**类属性 vs 实例属性（最容易混的点）**

```python
print(Dog.species)      # 'Canis'（类属性）
print(d1.species)       # 'Canis'（实例没自己的，就用类的）
Dog.species = "Wolf"    # 改类属性 → d1、d2 看到的都变
d1.species = "Fox"      # 给 d1 新建"实例属性"，遮蔽类属性
print(d1.species)       # 'Fox'
print(d2.species)       # 'Wolf'（不受 d1 影响）
```

- **读**：实例优先找自己的，找不到再找类的；
- **写 `实例.属性 = ...`**：在实例上**新建/覆盖**，不影响类和别的实例；
- **写 `类.属性 = ...`**：改类属性，未遮蔽的实例会一起受影响。

**方法也是定义在类上的**

```python
d1.bark()               # 通过实例调用：自动把 d1 作为 self
Dog.bark(d1)            # 等价写法：显式把实例传进去
Dog.bark()              # ❌ 缺 self，TypeError
```

**结合本项目的例子**

```python
self.device_manager = DeviceManager(self.config_loader)
#     ↑ 实例属性（挂在调用方实例上）   ↑ DeviceManager 是类；这行创建的是它的"实例"
```

- `DeviceManager`：类（模板）；
- `DeviceManager(cfg)`：实例（真实对象）；
- `self.device_manager`：保存这个实例的引用。

**易错点**

- 类**不能直接访问实例属性**：`Dog.name` 会报错（`name` 在实例上）；
- 实例**共享类属性**，改类属性会影响未遮蔽它的实例；
- `d1 = d2` 只是**两个名字指向同一个实例**，不是复制；要复制用 `copy.copy/deepcopy`；
- 类的"身份"和实例不同：`Dog is not d1`，别用 `is` 比较类和实例是否"相等"；
- 类是对象（`type` 的实例），但"类"和"它的实例"是两种角色。

### 20.8 工厂类（Factory）：为什么这样写，有什么用

```python
class DriverFactory:
    """按 driver_mode 创建 Stub 或 CBB 适配器。"""

    stub_profile: Optional[StubProfile] = None

    @classmethod
    def _profile(cls) -> StubProfile:
        return cls.stub_profile or StubProfile()

    @staticmethod
    def _cbb_unavailable(name: str):
        raise NotImplementedError(... % name)

    @classmethod
    def create_frequency_meter(cls, config) -> FrequencyMeterPort:
        if config.driver_mode == "cbb":
            cls._cbb_unavailable("FrequencyMeter")
        return StubFrequencyMeter(cls._profile())

    # create_chamber / create_power / create_board 同理
```

#### 什么是"工厂类"

**工厂类 = 专门负责"创建其它对象"的类**。调用方不直接 `StubFrequencyMeter(...)`，而是让工厂根据条件（这里 `driver_mode`）决定"**造哪个实现、怎么造**"，然后把对象交回来。

```python
meter = DriverFactory.create_frequency_meter(config)   # 调用方只管要"频率计"
# 具体是 Stub 还是 CBB，由工厂内部决定
```

#### 这个类里的三种成员各司其职

| 成员 | 作用 |
|---|---|
| `stub_profile`（类属性）| 全工厂共享的配置（可外部设置）|
| `_profile()`（classmethod）| 取配置，没有就新建一个默认 `StubProfile`；用 `cls` 便于子类覆盖 |
| `_cbb_unavailable()`（staticmethod）| 纯工具：CBB 未实现时抛异常，不需要 `self/cls` |
| `create_xxx()`（classmethod）| **工厂方法**：按 `driver_mode` 选择并构造具体实现 |

#### 为什么用工厂类（核心作用）

1. **封装创建逻辑 / 隐藏细节**
   调用方不需要知道 `StubFrequencyMeter` 怎么构造、要不要 `profile`、该用哪个类——只管调 `create_frequency_meter`。

2. **依赖接口而非具体实现（解耦）**
   这些方法返回类型是 `FrequencyMeterPort` / `ChamberPort` 等**接口（Port）**，调用方只依赖接口；将来把 `StubXxx` 换成 `CbbXxx`，调用方代码不用改。

3. **按条件选择实现（这里的关键）**
   ```python
   if config.driver_mode == "cbb":
       cls._cbb_unavailable(...)
   return StubFrequencyMeter(...)
   ```
   `driver_mode` 决定走哪条路，"选择逻辑"集中在工厂里，而不是散落在各处。

4. **统一配置 / 统一注入**
   所有创建出来的对象都拿同一个 `cls._profile()`，保证配置一致；也方便统一打桩、统一日志/监控。

5. **便于扩展**
   以后实现 CBB 适配器，只改工厂里对应分支，**调用方零改动**。

6. **便于测试（依赖注入）**
   回忆 `DeviceManager(config_loader, factory=DriverFactory)`：默认用真工厂，测试时可传一个 `FakeFactory`，从而**注入假驱动、不接真实硬件**。

7. **用 classmethod 的好处**
   - 不用先 `DriverFactory()` 实例化就能用；
   - `cls` 让**子类可继承/覆盖**（比如 `TestDriverFactory(DriverFactory)` 改 `_profile` 或某个 create）；
   - 所有创建入口集中在一个命名空间下，命名清晰（`DriverFactory.create_power`）。

#### 模式归类

- 常说的 **"简单工厂 / 静态工厂"**：一个类里放若干 `create_xxx`，按参数返回不同实现；
- 它返回的是**接口类型的实例**，符合"面向接口编程"；
- 与"直接 new"相比，多了一层**间接性**，换来解耦、可替换、可测试。

#### 易错点

- **工厂自己不产生业务数据**：它只负责"造对象"，别把业务逻辑塞进工厂；
- **`stub_profile` 是类属性**：所有实例/调用共享，注意可变性与并发；
- **`cls.stub_profile or StubProfile()`** 每次调用若为 `None` 都会新建一个（不复用），需要复用要显式缓存；
- **CBB 分支直接抛异常**：说明该实现尚未完成，属于"占位/未实现"的显式失败，比静默返回 `None` 好；
- **不要滥用工厂**：如果只有一种实现、且创建很简单，直接构造即可，工厂反而增加复杂度。

### 20.9 "只用类属性"的配置类（`classmethod reset`）

```python
class ClockICDeviceInfo:
    """设备级配置，只使用类属性，通过 reset() 恢复默认值。"""

    Bomcode: str = ""
    frequency_meter_ip: str = ""
    ...
    boards: List[BoardConfig] = []

    @classmethod
    def reset(cls) -> None:
        cls.Bomcode = ""
        cls.frequency_meter_ip = ""
        ...
        cls.boards = []
        cls.driver_mode = "stub"
```

#### 你的两个判断都对

1. **`cls` 就是 `ClockICDeviceInfo` 这个类本身**（因为 `reset` 被 `@classmethod` 装饰，Python 自动把类传进来）；
2. **`reset()` 就是在把各个属性重新赋回默认值**。

区别只是：这里赋的不是**实例属性**，而是**类属性**（`cls.Bomcode = ...` 改的是类上的属性）。

#### 这个类的设计意图

- 类里所有字段都是**类属性**（定义在类体、没有 `__init__`）；
- 它被当作**"全局配置"**使用：整程序共用一份，随处可通过 `ClockICDeviceInfo.字段` 读写；
- `reset()` 是**全局复位**：把所有字段恢复默认，供"每次测试前重置"之类场景使用。

```python
ClockICDeviceInfo.driver_mode          # 'stub'
ClockICDeviceInfo.driver_mode = "cbb"  # 改的是"类属性"→ 全局生效
ClockICDeviceInfo.reset()              # 全部恢复默认
```

#### 与"实例配置"的关键区别（易踩坑）

```python
info = ClockICDeviceInfo()

# 通过【类】赋值 → 改全局
ClockICDeviceInfo.driver_mode = "cbb"
print(ClockICDeviceInfo.driver_mode)   # 'cbb'

# 通过【实例】赋值 → 只在实例上新建属性，遮蔽类属性，不改全局
info.driver_mode = "stub"
print(info.driver_mode)                # 'stub'
print(ClockICDeviceInfo.driver_mode)   # 'cbb'（全局没变！）
```

- 要改全局，必须 `ClockICDeviceInfo.x = ...` 或类方法里 `cls.x = ...`；
- `info.x = ...` 改的是**实例自己的**属性，和全局无关。

#### 这种写法的优缺点

优点：

- **访问简单**：无需传对象，任何地方 `ClockICDeviceInfo.xxx` 直接读；
- **全局唯一**：适合"整机一套配置"的场景；
- **`reset` 明确**：一键恢复默认，测试/换产品时方便。

缺点/注意：

- **全局可变状态**：所有代码/线程共享，**不是线程安全**的，并行测试要小心；
- **实例赋值会遮蔽类属性**，容易造成"我明明改了却不生效/只改了自己"的困惑；
- **`boards: List[BoardConfig] = []` 是可变类属性**：谁直接 `ClockICDeviceInfo.boards.append(...)` 就改了全局；`reset` 里 `cls.boards = []` 是**重新绑定一个新列表**，这步是对的，但要确保没人持有旧列表引用；
- **`reset` 需手写所有字段**：新增字段容易漏改，维护成本高。可用"默认值字典 + 循环赋值"或 dataclass 减少重复：
  ```python
  _DEFAULTS = {"Bomcode": "", "driver_mode": "stub", ...}
  @classmethod
  def reset(cls):
      for k, v in cls._DEFAULTS.items():
          setattr(cls, k, v)
  ```
- **子类调用 `reset`**：`cls` 是子类，会在子类上重新赋值、遮蔽父类属性，注意语义。

#### 小结

- `cls` = 类本身 → `reset` 改的是**类属性（全局配置）**；
- 这是"用类当全局配置命名空间"的写法，靠 `@classmethod` 提供全局复位；
- 想改全局用**类名/`cls`**赋值，用**实例**赋值只会遮蔽、不改全局。

### 20.10 `stub_profile: Optional[StubProfile] = None` 到底赋值了吗

**赋值了，值是 `None`。** 这一行同时做了两件事：

- `: Optional[StubProfile]`：**类型注解**；
- `= None`：**赋值**，在类上创建了一个**类属性** `stub_profile`，当前值为 `None`。

```python
class DriverFactory:
    stub_profile: Optional[StubProfile] = None

DriverFactory.stub_profile          # None  ← 确实存在，值为 None
DriverFactory.stub_profile is None  # True
hasattr(DriverFactory, "stub_profile")   # True
```

#### 关键：`x: T` 和 `x: T = 值` 完全不同

| 写法 | 是否创建属性 | 含义 |
|---|---|---|
| `x: T`（只有注解）| ❌ 不创建 | 只在 `__annotations__` 里留个类型记录 |
| `x: T = None` | ✅ 创建，值为 `None` | 注解 + 赋默认值 |
| `x: T = 100` | ✅ 创建，值为 `100` | 注解 + 赋具体值 |

```python
class A:
    only_anno: int              # 只有注解
    with_none: int = None       # 注解 + 赋值

A.only_anno        # ❌ AttributeError: type object 'A' has no attribute 'only_anno'
A.with_none        # None  ✅
A.__annotations__  # {'only_anno': int, 'with_none': int}（两者都记录在注解里）
```

**注意**：`A.__annotations__` 里两者都有，但**只有带 `=` 的才是真正存在的属性**。

#### 在 dataclass 里这个区别另有含义

```python
@dataclass
class D:
    a: int            # 没有默认值 → 必填字段，必须传
    b: int = None     # 有默认值 → 可不传，默认 None
```

- dataclass 会**读取注解来生成 `__init__`**，有没有 `=` 决定该字段**有没有默认值**；
- 但 `DriverFactory` 是**普通类**，不是 dataclass，所以这里 `= None` 就只是"类属性默认值"。

#### 回到 `DriverFactory`

```python
@classmethod
def _profile(cls) -> StubProfile:
    return cls.stub_profile or StubProfile()
```

- 初始 `cls.stub_profile` 是 `None`（假值），所以 `_profile()` 会 **new 一个默认 `StubProfile`**；
- 若外部先设置过 `DriverFactory.stub_profile = StubProfile(...)`，则返回它（`or` 左边为真）；
- 也就是说，它**有一个"As None 的默认状态"，等外部注入配置**：
  ```python
  DriverFactory.stub_profile = StubProfile(connect_ok=False, latency_ms=200)
  ```

#### 易错点

- **以为 `x: T` 会创建属性**：不会，只有注解；
- **以为 `= None` 是"没赋值"**：它是明确赋了 `None`；
- `Optional[StubProfile] = None` 类型上自洽（允许 None）；若是 `StubProfile = None`，运行时能跑但类型检查器会警告；
- 普通类的 `= None` 是**类属性共享**，通过实例赋值会变成实例属性（见 20.9）。

### 20.11 `def __init__(self, **config)`：参数被收进一个 dict

```python
class CarrierBoardBase(ABC):
    def __init__(self, **config):
        self.ip_address = config.get("ip", config.get("ip_address"))
```

**是的**：`**config` 会把**调用时传入的所有"关键字参数"收集成一个 `dict`**，变量名就叫 `config`。

```python
board = CarrierBoardBase(ip="192.168.1.10", port=502, slave=1)
# 此时 __init__ 里：
# config == {"ip": "192.168.1.10", "port": 502, "slave": 1}   ← 一个 dict
```

所以 `config.get("ip", ...)` 就是在**这个字典里按键取值**（回顾 16.6.2）。

#### `*args` 和 `**kwargs` 的区别

| 写法 | 收集什么 | 得到的类型 |
|---|---|---|
| `def f(*args)` | 多余的**位置参数** | `tuple` |
| `def f(**kwargs)` | 多余的**关键字参数** | `dict` |
| `def f(*args, **kwargs)` | 两者都收 | tuple + dict |

本例只有 `**config`，所以：

- ✅ 只能用**关键字**传：`CarrierBoardBase(ip="x", port=1)`；
- ❌ 传位置参数会报错：`CarrierBoardBase("x", 1)` → `TypeError`（位置参数无处接收）；
- 参数名 `config` 只是变量名，叫 `**cfg`/`**kwargs` 都行。

#### 如果想传入一个现成的 dict

不能直接传字典本身，要**用 `**` 解包**：

```python
cfg = {"ip": "192.168.1.10", "port": 502}

# ❌ 错：把整个 dict 当成一个位置参数 → TypeError
CarrierBoardBase(cfg)

# ✅ 对：把 dict 的键值解包成关键字参数
CarrierBoardBase(**cfg)
```

#### 这种写法的特点

- **灵活**：参数数量/名字不固定，docstring 里说明支持 `ip/port/slave/timeout/server/logic_clk_hz` 等；
- **不校验**：传了不认识的键不会报错，只是没人用；缺失的键用 `.get` 兜底；
- **可读性/安全性弱**：拼错键名不会立刻报错，比显式参数更容易出错；
- 适合"配置项很多且大多可选"的场景，但关键参数最好用显式签名或做校验。

#### 易错点

- **`**config` 只收关键字参数**，位置参数会 `TypeError`；
- **传 dict 要加 `**`**，否则会把整个 dict 当位置参数；
- **`config` 是新建的 dict**，在 `__init__` 里改它不会影响调用方的 dict；
- **不会自动校验键名**，拼错键只会静默取到默认值；
- 若同时有 `def f(a, **config)`，`a` 是显式参数，其余关键字才进 `config`。

### 20.12 类没写 `__init__`，实例化得到什么

```python
class RegisterExecutor:
    """没有定义 __init__"""

executor = RegisterExecutor()
```

**得到的仍然是 `RegisterExecutor` 的一个正常实例**——`__init__` 不是必须的。

#### 实例化时到底发生了什么

1. `RegisterExecutor()` 调用类（背后是 `__new__`）**创建一个新对象**；
2. 再调用 `__init__` 初始化它。 **没写 `__init__` 时，用的是从父类继承来的**（最终是 `object.__init__`），它**什么也不做**；
3. 返回这个实例，赋给 `executor`。

```python
print(type(executor))                 # <class 'RegisterExecutor'>
print(isinstance(executor, RegisterExecutor))  # True
print(executor is RegisterExecutor)   # False（实例 ≠ 类）
print(executor.__dict__)              # {}  实例上没有自己的属性
```

所以"实例化的是什么"：**是 `RegisterExecutor` 类的实例对象**，只是**没有经过自定义初始化**，初始状态下没有实例属性。

#### 没有 `__init__` 时，属性和方法从哪来

- **类属性**：定义在类体里的属性，实例可以直接读：
  ```python
  class RegisterExecutor:
      DEFAULT_TIMEOUT = 5
  e = RegisterExecutor()
  print(e.DEFAULT_TIMEOUT)     # 5（读的是类属性）
  ```
- **方法**：照常调用，`self` 自动绑定：
  ```python
  class RegisterExecutor:
      def run(self): return "ok"
  RegisterExecutor().run()     # "ok"
  ```
- **实例属性**：可以运行时动态添加：
  ```python
  e.extra = 1
  print(e.__dict__)            # {'extra': 1}
  ```

#### 没写 `__init__` 但传参数会怎样

```python
class RegisterExecutor:
    pass

RegisterExecutor()        # ✅ 正常
RegisterExecutor(1)       # ❌ TypeError: RegisterExecutor() takes no arguments
```

因为默认的 `object.__new__/__init__` 不接受多余参数。要能传参，就得自己写 `__init__`（或继承一个有 `__init__` 的父类）。

#### 继承的情况

- 若父类定义了 `__init__`，子类没写，则**沿用父类的 `__init__`**：
  ```python
  class Base:
      def __init__(self, x): self.x = x
  class Sub(Base):
      pass
  Sub(10).x        # 10（用了 Base.__init__）
  ```
- 若父类也没有，就到 `object.__init__`。

#### 抽象类例外

如果这个类是 `ABC` 且还有**未实现的抽象方法**，那么**即使没写 `__init__` 也不能实例化**：

```python
from abc import ABC, abstractmethod
class Reg(ABC):
    @abstractmethod
    def run(self): ...
Reg()    # ❌ TypeError: Can't instantiate abstract class Reg
```

`RegisterExecutor()` 能实例化，说明它要么没抽象方法，要么已全部实现。

#### 小结

- **`__init__` 可有可无**；没有就用继承来的（默认什么都不做）；
- `executor = RegisterExecutor()` 依然得到**该类的一个实例**；
- 初始没有实例属性，类属性/方法照常可用；
- 要初始化状态、接收参数、建立内部对象，才需要自己写 `__init__`。

---
