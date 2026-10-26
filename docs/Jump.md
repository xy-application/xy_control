# 跳转 (Jump)

- **支持平台**：`Cross-Platform` (Windows / Linux / macOS)
- **需要管理员权限**：`否` (`requires_admin: false`)

## 功能描述
无条件跳转到指定的工作流动作步骤或标签处继续执行。

## 运行参数

* **目标节点/标签 (`target`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 跳转的目标动作标签或节点标识名称。

## 输出

* 类型: `None`
* 描述: 流程控制转移，跳转到指定步骤节点。

## 使用示例

```json
{
  "tag": "Jump",
  "target": "Step_Retry"
}
```
