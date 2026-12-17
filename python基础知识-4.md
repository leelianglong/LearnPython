## 11. Flask 的 `@setupmethod`

### 11.1 是什么

`@setupmethod` **不是 Python 标准库的东西**，而是 **Flask 内部的装饰器**（定义在 `flask.app` / `flask.sansio.app` 里），用于标记"**只能在应用启动前调用的配置类方法**"。

```python
@setupmethod
def before_request(self, f):
    self.before_request_funcs.setdefault(None, []).append(f)
    return f
```

`before_request` 只是众多被标记的方法之一，`route`、`add_url_rule`、`after_request`、`register_blueprint`、`errorhandler` 等也都是 setup 方法。

### 11.2 作用一句话

**守卫：这些方法必须（且只能）在"应用还没开始处理第一个请求"之前调用**；一旦应用已经跑起来（`_got_first_request` 为真 / 初始化已完成），再调用就抛 `AssertionError`。

```python
app.before_request(fn)          # 启动前：正常注册
app.run()                       # 开始服务
app.before_request(fn2)         # ❌ 抛 AssertionError：setup 已完成
```

### 11.3 原理（简化实现）

```python
from functools import update_wrapper

def setupmethod(f):
    def wrapper_func(self, *args, **kwargs):
        self._check_setup_finished(f.__name__)   # 核心：检查是否还能改
        return f(self, *args, **kwargs)
    return update_wrapper(wrapper_func, f)
```

`_check_setup_finished` 大致是：

```python
def _check_setup_finished(self, f_name):
    if self._got_first_request:
        raise AssertionError(
            f"The setup method '{f_name}' can no longer be called on the "
            f"application. It has already handled its first request, any "
            f"changes will not be applied consistently."
        )
```

即：**用一层 wrapper 在真正执行前插入"阶段检查"**，正是上一节讲的装饰器模式。

### 11.4 为什么要这样限制

1. **一致性**：路由表、请求钩子等在第一个请求后已被读取/缓存，再改会导致"部分请求用旧配置、部分用新配置"；
2. **线程安全**：服务启动后多线程并发处理请求，动态改全局结构会出竞态；
3. **尽早暴露错误**：与其静默不生效，不如直接报错，逼你把注册放在启动之前。

### 11.5 和普通装饰器的关系

`@setupmethod` 套在 `before_request` 这个"注册方法"上，而**你用 `@app.before_request` 装饰自己的函数**时，实际发生的是：

```python
@app.before_request      # 调用 app.before_request(your_fn)
def your_fn(): ...
# 等价于 your_fn = app.before_request(your_fn)
```

- 外层 `@setupmethod` 保护的是 `app.before_request` **这个注册动作**（不能在启动后注册）；
- 内层 `@app.before_request` 才是**把你的函数登记进钩子列表**。

### 11.6 易错点

- 别把 `@setupmethod` 当成标准库能直接 import 的工具，它是 Flask 私有实现，**只用于理解框架，不要在自己的代码里依赖**；
- 报错 `The setup method 'xxx' can no longer be called...` 通常意味着**在请求处理期间（或启动后）又动态注册了路由/钩子**；
- 想"运行时开关某逻辑"，不要改钩子注册，应在钩子函数**内部**用条件判断。

---

## 12. `api.model(...)` 与 Flask-RESTX 的 `fields`

### 12.1 `model` 是 Flask 的函数吗

**不是。** Flask 核心（`flask.Flask`）**没有** `.model` 方法，也没有 `fields`。

```python
api = Api(app)                 # 这里的 api 是 Flask-RESTX 的 Api，不是 Flask 本身
comrst = api.model("CommonResult", {...})
```

- 若 `api` 是真正的 `Flask()` 实例，`api.model(...)` 会直接 `AttributeError`；
- 能用 `api.model`，说明 `api` 是 **Flask-RESTX（或 Flask-RESTPlus）的 `Api` 对象**；
- `fields` 来自 `flask_restx.fields`（旧版为 `flask_restplus.fields`）。

```python
from flask import Flask
from flask_restx import Api, Resource, fields

app = Flask(__name__)
api = Api(app)                 # Api 包装 Flask app
```

### 12.2 `api.model` 干什么

`Api.model(name, model_dict)` 用来**定义/注册一个数据结构模型（schema）**，返回一个模型对象：

```python
comrst = api.model(
    "CommonResult",                        # 模型名：出现在 Swagger 文档的 Definitions 里
    {
        "result": fields.Boolean(required=True, description="返回值=[true, false]"),
        "value":  fields.Raw(required=True, description="返回结果=[String, List, Dict]"),
        "info":   fields.Raw(required=True, description="失败时错误信息"),
    },
)
```

拆解：

| 部分 | 含义 |
|---|---|
| `"CommonResult"` | 模型名，Swagger 文档里显示的定义名，需**唯一** |
| 字典的键 | 字段名（JSON 里的 key）|
| `fields.Xxx(...)` | 字段类型 + 约束 + 描述 |
| `required=True` | 文档/校验层面标记必填 |
| `description` | 写进 Swagger 的字段说明 |

这个模型本身**不存数据**，只是"形状描述"，用于：
1. **生成 Swagger 文档**（字段、类型、必填、说明）；
2. **序列化/反序列化**（配合 `@api.marshal_with`、`@api.expect`、`api.marshal`）。

### 12.3 常见 `fields` 类型

