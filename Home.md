API全局说明
--

### 发送的参数

除登录外每次请求都要发送`token`

字段 | 说明
----|---
token | 识别用户的token

### 响应

```json
{
  "apiVersion":"1.0",
  "status": 0,
  "message": "success",
  "data": {

  }
}
```

### 说明

字段 | 类型 | 说明
---| ----|-----
apiVersion| string | API version
status | int | 系统状态， 0 表示正常，-1 表示内部错误，其他自定
message | string | 具体的状态信息
data | json object | 具体的数据

### 全局返回错误

status | message
----|-----
1|没有权限



