## 15. `with` 语句与上下文管理器

### 15.1 `with open(xxx) as f:` 到底是什么

```python
with open("a.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

一句话：**`open(...)` 打开文件，`as f` 把"打开得到的对象"绑定到名字 `f`；`with` 负责在离开代码块时自动关闭它。**

- `open(xxx)` 返回一个**文件对象**（也是上下文管理器）；
- `as f` 不是给字符串 `xxx` 起别名，而是给 **`open()` 返回的对象**起名字；
- 代码块结束（正常结束**或抛异常**）时，自动执行清理（关闭文件）——这才是 `with` 的核心价值。

### 15.2 `as` 只是"起别名"吗

不完全是。准确说是：**把上下文管理器 `__enter__()` 的返回值绑定给变量**。

```python
with EXPR as VAR:
    ...
# 大致等价于：
mgr = EXPR
VAR = mgr.__enter__()      # ← as 绑定的是 __enter__ 的返回值
try:
    ...
finally:
    mgr.__exit__(...)       # ← 无论如何都会执行
```

- 文件对象的 `__enter__()` **返回自身**，所以 `f` 就是文件对象；
- 若某个上下文管理器的 `__enter__()` 返回别的东西（如锁对象返回 `None`），`VAR` 拿到的就是那个返回值，未必是 `EXPR` 本身。

### 15.3 为什么必须用 `with`（对比手动 open）

```python
# ❌ 手动管理：一旦 read() 抛异常，f.close() 可能执行不到
f = open("a.txt")
data = f.read()
f.close()

# ✅ with：无论是否异常，都会 close
with open("a.txt") as f:
    data = f.read()
```

`with` 展开 = `try/finally`，保证资源释放。常用场景：打开文件、数据库连接、锁、网络会话、临时目录。

### 15.4 自定义上下文管理器

```python
class Timer:
    def __enter__(self):
        import time
        self.t = time.perf_counter()
        return self                  # 返回值给 as 变量

    def __exit__(self, exc_type, exc_val, exc_tb):
        print("耗时", time.perf_counter() - self.t)
        return False                 # 返回 True 会"吞掉"异常

with Timer() as t:
    ...
```

- `__enter__`：进入时调用，返回值给 `as`；
- `__exit__(exc_type, exc_val, exc_tb)`：离开时调用，**正常/异常都会执行**；
- `__exit__` 返回 `True` 表示**抑制异常**（异常不再往外抛），返回 `False/None` 则继续传播。

也可以用**生成器 + 装饰器**更简单地写：

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.perf_counter()
    yield                            # yield 前=enter，后=exit
    print("耗时", time.perf_counter() - start)
```

### 15.5 多个上下文 / `async with`

```python
# 同时管理多个
with open("in.txt") as fin, open("out.txt", "w") as fout:
    fout.write(fin.read())

# 等价于嵌套
with open("in.txt") as fin:
    with open("out.txt", "w") as fout:
        ...

# 异步上下文管理器
async with aiohttp.ClientSession() as session:
    ...
```

### 15.6 `with self._meter_lock:` 是什么意思（用锁做上下文管理器）

```python
with self._meter_lock:
    self._check_stop()
    ret = board.select_meter_source()
```

**这里的 `with` 不是在打开文件，而是在"加锁/解锁"**：`self._meter_lock` 是一个**锁对象**（通常是 `threading.Lock` / `RLock`，或项目自定义的上下文管理器）。

- 进入 `with` 代码块时：自动调用锁的 `__enter__()` → **获取锁（acquire）**；
- 离开代码块时：自动调用 `__exit__()` → **释放锁（release）**，**无论正常结束还是抛异常都会释放**；
- 没有 `as xxx`，是因为**不需要锁的返回值**，只是用它"保护这段代码"。

等价写法：

```python
self._meter_lock.acquire()
try:
    self._check_stop()
    ret = board.select_meter_source()
finally:
    self._meter_lock.release()
```

