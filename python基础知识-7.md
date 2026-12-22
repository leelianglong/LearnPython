
## 21. `Callable`：可调用对象类型

`Callable` 是 `typing` 提供的**可调用对象类型提示**，用来标注"这个参数/变量可以被调用"，类似 C 的函数指针，但更宽泛。

```python
from typing import Callable

f: Callable[[], int]              # 无参，返回 int
g: Callable[[int], str]           # 接收 1 个 int，返回 str
h: Callable[[int, str], bool]     # 接收 int 和 str，返回 bool
i: Callable[..., SlotResult]      # 参数不限，返回 SlotResult
```

语法：`Callable[[参数类型列表], 返回值类型]`。

### 21.1 哪些对象算 `Callable`

只要实现了 `__call__()` 就能加括号调用，因此都算：

```python
def measure(slot): ...            # 普通函数
task = lambda slot: ...           # lambda
task = flow.measure_slot          # 绑定方法（自带 self）
class Worker:
    def __call__(self, slot): ... # 实现 __call__ 的实例
from functools import partial
task = partial(flow.measure_slot, board=board)   # 预绑定部分参数
```

所以 Python 的 `Callable` 比 C 函数指针更宽：它可以自带闭包变量、绑定 `self`、对象状态、`partial` 预绑定参数。

### 21.2 与 C 函数指针对比

| 对比项 | C 函数指针 | Python `Callable` |
|---|---|---|
| 本质 | 函数地址 | 可调用对象引用 |
| 能否带状态 | 一般不能 | 可以（闭包/对象/绑定方法） |
| 签名检查 | 编译期强约束 | 仅类型提示，运行时不强制 |
| 能否指向对象 | 不能 | 可以（实现 `__call__`） |
| 常见用途 | 回调、注册表、策略 | 回调、线程池任务、策略、依赖注入、装饰器 |

### 21.3 易错点

- **类型提示不校验**：`task("not int")` 运行时不一定立刻报错，靠 IDE / mypy / pyright 检查；
- **不要用 `isinstance(x, Callable)` 做运行时判断**：用内置 `callable(x)`；
- **参数/返回值要匹配**：标注接收 `int` 就别传字符串，否则属类型错误。

---

## 22. 闭包（Closure）

闭包 = **内层函数 + 内层函数引用的外层变量**。

> 嵌套函数引用了外层函数的局部变量，且这个内层函数在外部仍可使用；Python 把这些被引用的变量保存在"单元格（cell）"里，与内层函数一起构成闭包。

```python
def make_multiplier(n):
    def multiply(x):
        return x * n      # n 是外层变量（自由变量）
    return multiply

double = make_multiplier(2)   # double 指向 multiply，记住 n=2
triple = make_multiplier(3)   # 另一份独立闭包，记住 n=3
print(double(5), triple(5))   # 10 15
```

### 22.1 形成条件

1. 存在嵌套函数；
2. 内层函数引用了外层函数的局部变量；
3. 内层函数在外层返回后仍然存活（被返回/保存/当回调）。

没有引用外层局部变量的内层函数没有闭包，其 `__closure__` 为 `None`。

### 22.2 捕获的是变量绑定，不是当时的值

```python
def outer():
    value = 10
    def inner():
        return value
    value = 20
    return inner

print(outer()())   # 20，不是 10
```

### 22.3 循环中的闭包陷阱

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])   # [2, 2, 2]，共享同一个 i
```

修复一：默认参数在定义时绑定当前值：

```python
funcs = [lambda i=i: i for i in range(3)]   # [0, 1, 2]
```

修复二：用工厂函数为每次循环创建独立作用域：

```python
def make_func(i):
    return lambda: i
funcs = [make_func(i) for i in range(3)]    # [0, 1, 2]
```

### 22.4 `nonlocal`：在内层重新赋值外层变量

```python
def make_counter():
    count = 0
    def counter():
        nonlocal count
        count += 1
        return count
    return counter
