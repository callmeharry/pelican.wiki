/distribution/getMailList `POST`
--

### 参数

字段 | 说明
----|---
type | 类型
page | 第几页
limit| 每页多少条

### 相应

#### 获取成功

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "邮件列表获取成功",
	"data": {
		"total": "10"
                "items": [{ "id": 2,
                            "sender": "某人"
                            "subject": "求职申请",
                            "receiveTime": "2015-06-30 12:00:00",
                            "isHandled": false,
                           ......}]
	}
}
```

####获取失败

status | message
----|-----
101|邮件列表获取失败
