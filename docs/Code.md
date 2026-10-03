# 执行脚本 (Code)

跨平台嵌入式脚本执行节点。支持 Python、PowerShell、CMD 以及 Bash 脚本，支持环境自动检测适配，捕获标准输出并写入上下文变量。

## 权限要求
> 无要求（除非脚本内部需要管理员提权命令）

## 子流程
> 不支持

## 运行参数

* `script_type` (String)：脚本解释器类型。
  * `auto` (默认)：自动智能推导（代码含 `def `/`import ` 时选 Python；Windows 下使用 PowerShell，Linux/macOS 下使用 Bash）。
  * `python`：Python 3 脚本（优先通过嵌入式 PyO3 运行时在内存中秒级执行，支持降级到系统外部 Python 进程）。
  * `powershell`：Windows PowerShell 脚本。
  * `cmd`：Windows 命令提示符命令。
  * `bash`：Linux / macOS Shell 脚本。
* `code` (String)：要执行的脚本源码内容。支持通过 `{var_name}` 进行变量插值预处理。
* `out_variable` (String)：用于接收脚本标准输出 (stdout) 文本的变量名（可选）。
* `timeout_secs` (Number)：最大执行超时限制（秒，默认：`30` 秒）。

## 输出
> 返回脚本的标准输出字符串，并写回 `out_variable`。


## 注意事项
* Python 执行环境中预先注入了当前流程上下文变量（点号转换为下划线，例如 `global.user` 在 Python 中可通过 `global_user` 直接读取）。
* 外部进程执行带有超时监控，防止不可控的死循环脚本挂起流程引擎。