```

不写 `nonlocal` 会因 `count += 1` 把 `count` 当作局部变量而报 `UnboundLocalError`。

| 关键字 | 作用 |
|---|---|
| 不写 | 只读外层变量，不能重新绑定 |
| `nonlocal` | 修改外层函数作用域中的变量 |
| `global` | 修改模块级全局变量 |

### 22.5 查看闭包

```python
double = make_multiplier(2)
double.__closure__[0].cell_contents     # 2
double.__code__.co_freevars             # ('n',)
```

### 22.6 注意

- 闭包会**延长被引用对象的生命周期**（可能延迟回收）；
- 类作用域不是闭包作用域，方法里不会闭包捕获类属性，要用 `self.value` / `Demo.value`；
- 闭包常作为 `Callable` 传入线程池：任务函数捕获 `self`、`flow` 等，调用时只需再传 `slot`。

---

## 23. 异常处理：`raise` / `try-except` / 自定义异常

### 23.1 `raise` 执行后，后面代码还执行吗

```text
raise 一旦执行
  -> 当前正常流程立即中断
  -> 同级后续代码跳过
  -> 异常沿调用栈向上传播
```

但要注意：

- `finally` 仍会执行；
- `with` 的 `__exit__()` 仍会执行；
- 被 `try/except` 捕到后，从对应 `except` 继续执行；
- 子线程里的 `raise` 只中断该线程，主线程不自动中断；
- 一直没被捕获则当前线程退出并打印 traceback。

```python
def test():
    print("A")
    raise ValueError("出错了")
    print("B")      # 不执行

try:
    test()
except ValueError:
    print("C")      # 执行
print("D")          # 执行
```

跨函数、循环中同理：`raise` 会跳出当前函数/循环。线程池里 worker 的异常被存进 `Future`，主线程调用 `future.result()` 时才重新抛出。

`raise` 与 `raise exc`：`except` 里单独 `raise` 表示**原样重抛当前异常**；`raise exc` 是重抛指定异常对象。

`finally` 里写 `return` 会覆盖异常（异常不再传播），应避免。

### 23.2 `try` 的组合

`try` 后必须至少有一个 `except` 或 `finally`；`else` 只能与 `except` 搭配。

- `try / except`：最常见；
- `try / except / else`：`else` 在 try 无异常时执行；
- `try / except / finally`：`finally` 无论如何都执行；
- `try / finally`：没有 `except` 也合法，异常不吞，清理后继续向上抛。

要点：多个 `except` 自上而下匹配，**第一个匹配生效**；裸 `except:` 会捕获一切（含 `KeyboardInterrupt`），不推荐；`finally` 里避免 `return`。

### 23.3 异常捕获与"返回值判断"是两回事

| 机制 | 处理对象 | 触发条件 |
|---|---|---|
| `try/except` | 异常（exception） | 内部 `raise`、除零、KeyError、网络错误等，控制流中断 |
| `if not ret["result"]` | 返回值中的业务失败 | 函数正常返回 `{"result": False}`，没抛异常 |

两者互补、不能互相替代：只 `return {"result": False}` 不会触发 `except`；抛异常时没有正常返回值。

常见做法是：用一层包装把"异常"收敛成统一的"返回值"，调用方只按返回值判断，但异常与业务失败仍是两种来源。

### 23.4 自定义异常怎么被"识别"

不是系统自动识别，而是业务代码在条件成立时**显式 `raise`**，然后沿调用栈冒泡，由 `except` 按**异常类型**匹配。

- `ZeroDivisionError`、`IndexError` 等：解释器自动抛出；
- `TemperatureAlarmInterrupt` 等：业务代码检测到条件后手动 `raise`。

`except` 能匹配，本质是做"异常对象是否是某类或子类"的类型判断（类似 `isinstance`）。若没被专门捕获，会被外层 `except Exception` 兜住。

**异常捕获顺序：具体在前、宽泛在后**，否则具体异常永远轮不到。

```python
except TemperatureAlarmInterrupt as exc:   # 最具体
except TestStoppedError:                   # 次具体
except Exception as exc:                   # 兜底
```

### 23.5 为什么异常都定义成 class

因为 Python 里**异常就是 `BaseException` 的子类**，`raise` / `except` 围绕"类型"工作：

1. 可按类型精确捕获；
2. 可形成继承体系（基类统一处理 + 具体异常单独处理）；
3. 可携带结构化数据（如 `alarms`、`reason`）；
4. 可定制 `__str__`，打印更可读；
5. 名字即语义，新增错误只需加类。

只定义名称通常够用，父类 `Exception` 已提供消息保存、`__str__`、traceback；需要携带字段或定制打印时再加属性/方法。

### 23.6 异常日志写在哪里

**不要写在异常类的 `__init__` 里**（可能创建但不 raise、catch 后 re-raise 导致重复日志、缺少上下文，且把数据与副作用混在一起）。

正确做法：**在捕获并处理它的地方打日志**，那里有上下文。

```python
try:
    ...
