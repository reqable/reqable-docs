---
sidebar_position: 4
---

# Android

## v3.3.19 <small><small>*2026-12-09*</small></small>
- 💪 [OPT] Prefer connecting to IPv4 addresses over IPv6 when capturing traffic.
- 🐞 [FIX] A bug where the history in the URL input field could not be deleted.
- 🐞 [FIX] A bug where certain clients using HTTP2 might get stuck at 64k during the response.

## v3.3.18 <small><small>*2026-12-07*</small></small>
- 💪 [OPT] Support inheriting from the collection when the built-in request header is empty.
- 🐞 [FIX] A bug where the encoding for empty request and response bodies would not take effect.
- 🐞 [FIX] A bug where HTTP2 Trailers might not be handled correctly.

## v3.3.17 <small><small>*2026-12-01*</small></small>
- 💪 [OPT] Editable lists now support dragging column headers to reorder.
- 💪 [OPT] Support syntax highlighting for application/yaml type text.
- 💪 [OPT] Support dumping app information in non-enhanced mode.
- 🐞 [FIX] A bug where HTTP2 frame priority handling errors would cause PROTOCOL_ERROR.

## v3.3.16 <small><small>*2026-11-26*</small></small>
- 💪 [OPT] Support adding specified captured data to other tabs.
- 💪 [OPT] Support adding capture history to specified tabs.

## v3.3.15 <small><small>*2026-11-24*</small></small>
- 💪 [OPT] Added preview mode in the traffic list.
- 💪 [OPT] Automatically switch to the last viewed tab when viewing capture details.
- 🐞 [FIX] A bug where zstd codec would cause memory leaks.
- 🐞 [FIX] A bug where the API service might cause traffic to loop back.

## v3.3.14 <small><small>*2026-11-20*</small></small>
- 💪 [OPT] Exporting and importing HAR files will now handle Trailers.
- 💪 [OPT] OpenSSL security level check reduced from 2 to 1.
- 💪 [OPT] Increased the application FD limit.
- 🐞 [FIX] A bug where chunked encoded data with Trailers would cause parsing exceptions.
- 🐞 [FIX] A bug where chunked encoded data with Trailers would not handle terminators correctly after modification.
- 🐞 [FIX] A bug where the traffic proxy would handle HTTP2 request SETTINGS frames in the wrong order.
- 🐞 [FIX] A bug where the traffic proxy would not correctly handle the SecP521r1MLKEM1024 algorithm during SSL handshake.

## v3.3.13 <small><small>*2026-11-18*</small></small>
- 💪 [OPT] Improved the search performance in the traffic list.
- 💪 [OPT] gRPC requests now use `Reqable/Version` as the User-Agent.
- 🐞 [FIX] A bug where exporting HAR files would forcibly add the `.har` suffix.
- 🐞 [FIX] A bug where creating gRPC APIs from the traffic list would lose metadata.
- 🐞 [FIX] A bug where the debugging proxy would cause requests with data exceeding 134M to hang.
- 🐞 [FIX] A bug where the traffic proxy would cause a 32-bit integer overflow when processing Content-Length.

## v3.3.12 <small><small>*2026-11-12*</small></small>
- 💪 [OPT] When the Protobuf message type is not specified, it will prompt as not configured instead of a parsing error.
- 💪 [OPT] Protobuf now supports unsetting the message type.
- 💪 [OPT] Added detailed introduction for premium features.
- 🐞 [FIX] A bug where some premium features were not properly validated due to code refactoring.

## v3.3.11 <small><small>*2026-11-07*</small></small>
- 💪 [OPT] Environment variables now support nested definitions.
- 💪 [OPT] Support for GraphQL view.
- 💪 [OPT] Support for DNS message parsing results view.
- 💪 [OPT] gRPC message parsing now supports configuring service methods.
- 💪 [OPT] Access control now supports configuring CIDR address rules.
- 💪 [OPT] Loopback address detection is no longer limited to 127.0.0.1.
- 💪 [OPT] Support for previewing images of type `image/vnd.microsoft.icon`.
- 🐞 [FIX] A bug where localhost was forcibly resolved to 127.0.0.1.
- 🐞 [FIX] A bug where loopback listening would not take effect after the application restarts.
- 🐞 [FIX] A bug where the server address in the overview tab of the traffic details was not displayed correctly in IPv6 format.

## v3.3.10 <small><small>*2026-11-04*</small></small>
- ❗ [IMP] Adjusted the minimum system version to Android 6 (API 23).
- ❗ [IMP] Upgraded target SDK version to 36.
- 💪 [OPT] MCP now supports analyzing captured data across multiple tabs.
- 💪 [OPT] API service and MCP server now default to data masking (can be disabled in settings).
- 💪 [OPT] Support opening multiple HAR files at once from the file manager.
- 💪 [OPT] HTTP request header text mode now supports editing built-in headers.
- 💪 [OPT] The context menu for HAR files now provides an option to copy the name.

## v3.3.9 <small><small>*2026-10-30*</small></small>
- ❗ [IMP] For security reasons, the MCP service now requires the configuration of an access token.
- 💪 [OPT] The API service is disabled by default for security reasons and must be manually enabled in the settings, with the access token being mandatory.
- 💪 [OPT] SSL proxy, access control, report server, and secondary proxy now support control via MCP.
- 🐞 [FIX] A bug where some MCP tools might not work correctly due to access token issues.

## v3.3.7 <small><small>*2026-10-29*</small></small>
- 💪 [OPT] Axios code generation now provides an option to use async/await syntax.
- 💪 [OPT] Improved Python-Requests code generation for form requests.
- 🐞 [FIX] A bug where sending Digest authorization requests would cause the application to crash.
- 🐞 [FIX] A bug where the request path might lose the `/http` and `/https` prefixes for some HTTP/1.1 protocol requests during capture.
- 🐞 [FIX] A bug where the Socks proxy option in enhanced mode was not effective.

## v3.3.6 <small><small>*2026-10-28*</small></small>
- 🚀 [NEW] Added support for MCP.
- 💪 [OPT] Support enabling access tokens for the Reqable API and MCP.
- 💪 [OPT] Adjusted the categorization and order of options in the settings interface.
- 💪 [OPT] In URLEncoded request bodies, the `+` sign is now decoded as a space by default.

## v3.3.5 <small><small>*2026-10-22*</small></small>
- 💪 [OPT] Support importing intermediate CA certificates such as eMudhra.
- 💪 [OPT] Imported intermediate CA certificates are now marked as installed and trusted by default.
- 💪 [OPT] All UI text related to root certificates has been changed to CA certificates.
- 💪 [OPT] Deduplicated the display of methods in the gRPC service list.
- 💪 [OPT] Data marked as Javascript type but actually in JSON format will now be displayed as JSON.
- 🐞 [FIX] A bug where the `:authority` header in imported cURL requests was not handled correctly.

## v3.3.4 <small><small>*2026-10-21*</small></small>
- 💪 [OPT] gRPC now automatically selects the first defined method.
- 🐞 [FIX] A bug where gRPC reflection failed for non-443 port services.
- 🐞 [FIX] A bug where the request path was not handled correctly when using a secondary proxy after intercepting traffic with a SOCKS proxy.

## v3.3.3 <small><small>*2026-10-20*</small></small>
- 🐞 [FIX] A bug where gRPC methods might not be selectable.

## v3.3.2 <small><small>*2026-10-19*</small></small>
- 💪 [OPT] Added Yaml type to HTTP testing.
- 💪 [OPT] Moved the request body tab before the request header tab in HTTP testing.
- 💪 [OPT] In HTTP testing, automatically switch to the request body tab when a request body exists.
- 💪 [OPT] In HTTP testing, the protocol version information is displayed in the metrics tab.
- 💪 [OPT] Added import path configuration for gRPC and Protobuf.
- 💪 [OPT] gRPC testing supports inputting bytes type data as an int array.
- 💪 [OPT] In gRPC testing, detailed message conversion error information is displayed.
- 💪 [OPT] In the gRPC testing settings, added options for inputting and outputting bytes type data as an array.
- 💪 [OPT] gRPC and Protobuf data in the Raw tab now display Unicode characters instead of escape sequences.
- 💪 [OPT] Added an entry icon in the gRPC and Protobuf views to open the configuration definition.
- 💪 [OPT] Adjusted the display strategy when gRPC service and method are too long.
- 💪 [OPT] In HTTP testing, the status code, timing, and data size information is displayed in the subtitle.
- 💪 [OPT] The HTTP capture details tab bar will no longer display the request method, protocol, and status code labels.
- 🐞 [FIX] A bug where the Proto specification file references were not handled correctly.
- 🐞 [FIX] A bug where the file selector did not correctly restrict the selectable file types.
- 🐞 [FIX] A bug where the help document link address on the Protobuf definition configuration page was incorrect.