**作用：互斥（mutual exclusion）**——保证**同一时刻只有一个线程**能执行 `with` 块里的代码。这里就是把"检查停止 + 选择频率计源 + 后续测量"包成一个**不可被打断的临界区**，避免多个线程同时操作同一台频率计/同一资源。

常见用途对照：

| `with` 的对象 | 作用 |
|---|---|
| `open(...)` | 自动关闭文件 |
| `threading.Lock/RLock` | 加锁/解锁，保证临界区互斥 |
| 数据库连接/事务 | 自动提交/回滚/关闭 |
| `aiohttp.ClientSession` | 自动关闭会话 |
| `contextlib` 自定义 | 任意"进入/清理"逻辑 |

要点：

- `with` 后面必须是**支持上下文管理协议**的对象（有 `__enter__`/`__exit__`）；`with "字符串":` 会 `TypeError`；
- 锁必须在**所有访问同一资源的地方共用同一个对象**，否则互斥无效；
- `RLock`（可重入锁）允许同一线程重复进入；普通 `Lock` 重复获取可能死锁；
- `with` 只保证"这段代码持锁"，**块内函数本身是否线程安全**另说；
- 异常时也会释放锁，这是用 `with` 而不是手动 `acquire/release` 的最大好处。

### 15.7 易错点

- **`as` 绑定的是对象，不是路径**：`f` 是文件对象，不是 `"a.txt"`；
- **`with` 不只是"起别名"**：它的关键是**自动清理**，别名只是顺带；
- **`__exit__` 返回 True 会吞异常**，调试时容易"异常凭空消失"；
- **`with` 块内变量在块外仍可见**（Python 没有块级作用域），但 `f` 已关闭，再用会 `ValueError`；
- **`contextmanager` 生成器必须只 `yield` 一次**，否则报错。

---

## 16. Python 关键字总览

> 关键字（keyword）是**保留字**，**不能用作变量名/函数名/类名**。用 `import keyword; print(keyword.kwlist)` 可查当前版本全部关键字。Python 3.12 共 **35 个硬关键字**，另有几个**软关键字**（仅在特定位置有特殊含义）。

### 16.1 硬关键字逐一说明（按用途分组）

#### ① 常量 / 真假值

| 关键字 | 作用 |
|---|---|
| `True` | 布尔真 |
| `False` | 布尔假 |
| `None` | 空值（唯一实例，类型 `NoneType`）|

#### ② 逻辑运算

| 关键字 | 作用 |
|---|---|
| `and` | 逻辑与（短路）|
| `or` | 逻辑或（短路）|
| `not` | 逻辑非 |

#### ③ 成员 / 身份判断

| 关键字 | 作用 |
|---|---|
| `in` | 成员判断（`x in 容器`）、`for ... in` 迭代 |
| `is` | 身份判断（是否同一个对象，比较 `id`）|

> `is` 比"值相等"（`==`），如 `a is None` 判断是否就是 `None` 对象。

#### ④ 条件分支

| 关键字 | 作用 |
|---|---|
| `if` | 条件判断 |
| `elif` | 否则如果（`else if`）|
| `else` | 否则分支；也用于 `for/while` 的"未 break"分支、`try` 的无异常分支 |

#### ⑤ 循环

| 关键字 | 作用 |
|---|---|
| `for` | 遍历迭代对象 |
| `while` | 条件循环 |
| `break` | 跳出当前循环 |
| `continue` | 跳过本次剩余，进入下一次 |

#### ⑥ 异常处理

| 关键字 | 作用 |
|---|---|
| `try` | 尝试执行可能出错的代码 |
| `except` | 捕获指定异常 |
| `finally` | 无论是否异常都执行（清理）|
| `raise` | 主动抛出异常 |
| `assert` | 断言（不满足则抛 `AssertionError`；`-O` 运行时会被移除）|