except ChipNotOnlineError as exc:
    self.logger.error("芯片在位检查失败: %s", exc)
    return self._to_framework_result(OpResult.err(str(exc)))
```

需要堆栈用 `self.logger.exception(...)` 或 `logger.error(..., exc_info=True)`。

分层建议：异常类只做"类型 + 数据载体"；抛出点只 `raise`；捕获点记日志并决策；最外层兜底 `except Exception`，保证打日志、回调平台。

### 23.7 `except ... as ...` 说明

`as exc` 是把**捕获到的异常实例**绑定到局部变量 `exc`，不是给类型取别名。

| 写法 | 是否捕获 | 能否访问异常对象 |
|---|---|---|
| `except TestStoppedError:` | 是 | 否 |
| `except TestStoppedError as exc:` | 是 | 是 |

`except Exception as exc` 可兜底所有继承自 `Exception` 的普通异常，但抓不到 `KeyboardInterrupt`、`SystemExit` 等直接继承 `BaseException` 的异常。

---

## 24. 类属性 / 实例属性、`__new__` 与单例

### 24.1 类属性 vs 实例属性

- 直接写在类里的叫**类属性**，属于"类"，所有实例共享一份；
- 写在 `__init__` 里的 `self.xxx` 叫**实例属性**，属于"每个实例"，各有一份。

| 对比项 | 类属性（写在类里） | 实例属性（`self.xxx`） |
|---|---|---|
| 归属 | 类本身 | 某个具体实例 |
| 存储位置 | 类的 `__dict__` | 实例的 `__dict__` |
| 创建时机 | 类定义时创建一次 | 实例化时（执行到 `__init__`） |
| 数量 | 全类一份 | 每个实例各一份 |
| 共享性 | 所有实例共享 | 实例之间互不影响 |
| 访问方式 | `实例.attr` / `类.attr` 都可 | 只能 `实例.attr` |
| 适合放什么 | 常量、类级别共享状态 | 每个对象独有的状态 |

属性查找顺序：`实例.__dict__` → `类.__dict__` → 父类；实例自己一旦有同名属性就会"遮蔽"类属性。

#### 可变类属性被所有实例共享（常见坑）

```python
class A:
    items = []          # 类属性，所有实例共享同一个 list