## v3.3.0 <small><small>*2026-10-12*</small></small>
- 🚀 [NEW] Full support for gRPC testing and traffic capturing.
- 🚀 [NEW] Added HTTP raw message editing mode.
- 🚀 [NEW] Added an option in the settings page to listen on the loopback interface.
- 🚀 [NEW] Enhanced mode has been changed to a premium feature.
- 💪 [OPT] WebSocket request testing supports automatic saving to history.
- 💪 [OPT] WebSocket request testing message list will automatically restore after the app restarts.
- 💪 [OPT] cURL import now supports recognizing `curl.exe`.
- 💪 [OPT] Removed the `StackTrace` tab.
- 💪 [OPT] The URL input prompt option has been migrated to the app global settings.
- 💪 [OPT] Enhanced mode provides the option to switch between SOCKS proxy and HTTP proxy.
- 💪 [OPT] Enhanced mode provides the option to enable DNS caching.
- 💪 [OPT] Redesigned the environment variable editing feature.
- 🐞 [FIX] A bug where API global settings did not take effect for new APIs.
- 🐞 [FIX] A bug where the default language did not use the system language.
- 🐞 [FIX] A bug where reverse search in the traffic list did not work.
- 🐞 [FIX] A bug where SSE parsing did not correctly handle cases where there was no space after the name.
- 🐞 [FIX] A bug where SSE search results were abnormal.
- 🐞 [FIX] A bug where the request header, response header, and other lists were not sorted in descending order correctly.
- 🐞 [FIX] A bug where the version detection was incorrect in collaborative mode.

## v3.2.23 <small><small>*2026-08-10*</small></small>
- 💪 [OPT] Improved the performance of the log console.
- 🐞 [FIX] A bug where the content of HTTP plaintext requests might be displayed incorrectly.
- 🐞 [FIX] A bug where custom request headers were not populated when creating WebSocket from the traffic list.
- 🐞 [FIX] A bug where SSL handshake `group_list` parameter was not set correctly.

## v3.2.19 <small><small>*2026-08-05*</small></small>
- 💪 [OPT] Support saving WebSocket message list.
- 🐞 [FIX] A bug where HTML format was not correctly recognized.

## v3.2.18 <small><small>*2026-08-04*</small></small>
- 💪 [OPT] Improved the text quality of internationalization.
- 💪 [OPT] SOCKS5 UDP proxy automatically blocks HTTP3/QUIC requests.
- 💪 [OPT] cURL import now supports recognizing content with `//` and `#` comments.
- 💪 [OPT] cURL import now ignores the -o parameter.

## v3.2.17 <small><small>*2026-07-29*</small></small>
- 💪 [OPT] Added multi-language internationalization support for Traditional Chinese, Japanese, Korean, Spanish, French, German, and Russian.
- 💪 [OPT] Added an option in Settings to choose whether to show a notification when a version update is detected.
- 🐞 [FIX] A bug where the response body was not ignored for HEAD requests.
- 🐞 [FIX] A bug where the tab label displayed incorrectly when image decoding failed.

## v3.2.16 <small><small>*2026-07-28*</small></small>
- 💪 [OPT] Added an option to preserve environment variables when exporting cURL.
- 💪 [OPT] Removed URL validation during cURL import.
- 💪 [OPT] Readonly JSON will be formatted using serialization.
- 💪 [OPT] Auto-detect XML data and apply formatting.
- 🐞 [OPT] A bug where certain types of responses would remain in a loading state indefinitely.

## v3.2.15 <small><small>*2026-07-27*</small></small>
- 💪 [OPT] Reduced network latency that occurred when there was an excessive amount of data in the traffic list.
- 💪 [OPT] File cache migrated from /Android/data to /data/data.
- 🐞 [FIX] Corrected several English spelling and grammar errors.
- 🐞 [FIX] A bug where JSON minification did not correctly handle escape characters.
- 🐞 [FIX] A bug in the cURL generation feature where `-d` was incorrectly used instead of `--data-raw` when the request headers did not contain `Content-Type`.
- 🐞 [FIX] A bug in the cURL import feature where form data import was incorrectly used instead of raw import when the request headers did not contain `Content-Type`.

## v3.2.14 <small><small>*2026-07-24*</small></small>
- 💪 [OPT] Automatically detect the actual data type of `binary/octet-stream`.
- 💪 [OPT] SOCKS5 proxy DNS resolution uses local resolution instead of forcing the use of the `8.8.8.8` resolution server.
- 💪 [OPT] Added a toast when pasting long-text.
- 🐞 [FIX] The bug where WebSocket traffic capture `Sec-WebSocket-Extensions` response handling was incorrect.
- 🐞 [FIX] The bug where compressing certain JSON strings would cause the app to freeze.
- 🐞 [FIX] The bug where WebSocket closing would display status Aborted instead of Completed.

## v3.2.11 <small><small>*2026-07-20*</small></small>
- 💪 [OPT] Limit the maximum length of content in input fields such as URL, request parameters, and request headers to 8k.
- 💪 [OPT] Prohibit pasting text lines longer than 64k to prevent application freezing.
- 💪 [OPT] Prohibit compressing JSON payload larger than 64k to prevent application freezing.
- 🐞 [FIX] The bug where copying the request header as JSON did not merge cookies.

## v3.2.10 <small><small>*2026-07-17*</small></small>
- 💪 [OPT] Support formatting JSON with comments and syntax errors.
- 💪 [OPT] API testing header adds key-value pair copy icon button.
- 💪 [OPT] In the JSON request body, extra commas after comment fields will be automatically removed.
- 💪 [OPT] Close auto-cookie when creating API testing from the traffic list.
- 💪 [OPT] Close auto-cookie when creating API testing from cURL.
- 💪 [OPT] The cURL copied from the traffic list will automatically merge multiple Cookie headers.
- 💪 [OPT] Automatically infer the type when Content-Type is missing or binary.
- 🐞 [FIX] The bug where SOCKS5 proxy did not correctly handle the priority of domain lookups for the same IP.
- 🐞 [FIX] The bug where copying the API testing header as JSON did not merge cookies.
- 🐞 [FIX] The bug where JSON formatting could cause loss of precision in floating-point data.

## v3.2.9 <small><small>*2026-07-15*</small></small>
- 🐞 [FIX] The bug where not checking certificate security when proxying SSL requests could cause other issues.

## v3.2.8 <small><small>*2026-07-14*</small></small>
- 💪 [OPT] When proxying SSL requests, certificate security is no longer checked.
- 💪 [OPT] SSE supports configuring custom extractors.
- 💪 [OPT] JSON tree supports viewing details by single clicking on nodes.
- 🐞 [FIX] The bug where SSE list and preview did not automatically scroll to the bottom.
- 🐞 [FIX] The bug where responses missing `Content-Length` were not handled correctly.
- 🐞 [FIX] The bug where DNS resolution cache was not handled correctly when using a socks5 proxy.
- 🐞 [FIX] The bug where packet capture could cause crashes.

## v3.2.7 <small><small>*2026-07-10*</small></small>
- 🐞 [FIX] The bug where global environment variables could not be saved.

## v3.2.5 <small><small>*2026-07-09*</small></small>
- ❗ [IMP] When using collaborative mode, the desktop app version must be updated simultaneously.
- 💪 [OPT] cURL supports multi-line mode and defaults to multi-line mode.
- 💪 [OPT] cURL supports using single quote or double quote and defaults to single quote.
- 💪 [OPT] socks5 proxy supports UDP.
- 💪 [OPT] The traffic list URL scheme no longer uses the proxy protocol name when the request is not completed.
- 💪 [OPT] Report server URL now supports syntax highlighting and auto-completion.
- 💪 [OPT] In enhanced mode, the proxy protocol uses `socks5` instead of `http`.
- 🐞 [FIX] The bug where the proxy server could not connect in some cases.
- 🐞 [FIX] The bug where the request body in API testing caused a memory leak.
- 🐞 [FIX] The bug where adding a remote device failed after the proxy port conflicted and automatically incremented.
- 🐞 [FIX] The bug where report server rules could not be disabled.
- 🐞 [FIX] In enhanced mode, connection failures due to DNS resolution issues.

## v3.2.4 <small><small>*2026-07-02*</small></small>
- 💪 [OPT] API testing history now supports setting a retention period.
- 💪 [OPT] API testing history now remembers whether the display mode is by timeline or by URL.
- 💪 [OPT] API testing history now supports deleting by group.
- 💪 [OPT] A friendly toast message will appear when a feature requires a premium membership.
- 💪 [OPT] Redesign the API testing history cache settings page.
- 🐞 [FIX] The bug where images in the desktop app introduction failed to load.
- 🐞 [FIX] The bug where the options in the long-press menu of domain group requests were not working.

## v3.2.2 <small><small>*2026-06-30*</small></small>
- 💪 [OPT] In the Text view, the saved request and response bodies will now be written as binary data directly instead of being re-encoded using UTF-8.
- 🐞 [FIX] The bug where font files were not packaged correctly, causing fonts to display incorrectly.

## v3.2.1 <small><small>*2026-06-29*</small></small>
- 🐞 [FIX] The bug where the proxy port would automatically increment even when it was not in use.
- 🐞 [FIX] The bug where the title was not displayed correctly.

## v3.2.0 <small><small>*2026-06-29*</small></small>
- 🚀 [NEW] Open APIs for controlling various Reqable features.
- 💪 [OPT] After re-login, all data will be fully synchronized from the cloud to avoid inconsistencies between cloud and local data.
- 💪 [OPT] The maximum length of rule names has been increased from 32 to 64.
- 💪 [OPT] Added `reqablePort` built-in variable to environment, representing the current proxy port.
- 🐞 [FIX] The bug where WebSocket testing could not be created from the traffic list.
- 🐞 [FIX] The bug where WebSocket testing could not be added to the collection from the traffic list.
- 🐞 [FIX] The bug where 307 and 308 redirects changed the request method to GET and discarded the request body.
- 🐞 [FIX] The bug where SOCKS proxy options caused cURL import to fail.

