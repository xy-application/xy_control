# 🔀 官方逻辑控制套件 (Control Flow & Logic Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.57.1-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Control-purple.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

自动化工作流的核心逻辑控制基座。提供模块化子流程复用（Invoke）、条件分支（If / Switch）、多模式循环迭代（For / While）、内嵌多语言脚本执行（Python / PowerShell / Bash / CMD）、变量计算赋值（Assign）、异常抛出与重试保护（Throw / TryCatch）、毫秒级延时等待（Wait）、流程终止（Exit）及算术与布尔逻辑运算。

---

## 📖 简介 (Overview)

`xy_control` 套件为自动化流程提供图灵完备的程序控制能力与清晰的流程编排体验：
- **模块化设计**：支持通过 `Invoke` 跨包调用子流程，搭配 `isolate_scope` 实现独立的变量作用域隔离与返回值回传（`Return`）。
- **流程分支与多路选择**：原生支持 `If` 条件判断与 `Switch` 多路选择分支（依据 Key 匹配自动路由至对应关联子流程包，消除多层 If 嵌套）。
- **循环迭代机制**：支持固定次数/区间/集合遍历的 `For` 循环，以及带防死循环阈值的 `While` 轮询，配合 `Break` 与 `Continue` 灵活控制执行流。
- **跨平台脚本扩展**：支持内联执行 Python、PowerShell、Bash 和 CMD 脚本，带 `timeout_secs` 强制超时防护与标准输出捕获。
- **工业级健壮性与异常管控**：内置 `TryCatch` 异常捕获重试机制，支持通过 `Throw` 主动抛出自定义业务规则异常。
- **流程节奏与管线生命周期**：支持 `Wait` 高精度延时等待（支持浮点秒数与随机区间如 `1..5` 秒），以及 `Exit` 直接终止流程管线。
- **低代码表达式与运算**：内置独立的 `Assign` 变量计算赋值、基础四则运算（`ArithmeticCalculate`）、关系判断（`RelationalOperator`）与布尔逻辑组合（`LogicalOperator`）。
- **可视化结构容器**：提供无运行时开销的 `GroupAction` 步骤分组折叠器，对标 UiPath Sequence。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 描述 |
| :--- | :--- | :--- |
| `Invoke` | 调用子包 | 调用标记为独立复用组件的子流程包，支持参数注入、返回值捕获与作用域隔离 |
| `Break` | 跳出循环 / 退出分支 | 中断并跳出当前循环体 (`loop`) 或提前退出子流程分支 (`subflow`) |
| `Continue` | 继续下轮循环 | 跳过当前循环体剩余后续动作，直接推进至下一轮迭代 |
| `Return` | 退出子包并返回值 | 显式退出当前子流程包，并将计算结果或数据对象回传给调用方 |
| `While` | 条件循环 | 满足条件时持续循环执行，内置最大防死循环迭代限制与轮询间隔 |
| `For` | 循环遍历 | 支持固定次数 (`count`)、数值范围 (`range`) 与数组集合遍历 (`foreach`) |
| `If` | 条件分支 | 评估两个操作数之间的逻辑关系 (`==`, `!=`, `>`, `<`, `contains` 等) |
| `Switch` | 多路选择分支 | 评估目标变量，依据 Key 匹配分发并调用对应关联的独立子流程包 |
| `TryCatch` | 异常捕获与重试 | 捕获子动作块异常，支持失败重试次数、重试间隔及错误信息变量沉淀 |
| `Throw` | 抛出异常 | 主动抛出自定义业务规则异常，触发外层 TryCatch 容错恢复分支 |
| `Wait` | 延时等待 | 暂停执行等待指定时间（支持秒数、毫秒或随机范围如 `1..5` 秒） |
| `Exit` | 退出流程 | 直接终止当前自动化工作流程管线的执行 |
| `Code` | 执行脚本 | 跨平台执行内嵌 Python、PowerShell、CMD 或 Bash 脚本，带超时强杀防护 |
| `Assign` | 变量赋值 / 计算 | 对标 UiPath Assign，求值表达式并写入目标上下文变量 |
| `GroupAction` | 操作组 | 逻辑步骤区块容器与画布折叠区域，结构化分段与注释管理（零运行时开销） |
| `ArithmeticCalculate` | 算术运算 | 执行加、减、乘、除、取模 (`+`, `-`, `*`, `/`, `%`) 算术运算 |
| `RelationalOperator` | 关系运算 | 比较两个操作数的大小/包含关系，输出布尔值 (`1` 或 `0`) |
| `LogicalOperator` | 逻辑运算 | 执行布尔逻辑运算 (`AND`, `OR`, `XOR`, `NOT`)，输出真假值 (`1` 或 `0`) |

