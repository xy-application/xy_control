# 逻辑运算 (LogicalOperator)

执行布尔逻辑与、或、异或与非运算 (AND, OR, XOR, NOT)，输出真假结果数值 (1 或 0)。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `src` (MixedType)：第一逻辑操作数（支持 `1`、`0`、`true`、`false`、`yes`、`no` 等字符串或变量）。
* `operator` (String)：逻辑运算符。支持 `AND`（与）、`OR`（或）、`XOR`（异或）、`NOT`（非）。
* `tgt` (MixedType)：第二逻辑操作数（当运算符为 `NOT` 时可忽略）。
* `out_variable` (String)：用于存储逻辑运算结果 (`1` 或 `0`) 的变量名（可选）。

## 输出
> 返回布尔数值 (`ObjectValue::Number(1)` 或 `ObjectValue::Number(0)`)。

## 注意事项
* 输入操作数无论以数值 `1`/`0` 还是字符串 `"true"`/`"false"` 传入，均会自动进行松散真假值归一化解析。