#### ⑦ 定义函数/类/匿名函数

| 关键字 | 作用 |
|---|---|
| `def` | 定义函数/方法 |
| `class` | 定义类 |
| `lambda` | 定义匿名函数（单个表达式）|

#### ⑧ 导入

| 关键字 | 作用 |
|---|---|
| `import` | 导入模块 |
| `from` | 从模块中导入指定成员 |
| `as` | 起别名（导入/`with`/`except` 中都用）|

#### ⑨ 作用域 / 变量管理

| 关键字 | 作用 |
|---|---|
| `global` | 声明使用/修改**模块级**变量 |
| `nonlocal` | 声明使用/修改**外层函数**变量（闭包）|
| `del` | 删除引用（变量/元素/属性）|

#### ⑩ 返回 / 生成器

| 关键字 | 作用 |
|---|---|
| `return` | 从函数返回值并结束 |
| `yield` | 产出值并暂停函数，使其成为生成器 |

#### ⑪ 异步

| 关键字 | 作用 |
|---|---|
| `async` | 声明协程函数 `async def` / 异步上下文 `async with` / `async for` |
| `await` | 等待可等待对象（只能在 `async def` 内使用）|

#### ⑫ 上下文 / 占位

| 关键字 | 作用 |
|---|---|
| `with` | 上下文管理，自动进入/清理（见第 15 章）|
| `pass` | 空语句占位，什么也不做 |

### 16.2 一张表速览（35 个）

```
False  None   True   and    as     assert async  await  break
class  continue def   del    elif   else   except finally for
from   global if     import in     is     lambda nonlocal not
or     pass   raise  return try    while  with   yield
```

### 16.3 软关键字（soft keywords）

它们**只在特定语法位置**才被当作关键字，普通情况下可以当变量名（区别于硬关键字）：

| 软关键字 | 用途 | 版本 |
|---|---|---|
| `match` | 结构化模式匹配的分支起点 | 3.10+ |
| `case` | `match` 里的每个分支 | 3.10+ |
| `type` | 类型别名语句 `type X = int` | 3.12+ |
| `_` | 模式匹配中的通配符（不是普通变量赋值）| 3.10+ |

```python
match command:
    case "start":
        ...
    case _:
        ...
```

### 16.4 易错点

- **关键字不能当标识符**：`class = 1`、`def = 2`、`None = 3` 都是语法错误；
- **`True/False/None` 是关键字**，不能重新赋值（`None = 1` 报错）；
- **`is` ≠ `==`**：`is` 比身份（内存地址），`==` 比值；小整数/字符串缓存会让 `is` 偶尔"碰巧为真"，不要依赖；
- **`global` / `nonlocal` 不是声明变量，而是声明"用哪个作用域的变量"**，函数内不声明就赋值会创建局部变量；
- **`assert` 可能被优化掉**：生产环境加 `-O` 后 `assert` 不执行，不要用它做业务校验；
- **`await` 只能在 `async def` 里用**，`async` 也只能用于 `def/with/for`；
- **`lambda` 只能写单个表达式**，不能含语句（要复杂逻辑用 `def`）；
- **软关键字可当变量名**（如 `match = 1` 合法），但会降低可读性，不建议；
- **`del` 删的是"名字/引用"**，不保证对象立即释放（还有引用时对象仍在）。

### 16.5 简明应用举例（综合）

下面这个小程序把**大部分关键字**自然地串起来：读文件、跳过空行、生成器产出、算平均、排序取 Top3、异常处理与清理。

