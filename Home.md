# XXX 接口文档

<!-- markdownlint-disable MD033 inline html -->

* 正式服务器地址： https://example.com
* 测试服务器地址： https://xxx.demo.example.com

<!-- 以下是接口概述 -->

## 格式与编码

如非特殊说明，请求的 HTTP body 需格式化为 json 格式，并标记 `Content-Type` 为 `application/json`。

服务器返回也是 json 的，并标记 `Content-Type` 为 `application/json`。

内容的编码方式均为 UTF-8（无 BOM）。

## 鉴权

如非特殊说明，接口请求时需要客户端在 HTTP header 中通过 `Authorization` 字段带上 token，格式为：

> Authorization: ___token___

## 响应

请求成功时，响应 HTTP 状态码为 2xx，返回的内容包在 data 字段里，例如：

```json
{
    "code": 0,
    "data": {
        "seller_id": "1",
        "goods_id": "1",
        "goods_name": "跑鞋",
        "goods_inventory": 1000,
        "add_time": "2016-01-23 14:28:04",
        "goods_describe": "New Balance 余文乐同款",
        "goods_tag": "顺分包邮,s明星同款",
        "goods_price": 260,
        "goods_sales": 150,
        "goods_models": [SKUEntity],
        "goods_cover": ImageEntity
    }
}
```

请求失败，响应 HTTP 状态码为 4xx 或 5xx，返回的 code 非 0，并返回错误信息：

```json
{
    "code": 1000,
    "error": "错误信息"
}
```

<!-- 
响应体里无需重复添加 HTTP 状态码；
状态码尽量按标准的意义返回；
code 建议 1000 起，以便与 HTTP 状态码区分。
-->

通用的错误码有：

* 1003，token 无效，需要用户重新登入

## <a name="response_success"></a>响应：成功或失败

<!-- 这样的接口可能有多个，你可以添加一个链接过来，免于重复说明 -->
<!-- 模版：返回[成功或失败](Home#response_success) -->

有些操作的 API 只需返回是否成功的结果，此时成功返回 `true`：

```json
{
    "data": true
}
```

失败返回 `false`，错误信息是可选的：

```json
{
    "data": false,
    "code": 1000,
    "error": "可选的错误信息"
}
```

## <a name="page"></a>分页请求

<!-- 支持分页的接口会有多个，你可以添加一个链接过来，免于重复说明 -->
<!-- 模版：支持[分页参数](Home#page)，分页大小最大为 50 -->

分页参数：

* page，从 1 开始
* page_size，分页大小，默认 10

注意：请求的分页参数请必须通过 URL 参数传递，不能在 body 中。
<!-- 一般分页的都是 GET 请求，可以不注这段。如果确实需要用 POST 在 body 中用 JSON 把参数传进来，请标记参数类型是整型还是字符串 -->

## 特殊的返回数据

接口返回的日期统一为 ISO 8601 格式，形如 `2018-08-04T01:43:02Z`。

<!-- 日期一般还可以是毫秒时间戳（长整型）、UNIX 时间戳（推荐用浮点）或其他字符串，如 "2018-08-04 09:43:02"，但须注明使用时区 -->

像 id 编号，app 中注意要使用长整型（64位或更高）解析、保存。

## 国际化

<!-- 如果有国际化需要的话 -->

客户端通过 HTTP header 中的 `Accept-Language` 声明用户使用的语言，服务器根据该字段调整返回所用的语言。

> **举例**
>
> Accept-Language: en-US;q=1,zh-hans-US;q=0.9