| 字段 | 对应类型 |
|---|---|
| `fields.String` | str |
| `fields.Integer` | int |
| `fields.Boolean` | bool |
| `fields.Float` | float |
| `fields.List(fields.String)` | 列表 |
| `fields.Nested(other_model)` | 嵌套模型 |
| `fields.Raw` | 任意 JSON 值（不做类型约束）|

> `fields.Raw` 常用于"返回值形态不固定"的字段（如本项目 `value` 可能是 String/List/Dict），相当于"放行、不校验具体类型"。

### 12.4 怎么用这个模型

```python
@api.route("/read")
class Read(Resource):
    @api.marshal_with(comrst)              # 返回值按模型序列化，并进文档
    def get(self):
        return {"result": True, "value": 123, "info": ""}
```

- `@api.marshal_with(model)`：把方法返回的 dict **按模型过滤/序列化**后输出（模型没定义的字段会被丢掉）；
- `@api.expect(model)`：声明"请求体/参数是这个模型"，用于校验与文档；
- `api.marshal(data, model)`：手动序列化。

### 12.5 易错点

- **别把 Flask 和 Flask-RESTX 搞混**：`model`/`fields`/`marshal_with` 都是 RESTX 扩展，不是 Flask 内置；
- **`fields.Raw` 不做类型校验**：想要严格类型，用 `String/Integer/...`；
- **模型名重复**会报错或覆盖，一个 `Api` 内模型名要唯一；
- **`marshal_with` 会按模型裁剪字段**：返回里多出来的 key 不会出现在响应中；
- 老项目用 **Flask-RESTPlus**（已停止维护），导入路径是 `flask_restplus`，但用法基本一致。

### 12.6 `@ns_tu.expect(...)` 和 `@ns_tu.marshal_with(...)` 是什么

两者都是 **Flask-RESTX（`Namespace` / `Api` 对象）提供的装饰器**，本质是"**带参数的装饰器**"（回顾 10.4 的三层结构）。

```python
class CommonTest(Resource):
    @ns_tu.expect(stop_info)          # 声明：请求体/输入的模型
    @ns_tu.marshal_with(comrst)       # 声明：返回值的模型
    def delete(self):
        ...
```

| 装饰器 | 作用 |
|---|---|
| `@ns_tu.expect(model)` | 声明**输入**的形状：写进 Swagger 文档，让接口知道"请求体长这样"；可选校验（`validate=True`）|
| `@ns_tu.marshal_with(model)` | 声明**输出**的形状：把方法返回的 dict **按模型序列化**（只保留模型里的字段）并写进文档 |

### 12.7 `stop_info` / `comrst` 是参数吗

**是"装饰器的参数"，不是 `delete` 方法的参数。**

- `stop_info`、`comrst` 都是**模型对象**（`ns_tu.model(...)` / `api.model(...)` 的返回值）；
- 它们被**传给装饰器**：`expect(stop_info)`、`marshal_with(comrst)`；
- 被装饰的方法签名是 `def delete(self)`，**没有**多出 `stop_info` 参数；
- 请求里的真实数据要自己从 `api.payload` / `request` 取。

```python
# 概念上：
stop_info = ns_tu.model("StopInfo", {
    "uuid": fields.String(required=True, description="测试单元 uuid"),
})
comrst = api.model("CommonResult", {...})     # 见 12.1

@ns_tu.expect(stop_info)        # stop_info 作为参数传入装饰器
@ns_tu.marshal_with(comrst)     # comrst   作为参数传入装饰器
def delete(self):
    uuid = api.payload.get("uuid")            # 真实数据在这里取
```

> 注意：模型 ≠ 数据。`expect(stop_info)` 只是"说明/校验形状"，并不会把 `stop_info` 变成本次的请求数据。

### 12.8 两者组合时的行为

```python
@ns_tu.expect(stop_info)        # 外层：文档/输入
@ns_tu.marshal_with(comrst)     # 内层：包装返回值
def delete(self):
    ...
```

等价于：

```python
delete = ns_tu.expect(stop_info)(ns_tu.marshal_with(comrst)(delete))
```

- `marshal_with` 紧贴函数，负责把 `return {...}` 按 `comrst` 序列化；
- 返回的 dict 里 **模型没定义的字段会被丢弃**，所以 `{"result":..., "value":..., "info":...}` 必须与 `comrst` 的字段对得上；
- `info` 定义为 `fields.Raw`，因此可以塞嵌套 dict `{"cn":..., "en":...}`，不会被裁掉；
- `expect` 只影响文档与（可选）校验，**不改动函数参数**。

### 12.9 易错点

- **装饰器必须带括号**：`@ns_tu.expect(stop_info)` 对；写成 `@ns_tu.expect` 会把函数当模型传进去，错；
- **`expect` 默认不做严格校验**：它主要负责文档；要校验需 `@ns_tu.expect(model, validate=True)`（且受 RESTX 校验能力限制）；
- **`api.payload` 依赖 JSON 请求体**：DELETE 带 body 时，客户端要发 `Content-Type: application/json`，否则 `payload` 可能为 `None`；
- **`marshal_with` 会裁剪字段**：返回多了没用，返回少了（模型必填字段缺失）可能得到 `None` 或报错；
- `api.payload` 与 `ns_tu.payload` 用法类似，注意项目里到底用的是 `Api` 还是 `Namespace` 的方法。

---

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