```python
import json
from pathlib import Path as P          # import / from / as

def iter_scores(path):
    """逐行产出 (名字, 分数或 None)，跳过空行。"""
    with open(path, encoding="utf-8") as f:     # with / as
        for line in f:                          # for / in
            text = line.strip()
            if not text:                        # if / not
                continue                        # continue
            name, score = text.split(",")
            if score == "absent":
                yield name, None                # yield / None
            else:                               # else
                yield name, int(score)

def average(pairs):
    total = count = 0
    for _, score in pairs:
        if score is None:                       # is
            continue
        total += score
        count += 1
    assert count > 0, "没有有效成绩"             # assert
    return total / count                        # return

class Board:                                    # class
    def __init__(self, pairs):                  # def
        self.scores = dict(pairs)

    def top(self, k=3):
        valid = (item for item in self.scores.items() if item[1] is not None)
        return sorted(valid, key=lambda kv: kv[1], reverse=True)[:k]  # lambda

try:                                            # try
    pairs = list(iter_scores("scores.csv"))
    board = Board(pairs)
    print("Top3:", board.top())
    print("平均分:", average(pairs))
except FileNotFoundError as e:                  # except / as
    raise RuntimeError(f"找不到成绩文件: {e}")   # raise
finally:                                        # finally
    print("处理结束")
```

**覆盖到的关键字**：`import / from / as / def / class / with / for / in / if / else / not / continue / yield / None / is / assert / return / lambda / try / except / raise / finally`。

**其余关键字的最小示例**（`while / break / global / nonlocal / del / pass / async / await`）：

```python
count = 0
def bump():
    global count                # 改模块级变量
    count += 1

def outer():
    x = 0
    def inner():
        nonlocal x              # 改外层函数变量
        x += 1
    inner()
    return x

i = 0
while True:                     # while
    i += 1
    if i >= 3:
        break                   # break

d = {"a": 1}
del d["a"]                      # del

def todo():
    pass                        # pass 占位

async def fetch():              # async
    return await get_data()     # await
```

要点：这些关键字**不能当变量名**（如 `class = 1` 报语法错误）；`is` 用来判断 `None`，值比较用 `==`。

### 16.6 `and` / `in` 在一行里的含义

```python
if isinstance(sec, dict) and key in sec:
    return sec[key]
```

**是的，`and` 和 `in` 都是 Python 的硬关键字**（见 16.1）。

拆开看：

1. `isinstance(sec, dict)` → 返回 `bool`：`sec` 是否是 dict；
2. `key in sec` → **成员判断**：`key` 是否在 `sec` 中（对 dict 是判断**键**）；
3. `A and B` → **逻辑与**，两个都为真才为真；且**短路求值**：`A` 为假时**不会**再算 `B`。

短路在这里很关键：

```python
if isinstance(sec, dict) and key in sec:
```

如果 `sec` 不是 dict（第一个条件为假），**后面的 `key in sec` 根本不会执行**，避免了对非容器做成员判断可能引发的错误。等价写法：

```python
if isinstance(sec, dict):
    if key in sec:
        return sec[key]
```

补充：

- `and` 返回的是"某个操作数"而不是强转布尔：`a and b`，`a` 为假就返回 `a`，否则返回 `b`；这里两者都是 `bool`，所以结果是 `bool`；
- 优先级：`not` > `and` > `or`；`in` / `is` / 比较运算符优先级高于 `and`，所以 `a and b in c` 等价于 `a and (b in c)`；
- `in` 对不同类型语义不同：dict 查**键**、list/tuple 查**元素**、str 查**子串**；
- 两者都是关键字，**不能**当变量名。

### 16.6.1 `x in dict` 判断的是"键"，不是"值"

```python
if flat_key in raw:
    return raw[flat_key]
```

**是的**：对字典来说，`in` **只检查键（key）**，等价于 `flat_key in raw.keys()`。判断"值"要另写。

| 写法 | 判断的是 | 复杂度 |
|---|---|---|
| `x in raw` | **键**是否存在 | 哈希查找 O(1) |
| `x in raw.keys()` | 键（同上，等价）| O(1) |
| `x in raw.values()` | **值**是否存在 | 线性扫描 O(n) |
| `(k, v) in raw.items()` | 键值对 | O(n) |

