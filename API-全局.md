/login `POST`
--

### 参数

字段 | 说明
----|---
username | 用户名
password | 密码


### 响应

#### 登录成功

```json  
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "登录成功",
	"data": {
	    "username": "VincentBel",
	    "token": "klsdafjwojewqiojklweq",
            "role": "admin"
	}
}
```

#### 登录失败

status | message
----|-----
101|用户名或者密码错误


/username `GET`
--

### 参数

字段 | 说明
----|---
token | 用户token
id | 用户id

### 响应

```json
{                  "apiVersion":"0.1",
                   "status":0,
                   "message":"success",
                    "data":{
                     "_id":"5596938b6c6456be45d9d748",
                     "username":"dis",
                     "password":"123456",
                     "create_at":"2015-07-08T04:48:46.206Z",
                     "role":"distributor"
                     }
}
```