---

## 📚 详细参数说明与使用参考 (Detailed Reference)

### 1. 子流程模块化 (Subflow & Modularization)

#### `Invoke` - 调用子包
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `package_id` | 子包名称 | `string` | `""` | - | 目标子流程包名称 (`tabs.package=true`) |
  | `in_args` | 输入参数 | `string` | `{}` | `{}` | 传递给子包的 JSON 参数字典（如 `{"order_id": "123"}`） |
  | `out_variable` | 输出变量 | `string` | `""` | - | 用于接收子包返回值的变量名（可选） |
  | `isolate_scope`| 作用域隔离 | `boolean` | `true` | `true`, `false` | 是否为子流程启用独立的局部变量作用域 |

#### `Return` - 退出子包并返回值
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- |
  | `return_value` | 返回值 | `string` | `""` | 回传给调用方 (`Invoke`) 的结果值或变量表达式 |

---

### 2. 流程分支与循环结构 (Control Flow & Loops)

#### `If` - 条件分支
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐运算符 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `v1` | 左操作数 | `string` | `""` | - | 第一项待比对的数据或变量 |
  | `operator` | 比较关系 | `string` | `==` | `==`, `!=`, `>`, `<`, `>=`, `<=`, `contains`, `not_contains`, `is_empty`, `is_not_empty` | 比较运算符 |
  | `v2` | 右操作数 | `string` | `""` | - | 比对目标基准值或变量 |

#### `Switch` - 多路选择分支
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- |
  | `target` | 评估目标变量 | `string` | `""` | 待评估的目标变量名或表达式（如 `{order_status}`） |
  | `cases` | Case 映射表 | `string` | `{"PAID": "", "CANCELLED": "", "default": ""}` | 匹配值到关联子流程包名的 JSON 字典映射表 |
- **工具栏快捷操作：** 参数面板顶部工具栏支持 `[➕ 增加 Case]` 追加匹配项，以及 `[⚡ 自动创建子包]` 批量生成并自动绑定子流程包。

#### `For` - 循环遍历
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `mode` | 循环类型 | `string` | `count` | `count`, `range`, `foreach` | 次数模式、区间步进模式或集合遍历模式 |
  | `target` | 循环目标 / 次数 | `string` | `10` | `10`, `1..5`, `[]` | 循环次数或遍历目标集合对象（如 `{data_list}`） |
  | `step` | 步长 | `number` | `1` | `1`, `2` | 每次迭代递增量（默认 `1`） |
  | `var_name` | 当前项变量名 | `string` | `""` | `item`, `i` | 存储当前迭代项的局部变量名 |

#### `While` - 条件循环
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `condition` | 循环条件 | `string` | `true` | `true`, `{is_ready}`, `count < 10` | 持续执行的布尔条件表达式或布尔变量 |
  | `max_iterations` | 最大循环次数 | `number` | `1000` | `100`, `1000`, `5000` | 防死循环保护阈值 |
  | `interval_ms` | 循环间隔(毫秒) | `number` | `0` | `0`, `500`, `1000` | 每次循环迭代前的轮询等待毫秒数 |

#### `Break` 与 `Continue`
- **`Break`**：支持 `break_type = "loop"`（跳出当前循环）或 `break_type = "subflow"`（直接终止当前子流程分支）。
- **`Continue`**：无需字段，跳过当前循环块内后续步骤，推进至下一轮迭代。

