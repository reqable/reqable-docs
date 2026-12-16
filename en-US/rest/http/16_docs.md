---
title: API Documentation
description: Write and preview HTTP API documentation with Reqable's Markdown editor, and export it as a Markdown or PDF file.
---

# API Documentation

Reqable supports writing Markdown documentation for HTTP APIs to describe their purpose, request parameters, response examples, and more. You can preview the documentation in Reqable or export it to share with others.

## Writing and Previewing

Open an HTTP API, switch to the **Docs** tab, and click the edit button to write Markdown content. You can use headings, lists, tables, code blocks, and other formatting to organize your API description.

For example:

````markdown
# Get User Information

Retrieve information for a specified user.

| Item | Description |
| --- | --- |
| Request method | GET |
| Request path | /users/{id} |

## Example Response

```json
{
  "id": 1,
  "name": "Alice"
}
```
````

Switch to the preview to see the rendered Markdown:

![HTTP API documentation preview in Reqable](arts/docs_01.png)

## Exporting Documentation

Use the export function in the documentation area to export the API documentation as a Markdown (`.md`) file. macOS users can also export it as a PDF.

:::info PDF Export

Due to technical limitations, PDF export is only available on macOS.

:::

To export documentation for all APIs in a collection, see [Collection Management](../collection).