```python
d = {"a_1": 100, "b_2": 200}

"a_1" in d                 # True  —— 判键
100 in d                   # False —— 100 是值，不是键
100 in d.values()          # True  —— 判值要加 .values()
```

#### 判断"字典里有没有某个值"

```python
target = 200

if target in d.values():          # ✅ 判断值是否存在
    print("存在这个值")

# 想找出对应的键：
keys = [k for k, v in d.items() if v == target]   # ['b_2']

# 想拿到"第一个匹配的键"：
for k, v in d.items():
    if v == target:
        print(k)
        break
```

#### 易错点

- **`x in d` 永远判键**，不是判值——这是最常见的误解；
- `d.values()` 返回的是**视图**，`in` 做的是**线性扫描**；频繁判断值是否存在，建议**反转字典**建立 `值 → 键` 的索引：
  ```python
  reverse = {v: k for k, v in d.items()}
  if target in reverse: ...
  ```
- `x in d`（判键）要求 `x` **可哈希**，传列表等不可哈希对象会 `TypeError`；而 `x in d.values()` 不需要可哈希；
- 值比较用的是 `==`：嵌套的 list/dict 也能按结构比较；
- `d.get(k)` 只"取值/给默认值"，**不判断值是否存在**。

### 16.6.2 `raw.get(key, default)` 的含义

```python
info.Bomcode = str(raw.get("bom_code", raw.get("Bomcode", "")))
```

`dict.get(key, default)` 的语义：

- **键存在** → 返回该键对应的**值**；
- **键不存在** → 返回 `default`（不传 `default` 时返回 `None`）；
- **永远不抛 `KeyError`**（这是它和 `raw[key]` 的核心区别）。

所以 `raw.get("Bomcode", "")` = "取键 `Bomcode` 的值；**没有这个键就返回空字符串 `""`**"。这里的 `""` 是**兜底默认值**，通常是为了后续 `str(...)`、拼接、比较时不出现 `None`。

```python
d = {"a": 1}

d["a"]              # 1
d["b"]              # ❌ KeyError
d.get("b")          # None
d.get("b", "")      # ''    ← 没有 b，用默认值
d.get("b", 0)       # 0
d.get("a", 0)       # 1     ← 有 a，默认值不生效
```

#### 嵌套写法 `raw.get("bom_code", raw.get("Bomcode", ""))`

这是**"兼容多套键名 + 兜底"**的常见写法：

1. 先尝试新键 `"bom_code"`；
2. 没有就用旧键 `"Bomcode"`；
3. 再没有就返回 `""`。

```python
# 等价于：
if "bom_code" in raw:
    value = raw["bom_code"]
elif "Bomcode" in raw:
    value = raw["Bomcode"]
else:
    value = ""
```

注意：**`get` 的默认值参数是"立即求值"的**，不是惰性的。所以无论 `"bom_code"` 存不存在，里面那句 `raw.get("Bomcode", "")` 都会先算一遍（这里开销可忽略；但默认值若是昂贵函数，要留意）。

#### `get` vs 其它写法

| 写法 | 键缺失时 |
|---|---|
| `raw[key]` | 抛 `KeyError` |
| `raw.get(key)` | 返回 `None` |
| `raw.get(key, default)` | 返回 `default` |
| `key in raw` 再 `raw[key]` | 需先判断，略啰嗦 |
| `raw.setdefault(key, default)` | 缺失时**写入** `default` 再返回（会改字典）|

#### 例子：`raw.get("boards", [])`

```python
raw_boards = raw.get("boards", [])
```

**是的**，你的理解正确：

- 有 `"boards"` 这个键 → 返回它的**值**；
- 没有这个键 → 返回**空列表 `[]`**。

```python
{"boards": [1, 2]}.get("boards", [])   # [1, 2]  ← 有键，用真实值
{"other": 1}.get("boards", [])         # []      ← 无键，用默认空列表
```

