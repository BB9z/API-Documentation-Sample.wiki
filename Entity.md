# 模型

<!-- markdownlint-disable MD033 inline html -->

[< Back](Home)

未标明可选的字段都是必有的。

## <a name="top"></a>目录

<!-- 排序最好能按英文字母顺序 -->

* [AccountEntity 账户信息](#AccountEntity)
* [AttachmentEntity 附件](#AttachmentEntity)
* [TopicEntity 帖子](#TopicEntity)

<!-- 下面是示例和说明部分，比较明显的字段可以不说明 -->

## <a name="AccountEntity"></a>AccountEntity 账户信息

```json
{
  "id": "UAnOiIAvB1keXOBFfvUezgIQ",
  "name": "用户昵称",
  "sex": 1,
  "avatar": "https://usercontent.example.com/avatars/oeDabefYIMlT52eIW_3rOxIM2exlrwPgADbC1g"
}
```

* sex，枚举整型，-1 未设置，0 男，1 女，2 保密
* avatar，可选字符串，头像图片地址

## <a name="AttachmentEntity"></a>AttachmentEntity 附件

```json
{
  "type": "image",
  "url": "https://usercontent.example.com/a3efa4d/6Br3kigfxdhOKd5xQqoz2FrKidITvIurB2rtzw"
}
```

* type，枚举字符串
  * image，图片
  * video，视频
  * text，纯文本
* url，资源获取路径

## <a name="TopicEntity"></a>TopicEntity 帖子

```json
{
  "id": "TPD4Jqic9ow5nF9M8yDBpYQg",
  "title": "标题",
  "content": "文本",
  "create_time": "2000-01-01T00:00:00Z",
  "edit_time": "2000-01-01T00:02:00Z",
  "attachments": [AttachmentEntity],
  "allow_operations": ["comment", "like"],
  "comment_count": 0,
  "like_count": 0,
  "is_liked": false
}
```

* create_time，时间戳，创建时间
* edit_time，可选时间戳，最后编辑时间
* attachments，可选[附件](Entity#AccountEntity)数组
* allow_operations，枚举字符串数组，允许的操作
  * comment，留言
  * edit，对内容进行编辑
  * like，喜欢
  * forward，转发
  * moderate，管理员操作
* comment_count，整型，留言数
* like_count，整型，点赞数
* is_liked，布尔值，是否已点赞
