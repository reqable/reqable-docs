---
title: HTTP接口测试与调试
sidebar_label: HTTP
description: 使用Reqable发送和测试HTTP、HTTPS接口，支持HTTP/1.1、HTTP/2和HTTP/3，配置请求URL、请求方法、请求参数、请求头、请求体、授权、脚本和文档，并查看响应结果。
---

# HTTP接口测试

Reqable是一款跨平台的HTTP接口测试与调试工具。你可以通过图形界面构建和发送HTTP、HTTPS请求，查看服务器响应，并管理API请求，适用于接口开发、联调和问题排查。

## 支持的HTTP协议版本

Reqable的API测试功能支持以下HTTP协议版本：

| 协议版本 | 说明 |
| --- | --- |
| `HTTP/1.1` | 广泛支持的HTTP协议版本，适合测试大多数HTTP接口。 |
| `HTTP/2` | 支持多路复用和头部压缩，可用于测试支持 `HTTP/2` 的服务。 |
| `HTTP/3`（QUIC） | 基于QUIC传输协议，可用于测试支持 `HTTP/3` 的服务；此功能仅对高级会员开放。 |

你可以在请求设置中选择协议版本。实际使用的协议取决于服务端支持情况：如果服务端不支持所选的 `HTTP/2` 或 `HTTP/3`，Reqable会降级到 `HTTP/1.1`。发送请求后，可以在响应标签上查看实际使用的协议版本。详情请参阅[协议版本](./protocol)和[HTTP/3 测试](../../premium#http3_testing)。

## 如何发送HTTP请求

1. 在Reqable中点击标签栏的 `+`，新建一个API会话。
2. 选择[请求方法](./method)，例如 `GET` 或 `POST`，并输入HTTP或HTTPS地址，例如 `https://reqable.com?foo=bar`。
3. 根据接口需要配置请求参数、[请求头](./header)、[请求体](./body)、[授权](./authorization)和脚本。
4. 点击**发送**，查看响应数据及实际使用的协议版本。
5. 如需重复使用，可以将请求保存到[API集合](../collection)。

## HTTP接口测试功能

- [请求方法](./method)
- [请求头](./header)
- [请求体](./body)
- [授权](./authorization)
- [设置](./settings)
- [性能指标](./metrics)
- [环境变量](../../environment)
- [文档](./docs)
- [cURL](./curl)

## 常见问题

### Reqable可以测试HTTPS接口吗？

可以。在地址栏输入以 `https://` 开头的接口地址，即可发送HTTPS请求。HTTPS在HTTP的基础上使用TLS加密通信。

### 为什么选择 `HTTP/2` 或 `HTTP/3` 后，响应显示 `HTTP/1.1`？

HTTP协议版本需要服务端支持。如果服务端不支持所选版本，请求可能降级到 `HTTP/1.1`。请以响应标签显示的实际协议版本为准，并检查服务端的协议配置。

### 如何查看HTTP请求的详细流量？

可以在API请求中启用跟随调试，在发送请求时捕获流量，再从调试列表查看详情。操作步骤请参阅[调试联动](../../getting-started/tutorial-api#调试联动)。此调试功能暂不支持 `HTTP/3`。
