# XXX 接口文档

<!-- markdownlint-disable MD033 inline html -->

<!-- 后台开发安全备忘：
1. 务必检查 API 输入，谨防注入

-->

## <a name="top"></a>目录

* 接口概述
  * [地址](#api-root)
  * [格式与编码](#content-type)
  * [鉴权](#authorization)
  * [响应](#response)
  * [分页请求](#page)
  * [特殊数据的格式](#SectionDataType)
    * [日期](#SectionTypeDate)
    * [ID 编号](#SectionTypeID)
    * [密码](#SectionTypePassword)
  * [国际化](#localization)
* [模型定义](Entity)
* [账户接口](Account)
* [帖子接口](Topic)
* [用户接口](User)
* [其他接口](Others)

## <a name="api-root"></a>地址

* 正式服务器地址： <https://api.example.com>
* 测试服务器地址： <https://api.demo.example.com>

[:up:](#top)

## <a name="content-type"></a>格式与编码

如非特殊说明，请求的 HTTP body 需格式化为 json 格式，并标记 `Content-Type` 为 `application/json`。

服务器返回也是 json 的，并标记 `Content-Type` 为 `application/json`。

内容的编码方式均为 UTF-8（无 BOM）。

[:up:](#top)

## <a name="authorization"></a>鉴权

接口请求时需要客户端在 HTTP header 中通过 `Authorization` 字段带上 token，格式为：

> Authorization: ___token___

声明**无需权限验证**的接口不需要带 token。

[:up:](#top)

## <a name="response"></a>响应

请求成功时，响应 HTTP 状态码为 2xx，返回的内容包在 data 字段里，例如：

```json
{
  "code": 0,
  "data": {
    "id": "TP4bl6sJQ-ndMYZHpAxuLTsSw-GcQRpVET0a69nA",
    "title": "Updated for Swift 5.3",
    "content": "Added information about multiple trailing closures to the Trailing Closures section.\nAdded information about synthesized implementations of Comparable for enumerations to the Adopting a Protocol Using a Synthesized Implementation section.",
    "author": {
      "id": "UAnOiIAvB1keXOBFfvUezgIQ",
      "name": "演示用户"
    },
    "create_time": "2020-06-22T10:00:00Z",
    "status": [],
    "allow_operations": ["comment", "edit"],
    "comment_count": 0,
    "like_count": 0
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
响应体里不要重复添加 HTTP 状态码；
状态码尽量按标准的意义返回；
code 建议 1000 起，以便与 HTTP 状态码区分。
-->

通用的错误码有：

* 1003，token 无效，需要用户重新登入

[:up:](#top)

### <a name="response_success"></a>响应：成功或失败

<!-- 这样的接口可能有多个，你可以添加一个链接过来，免于重复说明 -->
<!-- 模版：返回[成功或失败](Home#response_success) -->

有些操作的 API 只需返回是否成功的结果，通过返回的 code 区分即可，0 成功，非 0 失败，这种情况错误是可选的。

## <a name="page"></a>分页请求

<!-- 支持分页的接口会有多个，你可以添加一个链接过来，免于重复说明 -->
<!-- 模版：支持[分页参数](Home#page)，分页大小最大为 50 -->

分页参数：

* page，从 1 开始
* page_size，分页大小，默认 10

注意：请求的分页参数需通过 URL 参数传递，不能在 body 中。
<!-- 一般分页的都是 GET 请求，可以不注这段。如果确实需要用 POST 在 body 中用 JSON 把参数传进来，请标记参数类型是整型还是字符串 -->

[:up:](#top)

## <a name="SectionDataType"></a>特殊数据的格式

### <a name="SectionTypeDate"></a>日期

接口发送、接受的日期格式统一为 ISO 8601 格式，形如 `2018-08-04T01:43:02Z`。

<!-- 日期一般还可以是毫秒时间戳（长整型）、UNIX 时间戳（推荐用浮点）或其他字符串，如 "2018-08-04 09:43:02"，但须注明使用时区 -->

[:up:](#top)

### <a name="SectionTypeID"></a>ID 编号

对于整型 ID，App 中注意要使用长整型（64位或更高）解析、保存。

[:up:](#top)

### <a name="SectionTypePassword"></a>密码

> 强烈不建议明文传密码，如果确实需要，请删除这段及链接到此处的链接

前端发送密码时需要对字段内容进行特殊处理，处理方式为 `sha512("原始内容"+"全局盐")`。

> 注意：服务器接收到的用户密码虽然是处理过的非明文，但也不可直接存，应使用 bcrypt、scrypt 或更安全的算法进行处理保存

[:up:](#top)

## <a name="localization"></a>国际化

<!-- 如果有国际化需要的话 -->

客户端通过 HTTP header 中的 `Accept-Language` 声明用户使用的语言，服务器根据该字段调整返回所用的语言。

> **举例**
>
> Accept-Language: en-US;q=1,zh-hans-US;q=0.9

[:up:](#top)
