# 账号相关

<!-- markdownlint-disable MD033 inline html -->
<!-- 本页基本是项目间互通的，改改应该就行 -->

## <a name="top"></a>目录

* [登录注册](#SectionLogin)
  * [发送登录注册短信](#SMSSend)
  * [验证注册短信](#RegisterCodeCheck)
  * [注册](#Register)
  * [验证码登录](#LoginSMS)
  * [密码登录](#LoginPassword)
  * [登录并刷新 token](#LoginToken)
* [账户信息](#SectionInfo)
  * [获取账户信息](#AccountInfo)
  * [修改账户信息](#AccountEdit)

## <a name="SectionLogin"></a>登录注册

### <a name="SMSSend"></a>发送登录注册短信

> POST /api/sms/send

无需权限验证，参数：

* mobile，字符串，手机号码

返回[成功或失败](Home#response_success)

错误码：

* 1010 刚刚发送，请用户稍后再试
* 1011 触发频次限制

[:up:](#top)

### <a name="RegisterCodeCheck"></a>验证注册短信

> POST /api/register/sms/check

无需权限验证，参数：

* mobile，字符串，手机号码
* code，字符串，短信验证码

返回[成功或失败](Home#response_success)

错误码：

* 1103 用户已注册

[:up:](#top)

### <a name="Register"></a>注册

> POST /api/register

无需权限验证，参数：

* mobile，字符串，手机号码
* code，字符串，短信验证码
* password，字符串，密码，长度 8-20 位
* name，字符串，昵称
* sex，整型 0-2，0 男，1 女，2 保密

错误码：

* 1103 用户已注册

[:up:](#top)

### <a name="LoginSMS"></a>验证码登录

> POST /api/login/sms

无需权限验证，参数：

* mobile，字符串，手机号码
* code，字符串，短信验证码

返回用户基本信息和 token

```json
{
    "id": 101,
    "name": "用户昵称",
    "token": "eyJzdWIiOjMsImlzcyI6Imh0dHA6Ly96aGV"
}
```

错误码：

* 1102 用户未注册

[:up:](#top)

### <a name="LoginPassword"></a>密码登录

> POST /api/login/password

无需权限验证，参数：

* mobile，字符串，手机号码
* password，字符串，用户密码

返回用户基本信息和 token

```json
{
    "id": 101,
    "name": "用户昵称",
    "token": "eyJzdWIiOjMsImlzcyI6Imh0dHA6Ly96aGV"
}
```

错误码：

* 1102 用户未注册

[:up:](#top)

### <a name="LoginToken"></a>登录并刷新 token

> POST /api/login

供已登入用户每次启动 app 时延长 token 的有效期

无参数

返回用户基本信息

```json
{
    "id": 101,
    "name": "用户昵称"
}
```

[:up:](#top)

## <a name="SectionInfo"></a>账户信息

### <a name="AccountInfo"></a>获取账户信息

> GET /api/user/{id}

参数：

* id，用户 ID

返回[用户信息](Entity#AccountInfo)

[:up:](#top)

### <a name="AccountEdit"></a>修改账户信息

> POST /api/user/{id}/info

参数：

* id，用户 ID
* 其他 [[Entity#AccountInfo]] 中的字段，均为可选

返回修改后的[用户信息](Entity#AccountInfo)

<!-- 像类似的修改接口，最好都返回修改后的模型 -->

[:up:](#top)
