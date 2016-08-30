#统一授权认证服务设计文档

[[_TOC_]]

## 背景

##授权认证服务结构

简单结构如下图：


![服务器通信结构](http://i1.piimg.com/570648/50ea8f9d5fc01f4cs.png)



##授权认证服务模块

###第三方应用注册模块

由于当前接入应用数量及时间进度安排，暂时由管理员手动注册。后期开发此模块，由用户自行注册。

### OAuth 2.0授权模块

[OAuth 2.0](http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html)

####授权流程

授权码模式：

![Markdown](http://i1.piimg.com/570648/4d6cc75721b1cb83s.png)


###授权信息监听推送模块

![Markdown](http://i2.piimg.com/570648/90a0dc17ed5e37b0s.png)

> 本功能主要防止查询认证模块访问压力过大，提前将授权信息推送给资源服务器，避免资源服务器资源被访问时，都向授权认证服务器发起授权查询。


###授权信息查询认证模块

####查询流程

![Markdown](http://i2.piimg.com/570648/4000ed160bc5de62s.png)


##接口定义

###接口统一约定

####请求地址定义

接口建议采用 HTTP 协议，基于 RESTFul 标准，请求路径格式统一采用如下格式：   

http(s)://host:port/api/version/resource?param1=xxxx&param2=xxxx……

说明：

1. http(s)根据服务器部署情况来确认是使用 HTTP 还是 HTTPS 协议
2. host:port 指认证服务器的地址和服务端口号
3. api 是固定名称
4. version 是 API 的特定版本号，如:v1,v2 等
5. resource 表示操作哪个资源如：Token（认证授权码）、SyncUser（用户同步）等
6. 参数可以使用 URL 的方式提交，也可以使用 POST 的方式

####提交方法
- PUT  更新数据
- DELETE  删除数据
- GET  查询数据
- POST  新增或大量数据内容的更新、文件上传等

####返回值
``` json
{
	"code":int,  ---状态码，1 默认为成功，其它见约定
	"message": string,  --描述信息，如：异常时的一些描述
	"data":object,  --接口返回对象
}
```

####JSONP 支持
在需要跨域访问的情况下，认证服务接口提供对 JSONP 的支持功能，需要在请求参数中指定 callback 参数，并且uri以 /json结尾 例如：

http://127.0.0.1/api/user/get/json?id=12&callback=callback_function_name

那么返回的内容格式如下：
``` json
callback_function_name({
	"code":int,
	"message": string,
	"data":object
})
``` 

`注：callback参数为保留参数，其它接口中不能使用此参数`

####错误码约定
Code 一共 8 位，每两位为一组，其含义如下：

![Markdown](http://i2.piimg.com/570648/99a174b67917b9c5s.png)

现有约定如下：
- 应用
	- 统一认证服务平台：10
- 模块
	- 统一认证模块：00
- 功能
	- 未特殊说明，功能代码为 00

公共异常代码列表（功能代码默认为 00）：



###授权信息展示
####功能说明
获取第三方应用的icon图标及待授权限

![Markdown](http://i2.piimg.com/570648/b3e11de915b98abfs.png)

####约定

- **URI：**  oauth/show/{client_id}/{scope}
- **method：** get

####参数

| 参数名      |    类型| 必须提供  |  说明
| :-------- | :--------| :-- | :------ |
| client_id  | string |  Yes   | 第三方应用客户端的ID|
| scope      | string |  Yes   | 申请的权限范围      |



####返回值

``` json
{
	"code":1,
	"message":"",
	"data":{
		"icon":"http://www.qiniu/oauth/icon.jpg",  --icon图标链接地址
		"app_name":"知乎客户端",
		"permissions":[  --待授权限列表
			{
				"name":"获取运动数据",
				"code":"scop_sport"
			},
			{
				"name":"获取定位数据",
				"code":"scop_position"
			}
		]
	}
}
``` 

####错误代码

| code      |    说明   |
| :-------- | :--------| 
| 10000001   | 客户端id不存在 |
| 10000002   | scop越权 |

###获取授权码

####功能说明
获取授权码，用于提取access_token。一个授权码只能用一次，并且存在有效期(10分钟)

####约定

- **URI：**  oauth/authorize
- **method：** get

####参数

| 参数名      |    类型| 必须提供  |  说明
| :-------- | :--------| :-- | :------ |
| resource_type      | string |  Yes   | 资源类型，用于决定账号属于哪个资源 |
| token      | SSOTokenVO |  Yes   | sso验证是否登陆对象 |
| client_id  | string |  Yes   | 第三方应用客户端的ID|
| response_type| string |  Yes   | 表示授权类型，必选项，此处的值固定为"code"|
| scope      | string |  No  | 申请的权限范围      |
| redirect_uri| string |  No   | 表示重定向URI      |
| state      | string |  No   | 表示客户端的当前状态，可以指定任意值，认证服务器会原封不动地返回这个值|
| extra | Map<String,Object>|  No   | 表示授权所需额外信息(如授权其绑定的模块手表)|

####SSOTokenVO 
| 参数名      |    类型| 必须提供  |  说明
| :-------- | :--------| :-- | :------ |
| accountId| string |  Yes   | 账号Id |
| mac| string |  Yes   | mac地址 |
| deviceId| string |  Yes   | 设备Id |
| ssoToken| string |  Yes   | 登陆ssoToken |




####返回值

``` json
{
	"code":1,
	"message":"",
	"data":{
		"code":"werfc@dsfas#$df"
	}
}
``` 

####错误代码

| code      |    说明   |
| :-------- | :--------| 
| 10000101   | 客户端id不存在 |
| 10000102   | 重定向url不对应 |
| 10000103   | scop越权 |
| 10000104   | 用户未登陆 |

###获取access_token

####功能说明
获取access_token，用于访问资源的凭证

####约定

- **URI：**  oauth/token
- **method：** post

####参数

| 参数名      |    类型| 必须提供  |  说明
| :-------- | :--------| :-- | :------ |
| client_id  | string |  Yes   | 第三方应用客户端的ID|
| client_secret | string |  Yes   | 第三方应用客户端的secret|
| response_type| string |  Yes   | 表示授权类型，必选项，此处的值固定为"code"|
| grant_type      | string |  Yes  | 采用的Authorization Grant类型，参数值为“ authorization_code” |
| redirect_uri| string |  Yes  | 之前获取Authorization Code时指定的重定向地址|
| code| string |  Yes  | 授权码|




####返回值

``` json
{
	"code":1,
	"message":"",
	"data":{
       "access_token":"2YotnFZFEjr1zCsicMWpAA",
       "token_type":"bearer",  --bearer类型或mac类型
       "expires_in":3600,
       "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA",
       "params":{
			Map<String,Object>对象
		}
    }
}
``` 

####错误代码

| code      |    说明   |
| :-------- | :--------| 
| 10000201   | 客户端id不存在 |
| 10000202   | 重定向url不对应 |
| 10000203   | scop越权 |
| 10000204   | 用户未登陆 |

###查询认证access_token

####功能说明
获取资源时，资源服务器调用该接口，对token进行查询认证

####约定

- **URI：**  oauth/verification
- **method：** get

####参数

| 参数名      |    类型| 必须提供  |  说明
| :-------- | :--------| :-- | :------ |
| access_token | string |  Yes   | 第三方应用客户端的ID|







####返回值

``` json
{
	"code":0,
	"message":"",
	"data":{
       "account_id":"23asd2332344", --账号
       "scope":[ --权限
			"scope_sport",
			"scope_postion"
		],
	  "extra":"{\"watchAccountId\":\"sdfsdkf234312ds\"}"
    }
   
}
``` 

####错误代码

| code      |    说明   |
| :-------- | :--------| 
| 10000201   | 客户端id不存在 |
| 10000202   | 重定向url不对应 |
| 10000203   | scop越权 |
| 10000204   | 用户未登陆 |
| 10000105   | 验证用户登陆接口异常 |



###刷新access_token

####功能说明
当access_token过期时，需调用此接口刷新access_token和refresh_token

####约定

- **URI：**  oauth/refreshtoken
- **method：** post

####参数

| 参数名      |    类型| 必须提供  |  说明
| :-------- | :--------| :-- | :------ |
| grant_type   | string |  Yes   | 表示使用的授权模式，此处的值固定为"refreshtoken"，必选项|
| refresh_token| string |  Yes   | 表示早前收到的更新令牌|
| scope        | string |  No  | 表示申请的授权范围，不可以超出上一次申请的范围，如果省略该参数，则表示与上一次一致|





####返回值

``` json
{
	"code":0,
	"message":"",
	"data":{
       "access_token":"2YotnFZFEjr1zCsicMWpAA",
       "token_type":"bearer",  --bearer类型或mac类型
       "expires_in":3600,
       "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA",
       "params":{
			Map<String,Object>对象
		}
    }
}
``` 

####错误代码

| code      |    说明   |
| :-------- | :--------| 
| 10000401   | grant_type类型错误 |
| 10000402   | refresh_token无效 |