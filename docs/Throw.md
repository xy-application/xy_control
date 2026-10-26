# 抛出异常 (Throw)

主动抛出自定义业务异常或错误信号。用于当数据校验失败或业务规则不满足时（如“账户余额不足”、“订单状态异常”），主动卡断当前流程并触发外层 **【异常捕获与重试 (TryCatch)】** 分支。

## 权限要求
> 无要求

## 运行参数

* `error_message` (MixedType)：异常描述文本或变量表达式（例如 `"账户余额不足"` 或 `{err_detail}`）。
* `error_code` (String)：可选的业务错误代码或分类标签（例如 `"ERR_INSUFFICIENT_BALANCE"`，默认：`"BUSINESS_ERROR"`）。

## 输出
> 无输出（主动返回失败状态 `ActionResult::fail`）。

## 💡 业务容错最佳实践 (Best Practices)
* **搭配 TryCatch 形成闭环**：将可能校验失败的步骤放在 **【TryCatch】** 动作块内部，当 `If` 判断条件不符时调用 `Throw`，外层 `TryCatch` 会自动捕获该异常，存储至 `error_message` 变量，并执行重试或容错分支（例如发送告警通知或回滚事务）。
