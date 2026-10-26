# 多路选择分支 (Switch)

评估目标变量或表达式，依据匹配的 Key 直接分发并调用对应绑定的子流程包（Subflow Package），消除深层 `If` 嵌套，保持自动化画布清爽。

## 权限要求
> 无要求

## 运行参数

* `target` (MixedType)：评估目标变量或表达式（例如 `{order_status}` 或 `{role_type}`）。
* `cases` (MixedType)：Case 分支映射 JSON 字典。格式如：
  ```json
  {
    "PAID": "pkg_handle_payment",
    "CANCELLED": "pkg_handle_cancel",
    "default": "pkg_handle_default"
  }
  ```

## 顶部工具栏快捷交互 (Header Toolbar)

在参数面板顶部工具栏中，提供以下快捷按钮：
* **`➕ 增加 Case` (`add_case`)**：在 JSON 映射表追加空匹配项。
* **`⚡ 自动创建子包` (`auto_create_subflows`)**：一键扫描填写的 Case 匹配值（如 `"PAID"`, `"CANCELLED"`），自动批量在项目侧边栏创建对应的独立子流程 Tab 并自动回填绑定。

## 输出
> 返回被调用的子流程包的执行结果。

## 💡 最佳实践 (Best Practices)
* **消除迷宫式 If 嵌套**：对于订单处理、审批流、API 状态码分发等多分支场景，优先使用 `Switch` 动作。每个 Case 独立为一个子包（`tabs.package = true`），代码结构清晰易维护。