a1, a2 = A(), A()
a1.items.append(1)
print(a2.items)         # [1]  —— a2 也受影响
a1.items = [9]          # 赋值：在 a1 上新建实例属性，遮蔽类属性
print(A.items, a2.items)  # [1] [1]  —— 类和 a2 仍是旧 list
```

记忆要点：`self.x = ...` 永远是"赋值给实例"并遮蔽同名类属性；`self.x.append(...)` 若无实例属性，则改的是共享的类属性对象。

### 24.2 `__new__` 与 `__init__`

| 对比项 | `__new__(cls)` | `__init__(self)` |
|---|---|---|
| 职责 | 创建/分配对象并返回实例 | 初始化已创建的实例 |
| 调用顺序 | 先调用 | 后调用 |
| 第一个参数 | `cls`（类本身） | `self`（实例） |
| 返回值 | 必须返回一个实例 | 必须返回 `None` |
| 是否每次都执行 | 每次调用类都执行 | 只要 `__new__` 返回的是本类实例就执行 |
| 典型用途 | 单例、不可变类型、控制实例创建 | 设置实例属性、初始化状态 |

对象创建近似于：

```text
obj = Cls.__new__(Cls)      # 先创建
if isinstance(obj, Cls):
    obj.__init__()          # 再初始化
```

### 24.3 用 `__new__` 实现单例

```python
def __new__(cls):
    if not hasattr(cls, "_instance"):          # 第一次判断
        with cls._instance_lock:               # 加锁
            if not hasattr(cls, "_instance"):  # 双重检查，防并发重复创建
                cls._instance = object.__new__(cls)
    return cls._instance                       # 永远返回同一个实例
```

注意：**单例只保证"同一个对象"，不阻止 `__init__` 重复执行**。每次 `GlobalData()`，`__new__` 返回同一实例后 `__init__` 仍会再跑一遍；若只想初始化一次，需在 `__init__` 里加标志位，或把初始化放进 `__new__`。

### 24.4 通过实例访问类属性

`global_inst` 是实例，不是类名；`global_inst.request_uuid_records` 是"实例访问类属性"：

- `request_uuid_records = []` 定义在类上，被所有实例共享；
- 查找顺序：实例 `__dict__` → 类 `__dict__` → 基类；实例没有该名字时取类属性；
- 若写 `global_inst.request_uuid_records = ...` 是**赋值**，会在实例上新建属性遮蔽类属性；此后用 `GlobalData.xxx` 访问仍是原类属性。

### 24.5 模板方法模式：基类定流程、子类重写钩子

子类**不是必须**重写父类方法。`do_init/do_test/do_exit` 被重写，是因为子类有具体事务要定制，而非语言强制。

- 基类 `run()` 固定流程（init → test → exit），通过 `self.do_xxx()` 动态调用钩子；
- 子类按需重写钩子，不必重写就自动继承父类实现；
- 基类 `do_test/do_exit` 可以是空实现（直接返回成功字典），所以"父类有"不构成"子类必须实现"的义务；
- 若子类重写了却忘了 `super()`，会丢掉基类行为；若刻意完全替换也可不调，但要自行保证父类不变量仍成立。

---

## 25. 切片与 `in` 成员测试

### 25.1 切片 `list[a:b]`

- 左闭右开：`lst[a:b]` 取 `a <= i < b` 的元素；省略 `a` 从头，省略 `b` 到结尾；
- `lst[50:]` = 从下标 50 到末尾（即第 51 个元素起）；
- 长度 ≤ 50 时返回**空列表 `[]`**，不报错；
- 切片读取会**创建新列表（浅拷贝）**。

```python
records = records[50:]     # 丢掉最旧的 50 条，保留后半段
```

### 25.2 `in` 是成员测试运算符

`in` 返回 `True/False`。**不同容器的语义不同**：

| 容器 | `x in 容器` 判断的是 |
|---|---|
| `dict` | **键（key）**，不是值 |
| `list` / `tuple` / `set` | 元素 |
| `str` | 子串（如 `"ab" in "abc"` 为 True） |

```python
if self.uuid in global_inst.testunit_stop_flag:   # 判断 key 是否存在
    ...

