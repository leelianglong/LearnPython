# pytest、Flask 与 Flask-RESTX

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
