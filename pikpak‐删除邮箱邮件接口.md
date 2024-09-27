## 警告⚠️

**该接口将删除邮箱下的所有邮件，短效邮箱无所谓，自用邮箱需谨慎！！！**

## pikpak-删除邮箱邮件接口

**注意接口有时间限制，30s 内未删除完成会报错。**

## 参数解释


 - userName：邮箱用户名 
 - passWord：邮箱pop授权码

**接口URL**

> https://ppcode.bilivo.top/del

**请求方式**

> POST

**Content-Type**

> json

**请求Body参数**

```javascript
{
	"userName": "npeu3mfiam85@outlook.com",
	"passWord": "Y6mzHMc6e6Szh"
}
```

| 参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述 |
| --- | --- | ---- | ---- | ---- |
| userName | 123@outlook.com | String | 是 | outlook用户名 |
| passWord | 123456 | String | 是 | outlook密码 |


**响应示例**

* 成功(200)

```json
{
	"code": 200,
	"msg": "删除完成"
}
```

* 失败(500)

```json
{
"code": 500, 
"msg": "删除邮件失败" 
}
```