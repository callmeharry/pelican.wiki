/check/list  `GET`
--
审核人员获取待审核邮件列表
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
			"receiveName": "苍井空",
			"receiveTime":"2015-6-29T13:00",
                        "content"
		},
		{
			"mailId":"123321",
			"title": "邮件2标题",
			"receiveName": "天海翼",
			"receiveTime":"2015-6-29T13:00"
		}
	]
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/check/detail `POST`
--
获取待审核邮件详细信息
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

/check/pass `POST`
--
审核人员将待审核邮件设置为通过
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
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/check/fail `POST`
--
审核人员将待审核邮件设置为未通过
### 参数

字段 | 说明
----|---
token  | 用户token
mailId | 邮件ID
failReason | 未通过原因（可以为空）

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/check/listDone  `GET`
--
审核人员获取已审核邮件列表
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
			"receiveName": "苍井空",
			"receiveTime":"2015-6-29T13:00",
                        "ifPass":1
		},
		{
			"mailId":"123321",
			"title": "邮件2标题",
			"receiveName": "天海翼",
			"receiveTime":"2015-6-29T13:00",
                        "ifPass":0
		}
	]
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/check/detailDone `POST`
--
查看已审核邮件详情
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
        "content":"(邮件内容，格式见前端wiki和后端mail的model)",
        "ifPass":1 or 0,
        "failReason":"哈哈哈哈哈哈"
}
```
#### 获取失败

status | message
----|-----
101|获取失败

