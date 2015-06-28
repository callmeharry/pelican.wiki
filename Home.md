API全局返回说明
--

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