## v3.1.3 <small><small>*2026-05-29*</small></small>
- 💪 [OPT] Update Android certificate installation Magisk module.
- 🐞 [FIX] The bug where SSL was not compatible with unsafe legacy renegotiation.
- 🐞 [FIX] The bug where URL was not correctly encoded in some language code snippet.
- 🐞 [FIX] The bug where numeric domain names could not be resolved.

## v3.1.2 <small><small>*2026-05-26*</small></small>
- 🐞 [FIX] The bug where URL parameters `+` were automatically decoded as spaces.
- 🐞 [FIX] The bug where single quotes were not handled correctly when generating cURL commands.
- 🐞 [FIX] The bug where empty response bodies in capture details were always shown as loading.
- 🐞 [FIX] The bug where the Android Magisk plugin archive structure was incorrect, causing installation failures.
- 🐞 [FIX] The bug where collaborative device information did not update after being added.
- 🐞 [FIX] The bug where the picture-in-picture mode did not clear collaborative capture records.

## v3.1.1 <small><small>*2026-05-10*</small></small>
- 🐞 [FIX] The bug where WebSocket send and receive icons were reversed.
- 🐞 [FIX] The bug where the message sent while WebSocket was not connected did not show in the message list.
- 🐞 [FIX] The bug where reopening HAR files caused unresponsive operations.

## v3.1.0 <small><small>*2026-05-09*</small></small>
- 🚀 [New] Introduce API documentation feature.
- 🚀 [New] Redesign capture gateway, supporting network Layer4 and Layer7 configurations and other new features.
- 🚀 [New] Redesign SSE view, supporting raw view and Markdown preview.
- 🚀 [New] Redesign remote device management features.
- 🚀 [New] Add rename option in the API collection and folder settings page menu.
- 💪 [OPT] Upgrade OpenSSL version to 3.6.1.
- 💪 [OPT] Align API names in the API collection list.
- 💪 [OPT] SSE chat view now limits each text message to 4k characters.
- 💪 [OPT] SSE list may experience lag due to long text.
- 💪 [OPT] WebSocket chat view now limits each text message to 4k characters.
- 💪 [OPT] WebSocket list may experience lag due to long text.
- 💪 [OPT] Update Magisk module template.
- 🐞 [FIX] The bug where capturing failed when the server used new algorithms like X25519MLKEM768.
- 🐞 [FIX] The bug where the application crashed when the API carried a non-standard `Referer` header.
- 🐞 [FIX] The bug where `Content-Type` was displayed incorrectly in the capture overview.
- 🐞 [FIX] The bug where API collection and folder settings did not sync correctly with the cloud.
- 🐞 [FIX] The bug where API request Cookie headers were not automatically updated.
- 🐞 [FIX] The bug where the order of cURL request headers was incorrect when copying from traffic list.

## v3.0.40 <small><small>*2026-03-27*</small></small>
- 💪 [OPT] Show relevant tips when VPN service is unavailable.
- 🐞 [FIX] The bug where the response data in the raw tab did not automatically update.
- 🐞 [FIX] A bug in the curl command where the `-no-buffer` option causes import failures.
- 🐞 [FIX] The bug where JSONP data with a trailing semicolon was not formatted correctly.

## v3.0.39 <small><small>*2026-03-06*</small></small>
- 💪 [OPT] Support adding multiple records from the traffic list to API collection at once.
- 💪 [OPT] Go code snippet now fully supports form requests.
- 💪 [OPT] Optimize error message when opening HAR files.
- 🐞 [FIX] The bug where SSL exceptions with Missing Authority Key Identifier might occur during capture.
- 🐞 [FIX] The bug where data in the capture overview did not update with request status.
- 🐞 [FIX] The bug where binary data in non-ASCII headers in the raw tab of the capture details was incorrect.
- 🐞 [FIX] The bug where custom encoding without specifying the encoding type in `Content-Disposition` caused file names to appear garbled when saving response content.
- 🐞 [FIX] A bug in the curl command where the `-g` option causes import failures.

## v3.0.38 <small><small>*2026-02-02*</small></small>
- 🐞 [FIX] The bug where SOCKS proxy URLs were not syntax highlighted.
- 🐞 [FIX] The bug where URL syntax highlighting for IPv6 addresses was abnormal.
- 🐞 [FIX] The bug where IPv6 address requests were interrupted under SOCKS proxy.
- 🐞 [FIX] The bug where URL was incorrect when creating IPv6 requests from the traffic list.
- 🐞 [FIX] The bug where enabling follow debug caused the application to crash with IPv6 requests.
- 🐞 [FIX] The bug where the new version changelog did not refresh after switching languages in app settings.

## v3.0.37 <small><small>*2026-01-22*</small></small>
- 🐞 [FIX] The bug where the port number for HTTP access to the local server may be incorrect.

## v3.0.36 <small><small>*2026-01-20*</small></small>
- 💪 [OPT] Update CA certificate download link.
- 🐞 [FIX] The bug where fonts displayed abnormally on high-resolution monitors.

## v3.0.35 <small><small>*2026-01-19*</small></small>
- 💪 [OPT] Support input and parsing of `foo=bar&abc=123` format in urlencode request text mode.

## v3.0.34 <small><small>*2026-01-16*</small></small>
- 💪 [OPT] Code snippet supports Dart-Dio.
- 💪 [OPT] JSON Tree view will remember the last search type.

## v3.0.33 <small><small>*2026-01-07*</small></small>
- 💪 [OPT] Automatically format node content in JSON tree view.
- 💪 [OPT] WebSocket testing will cache the last sent message.
- 🐞 [FIX] The bug where HTTP redirects did not correctly handle current path redirects.

## v3.0.32 <small><small>*2026-01-05*</small></small>
- 💪 [OPT] In the Cookie view, copying icon now copies the concatenated cookie string instead of key-value entries.
- 💪 [OPT] JSON tree view node context menu adds copy dictionary path option.
- 💪 [OPT] Protocol version is no longer specified when copying cURL from the traffic list.
- 💪 [OPT] Code snippet for Java-HttpClient adds main method and prints body text to console.
- 🐞 [FIX] The bug where code snippet for Java-HttpClient did not correctly handle query and form encoding.
- 🐞 [FIX] The bug where code snippet for Python-http.client did not correctly handle query and form encoding.
- 🐞 [FIX] The bug where WebSocket details changed with data updates.
- 🐞 [FIX] The bug where SSE details changed with data updates.

## v3.0.31 <small><small>*2025-12-25*</small></small>
- 🚀 [New] Code snippet supports setting indentation.
- 🚀 [New] Code snippet for Python-Requests supports whether to use dictionary parameters.
- 💪 [OPT] Added background color to third-party login icon buttons.
- 💪 [OPT] API testing can inherit common headers defined in the folder when the current is not selected.
- 💪 [OPT] API testing can inherit common parameters defined in the folder when the current is not selected.
- 💪 [OPT] Automatically fill in the `Content-Length` header when generating cURL if a request body is expected but not present.
- 🐞 [FIX] The bug where exporting cURL did not correctly handle duplicate headers.
- 🐞 [FIX] The bug where code snippet did not correctly handle duplicate headers.

## v3.0.30 <small><small>*2025-12-08*</small></small>
- 💪 [OPT] form-data parts no longer send Content-Length headers.
- 🐞 [FIX] The bug where cURL import failed due to CRLF line-break.
- 🐞 [FIX] The bug where cURL import of form-data requests lost custom part headers.
- 🐞 [FIX] The bug where the text editor did not correctly locate the next match after replacing content.

## v3.0.29 <small><small>*2025-12-04*</small></small>
- 💪 [OPT] Add refresh option to HAR tab context menu.
- 🐞 [FIX] Digest authorization did not correctly handle environment variables.

## v3.0.28 <small><small>*2025-11-18*</small></small>
- 💪 [OPT] Replace cURL command parser.
- 💪 [OPT] Importing curl no longer blocks if a file is not found.
- 💪 [OPT] form-data adds a warning for missing files.
- 💪 [OPT] Compatible with some non-standard `content-type` types.
- 🐞 [FIX] HEX view in WebSocket and SSE could not gain focus, causing shortcut keys to be not working.
- 🐞 [FIX] SSE view in traffic list did not display data due to encodings.
- 🐞 [FIX] XML prettify did not correctly handle nested `>` and `<` characters.
- 🐞 [FIX] Importing cURL did not handle single and double quotes correctly.

## v3.0.27 <small><small>*2025-11-18*</small></small>
- 💪 [OPT] Display all new version logs during version updates.
- 💪 [OPT] Display VPN addresses in the IP list.
- 💪 [OPT] Automatically clean up outdated log files.
- 🐞 [FIX] Remove trailing `;` when importing cURL headers with empty values.
- 🐞 [FIX] Application does not automatically open files when launched from file association.
- 🐞 [FIX] API request tab save prompt status not displaying correctly in some cases.
- 🐞 [FIX] Tabs did not restore the previously selected remote device after app restart.

## v3.0.26 <small><small>*2025-11-14*</small></small>
- 💪 [OPT] Improve the logic for creating APIs from raw HTTP messages.
- 💪 [OPT] cURL import input box automatically gains focus.
- 💪 [OPT] cURL import automatically filters leading and trailing spaces and line breaks.
- 💪 [OPT] API request form supports selecting multiple files at once.
- 💪 [OPT] API request body formdata will show more action icon by default.
- 💪 [OPT] API request body formdata switches to file type automatically open file selector.
- 💪 [OPT] API request body formdata switches to multiline text type automatically open text editor and focus.
- 🐞 [FIX] Data is not displayed initially in non-table mode.
- 🐞 [FIX] API request apikey authorization value was used incorrectly.
- 🐞 [FIX] Email addresses containing `+` were not passing validation.

