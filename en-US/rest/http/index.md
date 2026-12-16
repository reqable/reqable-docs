---
title: HTTP API Testing and Debugging
sidebar_label: HTTP
description: Send and test HTTP and HTTPS APIs with Reqable. Configure requests and inspect responses using HTTP/1.1, HTTP/2, or HTTP/3.
---

# HTTP API Testing

Reqable is a cross-platform HTTP API testing and debugging tool. You can build and send HTTP and HTTPS requests through a graphical interface, inspect server responses, and manage API requests during development, integration, and troubleshooting.

## Supported HTTP Versions

Reqable's API testing feature supports the following HTTP versions:

| Version | Description |
| --- | --- |
| `HTTP/1.1` | A widely supported HTTP version suitable for testing most HTTP APIs. |
| `HTTP/2` | Supports multiplexing and header compression for testing services that support `HTTP/2`. |
| `HTTP/3` (QUIC) | Uses the QUIC transport protocol to test services that support `HTTP/3`. This feature is available only to premium members. |

You can select a protocol version in the request settings. The actual version used depends on server support: if the server does not support the selected `HTTP/2` or `HTTP/3` version, Reqable falls back to `HTTP/1.1`. After sending a request, check the response label for the version actually used. See [Protocol](./protocol) and [HTTP/3 Testing](../../premium#http3_testing) for details.

## How to Send an HTTP Request

1. Click `+` in Reqable's tab bar to create an API session.
2. Select a [request method](./method), such as `GET` or `POST`, and enter an HTTP or HTTPS address, such as `https://reqable.com?foo=bar`.
3. Configure request parameters, [headers](./header), [body](./body), [authorization](./authorization), and scripts as needed.
4. Click **Send** to inspect the response and the protocol version actually used.
5. To reuse the request, save it to an [API collection](../collection).

## HTTP API Testing Features

- [Request Method](./method)
- [Request Headers](./header)
- [Request Body](./body)
- [Authorization](./authorization)
- [Settings](./settings)
- [Performance Metrics](./metrics)
- [Environment Variables](../../environment)
- [Documentation](./docs)
- [cURL](./curl)

## Frequently Asked Questions

### Can Reqable test HTTPS APIs?

Yes. Enter an API address beginning with `https://` in the address bar to send an HTTPS request. HTTPS uses TLS to encrypt HTTP communication.

### Why does the response show `HTTP/1.1` after I select `HTTP/2` or `HTTP/3`?

The server must support the selected HTTP version. If it does not, the request may fall back to `HTTP/1.1`. Check the response label for the version actually used and verify the server's protocol configuration.

### How can I inspect detailed HTTP request traffic?

Enable Follow Debug in the API request to capture traffic when you send it, then inspect the details in the traffic list. See [Follow Debug](../../getting-started/tutorial-api#follow-debug) for instructions. This debugging feature does not currently support `HTTP/3`.