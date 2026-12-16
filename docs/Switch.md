# 多路选择分支 (Switch)

评估目标变量或表达式，依据匹配的 Key 直接分发并调用对应绑定的子流程包（Subflow Package），消除深层 `If` 嵌套，保持自动化画布清爽。

## 权限要求
> 无要求

## 运行参数

* `target` (MixedType)：评估目标变量或表达式（例如 `{order_status}`、`{role_type}` 或 `{request_path}`）。
* `cases` (MixedType)：Case 分支映射 JSON 字典。支持业务状态码或 HTTP 路由路径分发（如 `/` 返回首页，`/api/inspect` 提供检测）。格式如：
  ```json
  {
    "/": "pkg_home",
    "/api/inspect": "pkg_inspect",
    "default": "pkg_404"
  }
  ```

## 作用域与变量导出契约 (Scope & Export Contract)

* **零拷贝父子作用域 (Child Scope)**：进入子流程包时继承父流程上下文，避免内存重复深拷贝。
* **显式导出白名单 (`exports`)**：若子包中设置了 `${exports}` 变量（如 `"uploaded_file_bytes, uploaded_file_name"`），执行结束时仅将白名单列表中的变量写回主流程，子包内的局部中间变量随作用域销毁自动隔离。

## 工具栏与编辑交互

* **`➕ 增加 Case` (`add_case`)**：位于 `cases` 字段多行编辑框的行内工具栏，可在 JSON 映射表中快速追加匹配项。
* **`⚡ 自动创建子包` (`auto_create_subflows`)**：位于顶部工具栏，一键扫描填写的 Case 匹配值，自动批量在项目侧边栏创建对应的独立子流程 Tab 并自动回填绑定。

## 输出
> 返回被调用的子流程包的执行结果。

## 💡 最佳实践 (Best Practices)
* **消除迷宫式 If 嵌套**：对于订单处理、审批流、API 状态码分发或结合 `HttpServerListen` 实现 Web API 路由分发（如 `/` 返回首页，`/api/inspect` 提供检测）等多分支场景，优先使用 `Switch` 动作。每个 Case 独立为一个子包（`tabs.package = true`），代码结构清晰易维护。