## v3.0.24 <small><small>*2025-11-12*</small></small>
- 🐞 [FIX] Data loss of secondary folders when upgrading from versions before v2.32.0 to the new version.

## v3.0.23 <small><small>*2025-11-11*</small></small>
- 💪 [OPT] Check if the current version is a downgrade and display a warning.
- 🐞 [FIX] API authorization referencing environment variables not taking effect.
- 🐞 [FIX] API authorization type switching not taking effect.
- 🐞 [FIX] WebSocket request header case sensitivity issue.
- 🐞 [FIX] Custom theme color settings are not working.
- 🐞 [FIX] Rewrite query parameters are double encoded.
- 🐞 [FIX] Unable to open HAR files.
- 🐞 [FIX] Opening history and favorites did not correctly display loading and error messages.

## v3.0.22 <small><small>*2025-11-05*</small></small>
- 💪 [OPT] Improve login and registration process.
- 💪 [OPT] Add compatibility check for `curl_close` in generated PHP code.
- 🐞 [FIX] `{{` and `}}` in JSON would be incorrectly replaced with `<<` and `>>` when importing collection data.
- 🐞 [FIX] WebSocket requests created from the sidebar `+` menu were incorrectly created as HTTP requests.

## v3.0.21 <small><small>*2025-11-05*</small></small>
- 🚀 [NEW] Changed premium authorization from license to account.
- 🚀 [NEW] Support for cloud data storage.
- 🚀 [NEW] Support for multi-device synchronization and collaboration.
- 🚀 [NEW] A new tab for environment variable editing.
- 🚀 [NEW] Now can preview SVG images.
- 💪 [OPT] Changed the URL auto-completion scheme from https to http.
- 💪 [OPT] cURL import will automatically handle JSON escape characters.
- 💪 [OPT] Improved error message for environment variable name.
- 💪 [OPT] In code snippet, using dynamic import for Node fetch in code snippet.
- 💪 [OPT] In code snippet, axios outputs the response body instead of the entire response object.
- 💪 [OPT] Entries are now displayed in text mode instead of table mode by default.
- 💪 [OPT] Ignore traffic records larger than 16MB when searching to prevent OOM.
- 💪 [OPT] 64-bit devices support 16k page size alignment.
- 🐞 [FIX] Rewrite help document path redirected incorrectly.
- 🐞 [FIX] Closing a newly created, unedited API would prompt a save request.
- 🐞 [FIX] Urlencode encoding was incorrect.
- 🐞 [FIX] Custom proxy settings for API testing were not saved correctly.
- 🐞 [FIX] The tab modification status was not updated in time when the API request body was modified.
- 🐞 [FIX] API redirection failed to handle the location starting with `//`.
- 🐞 [FIX] API request global settings did not take effect in certain scenarios.
- 🐞 [FIX] API request inherited basic auth environment variables were not resolved.
- 🐞 [FIX] API request basic auth environment variables were not effective after switching the current environment.
- 🐞 [FIX] Hoppscotch environment variables were lost after import.
- 🐞 [FIX] Malformed cookies could cause the app to freeze.
- 🐞 [FIX] Cookie creation and editing did not take effect.
- 🐞 [FIX] Some HAR files could not be parsed correctly.
- 🐞 [FIX] Search results in the text editor could be obscured.
- 🐞 [FIX] HTTP2 requests could fail in certain situations.
- 🐞 [FIX] Selecting items in the traffic list and adding it to a new session would clear the list.
- 🐞 [FIX] Input an invalid regex in HexViewer search would cause always no result.
- 🐞 [FIX] Long press options on the tab and Tooltip conflicted.
- 🐞 [FIX] Paste multi-line text from the IME's clipboard will make text editor display abnormally.
- 🐞 [FIX] Tab index in history page is incorrect.
- 🐞 [FIX] Version update prompt was obscured by the bottom navigation bar.

## v2.33.12 <small><small>*2025-04-23*</small></small>
- 💪 [OPT] Reduce memory usage and lag in some scenarios.
- 💪 [OPT] Large data is displayed as `<...>` in the raw tab to avoid performance issues.
- 💪 [OPT] Python-Requests code snippet will use full url instead of param dict.
- 💪 [OPT] The `=` in the parameter value of URL is no longer automatically transcoded to `%3D`.
- 💪 [OPT] Collaborative QR code IP address list will remove the VPN virtual address.
- 🐞 [FIX] The bug that the parameter name and parameter value of the URL will be lost when both are empty.
- 🐞 [FIX] A bug that caused a traffic loop when accessing the device remotely after switching networks.

## v2.33.11 <small><small>*2025-04-22*</small></small>
- 💪 [OPT] SSE list supports switching between positive and reverse order.
- 💪 [OPT] WebSocket list supports switching between forward and reverse order.
- 🐞 [FIX] The bug that the WebSocket frame read status is incorrect after search and filtering.
- 🐞 [FIX] The bug that the HTTP method of the new location is not changed to GET during 301, 302 and 303 redirection.
- 🐞 [FIX] The bug that the icon button may not trigger the click event when clicked continuously.

## v2.33.10 <small><small>*2025-04-21*</small></small>
- 💪 [OPT] When MIME is non-text type, the data will not be detected for character encoding.
- 💪 [OPT] API testing turns off `Follow Debug` will switch to `Unset` instead of `Follow System`.
- 🐞 [FIX] The bug that data saved under the `Hex` may not be the displayed data.

## v2.33.9 <small><small>*2025-04-15*</small></small>
- 💪 [OPT] Copy as JSON will automatically remove the built-in empty value header.

## v2.33.8 <small><small>*2025-04-02*</small></small>
- 💪 [OPT] WebSocket and SSE JSON payload will prettified automatically.
- 💪 [OPT] Multi-select mode for adding target applications.
- 🐞 [FIX] The bug that the `Content-Type` header is not automatically deleted when creating form-data API from traffic list.
- 🐞 [FIX] The bug that generated MITM certificates are not cleared after importing CA certificate.
- 🐞 [FIX] The bug that some requests have been completed but the status is displayed as processing or abort.
- 🐞 [FIX] The bug that cURL export does not correctly handle JSON comments.

## v2.33.7 <small><small>*2025-03-27*</small></small>
- 🐞 [FIX] The bug that the boundary in `Content-Type` was missing in form-data requests.

## v2.33.6 <small><small>*2025-03-27*</small></small>
- 💪 [OPT] Set the built-in headers `Content-Type` and `Content-Length` of API to be unchecked.
- 💪 [OPT] Some icons of the API text input box are no longer displayed as available when there is no content.
- 💪 [OPT] When cURL imports urlencode, it will automatically decode the key-value.
- 💪 [OPT] When cURL exports urlencode, if the value is empty, the equal sign will be omitted.
- 🐞 [FIX] The bug that the built-in header `Content-Length` of API may lost.

## v2.33.5 <small><small>*2025-03-20*</small></small>
- 💪 [OPT] JSON syntax highlighting uses loop mode.
- 💪 [OPT] JSON Streaming data is automatically combined into an array when displayed.
- 💪 [OPT] Set-Cookie parsing no longer verifies data.
- 🐞 [FIX] The bug that `+` in URL parameters is automatically encoded as `%2B`.
- 🐞 [FIX] The bug that the new location URL has an encoding error in redirection.

## v2.33.4 <small><small>*2025-03-17*</small></small>
- 🐞 [FIX] A bug that API converts `%20` to `+`.
- 🐞 [FIX] A bug that duplicate `Transfer-Encoding` and `Content-Encoding` will cause repeated decoding.

## v2.33.3 <small><small>*2025-03-12*</small></small>
- 💪 [OPT] Greatly improve the performance of JSON syntax highlighting.
- 💪 [OPT] Improve the implementation of HTTP2 protocol.
- 🐞 [FIX] The bug of abnormal syntax highlighting when the HTTP header contains a name starting with a number.
- 🐞 [FIX] The bug of abnormal syntax highlighting when the HTTP header contains a dot symbol.

## v2.33.2 <small><small>*2025-03-07*</small></small>
- 💪 [OPT] Support disabling URL input autocomplate in API request settings.
- 🐞 [FIX] SSE cannot be displayed when response header Content-Type contains charset.

## v2.33.0 <small><small>*2025-03-04*</small></small>
- 💪 [OPT] Automatically restore the response data of API testing after the application is restarted.
- 💪 [OPT] Turn off automatic query parameter decoding when inputting URL in API testing.
- 💪 [OPT] API testing provides query parameter decoding option.
- 💪 [OPT] The default setting of REST proxy option is changed to `No Proxy`.
- 💪 [OPT] API collection will check and fix duplicate IDs.
- 💪 [OPT] Unify the size and color value of borders and dividers.
- 💪 [OPT] Automatically refresh cookies when redirecting.
- 🐞 [FIX] The bug that redirect data is displayed in disorder.
- 🐞 [FIX] The bug that the prompt in traffic details is incorrect when the root certificate is not installed.

## v2.32.5 <small><small>*2025-02-26*</small></small>
- 💪 [OPT] Disable charset detection for JSON data, and use utf-8 by default.

## v2.32.4 <small><small>*2025-02-26*</small></small>
- 💪 [OPT] Improve charset detection mechanism.
- 🐞 [FIX] A bug in which garbled characters may be displayed after modifying data using rewrite, breakpoints, and scripts.

