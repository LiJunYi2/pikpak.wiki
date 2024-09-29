## 接口原因

PikPak 近期将某些验证改为了谷歌验证，并且在谷歌验证后，还需要生成三个新参数来获取最终的`captchaToken`：`request_id`、`rtc_token`、`sign`。

- 0922 更新说明：
    - 已添加重试机制。
    - 当`rtc_token`传空字符串时，则自动调用`https://pik-rtctoken.bilivo.top/rtc`接口获取`rtc_token`。
- 0929 更新说明：
    - 因免费程序被人拿去售卖，站点被恶意请求，所以bilivo域名加了防护，新加备份接口域名：pik-sign.98tt.me

## `rtc_token` 获取方式：

一、`html`页面自行引入[rtc_jm.js](https://xcx.lijunyi.xyz/pikpak/rtc_jm.js)，页面引入后，每次进入会在`localStorage`存一个`rtc_token`值。自行获取同表单一起传给后端。
二、自行接入`PikPak-rtcToken`接口 。

## 简单的使用说明
1、以 `pikpak`注册流程为例，执行`xxx/v1/shield/captcha/init`方法后，会得到一个初始的`captcha_token`，然后需要通过打码得到一个`谷歌token`值。

2、得到`rtc_token`的值，获取方式看上面。

3、调用本接口，传入`captchaCode`和`rtcToken`，获取`sign`、`request_id`等值。其中`captchaCode`就是初始的`captcha_token`。

4、最后构造请求参数，执行`https://user.pikpak.me/credit/v1/report`方法，获取最终能够使用的`captcha_token`。其他 有谷歌验证的地方应该都是类似的操作。

## `report`方法官方示例
获取到`sign`、`rtcToken`、`request_id`、`captcha_token`等数据后，构造如下请求获取最终所需的`captcha_token`用于后续请求即可。

其中`data`数据为谷歌验证打码后的`token`值。打码平台推荐：[yescaptcha] (https://yescaptcha.com/i/38W0wk) 、[captcha](https://captcha.run/sso?inviter=18483c2c-58d6-44c5-9b1d-81e7d425d5b7)

![注册账号时谷歌验证.png](https://img.cdn.apipost.cn/upload/user/5500/log/cff9fbf0-20e2-4728-b343-7e6da625010b.png "注册账号时谷歌验证.png")

**接口状态**

> 已完成

**接口URL**

> https://pik-sign.bilivo.top/getSign

**请求方式**

> POST

**Content-Type**

> json

**请求Body参数**

```json
{
    "captchaCode": "ck0.5LX7Srknu15Mze4qMFkqGaRA7SfMZjcqM3-uTou9MChqyHpeKNa7FUffez2C8_JnIzAkj2WlZkm3kZlawxIhKcyR5CEUnjiM6TrF2b19FYbUNHndomL5Eyfr6flbFNF95rZGCICfyMAcDAwSwQZMOnzm1dZa2K90EYbTeUj6G4mMweRtzTRjNKxr1O9urXDwMbpN6n9QnmTjdhraUBDPXvvfkF74gceg7wr4feQ_IS7uhy2cyyFkfS-9qci-g4hAAz7ZmPMKhUFnQ3T5pWFMAAzXB150SLSLWzlA-IP1oMDm4jdUuPCJoWNp2gAVP9emOZKACJtfrd94TfSf7d0Mi2LJ--JnPmjJiK9LwWazGsQAMPFjWn_o2HFbKvhcvAoc",
    "rtcToken":"2415:869c:66ea:9e0f:4b52:a04c:b4f8:5be6"
}
```
**响应示例**

* 成功(200)

```json
{
	"code": 200,
	"data": {
		"request_id": "ca3dd463-d173-4e78-aada-c42c3605dd9c",
		"rtc_token": "2415:869c:66ea:9e0f:4b52:a04c:b4f8:5be6",
		"sign": "he9JgUOdXzWDCADTNjWI5iYfLJk="
	},
	"msg": "success"
}
```