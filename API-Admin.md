/admin/login `POST`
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
		"token": "klsdafjwojewqiojklweq"
	}
}
```

#### 登录失败

status | message
----|-----
101|用户名或者密码错误



/admin/mailConfig `GET`
--

### 响应

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "success",
	"data": {
		"domain":"QQ",
		"mailAddress":"aaa@buaa.edu.cn",
		"smtp":"smtp.buaa.edu.cn",
                "smtpPort":465,
		"pop3":"pop3.buaa.edu.cn",
		"imap":"imap.163.com",
                "imapPort":993
	}
}
```

#### 部分字段说明

字段 | 类型 | 说明
----|-----|----
domain|string|邮件服务提供方，例如：QQ，163，北航
smtp | string | smtp服务器地址
pop3/imap | string | pop3 或者 imap 服务器，两者只会有一个

/admin/mailConfig `POST`
--

### 参数

字段 | 说明
----|---
token | 识别用户的token
mailAddress | 邮箱地址
password | 邮箱密码
smtp  | smtp服务器地址
smtpHost  | smtp端口号 
pop3 或 imap | pop3 或者 imap 服务器地址，两者只会有一个
imapHost  | imap端口号


### 响应

#### 设置成功

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "修改成功",
}
```

#### 设置失败

status | message
----|-----
101|邮箱名或密码不正确
102|无法连接到pop3服务器
103|无法连接到imap服务器
104|无法连接到smtp服务器


/admin/users `GET`
--

获取系统中的所有用户列表


### 响应

```json
"apiVersion": "1.0",
"status": 0,
"message": "获取成功",
"data": {
	"count": 123,
	"users": [{
		"id": "klasdjflksajf",
		"username": "sss",
		"role": "邮件分发人员"
	}, {
		"id": "klasdjflksajf",
		"username": "sss",
		"role": "邮件处理人员"
	}]
}
```

/admin/user/create `POST`
--

### 参数

字段 | 说明
----|---
token | 识别用户的token
username | 用户名
role | 用户角色，包括：handler(邮件处理人员)、distribution(邮件分发人员)、check(邮件审核人员)、admin(管理员)


### 响应

#### 添加成功


```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "添加成功",
	"data": {
	    "id": "asdfasfasfsaf",
	    "username": "sss",
		"password": "slkajsdla(系统生成的密码)",
		"role": "系统管理员"
	}
}
```


#### 添加失败

status | message
----|-----
1|没有权限
101|用户名已存在


/admin/user/update `POST`
--

### 参数

字段 | 说明
----|---
token | 识别用户的token
id | 用户id
username | 用户名
role | 用户角色，包括：handler(邮件处理人员)、distribution(邮件分发人员)、check(邮件审核人员)、admin(管理员)


### 响应

#### 修改成功


```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "修改成功",
	"data": {
	    "id": "asdfasfasfsaf",
	    "username": "sss",
		"role": "系统管理员"
	}
}
```


#### 修改失败

status | message
----|-----
1|没有权限
101|用户不存在
102|用户名已存在



/admin/user/delete `POST`
--

### 参数

字段 | 说明
----|---
token | 识别用户的token
id | 用户id


### 响应

#### 删除成功

```json
{
	"apiVersion": "1.0",
	"status": 0,
	"message": "删除成功"
}
```

#### 删除失败

status | message
----|-----
1|没有权限
101|用户不存在