# 等价于
self.uuid in global_inst.testunit_stop_flag.keys()
```

底层调用对象的 `__contains__`；没有则回退为迭代比较。查值用 `d.values()`，查键值对可用 `any(k == ... for k, v in d.items())`。`dict` 的 key 必须可哈希，字符串没问题。

---

## 26. 字符串格式化与类型转换

### 26.1 三种字符串格式化

```python
"A=%s, B=%s" % (a, b)          # 旧式 printf 风格
"A={}, B={}".format(a, b)      # str.format
f"A={a}, B={b}"                # f-string（3.6+，推荐）
```

`%` 只是其中一种，不是打印/拼串的唯一手段：

- 多个参数必须包成元组：`"%s,%s" % (a, b)`；
- 单个参数可写：`"%s" % x`；
- 字典占位：`"%(name)s" % {"name": v}`；
- 占位符数量必须与参数个数一致，否则报错；
- 相邻字符串字面量会自动拼接成一个，再整体做 `%` 运算。

`"...".format(x)` 会把 `x` 用 `str()` 转成字符串填入 `{}`。

### 26.2 Python 变量没有"写在名字上的类型"

```python
log_info = "do_init() return : {}".format(ret0)
```

这行同时完成"**定义（绑定）+ 初始化**"，`log_info` 是局部变量并赋了初值。它**有类型**（此刻是 `str`），只是 Python 不在变量名上写类型——类型属于"值"而不属于"变量名"，可用 `type(log_info)` 验证。之后 `log_info = 123` 也合法，类型随当前值变化，这就是动态类型。需要提示可写 `log_info: str = ...`，但运行时不强制。

### 26.3 `int(x)` 不是 C 的 `(int)x`

`int(...)` 是内置**构造函数**，返回一个新的 `int` 对象，语义比 C 的强转更丰富：

```python
int(3.9)      # 3   （向零截断，与 C 的 (int) 一致）
int(-3.9)     # -3  （不是向下取整的 -4；math.floor(-3.9) 才是 -4）
int("123")    # 123 （C 不存在这种字符串解析）
int("3.9")    # ValueError
int(True)     # 1
```

要点：

- 对 `float` 向零截断；对 `str` 是**解析**，失败抛 `ValueError`；
- Python `int` 是**任意精度**，不会像 C 那样 32/64 位溢出；
- 若对象实现 `__int__` / `__index__`，`int(obj)` 会调用它。

---

## 27. `__file__` 与 `pathlib.Path.parent`

`parent` 每加一个就**向上退一级目录**：

```python
Path(__file__).resolve().parent.parent.parent
```

| 表达式 | 结果（示例） |
|---|---|
| `Path(__file__)` | `...\baseunit\global_data.py` |
| `.resolve()` | 转成绝对路径（并解析符号链接/`..`） |
| `.parent` | `...\baseunit`（文件所在目录） |
| `.parent.parent` | `...\IQC_CRISTAL-OSCILLATOR`（项目根） |
| `.parent.parent.parent` | 项目根的上一级 |

- `os.path.abspath(...)` 与 `Path(__file__).resolve()` 都在做"绝对化 + 规范化"，叠加有点冗余但无害；
- 3 个 `parent` 表示多退了一级，落到了项目根的父目录；想回到项目根用 2 个即可；
- 这种写法**强依赖文件所在目录层级**，文件移动/打包层级变化就会算到别的目录；更稳妥的是显式配置路径，或基于一个锚点文件（如 `pyproject.toml`）定位。

---

## 28. 线程池 `ThreadPoolExecutor`

### 28.1 为什么用线程池

直接用 `threading.Thread` 的缺点：

- 每次任务都**新建线程**，创建/销毁开销大；
- 线程数量**不可控**，任务一多就爆；
- 结果收集、异常传递、等待结束都要自己写。

线程池 = **固定数量的工作线程 + 任务队列 + 结果凭证（Future）**，线程复用、并发受限、统一管理。

### 28.2 原理

```text
submit(task) --> 工作队列(SimpleQueue) --> 空闲 worker 线程取任务执行
                      |
                      +--> 立即返回 Future（结果占位符）