## v2.32.3 <small><small>*2025-02-25*</small></small>
- 💪 [OPT] Automatic inference will be attempted when charset is not specified in the `Content-Type` header.
- 💪 [OPT] The export curl window will no longer be automatically closed after copying.
- 💪 [OPT] The limit of database capacity is increased from 10G to 64G.
- 💪 [OPT] The API collection setting page supports left and right sliding tabs.
- 🐞 [FIX] A bug that REST API may fail to merge cookies.
- 🐞 [FIX] A bug that may show a gray screen when opening the favorited WebSocket.
- 🐞 [FIX] A bug that causes the redirect title display to overlap.
- 🐞 [FIX] A bug that causes incorrect response body processing when the response header does not contain `Content-Length` and `Transfer-Encoding`.
- 🐞 [FIX] The bug that the API collection list is not updated after the API is updated.
- 🐞 [FIX] The bug that the environment variable displays the data import entry.

## v2.32.2 <small><small>*2025-02-21*</small></small>
- 💪 [OPT] Report server supports uploading a user defined tag.
- 💪 [OPT] Android network request stacktrace supports syntax highlighting.
- 💪 [OPT] JSON tree key-value width adjustment is more sensitive.
- 🐞 [FIX] The bug that a gray screen will shown when exporting curl of basic auth API.
- 🐞 [FIX] The bug that basic authorized curl becomes digest authorized after import.

## v2.32.1 <small><small>*2025-02-19*</small></small>
- 🐞 [FIX] The bug where the API collection subfolder name may become untitled after upgraded from an old version.

## v2.32.0 <small><small>*2025-02-17*</small></small>
- ❗ [IMP] Data structure upgrade, please do not downgrade to the old version after upgrading.
- 🚀 [NEW] API collection supports folder-level configuration like authorization and scripting.
- 💪 [OPT] Redesign the UI/UX of HTTP custom method management.
- 💪 [OPT] JSON tree view supports node single-click.
- 💪 [OPT] File naming rules for traffic list data export.
- 💪 [OPT] The description of the user certificate installation guide is more accurate.
- 🐞 [FIX] A bug that the API tab fails to be automatically closed when deleting an API from the collection.
- 🐞 [FIX] A bug that the API header name uses environment variables to prompt an illegal name.
- 🐞 [FIX] A bug that the Android network stack information is not saved in the history.
- 🐞 [FIX] A bug that the collaborative QR code displays no valid IP address.
- 🐞 [FIX] A bug that the Android official document link is misspelled in English.
- 🐞 [FIX] A bug that a crash may occur when opening the application list.
- 🐞 [FIX] A bug that the API collection page does not return to the parent directory but returns to the homepage after pressing the back key.

## v2.31.3 <small><small>*2025-01-21*</small></small>
- 🐞 [FIX] The bug that the exported raw data has no separator between request and response.
- 🐞 [FIX] in API testing, the sent request body is not updated after replacing the content.

## v2.31.2 <small><small>*2025-01-15*</small></small>
- 🐞 [FIX] The bug that API testing Bearer Token authorization cannot be used.
- 🐞 [FIX] The bug that some text is overflow or clipped.

## v2.31.1 <small><small>*2025-01-14*</small></small>
- ❗ [IMP] Data structure upgrade, please do not downgrade to the old version after upgrading.
- 💪 [OPT] API testing supports JSON single-line comments.
- 💪 [OPT] User-Agent is no longer filled in by default, but the request sent will still use the Reqable flag.
- 💪 [OPT] After disabling Reqable Id in the API settings, this item will no longer be displayed in the header list.
- 💪 [OPT] Form-data body supports entering JSON key-value pairs in text mode.
- 💪 [OPT] In API testing, comments in text editing mode will be highlighted.
- 🐞 [FIX] The bug that the data of unchecked parameters in API testing is wrong after reloading.
- 🐞 [FIX] The bug that digest authorization may fail.
- 🐞 [FIX] The bug that the cURL imported with cmd format did not correctly handle some `^` escape characters.
- 🐞 [FIX] The bug that some JSONP could not be automatically parsed into JSON.
- 🐞 [FIX] The bug that the environment variables were not displayed properly in ellipsis mode in the table view.
- 🐞 [FIX] The bug that may report an error when starting after upgrading the version.
- 🐞 [FIX] The bug that the pop-up window cannot be opened correctly when exporting cURL for illegal URLs.
- 🐞 [FIX] The bug that the rewrite, breakpoint and scripting may cause some HTTP2 requests to fail.

## v2.30.4 <small><small>*2025-01-10*</small></small>
- ❗ [BETA] v2.31.0 beta testing.

## v2.30.3 <small><small>*2024-12-05*</small></small>
- 🐞 [FIX] The bug that failed to import cURL in cmd format.
- 🐞 [FIX] The bug that text search has results but cannot be automatically located.
- 🐞 [FIX] The bug that text rendering issue in search mode.

## v2.30.2 <small><small>*2024-11-29*</small></small>
- 💪 [OPT] Some large texts cause the application to freeze.
- 💪 [OPT] SSE supports displaying non-standard formatted messages.
- 💪 [OPT] SSE search is not case-sensitive now.
- 💪 [OPT] SSE message list supports the shortcut key `Control + F` to open the search input.
- 💪 [OPT] SSE message list displays raw data instead of prettified data.
- 💪 [OPT] WebSocket frame list supports the shortcut key `Control + F` to open the search input.
- 💪 [OPT] WebSocket frame list displays raw data instead of prettified data.
- 💪 [OPT] JSON Tree supports copying the path of a node.
- 💪 [OPT] JSON Tree supports expanding and collapsing all child nodes.
- 💪 [OPT] JSON type detection is more accurate.
- 💪 [OPT] JSONP is automatically parsed as JSON format.
- 💪 [OPT] SSE message list supports long-press context menu.
- 💪 [OPT] WebSocket frame list supports long-press context menu.
- 🐞 [FIX] A bug that caused the application to crash when inputting an non-ascii domain name.
- 🐞 [FIX] A bug that failed to import the API through cURL in some cases.

## v2.30.1 <small><small>*2024-11-26*</small></small>
- 🚀 [NEW] Fully support SSE real-time streaming.
- 🚀 [NEW] API testing supports digest-auth authorization.
- 🚀 [NEW] Add JSON tree viewer.
- 💪 [OPT] Minor adjustments to the background colors of light and dark themes.
- 💪 [OPT] MITM proxy server requests will display in the traffic list.
- 💪 [OPT] The request body and response body will automatically save the state when switching between different views.
- 💪 [OPT] The URL generated by the basic authorization request uses the `--basic` parameter instead of the `Authorization` request header.
- 💪 [OPT] Payload with encoding errors will display the original data instead of the FormatException error.
- 🐞 [FIX] The bug of infinite loop when sending requests to MITM server with LAN IP.

## v2.29.2 <small><small>*2024-11-14*</small></small>
- 🐞 [FIX] The bug that name of attachment file is incorrect.
- 🐞 [FIX] The bug that some HTTP traffic may not be displayed correctly.

## v2.29.1 <small><small>*2024-11-14*</small></small>
- 🐞 [FIX] The bug that the `-u` authorization is lost after importing cUrl.
- 🐞 [FIX] The bug that some HTTP traffic may not be displayed.

## v2.29.0 <small><small>*2024-11-10*</small></small>
- 🚀 [NEW] Some lists provide sorting options.
- 💪 [OPT] The API `Omit Equal Sign` option is moved to the request settings.
- 💪 [OPT] Python-Requests code generation template.
- 🐞 [FIX] The file name for uploading is no longer URL-encoded.
- 🐞 [FIX] The bug that multipart header names are converted to lowercase when parsing.

## v2.28.0 <small><small>*2024-11-04*</small></small>
- 🚀 [NEW] The `Raw` tab will display the decoded body by default.

## v2.27.2 <small><small>*2024-10-29*</small></small>
- 💪 [OPT] Adjust UI of some dialogs.
- 💪 [OPT] Keep the selected display type of body when switching.
- 💪 [OPT] Remember the `Group by Host` option.
- 🐞 [FIX] The bug that adding or modifying the comment of favorites will not be saved.
- 🐞 [FIX] The bug that non-ASCII file names cause multipart data to not display properly.
- 🐞 [FIX] The bug that some settings do not take effect when importing cURL or HTTP raw for API.

## v2.27.1 <small><small>*2024-10-22*</small></small>
- 🚀 [NEW] Support more accent colors and user-defined accent colors.
- 🚀 [NEW] Show application information in request overview.
- 🚀 [NEW] Support creating API from HTTP raw request message.
- 💪 [OPT] Request overview will remember the expanded and closed states of each group.
- 💪 [OPT] History will remember the last selected type.
- 💪 [OPT] Generated cURL command will include protocol version.
- 💪 [OPT] Enhance cURL command import.

## v2.26.1 <small><small>*2024-10-14*</small></small>
- 🐞 [FIX] A bug that WebSocket will broken due to incorrect frame codec.

## v2.25.1 <small><small>*2024-10-07*</small></small>
- 🚀 [NEW] Applications support bypass mode.
- 💪 [OPT] WebSocket message timestamp is accurate to milliseconds.
- 💪 [OPT] Android certificate installation guide.
- 💪 [OPT] When selecting the target application, it will remember whether the system application is displayed.
- 💪 [OPT] Now can automatically install user certificate on Android Q and before.
- 🐞 [FIX] A bug that data will be lost after canceling a favorite and then adding it again.
- 🐞 [FIX] A bug that may cause network error in enhanced mode.

