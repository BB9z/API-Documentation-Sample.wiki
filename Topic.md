# 帖子

<!-- markdownlint-disable MD033 inline html -->

[< Back](Home)

## <a name="top"></a>目录

* [帖子列表](SectionList)
  * [推荐的帖子列表](#TopicListRecommended)
  * [我的帖子列表](#TopicListMine)
  * [用户的帖子列表](#TopicListUser)
* [帖子操作](SectionDetail)
  * [帖子详情](#TopicDetail)
  * [点赞帖子](#TopicLikedAdd)
  * [取消帖子点赞](#TopicLikedRemove)
* [帖子评论](SectionComment)
  * [帖子的评论列表](#CommentListTopic)
  * [创建评论](#CommentCreate)

## <a name="SectionList"></a>帖子列表

### <a name="TopicListRecommended"></a>推荐的帖子列表

> GET /topics/recommended

支持[分页参数](Home#page)，分页大小最大为 50

返回[[Entity#TopicEntity]]数组

[:up:](#top)

### <a name="TopicListMine"></a>我的帖子列表

> GET /account/topics

支持[分页参数](Home#page)，分页大小最大为 50

返回[[Entity#TopicEntity]]数组

[:up:](#top)

### <a name="TopicListUser"></a>用户的帖子列表

> GET /users/{user_id}/topics

支持[分页参数](Home#page)，分页大小最大为 50。其他参数：

* user_id, 用户 ID

返回[[Entity#TopicEntity]]数组

[:up:](#top)

## <a name="SectionDetail"></a>帖子操作

### <a name="TopicDetail"></a>帖子详情

> GET /topics/{topic_id}

参数：

* topic_id, 帖子的 ID

返回[[Entity#TopicEntity]]

[:up:](#top)

### <a name="TopicLikedAdd"></a>点赞帖子

> POST /topics/{topic_id}/like

参数：

* topic_id, 帖子的 ID

返回[成功或失败](Home#response_success)

[:up:](#top)

### <a name="TopicLikedRemove"></a>取消帖子点赞

> DELETE /topics/{topic_id}/like

参数：

* topic_id, 帖子的 ID

返回[成功或失败](Home#response_success)

[:up:](#top)

## <a name="SectionComment"></a>帖子评论

### <a name="CommentListTopic"></a>帖子的评论列表

> GET /topics/{topic_id}/comments

支持[分页参数](Home#page)，分页大小最大为 50。其他参数：

* topic_id, 帖子 ID

返回[[Entity#CommentEntity]]数组

[:up:](#top)

### <a name="CommentCreate"></a>创建评论

> POST /comment

参数：

* topic_id, 可选，帖子 ID
* comment_id, 可选，评论 ID
* content, 评论内容

topic_id 或 comment_id 至少有一个

返回创建好的[[Entity#CommentEntity]]

[:up:](#top)