```

1. 创建 `ThreadPoolExecutor(max_workers=N)` 时**不马上建 N 个线程**，而是按需创建，最多 N 个；
2. `submit(fn, *args)` 把任务包装成 work item 放进队列，返回 `Future`；
3. 空闲 worker 从队列取任务执行，执行完把结果/异常写进对应 `Future`；
4. 主线程用 `Future.result()` 阻塞取结果，或用 `as_completed()` 谁先完成先处理谁；
5. 线程**不销毁、复用**，任务做完回池里等下一个；
6. `shutdown()` / `with` 退出时通知 worker 结束并回收。

> **GIL**：同一进程内 Python 字节码同一时刻只有一个线程执行。所以线程池适合 **I/O 密集**（网络、串口、VISA、等待），**CPU 密集不会加速**（要用 `ProcessPoolExecutor`）。

### 28.3 核心 API

```python
from concurrent.futures import ThreadPoolExecutor, as_completed, wait

with ThreadPoolExecutor(max_workers=4) as executor:
    f1 = executor.submit(func, 1, x=2)   # 提交任务，返回 Future
    results = executor.map(func, items)  # 按输入顺序返回结果（惰性）
    for future in as_completed([f1]):    # 谁先完成先处理
        value = future.result()          # 取结果；异常在这里抛出
```

`max_workers` 不传时，3.8+ 默认 `min(32, os.cpu_count() + 4)`。

### 28.4 `Future` 是什么

`submit()` 返回的不是任务结果，而是 `Future`——一个"带锁和状态的结果容器/提货单"：

```text
Future 对象
  ├─ 任务状态：PENDING / RUNNING / FINISHED / CANCELLED
  ├─ 任务返回值：完成后保存 fn(*args) 的结果
  ├─ 任务异常：任务抛的异常也保存在 Future 中
  ├─ 等待条件：result() 用来等待完成
  └─ 完成回调：add_done_callback() 注册的函数
```

| 方法/属性 | 作用 |
|---|---|
| `result(timeout=None)` | 阻塞取结果；任务异常会重新抛出 |
| `exception()` | 取异常（没有则 None） |
| `done()` | 是否完成 |
| `cancel()` | 取消（**只有未开始的任务才有效**） |
| `add_done_callback(fn)` | 完成后自动回调 |

`Future` 是对象实例，不是字符串也不是业务数据；它的默认哈希按对象身份，所以可以当 dict 的 key。

### 28.5 `as_completed()` 与 `executor.map()` 的区别

```text
executor.map()：按输入顺序返回结果
as_completed()：按任务完成顺序产出 Future
```

- `as_completed(futures)` 输入一组 `Future`，返回迭代器，**谁先完成先产出谁**；
- 它不执行任务（任务已由 `submit()` 提交），也不直接返回结果，仍要 `future.result()`；
- 迭代取下一个时若没有已完成任务会等待，全部完成后结束；
- 任务异常不会由 `as_completed()` 抛出，而在 `future.result()` 时抛出。

多个任务耗时不同时，用 `as_completed()` 可以先处理先完成的，避免被最慢的拖住。若最终结果顺序要求稳定，可再按 slot 排序返回。

### 28.6 `with ThreadPoolExecutor(...) as executor` 的作用

`with` 保证代码块结束后线程池一定被关闭，等价于：

```python
executor = ThreadPoolExecutor(max_workers=...)
try:
    ...
finally:
    executor.shutdown(wait=True)
```

`__exit__()` 会调用 `shutdown(wait=True)`：不再接受新任务、等待已提交任务完成、回收 worker 线程；即使块内抛异常也会清理，再把异常继续向外抛（不会吞异常）。

`as executor` 拿到的是 **`ThreadPoolExecutor` 实例本身**（`__enter__()` 返回 `self`），不是任务结果、不是 `Future`、不是 worker 线程。代码块包含 `with` 下面**所有缩进的语句**，缩进结束或 `return`/异常时才离开 `with`。

### 28.7 典型用法（future 反查 slot）

```python
with ThreadPoolExecutor(max_workers=min(self.max_workers, max(1, len(slots)))) as executor:
    futures = {executor.submit(task, slot): slot for slot in slots}

    for future in as_completed(futures):
        slot = futures[future]        # as_completed 只给 Future，用 dict 反查 slot
        try:
            results[slot] = future.result()
        except TemperatureAlarmInterrupt as exc:
            alarm = exc
            self.stop_event.set()
            for pending in futures:
                pending.cancel()