要点：

- 这里的 `[]` 是**每次调用时新建的空列表字面量**，不是共享的类属性默认值，所以不用担心像 dataclass `= []` 那样被多方共用；
- 它**只保证"缺键时是 list"**，不保证"值一定是 list"：若 `"boards"` 存在但值是 `None` 或 dict，返回的就是 `None`/dict：
  ```python
  {"boards": None}.get("boards", [])   # None，不是 []
  ```
  想强制兜底成列表，可加判断：
  ```python
  raw_boards = raw.get("boards")
  if not isinstance(raw_boards, list):
      raw_boards = []
  ```

#### 易错点

- **键存在但值是 `None` / `""` / `0` 时，`get` 返回的是那个值，不是默认值**：
  ```python
  d = {"a": None}
  d.get("a", "")       # None，不是 ''
  ```
  想"空值也兜底"要写 `d.get("a") or ""`（注意 `0/False` 也会被替换）；
- **`get` 不会创建/写入键**（要写入用 `setdefault`）；
- 默认值只在**键不存在**时使用，别误以为能"合并"已存在但为空的值；
- 嵌套 `get` 的默认值表达式**会被提前求值**。

---

## 17. `super()` 与继承 / MRO

### 17.1 `super()` 是父类对象吗

**不是。** `super()` 返回的是一个**代理对象（proxy）**，它**不是父类的实例，也不是父类本身**；它只是"**按方法解析顺序（MRO），把属性访问转发给当前类的下一个类**"，并且**绑定的是同一个 `self`**。

```python
class Base:
    def __init__(self, **payload):
        self.payload = payload

    def do_init(self) -> dict:
        print("Base.do_init")
        return {"result": True}

class Child(Base):
    def __init__(self, **payload):
        super().__init__(**payload)     # 调 Base.__init__，但 self 仍是同一个 Child 实例

    def do_init(self) -> dict:
        ret = super().do_init()          # 调 Base.do_init，绑定同一个 self
        print("Child.do_init 追加逻辑")
        return ret

c = Child(a=1)
print(c.__dict__)                        # {'payload': {'a': 1}}，没有新建 Base 实例
```

- `super()` **不会**创建父类对象；`self` 从头到尾都是 `Child` 那个实例；
- `super().do_init()` 等价于"在 MRO 里找 `Child` 之后第一个定义了 `do_init` 的类，并把它当作 **绑定方法** 调用"。

### 17.2 原理：沿 MRO 往后找

```python
print(Child.__mro__)
# (<class 'Child'>, <class 'Base'>, <class 'object'>)
```

- `super()` 从**当前类在 MRO 中的下一个位置**开始查找；
- 在 `Child` 里 `super().do_init()` → 找到 `Base.do_init`；
- 零参 `super()` 等价于 `super(Child, self)`（自动拿当前类和 `self`）。

```python
super().do_init()               # 常用写法（在类的方法内）
super(Child, self).do_init()    # 等价的显式写法
```

### 17.3 本例里的两处 `super()`

```python
@register_testinit("31750GW_IQC")
class ClockIcTestInit(ClockIcTestUnitBase):
    def __init__(self, **payload):
        super().__init__(**payload)     # ① 先执行父类初始化
        self.do_base_exit = False       # ② 再补充子类自己的状态
        self._init_result_notified = False

    def do_init(self) -> dict:
        try:
            ret = super().do_init()     # ③ 先拿到父类的结果
            if not ret.get("result"):
                return ret              # ④ 父类失败直接返回
            self.context.reset()        # ⑤ 父类成功后再追加自己的逻辑
            ...
        except ...:
            ...
```

这是典型的 **"扩展父类行为"** 模式：

- ① 保证父类的初始化先完成（基类字段/`context` 等就绪）；
- ③ 复用父类 `do_init` 的结果，再在其基础上加逻辑，避免重复代码。

