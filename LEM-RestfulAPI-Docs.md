# Rest API Docs

## Namespace
### 0x01. 创建命名空间
- 请求方式: POST
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以在系统中创建一个命名空间
- 请求参数: 
```javascript
{
  "name": "my-namespace", // string 命名空间名称
  "description": "这是对命名空间的描述" // string 命名空间描述
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 创建成功返回true，失败返回false
  "code": "", // string 若创建成功返回空字符串，否则返回具体的错误码
  "data": {} // object本接口无需特殊的返回值，始终返回空对象
}
```

## App

## Version

## Tag

## Publish