## v2.25.0 <small><small>*2024-09-30*</small></small>
- 🚀 [NEW] Introduce favorite request list.
- 🚀 [NEW] Support deleting items in traffic history list.
- 🚀 [NEW] Add `Social and Community` to the sidebar.
- 💪 [OPT] Backup the database instead of deleting it when the database is downgraded and cannot be opened.
- 💪 [OPT] Hide script tab in API testing editor.
- 🐞 [FIX] The bug that AVIF images cannot be displayed normally on some platforms.
- 🐞 [FIX] The bug that Android certificate hash name may lack prefix 0.
- 🐞 [FIX] A bug where creating API request from the traffic list could not automatically back to home.

## v2.24.0 <small><small>*2024-09-23*</small></small>
- 💪 [OPT] Support previewing of image in AVI, AVIF and APNG formats.
- 💪 [OPT] Repeat provides a reuse connection option, and the connection is no longer reused by default.
- 🐞 [FIX] The bug that animated image only display the first frame.

## v2.23.1 <small><small>*2024-09-12*</small></small>
- 💪 [OPT] Deflate encoding supports decoding with and without headers.
- 💪 [OPT] Update the UI style of some multi-line input boxes.
- 🐞 [FIX] The bug of no traffic when switching between local capture and collaborative capture.

## v2.23.0 <small><small>*2024-09-05*</small></small>
- 🚀 [NEW] Support Internationalized Domain Name (IDN) API.
- 💪 [OPT] Use the decoded file name when saving the request and response.
- 🐞 [FIX] The bug that some requests in HAR file cannot be edited and repeated.
- 🐞 [FIX] The bug that importing some cURLs will lose the body payload.

## v2.22.2 <small><small>*2024-08-28*</small></small>
- 💪 [OPT] Backup SharedPreferences and some other config files.
- 💪 [OPT] WebSocket supports clearing message list.
- 💪 [OPT] WebSocket read messages are displayed in gray.
- 💪 [OPT] WebSocket message details display frame number.
- 💪 [OPT] A new overview URL display view.

## v2.22.1 <small><small>*2024-08-27*</small></small>
- 💪 [OPT] HAR files support WebSocket message frames.
- 💪 [OPT] A new URL redirection UI and UX.
- 💪 [OPT] The title bar more menu is no longer folded twice.
- 🐞 [FIX] A bug that the API testing environment variables may cause the request to fail.
- 🐞 [FIX] A bug that the API testing history may lose the response body.

## v2.22.0 <small><small>*2024-08-19*</small></small>
- 💪 [OPT] Improve configuration file storage performance.
- 🐞 [FIX] Form form multiple decoding causes `+` to become a space bug.
- 🐞 [FIX] The bug that HexViewer selection may be lost in WebSocket viewing.
- 🐞 [FIX] The bug that deflate is not correctly encoded and decoded.
- 🐞 [FIX] The bug that environment variable in `Basic Auth` is not working.

## v2.21.4 <small><small>*2024-08-08*</small></small>
- 💪 [OPT] Duration time format of history.
- 💪 [OPT] HexViewer supports viewing the total count of bytes.
- 💪 [OPT] Improve the interactive experience of ImageViewer.
- 💪 [OPT] Improve the WebSocket UI.
- 💪 [OPT] Bearer Token input box is changed from single line to multiple lines.
- 💪 [OPT] HTTP request method and response status code can go to MDN documentation.
- 💪 [OPT] Editor search no longer displays the result count.
- 🐞 [FIX] A bug that HTTP raw message syntax may not be highlighted.

## v2.21.2 <small><small>*2024-08-02*</small></small>
- 💪 [OPT] Supports HTTP `103 Early Hints`.
- 💪 [OPT] Supports HTTP2 `Trailers`.
- 💪 [OPT] Supports `Windows-31J`, `Shift-31J` and `EUC-JP` character encodings.
- 💪 [OPT] Adjust the HexViewer space to better adapt to mobile devices.
- 💪 [OPT] The collaborative device page provides a quick entry for selecting applications.
- 🐞 [FIX] The bug where `Early Hints` causes the response header and body to not display correctly.
- 🐞 [FIX] MITM does not handle `100 Continue` requests correctly.

## v2.21.1 <small><small>*2024-07-29*</small></small>
- 💪 [OPT] Automatically decode URL parameters when importing cURL.
- 🐞 [FIX] A bug that may lose the request body when importing form-data cRUL requests.
- 🐞 [FIX] A bug that the generated code Python-requests may lose the form-data request body.

## v2.21.0 <small><small>*2024-07-23*</small></small>
- 🚀 [NEW] Support editing HAR files.
- 🚀 [NEW] Support access control.
- 🚀 [NEW] Support text editing mode for form-data.
- 🚀 [NEW] Copy query parameters, headers, etc. as JSON.
- 🚀 [NEW] Add `Settings` in the side menu.
- 🚀 [NEW] Add `Feedback` in the side menu.
- 🚀 [NEW] Add `Review App` in the side menu.
- 💪 [OPT] Tab title style and indicator style.
- 💪 [OPT] HAR export request and response body do not use base64 encoding first.
- 💪 [OPT] Compatible with some non-standard IPv6 proxy requests.
- 🐞 [FIX] The bug that that may fail to open HAR file.
- 🐞 [FIX] Secondary proxy authentication issue.
- 🐞 [FIX] The bug that SSL proxy cannot hit some HTTPS requests.
- 🐞 [FIX] A bug that highlighted information is lost when opening sub-list from the grouped host.

## v2.20.2 <small><small>*2024-07-16*</small></small>
- 💪 [OPT] Key-value pair type data supports copying as JSON.
- 🐞 [FIX] The bug that may fail to open HAR file.

## v2.20.1 <small><small>*2024-07-12*</small></small>
- 💪 [OPT] Support HEX viewer for raw message.
- 💪 [OPT] Delete duplicate java.net.http code snippet.
- 💪 [OPT] API testing supports sending request with empty request header value.
- 🐞 [FIX] A bug where importing raw multipart curl loses the last Part.
- 🐞 [FIX] Incorrect implementations for websocket extensions.
- 🐞 [FIX] Open a HAR file will lost the highlighting.

## v2.20.0 <small><small>*2024-07-08*</small></small>
- 🚀 [NEW] Introduce report server feature.
- 🚀 [NEW] Supports `Zstandard` encoding and decoding.
- 🚀 [NEW] Supports C# HttpClient and RestSharp code snippet.
- 🚀 [NEW] Supports Java Apache HttpClient code snippet.
- 🚀 [NEW] Supports raw multipart data from curl.
- 💪 [OPT] SSL proxy rules support configuring port numbers.
- 💪 [OPT] Improve API request cURL import and export input box.
- 💪 [OPT] Improve multipart table mode UI/UX.
- 💪 [OPT] After initializing with collaborative mode, will automatically switch to the remote device page.
- 💪 [OPT] `.0` certificate files can be downloaded from the browser.
- 🐞 [FIX] The bug of syntax highlighting rendering.
- 🐞 [FIX] The bug that request parameters may be lost when reading HAR files.
- 🐞 [FIX] A bug where the host grouping page displays irrelevant domain name data.

## v2.19.1 <small><small>*2024-07-02*</small></small>
- 💪 [OPT] API requests give priority to using custom Host as SNI.
- 💪 [OPT] API request parameters, headers, and form editing automatically convert JSON key-value pairs.
- 💪 [OPT] curl import and export support `--insecure` option.
- 💪 [OPT] Enhanced mode DNS resolution.
- 🐞 [FIX] The bug of the top safe area height being too large.

## v2.19.0 <small><small>*2024-06-26*</small></small>
- 🚀 [NEW] Support enhanced mode and non-enhanced capture mode.
- 💪 [OPT] The traffic export provides more options.
- 💪 [OPT] The image preview displays information such as format, size and size.
- 💪 [OPT] If the Download directory does not exist, will automatically create it.
- 💪 [OPT] In enhanced mode, virtual DNS strategy is used instead of the direct strategy.
- 💪 [OPT] Apps can be added/deleted when vpn is started.
- 🐞 [FIX] The bug that the remote device details page do not exit after deleting the device.

## v2.18.1 <small><small>*2024-06-17*</small></small>
- 💪 [OPT] Cookie view allows cookies to be displayed in a merged or split.
- 💪 [OPT] Traffic list allows cURLs for multiple requests to be copied at once.
- 💪 [OPT] Traffic list allows multiple API requests to be created at once.
- 💪 [OPT] More options are provided for sharing and exporting traffic item.
- 💪 [OPT] Long press menu of collaborative device in sidebar supports deleting device.
- 💪 [OPT] Title action menu of collaborative device supports viewing device info.
- 💪 [OPT] Click the warning icon in the collaborative device title bar can synchronize the certificate directly instead of jumping to the device detail page.
- 🐞 [FIX] A bug that ALPN is displayed incorrectly.
- 🐞 [FIX] A bug that some empty tips are displayed incorrectly.
- 🐞 [FIX] A bug that using IP by SOCKS proxy are automatically bypassed by SSL proxying.
- 🐞 [FIX] A bug that restarting MITM proxy server may fail.
- 🐞 [FIX] The bug that the collaborative device synchronization data will reset the device name.
- 🐞 [FIX] The bug that the status of the warning icon in the collaborative device title bar is not updated in time.

