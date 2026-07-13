# 09 · 文件服务模块(ruoyi-file,端口 9300,网关前缀 /file)

> 依赖 `00-总览与开发规范.md`。Controller:`SysFileController`。

## 9.1 文件上传

- **URL**:`POST /file/upload`
- **权限**:登录即可(通常不做细粒度按钮权限控制)
- **请求**:`multipart/form-data`,字段名 `file`
- **返回**:

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "url": "http://minio-or-local/xxx.jpg",
    "fileName": "xxx.jpg",
    "newFileName": "存储后的实际文件名",
    "originalFilename": "用户上传时的原始文件名"
  }
}
```

## 9.2 存储策略

`ruoyi-file` 支持本地磁盘存储和 MinIO / 阿里云 OSS 等对象存储(通过配置切换,`RemoteFileService` Feign 接口对上层调用方屏蔽了具体存储实现)。其他微服务(如 system 的头像上传)通过 Feign 调用 `RemoteFileService.upload()`,不直接依赖具体存储 SDK。

```java
@FeignClient(contextId = "remoteFileService", value = ServiceNameConstants.FILE_SERVICE)
public interface RemoteFileService
{
    @PostMapping(value = "/file/upload", headers = SecurityConstants.FROM_SOURCE + "=" + SecurityConstants.INNER)
    R<SysFile> upload(@RequestPart(value = "file") MultipartFile file);
}
```

**AI 提示:任何模块需要"上传文件/图片"功能时,规范做法是注入 `RemoteFileService` 走 Feign 调用,而不是自己在业务微服务里重复实现一套文件存储逻辑;这样切换存储介质(本地→OSS)只需要改 `ruoyi-file` 一个地方,不影响其他业务模块代码。**

## 9.3 文件大小与类型限制

上传大小、允许的文件后缀通常在 `ruoyi-common-core` 里通过 `MimeTypeUtils`/`FileUploadUtils` 做统一校验(常见图片后缀 `bmp/gif/jpg/jpeg/png`,常见文档后缀 `doc/docx/xls/xlsx/ppt/pptx/pdf`),超出大小或类型不合法会返回 `R.fail` 及具体原因,不会走到实际存储环节。
