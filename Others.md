# 其他接口

<!-- markdownlint-disable MD033 inline html -->

[< Back](Home)

## <a name="top"></a>目录

* [单图片上传](#ImageUpload)

### <a name="ImageUpload"></a>单图片上传

> POST /upload/image

上传内容需按 `multipart/form-data` 格式化，字段：

* file，文件内容
* file_type，文件类型，如 `jpg`、`png`

返回：

```json
{
  "url": "https://example.com/upload/image/12269C60A050E4C00068"
}
```

* url，传好的图片绝对路径
