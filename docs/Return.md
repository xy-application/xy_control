# 退出子包并返回值 (Return)

显式退出当前子流程包的执行，并将计算结果或数据对象回传给外层调用方 (`Invoke`)。

## 权限要求
> 无要求

## 子流程
> 不支持

## 运行参数

* `return_value` (MixedType)：回传给调用方的值或表达式对象。支持常量字符串、数值、JSON 结构体或变量引用（如 `{token}`、`{calc_result}`）。

## 输出
> 触发流程引擎提前返回信号 (`ActionFlow::Return`)，并携带 `ActionResult::return_value`。

## 注意事项
* 在被 `Invoke` 调用的子流程中触发 `Return` 时，`Invoke` 节点的 `out_variable` 将捕获到该返回值，同时子流程后续动作不再执行。
* 若在根主流程中调用 `Return`，将直接正常结束整个流程。