## v2.18.0 <small><small>*2024-06-11*</small></small>
- 🚀 [NEW] WebSocket frames support search and filtering.
- 💪 [OPT] Improve the prompt text for errors of certificate import and export.
- 💪 [OPT] The `=` in the API request URL is no longer automatically encoded.
- 💪 [OPT] Improve the Android certificate installation guide.
- 🐞 [FIX] The bug that single quotes are not escaped when importing and exporting cURL.
- 🐞 [FIX] The bug that the SSL certificate enable/disable status cannot be saved.
- 🐞 [FIX] The bug that the SSL certificate domain name modification cannot be saved.

## v2.17.0 <small><small>*2024-06-05*</small></small>
- 🚀 [NEW] Support `SSL Proxying`.
- 🚀 [NEW] Add a search icon in `Raw` tab.
- 🚀 [NEW] Remove magic service application.
- 🚀 [NEW] Support IPv6.
- 💪 [OPT] Remove `SSL Bypass` and merge it into the `SSL Proxying`.
- 💪 [OPT] Provide more export solutions for capture traffic.
- 💪 [OPT] Automatically remember word wrap status.
- 💪 [OPT] Support opening the browser to download the crt format certificate.
- 🐞 [FIX] A bug that the API request Cookie path is forcibly converted to lowercase.
- 🐞 [FIX] A bug that the SOCKS proxy does not display the host if hits SSL bypass.

## v2.16.1 <small><small>*2024-05-20*</small></small>
- 🚀 [NEW] Support starting app from HAR file.
- 💪 [OPT] HTTP2 disables server push by default.
- 💪 [OPT] Traffic list in host view will receive updates.
- 🐞 [FIX] The bug of gray screen when opening from host traffic list.

## v2.16.0 <small><small>*2024-05-17*</small></small>
- 🚀 [NEW] WebSocket supports list display mode.
- 🚀 [NEW] Request parameter supports whether to omit `=` for empty value.
- 🚀 [NEW] Supports quick selection of target applications from the home page.
- 💪 [OPT] Creating API requests from the traffic list no longer checks non-ASCII characters.
- 💪 [OPT] The default display of WebSocket is changed from chat mode to list mode.
- 💪 [OPT] WebSocket chat mode performance.
- 💪 [OPT] Hide system applications by default in target app selection.
- 💪 [OPT] Applications will be sorted by update time in target app selection.
- 💪 [OPT] Improve the application list loading time.
- 🐞 [FIX] The bug where WebSocket filtering does not reset type and code filters.

## v2.15.1 <small><small>*2024-05-13*</small></small>
- 💪 [OPT] Prompted to turn off SSL certificate verification when a certificate error occurs.
- 💪 [OPT] The count of sub-files is displayed after the API collection name.
- 💪 [OPT] API collection supports expanding/collapsing all subfolders.
- 🐞 [FIX] The bug of HTTP proxy request failure in some cases.
- 🐞 [FIX] The bug of losing request headers when importing Reqable collection.
- 🐞 [FIX] Weird text rendering issue after the system installs custom fonts.

## v2.15.0 <small><small>*2024-05-09*</small></small>
- 🚀 [NEW] Supports configuring custom SSL certificates.
- 🚀 [NEW] Supports previewing SSL certificate details in capture overview.
- 🚀 [NEW] Supports creating REST API from redirected URLs.
- 💪 [OPT] Certificate info will display more details.
- 💪 [OPT] Adjust the UI details of redirect Tab.
- 💪 [OPT] The copy button of `Cookie View` will copy the full cookie string instead of the key-value pair.
- 🐞 [FIX] A bug where `Content-Type` may be lost when copying cURL from traffic list.
- 🐞 [FIX] The bug that the content of the client certificate in the overview is incorrect.

## v2.14.1 <small><small>*2024-04-30*</small></small>
- 💪 [OPT] Traffic analysis supports abnormal requests with `Content-Length`.
- 💪 [OPT] The file name of request and response body.
- 💪 [OPT] API testing no longer verifies the validity of response headers.
- 🐞 [FIX] The bug that the secondary proxy connection may fail.
- 🐞 [FIX] The bug of API testing settings being reset after restarting the application.
- 🐞 [FIX] A bug where some files were not cleaned after deleting the API testing history.
- 🐞 [FIX] The bug that parsing API testing query input incorrectly.
- 🐞 [FIX] The bug that root certificate cannot be downloaded in collaboration mode.

## v2.14.0 <small><small>*2024-04-29*</small></small>
- 💪 [OPT] Traffic analysis supports abnormal requests with `Content-Length`.
- 💪 [OPT] The file name of request and response body.
- 💪 [OPT] API testing no longer verifies the validity of response headers.
- 🐞 [FIX] The bug that the secondary proxy connection may fail.
- 🐞 [FIX] The bug of API testing settings being reset after restarting the application.
- 🐞 [FIX] A bug where some files were not cleaned after deleting the API testing history.
- 🐞 [FIX] The bug that root certificate cannot be downloaded in collaboration mode.

## v2.13.0 <small><small>*2024-04-24*</small></small>
- 🚀 [NEW] API testing supports setting whether to verify SSL certificate.
- 🚀 [NEW] API testing response displays redirect URLs.
- 💪 [OPT] Clear cache in settings will only clear temporary data and not include user data.
- 💪 [OPT] Reduce the size of the toolbar menu that pops up after selection in the editor.
- 💪 [OPT] UI details of license pricing page.
- 🐞 [FIX] The bug that the redirected request will fail due to incorrect `Host` header value.
- 🐞 [FIX] The bug that `OPTIONS` request status is incorrect.
- 🐞 [FIX] The bug of clearing cache and resetting app in settings does not take effect.

## v2.12.1 <small><small>*2024-04-19*</small></small>
- 🐞 [FIX] The bug of API request global setting not taking effect in some cases.
- 🐞 [FIX] The bug that the API request domain name cannot be associated with cookies when using environment variables.
- 🐞 [FIX] The bug that `=` and `&` in API request query entry are not automatically encoded.
- 🐞 [FIX] A bug that some exceptions caused by automatic decoding of API query when created from the traffic list.
- 🐞 [FIX] The bug that the table mode input autocomplte list will be display incomplete near the bottom of the application.
- 🐞 [FIX] A bug that may cause crash when importing p12 certificate.

## v2.12.0 <small><small>*2024-04-13*</small></small>
- 🚀 [NEW] Automatic generate a magisk module to install CA certificate.
- 🚀 [NEW] Supports purchasing lifetime professional license.
- 💪 [OPT] Prompt whether to clear license information when unregistering license.
- 💪 [OPT] Automatically delete configuration backup files older than 14 days.
- 💪 [OPT] Refactor the Android certificate installation guide.
- 🐞 [FIX] The bug that the editor input keyboard cannot pop up.
- 🐞 [FIX] The bug where the newline key in the editor cannot work.

## v2.11.1 <small><small>*2024-04-09*</small></small>
- 🚀 [NEW] Remove the restriction of API collections for Community Edition.
- 💪 [OPT] Remove the restriction that the depth of API collections is up to 4.
- 💪 [OPT] Display text first if `application/octet-stream` is a text.
- 💪 [OPT] Adjust the UI margin of the traffic list.
- 💪 [OPT] Adjust the URL display color in the traffic list.
- 🐞 [FIX] The bug of incorrect toolbar position of the code editor.
- 🐞 [FIX] The bug that the selector handles are not displayed after the code editor is long pressed.
- 🐞 [FIX] The bug that uninstalled apps are not displayed in the target app list.

## v2.10.1 <small><small>*2024-04-02*</small></small>
- 💪 [OPT] Query parameter parsing automatically identifies gbk encoding.
- 💪 [OPT] Open a new page instead of a dialog to view url.
- 🐞 [FIX] The bug that the environment variable `<<url>>` is not highlighted.
- 🐞 [FIX] The bug of abnormal `chunked` decoding in some cases.
- 🐞 [FIX] The bug that exporting HAR throws the format error.

## v2.10.0 <small><small>*2024-03-29*</small></small>
- 🚀 [NEW] Support opening all APIs in the collection at one time.
- 🚀 [NEW] Increase the available number of API collections for Community Edition users from 2 to 3.
- 🚀 [NEW] Increase the available number of Environments for Community Edition users from 2 to 3.
- 🐞 [FIX] A bug where duplicate encoding of request parameters in code generation.
- 🐞 [FIX] Corrected the logic for saving form requests in API testing.
- 🐞 [FIX] A bug where there was an exception in parsing text for API request parameters.
- 🐞 [FIX] A bug where parameters and headers starting with `_` were not highlighted.
- 🐞 [FIX] A bug where environment name is empty.
- 🐞 [FIX] A bug where illegal values in Set-Cookie were not displayed correctly.
- 🐞 [FIX] The bug of incorrect HEX export data.
- 🐞 [FIX] A bug where input content was lost in certain scenarios in the text editor.

## v2.9.0 <small><small>*2024-03-22*</small></small>
- 🚀 [NEW] Introduce environment variables.
- 🚀 [NEW] Now can rename the API request.
- 💪 [OPT] Generate Python-Requests code using query parameters instead of long url.
- 🐞 [FIX] The bug that API can not use Python script to process form data.
- 🐞 [FIX] The bug that API space will encodes to `%20` rather than `+`.
- 🐞 [FIX] The bug that it will prompt to save when closing the API test tab.
- 🐞 [FIX] The bug that correctly to handle `--data-raw` when importing a cURL.

