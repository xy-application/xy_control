# 关系运算 (RelationalOperator)

计算两项数据之间的关系比较结果（等于、不等于、大于、小于、大于等于、小于等于、包含），并将布尔判定输出为数值 (1 或 0)。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `src` (MixedType)：第一操作数，支持变量插值或常量值。
* `operator` (String)：关系运算符。支持 `==`、`!=`、`>`、`<`、`>=`、`<=`、`contains`。
* `tgt` (MixedType)：第二操作数。
* `out_variable` (String)：用于存储判定结果布尔值 (`1` 或 `0`) 的变量名（可选）。

## 输出
> 返回布尔数值 (`ObjectValue::Number(1)` 或 `ObjectValue::Number(0)`)。


## 注意事项
* 若需要直接控制流程执行分支走向，可优先使用 `If` 动作节点；若只需保存布尔标志位以便后续复用，推荐使用 `RelationalOperator`。