---

### 3. 代码扩展、异常处理与生命周期 (Execution & Error Lifecycle)

#### `Code` - 执行脚本
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设可选值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `script_type` | 脚本解释器 | `string` | `auto` | `auto`, `python`, `powershell`, `cmd`, `bash` | 脚本解释引擎类型 |
  | `code` | 脚本代码 | `string` | `""` | - | 内联执行源码（支持 `${var}` 变量插值） |
  | `out_variable` | 输出变量名 | `string` | `""` | `output`, `res` | 接收标准输出（stdout）的上下文变量名 |
  | `timeout_secs` | 超时时间(秒) | `number` | `30` | `10`, `30`, `60` | 最大允许执行时长，超时自动强杀子进程 |

#### `TryCatch` - 异常捕获与重试
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `retry_count` | 失败重试次数 | `number` | `0` | `0`, `1`, `3` | 子动作失败时的自动重试次数（`0` 不重试） |
  | `retry_interval_ms`| 重试间隔(毫秒) | `number` | `1000` | `500`, `1000`, `3000` | 重试之间的等待缓冲时间 |
  | `error_variable` | 错误信息变量名 | `string` | `error_message` | `error_message`, `err` | 捕获到异常时存储异常详情的变量名 |

#### `Throw` - 抛出异常
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- |
  | `error_message` | 异常描述文本 | `string` | `"业务逻辑检验失败"` | 异常文本或变量表达式，触发外层 TryCatch 容错分支 |
  | `error_code` | 异常代码(可选) | `string` | `"BUSINESS_ERROR"` | 业务错误代码或分类标签 |

#### `Wait` - 延时等待
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `value` | 等待时长 | `number` | `1` | `0.5`, `1`, `2`, `5`, `1..5` | 暂停等待的秒数（支持小数与随机区间） |

#### `Exit` - 退出流程
- **说明：** 无需字段，直接终止当前自动化工作流程管线的执行。

---

### 4. 变量、计算与布尔逻辑 (Assign & Logic Math)

#### `Assign` - 变量赋值 / 计算
- **输入参数：**
  - `target_variable` (*string*): 接收结果的变量名（如 `result`, `count`）。
  - `expression` (*string*): 表达式或赋值内容（支持 `${var}` 插值与计算规则）。

#### `ArithmeticCalculate` - 算术运算
- **支持运算符：** `+`, `-`, `*`, `/`, `%`
- **参数：** `src`（首操作数）、`operator`（算术符号）、`tgt`（次操作数）、`out_variable`（结果变量名）。

#### `RelationalOperator` - 关系比较
- **支持运算符：** `==`, `!=`, `>`, `<`, `>=`, `<=`, `contains`
- **参数：** `src`（左比对值）、`operator`（关系符号）、`tgt`（右基准值）、`out_variable`（接收 `1` 或 `0` 的布尔变量）。

#### `LogicalOperator` - 逻辑运算
- **支持逻辑门：** `AND`, `OR`, `XOR`, `NOT`
- **参数：** `src`（布尔值 1）、`operator`（逻辑符）、`tgt`（布尔值 2，NOT 时忽略）、`out_variable`（接收 `1` 或 `0` 的结果变量）。

#### `GroupAction` - 操作组与步骤容器
- **作用：** 提供画布置入式逻辑折叠与序列分组（类似于代码中的 `#region` 与 UiPath Sequence），用于划分“初始化”、“数据清洗”、“清理归档”等阶段，**完全零运行时开销**。

---

## 📦 插件配置结构 (Manifest Reference)

```json
{
  "plugin_id": "xy_control",
  "name": "官方逻辑控制套件 (Control Flow & Logic Suite)",
  "version": "0.51.1",
  "group": "Control",
  "group_icon": "🔀",
  "description": "提供自动化工作流的核心逻辑控制能力，包含子流程调用、分支判断、多路选择、循环遍历、多语言脚本、变量赋值、异常重试与延时终断机制",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
