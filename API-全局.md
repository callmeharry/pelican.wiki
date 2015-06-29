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
