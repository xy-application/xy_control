# 调用子包 (Invoke)

调用项目中标记为可复用独立流程包 (package=true) 的子工作流。

## 权限要求
> 无要求

## 子流程
> 支持

## 运行参数

- `package_id`: 子包名称或 ID (MixedType)，被调用的目标子流程表名。
- `in_args`: 输入参数字典 (MixedType)，JSON 格式参数键值对，用于向子包注入参数。
- `out_variable`: 输出变量名 (String)，在当前上下文保存子包返回值的变量名。
- `isolate_scope`: 作用域隔离 (Boolean)，是否隔离子流程与父流程的变量空间。

## 输出

返回子流程包通过 Return 节点返回的结果对象。