## v2.8.2 <small><small>*2024-03-06*</small></small>
- 💪 [OPT] Coloring request methods.
- 💪 [OPT] Correct some tips.
- 🐞 [FIX] The bug of importing ApiFox collection failed in some cases.
- 🐞 [FIX] The bug where the response raw message is incorrect.
- 🐞 [FIX] Incorrect highlighting of query parameters and cookies.
- 🐞 [FIX] The bug where `startedDateTime` of the exported HAR format is incorrect.
- 🐞 [FIX] The bug that the app name is displayed incorrectly.

## v2.8.0 <small><small>*2024-02-29*</small></small>
- 🚀 [NEW] Available API tabs of community version are increased from 2 to 4.
- 🚀 [NEW] Adds three new tabs, Cookies, Set-Cookies and Comment.
- 🚀 [NEW] Now you can comment a traffic record.
- 🚀 [NEW] Custom request and response tabs.
- 💪 [OPT] Adjust the margins of the dialogs.
- 🐞 [FIX] The cookie automatic update mechanism causes a bug that requires saving when closing a API Tab.
- 🐞 [FIX] The bug of incorrect parsing of the '--data-urlencode' parameter when importing a cURL.
- 🐞 [FIX] The bug in which the content displayed in the Tab title is truncated.
- 🐞 [FIX] The bug where `wss` in HAR file is recognized as `ws`.
- 🐞 [FIX] The bug where the content at the bottom of some dialogs is incompletely displayed.
- 🐞 [FIX] The bug that the editor toolbar display and disappear are incorrectly handled.

## v2.7.1 <small><small>*2024-02-22*</small></small>
- 💪 [OPT] HEX will be displayed first when the image data decoding fails.
- 🐞 [FIX] The bug of incorrect encoding and decoding of URL query parameters.
- 🐞 [FIX] The bug in parsing HAR files does not correctly handle the MIME type.
- 🐞 [FIX] The bug of secondary proxy account authentication not works.

## v2.7.0 <small><small>*2024-02-20*</small></small>
- 🐞 [FIX] The bug that the unmodified API will prompt to save when closing.
- 🐞 [FIX] The bug that closing other tabs will close all tabs.
- 🐞 [FIX] The bug of incorrect encoding of `space` and `=` in request query parameters.

## v2.6.3 <small><small>*2024-02-07*</small></small>
- 💪 [OPT] Remote device will wait for 5 seconds to reconnect.
- 🐞 [FIX] A bug in which the status of magic service is not determined before recording is started.

## v2.6.2 <small><small>*2024-02-04*</small></small>
- 💪 [OPT] Determination logic for entering picture-in-picture mode.
- 🐞 [FIX] A bug where some webSocket requests are not recognized.

## v2.6.1 <small><small>*2024-01-31*</small></small>
- 🚀 [NEW] Code editor supports code auto-completion.
- 🚀 [NEW] Supports manual input the remote device address in collaboration mode initialization.
- 🚀 [NEW] Will display the picture-in-picture window in collaboration mode.
- 💪 [OPT] Correct the guidance command for adb installation certificate.
- 🐞 [FIX] The bug that text syntax highlighting may be incorrect.
- 🐞 [FIX] The bug that missing `/` at the end of URL.
- 🐞 [FIX] The bug that `HexViewer` will get focus by default.
- 🐞 [FIX] The bug that IP was displayed rather than host.
- 🐞 [FIX] The bug that the rescanned device address displays incorrectly after the remote device address changes.
- 🐞 [FIX] The bug that Android 6.0 will crash when scanning QR code.

## v2.5.0 <small><small>*2024-01-25*</small></small>
- 🚀 [NEW] Introduce scripting for API testing.
- 🚀 [NEW] Introduce script templates.
- 🚀 [NEW] Fork templates from public script repositories.
- 🚀 [NEW] Introduce zen mode.
- 🚀 [NEW] Support the x86_64 architecture.
- 💪 [OPT] New console for script editor.
- 💪 [OPT] Remember highlight and application informations when saving HAR files.
- 💪 [OPT] Try to reconnect after the remote device is disconnected.
- 💪 [OPT] Support downloading the root certificate from the browser.
- 🐞 [FIX] The secondary proxy may cause an infinite loop of requests.
- 🐞 [FIX] The bug that unable to capture HTTP2 plaintext traffic.
- 🐞 [FIX] The bug that handling HTTP trailer incorrectly.
- 🐞 [FIX] The bug of failing to handle WebSocket compression extension correctly.
- 🐞 [FIX] The bug that text selection is incorrect after double-clicking a word.
- 🐞 [FIX] The bug that the editor composing menu does not follow the input position.
- 🐞 [FIX] The bug that the remote device connection status displays incorrectly.

## v2.4.1 <small><small>*2024-01-16*</small></small>
- 💪 [OPT] Use form body when creating API requests from the form request cURL.
- 💪 [OPT] Coloring response status line.
- 🐞 [FIX] The bug of duplicate cookie values in the code snippet.
- 🐞 [FIX] The bug that unable to decode deflate data.
- 🐞 [FIX] A bug that may trigger content selection when scrolling the editor.
- 🐞 [FIX] The bug that unable to copy cURL of the WebSocket request.
- 🐞 [FIX] The bug of failing to handle WebSocket compression extension correctly.
- 🐞 [FIX] The bug that cannot create form request or copy cURL from traffic list.
- 🐞 [FIX] The bug that auto-highlighting configuration cannot be saved.
- 🐞 [FIX] The bug that search does not work.

## v2.4.0 <small><small>*2024-01-12*</small></small>
- 🚀 [NEW] Introduce a new secondary proxy feature.
- 🚀 [NEW] Supports double-clicking the title to open the search bar.
- 🐞 [FIX] The bug that the generated cURL does not merge cookies.
- 🐞 [FIX] The bug that the `Referer` header cannot be sent in API requests.
- 🐞 [FIX] The bug of missing `application/x-www-form-urlencoded` header in code snippet.
- 🐞 [FIX] A bug that may crash when exporting P12 format certificate.
- 🐞 [FIX] The bug where the proxy port number display is inconsistent with the actual one.
- 🐞 [FIX] The bug that the remote device may not be able to coordinate after the address is changed.

## v2.3.2 <small><small>*2024-01-08*</small></small>
- 🚀 [NEW] Introduce picture-in-picture mode.
- 💪 [OPT] Adjustment of some UI details.
- 🐞 [FIX] The bug that the raw message in the traffic details cannot be code highlighted.
- 🐞 [FIX] The bug that JSON array type throws an error int code snippet.
- 🐞 [FIX] The selection handles render incorrectly after long pressing to select.
- 🐞 [FIX] The bug that CONNECT requests can be repeated.
- 🐞 [FIX] The bug that the service notification is not displayed.
- 🐞 [FIX] The bug that some devices failed to load the so library correctly.

## v2.3.0 <small><small>*2024-01-05*</small></small>
- 🚀 [NEW] Upgrade the Flutter framework to the latest version 3.16.5.
- 🚀 [NEW] Use Material Design 3 styles.
- 🚀 [NEW] 15 code syntax highlighting color options.
- 🚀 [NEW] Add the application ID column for traffic list.
- 🚀 [NEW] Context menu for traffic overview URL.
- 🚀 [NEW] Introduce secondary proxy for SOCKS and VPN modes.
- 🚀 [NEW] Remote app can control the recording status of the host app.
- 🚀 [NEW] Allow refreshing installed application list.
- 💪 [OPT] Adjust the proxy port detection logic and automatically change the port number when a conflict is detected.
- 💪 [OPT] URL syntax highlighting supports universal schemes.
- 💪 [OPT] Apply URL syntax highlighting for QR code input text.
- 💪 [OPT] The traffic record in collaborative mode will display domain name instead of IP address.
- 💪 [OPT] Enable horizontal scroll gesture to switch tabs.
- 🐞 [FIX] The bug that the urlencode request body may be lost when parsing HAR files.
- 🐞 [FIX] A failure with non-standard HAR connection fields.
- 🐞 [FIX] The bug that the uppercase encoding value such as GZIP cannot be recognized.
- 🐞 [FIX] The bug that the keyboard will pop up when scrolling code editor content.
- 🐞 [FIX] The bug of being unable to collaborative with remote devices when Magic Service is off.

## v2.2.0 <small><small>*2023-12-28*</small></small>
- 🚀 [NEW] API testing supports splitting merged cookies into multiple ones.
- 🚀 [NEW] API testing supports opening additional editors to edit cookies.
- 💪 [OPT] Prevent URL from wrapping automatically in traffic list.
- 💪 [OPT] Remove the custom transition animation effect of entering details from the traffic list.
- 🐞 [FIX] The bug where some items in the traffic list were sorted incorrectly.
- 🐞 [FIX] The bug that the application cannot start in some cases.

## v2.1.1 <small><small>*2023-12-25*</small></small>
- 🚀 [NEW] Allow root certificate regeneration.
- 🚀 [NEW] You can share the app from side drawer.
- 🚀 [NEW] You can add a traffic item to API collections and ssl-bypass rules.
- 💪 [OPT] API testing `reqableId` supports displaying in two lines.
- 💪 [OPT] API testing will automatically fill key-value entries when switching from text.
- 💪 [OPT] Use an external browser to open links instead of within the app.
- 🐞 [FIX] The bug that it is unable to install root certificate.
- 🐞 [FIX] The bug of abnormal display of collaborative QR code when there is no local IP.
- 🐞 [FIX] A bug that the mirror icon will display incorrectly in some cases.
- 🐞 [FIX] A bug where the traffic list application name was too long.
- 🐞 [FIX] The bug that the certificate guide command of adb is incorrect.

## v2.0.0 <small><small>*2023-12-15*</small></small>
- 🚀 [NEW] First version!
