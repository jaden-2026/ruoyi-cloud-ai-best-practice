# 01 · 认证中心(ruoyi-auth,端口 9200,网关前缀 /auth)

> 依赖 `00-总览与开发规范.md` 的统一响应结构。本模块接口**大部分不需要 Token**(登录前调用),是唯一的例外区域。

## 1.1 用户登录

- **URL**:`POST /auth/login`
- **权限**:公开,无需 Token
- **Controller**:`TokenController`(ruoyi-auth)

请求参数:

```json
{
  "username": "admin",
  "password": "admin123",
  "code": "1234",
  "uuid": "验证码对应的uuid"
}
```

返回:

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "access_token": "eyJhbGciOiJIUzUxMiJ9...",
    "expires_in": 720
  }
}
```

后续请求携带:`Authorization: Bearer {access_token}`。

## 1.2 用户登出

- **URL**:`DELETE /auth/logout`
- **权限**:需要 Token
- **说明**:使当前 Token 失效(从 Redis 中删除对应登录信息),同时记录登出日志。

## 1.3 刷新 Token

- **URL**:`POST /auth/refresh`
- **权限**:需要 Token
- **说明**:延长当前 Token 的有效期,不返回新 Token,仅刷新 Redis 中的过期时间。

## 1.4 获取验证码

- **URL**:`GET /code`(注意:验证码接口通常在网关层单独配置,不走 `/auth` 前缀,以实际网关路由为准)
- **权限**:公开
- **Controller**:`CaptchaController`

返回:

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "uuid": "唯一标识,登录时需回传",
    "img": "base64图片字符串",
    "captchaEnabled": true
  }
}
```

若系统关闭验证码(`captcha.enabled=false`),`captchaEnabled` 为 `false`,登录时可不传 `code`/`uuid`。

## 1.5 内部调用说明

`ruoyi-auth` 本身**不直接查数据库校验用户名密码**,而是通过 Feign 调用 `ruoyi-system` 暴露的 `RemoteUserService.getUserInfo()` 获取用户信息与密码,再本地做密码比对、签发 Token。这是典型的"认证与用户数据分离"设计。

**AI 需要新增登录方式(如短信登录、第三方登录)时,应在 `ruoyi-auth` 的 `SysLoginService` 里扩展登录逻辑,并复用 `RemoteUserService` 获取/校验用户,而不是让 `ruoyi-auth` 直连 system 库。**
