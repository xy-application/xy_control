# 代码表达式 (CodeExpression - 兼容)

> **注意：** 本动作为历史版本兼容别名，其底层实现已全面重构升华至 [变量赋值与计算 (Assign)](./Assign.md)。在新建自动化流程时，推荐直接使用 `Assign` 动作节点。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `target_variable` (String)：目标变量名。
* `expression` (MixedType)：计算表达式或要赋的值。

## 输出
> 返回表达式计算后的结果值，并写回目标变量。
