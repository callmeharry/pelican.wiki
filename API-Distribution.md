/distribution/getMailList `POST`
--

### 参数

字段 | 说明
----|---
type | 类型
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
		"total": "10",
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

/distribution/distributeMail `POST`
--

### 参数

字段 | 说明
----|---
id | 邮件id
receiverId | 邮件处理人员Id

### 响应

#### 分发成功

status | message
----|-----
101|邮件分发成功

#### 分发失败

status | message
----|-----
102|邮件分发失败