> `@register_testinit("31750GW_IQC")` 是**项目自定义的注册装饰器**（不是 Python 内置），作用是把这个类按名字登记到某个注册表，框架后续按 `"31750GW_IQC"` 找到并实例化它——属于装饰器里的"注册类"用法（见 10.9.5）。

### 17.4 多继承时 `super()` 不等于"直接父类"

`super()` 按 **MRO 顺序**找**下一个**类，可能跳到"兄弟类"，不一定是你以为的那个父类：

```python
class A:
    def f(self): print("A")
class B(A):
    def f(self): print("B"); super().f()
class C(A):
    def f(self): print("C"); super().f()
class D(B, C):
    def f(self): print("D"); super().f()

print(D.__mro__)   # (D, B, C, A, object)
D().f()            # D → B → C → A
```

所以 `super()` 的准确含义是"**MRO 中当前类的下一个**"，不是"父类对象"。

### 17.5 易错点

- **`super()` 不是父类实例**：它是代理，`type(super())` 是 `super`，不持有数据；
- **零参 `super()` 只能在类的方法体内用**：它依赖编译器注入的 `__class__` 单元格，写到普通函数/类外面会报错；
- **忘了调用 `super().__init__()`**：父类初始化没执行，基类属性可能缺失；
- **多继承顺序由 MRO 决定**：不是"谁写在括号里就先调谁"这么简单，遵循 C3 线性化；
- **`super()` 只是"转发 + 绑定 self"**，不会帮你合并返回值；像 `ret = super().do_init()` 这样自己接收并处理；
- **参数要匹配**：多继承合作式初始化时，各层 `__init__` 的参数签名要能配合 `*args, **kwargs` 传递。

---

## 18. 推导式（Comprehension）

### 18.1 列表推导式基础

```python
[表达式 for 变量 in 可迭代对象 if 条件]
```

含义：**遍历可迭代对象，对每个元素求"表达式"，把结果收集成一个新列表**（`if` 可选）。

```python
nums = [1, 2, 3, 4]
squares = [n * n for n in nums]              # [1, 4, 9, 16]
evens   = [n for n in nums if n % 2 == 0]    # [2, 4]
```

等价于普通 for 循环：

```python
squares = []
for n in nums:
    squares.append(n * n)
```

### 18.2 逐层拆解本例

```python
pages = [
    RegisterPage(
        page=self._to_int(item.get("page"), 0),
        name=str(item.get("name", "")),
        registers=[
            RegisterWrite(
                addr=self._to_int(reg.get("addr"), 0),
                value=self._to_int(reg.get("value"), 0),
                mask=self._to_int(reg.get("mask", 0xFF), 0xFF),
                desc=str(reg.get("desc", "")),
            )
            for reg in item.get("registers", [])
        ],
    )
    for item in raw.get("page_sequence", [])
]
```

**`pages` 是什么**：是的，`pages` 是**元素为 `RegisterPage` 实例的 list**（`List[RegisterPage]`）。它不是 `RegisterPage` 类的列表，而是**已构造好的对象**组成的列表。

**`for item in raw.get("page_sequence", [])` 怎么读**：

- `raw.get("page_sequence", [])`：从 `raw` 取 `"page_sequence"` 的值；**没有这个键就返回 `[]`**；
- 该值预期是一个**列表**，列表里每个 `item` 是一个描述"寄存器页"的 **dict**；
- `for item in ...`：**逐个取出每个页 dict**，对每个都执行前面的 `RegisterPage(...)`；
- 最后把每个 `RegisterPage` 实例收集成一个新列表赋给 `pages`。

所以整段的意思是：**"把 `page_sequence` 里的每个页描述，转换成一个 `RegisterPage` 对象，组成 `pages` 列表"**。

**`registers=[... for reg in item.get("registers", [])]` 是嵌套推导式**：