```

要点：

- 并发上限 `min(配置 max_workers, 载板数量)`，worker 按需创建、复用，不固定绑定某个载板；
- **worker 线程的异常不会自动冒到主线程**，必须在 `future.result()` 处捕获，再在主线程 `raise`；
- `as_completed` 给的是 `Future`，需要用 `{future: slot}` 反查业务标识；
- 共享资源（载板/频率计）要加锁，线程池不提供数据同步；
- `results` 只由主线程写入，避免多个 worker 同时写同一个结果字典。

### 28.8 使用注意事项

1. **异常会被"吞"**：不调用 `result()/exception()` 就不知道任务失败；
2. **不要在池里再开大池**，容易线程爆炸，嵌套要限制；
3. **`cancel()` 只能取消还没开始的任务**，运行中的停不下来，要用事件/标志协作退出；
4. **Python 3.8 没有 `shutdown(cancel_futures=...)`**（3.9+ 才有），可用 `stop_event` 代替；
5. **共享可变状态要加锁**；
6. **阻塞调用仍占线程**：I/O 要设超时，否则 worker 被长期占住；
7. `with` 退出会 `shutdown(wait=True)`，**等待所有已提交任务结束**才返回。

### 28.9 与相近技术对比

| 技术 | 适用 | 特点 |
|---|---|---|
| `threading.Thread` | 少量长任务 | 手动管理，无复用 |
| `ThreadPoolExecutor` | 大量短任务、I/O 密集 | 复用线程、Future、限流 |
| `ProcessPoolExecutor` | CPU 密集 | 多进程绕过 GIL，开销大 |
| `asyncio` | 高并发 I/O | 单线程协程，需全链路 async |

一句话：**线程池就是"限量工人 + 任务队列 + 结果单"**；适合"多块载板并行、每板任务独立、结果要汇总"的场景。

---

## 29. Python 版本兼容性（以 3.8 为基线）

若生产解释器是 Python 3.8，以下 3.9+ 写法都不能用：

| 特性 | 版本 | 3.8 替代写法 |
|---|---|---|
| PEP 585 内置泛型 `list[int]`、`dict[str, int]` | 3.9+ | `List[int]`、`Dict[str, int]` |
| PEP 604 联合类型 `str \| None` | 3.10+ | `Optional[str]` / `Union[str, None]` |
| `str.removeprefix` / `removesuffix` | 3.9+ | 切片或 `str.replace` |
| `zoneinfo`、`graphlib`、`functools.cache` | 3.9+ | 第三方库 / `lru_cache` |
| `typing.Annotated`、`ParamSpec`、`TypeAlias`、`TypeGuard` | 3.9+/3.10+ | 不使用或 `typing_extensions` |
| `match` 语句 | 3.10+ | `if/elif` |
| `def f[T](...)`（PEP 695） | 3.12+ | 先声明 `TypeVar` + `Generic[T]` |

要点：

- 统一用 `typing.List` / `typing.Dict` / `typing.Optional` 兼容 3.8；
- 需要写 `list[int]` 等新语法时，可在文件头加 `from __future__ import annotations`（把注解延迟为字符串，3.8 支持）；
- 注意区分：`chip_config_dispatcher.py` 里的 `|` 是**位运算**，不是类型联合；
- 文档示例里的 `list[int]`、`BoardConfig | None` 不会被代码执行；复制进 `.py` 前要改写法或加 future 导入；
- 验证方式：全量 `compileall` + 全量业务模块 import（触发运行期注解求值）。

---
