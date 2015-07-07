/check/unCheckList  `GET`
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
			"receiver": [
                           {
                           "address": "jiangmingyi@163.com",
                           "name": "蒋明懿"
                            }
                        ],
			"receiveTime": "2015-6-29T13:00",
                        "fromNow": "三天前"
		},
		{
			"mailId":"12312324",
			"title": "邮件2标题",
			"receiver": [{
                           "address": "jiangmingyi2@163.com",
                           "name": "蒋明懿2"
                        }],
			"receiveTime":"2015-6-29T13:00",
                        "fromNow":"两天前"
		}
	]
}
```
#### 获取失败

status | message
----|-----
101|获取失败


/check/checkedList  `GET`
--
审核人员获取已审核邮件列表(包括通过和审核未通过的)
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
			"receiver": [{
                           "address": "jiangmingyi@163.com",
                           "name": "蒋明懿"
                        }],
			"receiveTime": "2015-6-29T13:00",
                        "fromNow": "三天前",
                        "isChecked": "checked"
		},
		{
			"mailId": "12312324",
			"title": "邮件2标题",
			"receiver": [{
                           "address":"jiangmingyi2@163.com",
                           "name":"蒋明懿2"
                        }],
			"receiveTime": "2015-6-29T13:00",
                        "fromNow": "两天前",
                        "isChecked": "returned"
		}
	]
}
```
#### 获取失败

status | message
----|-----
101|获取失败


/check/setCheckStatus `POST`
--
审核人员设置审核是否通过
### 参数

字段 | 说明
----|---
token  | 用户token
mailId | 邮件ID
check | 审核是否通过("passed" | "failed")
checkContent | 审核原因内容

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
        "message":"发送/退回 成功"
}
```
#### 获取失败

status | message
----|-----
101|获取失败

/check/getMailInfo `GET`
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
        "checkContent":"你是傻逼",
        "isChecked":"returned"
}
```
#### 获取失败

status | message
----|-----
101|获取失败