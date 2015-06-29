/email/list  `GET`
--
处理人员获取待处理邮件列表
### 参数

字段 | 说明
----|---
token | 用户token

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"list": [
		{
			"mailId":"123123",
			"title": "邮件1标题",
			"content": "邮件1内容",
			"senderName": "苍井空",
			"receiveTime":"2015-6-29T13:00"
		},
		{
			"mailId":"123321",
			"title": "邮件2标题",
			"content": "邮件2内容",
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

/email/reply  `POST`
--
处理人员回复邮件
### 参数

字段 | 说明
----|---
token | 用户token
title | 邮件标题
content | 邮件内容

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "回复成功"
}
```
#### 发送失败

status | message
----|-----
101|具体的错误信息

/email/manage `POST`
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

/email/send `POST`
--
处理人员发送邮件

### 参数

字段 | 说明
----|---
token | 用户token
receiver | 收件人邮箱
title | 邮件标题
content | 邮件正文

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

/email/detail `GET`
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
	"title": "邮件标题",
	"content": "邮件正文.....",
	"senderName":"苍井空",
	"senderMail":"cangjinkong@163.com",
	"receiveTime":"2015-6-29T13:00"
}
```
#### 获取失败

status | message
----|-----
101|获取失败