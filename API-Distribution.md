/distribution/getMailList `GET`
--

获取企业邮箱中所有邮件的列表

### 参数

字段 | 说明
----|---
type | 要获取的类型：有4类：`new`:待分发；`distributed`: 已分发； `outdated`: 已过期；`returned`: 已退回
page | 第几页

### 响应

#### 获取成功

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "邮件列表获取成功",
	"data": {
		"count": "10",
                "pageCount": "3",
		"items": [{
			"id": "2",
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

/distribution/getMailInfo `GET`
--

获取特定邮件的内容

### 参数

字段 | 说明
----|---
mailId | 邮件id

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

/distribution/handlers `GET`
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
mailId|string|邮件id
handlerId|string|邮件处理人员id
readerIds | json数组 | 有阅读权限的邮件处理人员
deadline|string|邮件处理时限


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

邮件分发成功时，需要将该邮件的isDistributed字段设为true




/mailTag `GET`
--

获取所有的邮件标签


### 响应

#### 获取成功

```json
{
  "apiVersion": "1.0",
  "status": 0,
  "message": "获取成功",
  "data": {
    "count": 12,
    "tags": [{
      "id": "klasdjflksajf",
      "tag": "紧急"
    }, {
      "id": "klasdjflksajf",
      "tag": "运营业务"
    }]
  }
}


```

#### 获取失败

status | message
----|-----
101|获取失败



/mailTag/add  `POST`
--

增加一个邮件标签


### 参数

字段 | 说明
----|---
tagName | 需要添加的tag名


### 响应

#### 获取成功

```json
{
  "apiVersion": "1.0",
  "status": 0,
  "message": "添加成功",
  "data": {
     "id":"sasfdas",
     "tagName":"紧急"
  }
}
```

#### 获取失败

status | message
----|-----
1 | 没有权限
101 | tag已存在
102 | 添加失败



/mailTag/delete  `POST`
--

删除一个邮件标签

### 参数

字段 | 说明
----|---
tagId | tag id
tag | tag 名称

> 以上两个参数只需要传一个。如果两个都传，以`tagId`为准


### 响应

#### 获取成功

```json
{
  "apiVersion": "1.0",
  "status": 0,
  "message": "删除成功"
}
```

#### 获取失败

status | message
----|-----
1 | 没有权限
101 | tag 不存在
102 | 添加失败