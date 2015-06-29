/distribution/getMailList `POST`
--

获取企业邮箱中所有邮件的列表

### 参数

字段 | 说明
----|---
page | 第几页
limit| 每页多少条

### 响应

#### 获取成功

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "邮件列表获取成功",
	"data": {
		"count": "10",
                "items": [{ "id": "2",
                            "sender": "某人",
                            "subject": "求职申请",
                            "receiveTime": "2015-06-30 12:00:00",
                            "isHandled": false,
                         }]
	}
}
```

#### 获取失败

status | message
----|-----
101|邮件列表获取失败

#### 部分字段说明

字段 | 类型 | 说明
----|-----|----
id | string | 邮件id
sender | string | 发信人
isHandled | boolean | 是否已处理，默认为false

/distribution/getMailInfo `POST`
--

获取特定邮件的内容

### 参数

字段 | 说明
----|---
id | 邮件id

### 响应

#### 获取成功
```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "邮件内容获取成功",
	"data": {
		"id": "2",
                "subject": "求职申请",
                "content": "<html>blablabla</html>",
                "receiveTime": "2015-06-30  12:00:00"
	}
}
```

#### 获取失败

status | message
----|-----
101|邮件内容获取失败

/admin/handlers `GET`
--

获取系统中的邮件处理用户列表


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
		"role": "邮件处理人员"
	}, {
		"id": "klasdjflksajf",
		"username": "sss",
		"role": "邮件处理人员"
	}]
}
```

#### 获取失败

status | message
----|-----
101|获取失败


/distribution/distributeMail `POST`
--

将邮件分发给特定处理人员

### 参数

字段 | 类型 | 说明
----|-----|----
id|string|邮件id
receiverId | json数组 | 邮件处理人员id，可能为一个或多个


### 响应

#### 分发成功

status | message
----|-----
101|邮件分发成功

#### 分发失败

status | message
----|-----
102|邮件分发失败

#### 补充说明

邮件分发成功时，需要将该邮件的isHandled字段设为true

