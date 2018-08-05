# 模型

<!-- markdownlint-disable MD033 inline html -->

未标明可选的字段都是必有的。

## <a name="top"></a>目录

<!-- 排序最好能按英文字母顺序 -->

* [AccountInfo 账户信息](#AccountInfo)

<!-- 下面是示例和说明部分，比较明显的字段可以不说明 -->

## <a name="AccountInfo"></a>AccountInfo 账户信息

```json
{
    "id": 101,
    "name": "用户昵称",
    "sex": 1,
    "avatar": "https://example.com/user/1127.jpg"
}
```

* sex，枚举整型，-1 未设置，0 男，1 女，2 保密
* avatar，可选字符串，头像图片地址
