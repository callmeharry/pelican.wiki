/handler/unseen  `GET`
--
/handler/managed  `GET`
--
/handler/return  `GET`
--
/handler/sent  `GET`
--
/handler/checking  `GET`
--
处理人员获取待处理/已处理/已退回/已发送/审核中邮件列表
### 参数

字段 | 说明
----|---
token | 用户token
page | 页码（每页30条）

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
    "pageCount": 3,
	"list": [
		{
			"mailId":"123123",
			"title": "邮件1标题",
			"senderName": "苍井空",
			"receiveTime":"2015-6-29T13:00"
		},
		{
			"mailId":"123321",
			"title": "邮件2标题",
			"senderName": "天海翼",
			"receiveTime":"2015-6-29T13:00"
		}
	]
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/handler/reply  `POST`
--
处理人员回复邮件
### 参数

字段 | 说明
----|---
token | 用户token
subject | 邮件主题
senderName | 发件人名字
senderAddress | 发件人邮箱
html | 邮件内容（html格式）
text | 邮件内容（文本格式）
to | 收件人邮箱，（例子：'bar@blurdybloop.com, baz@blurdybloop.com'，多个邮箱由逗号分隔）
checker | 审核人员id 如果不选择审核人员 此字段为空

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "success"
}
```
#### 发送失败

status | message
----|-----
101|具体的错误信息

/handler/manage `POST`
--
处理人员将邮件标记为“已处理”

### 参数

字段 | 说明
----|---
token | 用户token
mailId | 邮件id

### 响应

#### 处理成功

```json
{
    "apiVersion": "1.0",
    "status": 0,
    "message": "success"
}
```
#### 处理失败

status | message
----|-----
101|处理失败

/handler/send `POST`
--
处理人员发送邮件

### 参数

字段 | 说明
----|---
token | 用户token
subject | 邮件主题
senderName | 发件人名字
senderAddress | 发件人邮箱
html | 邮件内容（html格式）
text | 邮件内容（文本格式）
to | 收件人邮箱，（例子：'bar@blurdybloop.com, baz@blurdybloop.com'，多个邮箱由逗号分隔）

### 响应

#### 成功发送

```json
{
    "apiVersion": "1.0",
    "status": 0,
    "message": "success",
}
```
#### 发送失败

status | message
----|-----
101|具体的错误信息

/handler/detail `GET`
--
获取邮件详细信息
### 参数

字段 | 说明
----|---
token  | 用户token
mailId | 邮件ID

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"content":"(邮件内容，格式见前端wiki和后端mail的model)"
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/handler/checkers `GET`
--

获取系统中的邮件处理用户列表
### 参数

字段 | 说明
----|---
token  | 用户token

### 响应

#### 获取成功

```json
"apiVersion": "1.0",
"status": 0,
"message": "获取成功",
"data": {
	"count": 123,
	"users": [{
		"id": "klasdjflksajf",
		"username": "sss",
		"role": "邮件审核人员"
	}, {
		"id": "klasdjflksajf",
		"username": "sss",
		"role": "邮件审核人员"
	}]
}

```

#### 获取失败

status | message
----|-----
101|获取失败