- 对当前这个页 `item`，再取它的 `"registers"` 列表（缺省 `[]`）；
- 对其中每个寄存器 dict `reg`，构造一个 `RegisterWrite`；
- 这些 `RegisterWrite` 组成一个列表，作为该 `RegisterPage` 的 `registers` 字段。

**用普通循环等价展开**（更直观）：

```python
pages = []
for item in raw.get("page_sequence", []):        # 外层：每个页
    registers = []
    for reg in item.get("registers", []):        # 内层：该页的每个寄存器
        registers.append(
            RegisterWrite(
                addr=self._to_int(reg.get("addr"), 0),
                value=self._to_int(reg.get("value"), 0),
                mask=self._to_int(reg.get("mask", 0xFF), 0xFF),
                desc=str(reg.get("desc", "")),
            )
        )
    pages.append(
        RegisterPage(
            page=self._to_int(item.get("page"), 0),
            name=str(item.get("name", "")),
            registers=registers,
        )
    )
```

**执行顺序**：外层每取到一个 `item`，先算它的 `registers`（内层推导式跑完），再构造 `RegisterPage`，然后进入下一个 `item`。

**边界情况**：

- `page_sequence` 缺失或为 `[]` → `pages == []`；
- 某个页没有 `registers` → 该页的 `registers == []`；
- 若 `page_sequence` 里混入非 dict 元素，`item.get(...)` 会报错（需上游保证结构）。

### 18.3 推导式的其它形式

```python
# 字典推导式
{k: v for k, v in pairs}

# 集合推导式
{n % 3 for n in nums}

# 生成器表达式（惰性，不立即建列表）
gen = (n * n for n in nums)

# 多层 for（等价嵌套循环，外层在前）
[(x, y) for x in [1, 2] for y in ["a", "b"]]
# [(1,'a'), (1,'b'), (2,'a'), (2,'b')]

# 带条件
[n for n in nums if n > 1 if n < 4]     # 多个 if 相当于 and
```

### 18.4 易错点

- **`item` / `reg` 只在推导式内部有效**（Python 3 不泄漏到外部），但**若外层已有同名变量，推导式内会遮蔽它**；
- **`.get("page_sequence", [])` 只保证缺键时是空列表**，不保证值一定是 list；
- **推导式里不要写"副作用"逻辑**（如打印、发请求、改外部状态），可读性差；复杂逻辑用普通 for；
- **嵌套推导式的 `for` 顺序 = 嵌套循环顺序**：先写的 `for` 是外层；
- **大列表/只需遍历一次** 时用生成器表达式 `(...)`，避免一次性占内存；
- **构造的是实例列表**：`[RegisterPage(...) for ...]` 里每次都调用构造器，不是放类对象。

---

## 19. 字面量：`{}` 与 `[]`（dict / list）

### 19.1 这段代码在做什么

```python
body = {
    "notification": {
        "autoflip": "string",
        "controllers": [
            {
                "controllers": [
                    {"name": "Info", "title": title, "type": "image",
                     "value": image_path, "hint": msg}
                ],
                "name": "image",
                "type": "image",
            }
        ],
        "name": btn_type,
        "type": "uiinput",
        "title": title,
    }
}
```

**是的：这就是直接用一个"字面量"定义出一个嵌套的数据结构**（嵌套的 dict + list），把它赋给 `body`。

- 它不是类、不是 schema、不是模板，**就是一个运行时存在的字典对象**；
- 里面 `title`、`image_path`、`msg`、`btn_type` 这些是**变量**，创建时**立即求值**后放进去；
- 每次执行到这段，都会**新建**一个这样的对象；
- 它的结构和 JSON 一一对应，所以通常直接 `json.dumps(body)` 发给接口。

访问方式：

```python
body["notification"]["controllers"][0]["name"]        # "image"
body["notification"]["controllers"][0]["controllers"][0]["hint"]
```
