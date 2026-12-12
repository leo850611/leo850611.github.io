---
title: "PortSwigger Server-side Parameter Pollution 解題筆記"
description: "忘記密碼表單背後的第二個請求"
date: 2026-12-12T00:00:00+08:00
slug: portswigger-server-side-parameter-pollution-query-string
categories:
    - Security
tags:
    - PortSwigger
image: server-side-parameter-pollution.png
draft: false
---

忘記密碼表單送出後，後端可能還要向內部 API 查詢帳號資料。如果後端直接把使用者輸入拼進查詢網址，輸入中的特殊字元就可能改變內部請求的參數結構。這就是這題的 Server-side Parameter Pollution（SSPP，伺服器端參數污染）。

## 正常請求與回應

正常流程會回傳遮蔽過的信箱。以下節錄請求行和表單 body，對照後續測試的回應。 [PortSwigger Lab](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string)

```http
POST /forgot-password HTTP/1.1

username=administrator
```

```json
{"result":"*****@normal-user.net","type":"email"}
```

## 雙引號和 `#` 的回應

使用者名稱只有一個雙引號時，回應包含以下錯誤。訊息顯示解析提前到達結尾，解析的層級和格式仍不明。

```text
got EOF at [line 1, column 31]
```

手動在 POST body 的使用者名稱後加上 `#` 後，錯誤變成缺少 `field`。

```json
{"error":"Field not specified."}
```

## 外層表單的 `field`

**`field` 是獨立的表單欄位**

發現 `field` 後，先把它當成外層表單的獨立欄位。試了幾次，回應都和正常流程一樣，仍然是遮蔽過的信箱。

**Request body**

```text
username=administrator&field=type#
```

**Response**

```json
{"result":"*****@normal-user.net","type":"email"}
```

**改變編碼後使用既有帳號**

**Request**

```text
username=administrator%26field=type#
```

**Response**

```json
{"type":"ClientError","code":400,"error":"The field name is not supported."}
```

**同組測試改用不存在的帳號**

**Request**

```text
username=any%26field=type#
```

**Response**

```json
{"type":"ClientError","code":400,"error":"Invalid username."}
```

同一個 `&` 在兩次解析中扮演不同的角色。

1. **解析外層表單。** 後端先用未編碼的 `&` 分隔欄位，再把 `%26` 解碼成 `&`。此時這個 `&` 仍是欄位值的一部分。 [WHATWG URL Standard 的表單解析規則](https://url.spec.whatwg.org/#urlencoded-parsing)
2. **解析內部請求。** 如果後端直接把解碼後的值拼進新的 URL，內部 API 解析 query string 時，就可能把這個 `&` 當成參數分隔符號。因此，後端組新 URL 時需要重新編碼每個參數值。

這也能解釋前面兩種錯誤。既有帳號收到欄位名稱錯誤，換成不存在的帳號則收到使用者名稱錯誤，支持後端分別判讀 `username` 和 `field` 的推測。

## `#` 為什麼會截斷內部請求？

一種可能的實作是後端讀取表單值，再直接拼成內部 API 的 URL。以下使用虛構路徑示意。 [PortSwigger 對 Server-Side Parameter Pollution 的說明](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution)

```text
username = 從表單讀出已解碼的 username
url = "/internal/users?username=" + username + "&view=summary"
用這個 URL 向內部 API 發送 GET 請求
```

POST body 裡的 `#` 是表單資料。頁面送出時會把它編成 `%23`，表單解析時再還原。沿用前面測試的 `administrator#`，如果把這個值直接拼進示意 URL，`#` 就會開始 fragment。HTTP client 會省略 fragment，因此例子中的 `view` 沒有送出。 [MDN 的 URI fragment 說明](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment)

```text
組好的 URL      /internal/users?username=administrator#&view=summary
實際請求行      GET /internal/users?username=administrator HTTP/1.1
```

如果 Lab 的 `field` 也接在使用者名稱後面，就能解釋 `Field not specified.` 這個回應。正常回應的 `"type":"email"` 提供了欄位名稱的線索，PortSwigger 題解也記錄查詢 `email` 會得到和正常流程相同的回應，因此截斷前很可能是 `field=email`。

## 從 JavaScript 找到 `reset_token`

`/static/js/forgotPassword.js` 從目前網址讀取連字號版的 `reset-token`，有值時會轉址到重設密碼頁面 `/forgot-password?reset_token=…`。轉址使用的底線版 `reset_token` 也是後端查詢欄位的候選名稱。

```js
const resetToken = urlParams.get('reset-token');
if (resetToken)
{
    window.location.href = `/forgot-password?reset_token=${resetToken}`;
}
```

HTTP 回應從遮蔽信箱變成重設 token，`type` 也從 `email` 變成 `reset_token`，支持 `field` 決定回傳欄位的推測。

**Request**

```text
username=administrator%26field=reset_token#
```

**Response**

```json
{"result":"679ilj3g68f5pe******************","type":"reset_token"}
```

若頁面的表單程式收到含有 `result` 的 JSON，還會把這個值放進 `Please check your email` 提示。

## Lab 完成結果

這次測試在未存取管理員信箱的情況下，驗證了外洩的重設 token 足以接管 `administrator` 帳號。Lab 最後也完成了刪除 `carlos` 的指定操作。

## 修正方式

透過 `url.searchParams.set()` 設定內部 query 參數，讓參數值中的 `&`、`#` 分別以 `%26`、`%23` 表示。

```js
const url = new URL("https://example.test/internal/users");
url.searchParams.set("username", username);
url.searchParams.set("view", "summary");
```

內部 API 也應依操作用途限制可回傳欄位，避免一般帳號查詢帶回重設 token。 [PortSwigger 對 Server-Side Parameter Pollution 的說明](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution)
