---
title: API文档
description: 使用Reqable的Markdown编辑器编写和预览HTTP接口文档，并将文档导出为Markdown或PDF文件。
---

# API文档

Reqable支持为HTTP接口编写Markdown文档，记录接口用途、请求参数和响应示例等信息。编写完成后，可以在Reqable中预览文档，也可以导出文件分享给其他人。

## 编写与预览

打开HTTP接口，切换到**文档**标签，点击编辑按钮即可编写Markdown内容。可以使用标题、列表、表格和代码块等格式组织接口说明。

例如：

````markdown
# 获取用户信息

查询指定用户的信息。

| 项目 | 说明 |
| --- | --- |
| 请求方法 | GET |
| 请求路径 | /users/{id} |

## 响应示例

```json
{
  "id": 1,
  "name": "Alice"
}
```
````

切换到预览后，可以查看Markdown渲染后的效果：

![Reqable中的HTTP接口文档预览](arts/docs_01.png)

## 导出文档

使用文档区域的导出功能，可以将接口文档导出为Markdown（`.md`）文件。macOS用户还可以导出为PDF文件。

:::info PDF导出
由于技术限制，导出PDF仅在macOS上可用。
:::

如果需要导出集合中所有API的文档，请参阅[集合管理](../collection)。
