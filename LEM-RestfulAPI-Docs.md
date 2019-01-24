# Rest API Docs

## Namespace
### 0x01. 创建命名空间
- 请求方式: POST
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以在系统中创建一个命名空间
- 请求参数: 
```javascript
{
  "space_name": "my-namespace", // string 命名空间名称
  "space_description": "这是对命名空间的描述" // string 命名空间描述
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

### 0x02. 查询所有的命名空间
- 请求方式: GET
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以查询账号下的所有命名空间信息
- 请求参数: 
```javascript
无
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "space_key": "space_key", //string 命名空间的key
      "space_name": "my-namespace", // string 命名空间名称
      "space_description": "这是对命名空间的描述", // string 命名空间描述（非必填）
      "create_time": "" //创建时间
    }
  ] // array 如果没有查询到就是空数组
}
```

### 0x03. 修改某个命名空间的信息
- 请求方式: PUT
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以修改命名空间的信息
- 请求参数: 
```javascript
{
  "space_key": "", //string 命名空间的key
  "space_name": "my-namespace", // string 命名空间名称
  "space_description": "这是对命名空间的描述" // string 命名空间描述（非必填）
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若修改成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```

### 0x04. 删除命名空间
- 请求方式: DELETE
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以删除命名空间
- 请求参数: 
```javascript
{
  "space_key": "" //string 命名空间的key
} object
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若删除成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```
## App
### 0x01. 创建app
- 请求方式: POST
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以在一个命名空间中创建一个app
- 请求参数: 
```javascript
{
  "space_key": "space_key", // string 在哪个命名空间下创建
  "platform": "ios/android", // string 平台（ios/android）
  "app_name": "my-appname", // string 命名app名称（同平台下appname需要唯一，不同平台appname可以重复）
  "app_description": "这是对app的描述" // string app描述（非必填）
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

### 0x02. 查询某个命名空间下所有的app
- 请求方式: GET
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以查询某个命名空间下所有的app
- 请求参数: 
```javascript
{
  "space_key": "space_key", // string 命名空间的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "app_key": "app_key", //string app的key
      "app_name": "my_app_name", // string app名称
      "platform": "ios/android", // string 平台（ios/android）
      "app_description": "这是对app的描述", // string app描述
      "create_time": "" // string app创建时间
    }
  ] // array 如果没有查询到就是空数组
}
```

### 0x03. 修改某个app的信息
- 请求方式: PUT
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以修改命名空间的信息
- 请求参数: 
```javascript
{
  "app_key": "app_key", // string app的key
  "platform": "ios/android", // string 平台（ios/android）
  "app_name": "my-appname", // string 命名app名称（同平台下appname需要唯一，不同平台appname可以重复）
  "app_description": "这是对app的描述" // string app描述（非必填）
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若修改成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```

### 0x04. 删除app
- 请求方式: DELETE
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以删除app
- 请求参数: 
```javascript
{
  "app_key": "app_key", // string app的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若删除成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```
## Tag
### 0x01. 为某个app创建tag
- 请求方式: POST
- 接口地址: `/v1/tag`
- 接口说明：通过本接口可以在一个app下创建一个tag
- 请求参数: 
```javascript
{
  "app_key": "app_key", //string 在哪个app下创建
  "tag_name": "my-tagname", // string tag名称（同app下不可重复）
  "tag_description": "这是对tag的描述" // string tag描述（非必填）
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

### 0x02. 查询某个app所有的tag
- 请求方式: GET
- 接口地址: `/v1/tag`
- 接口说明：通过本接口可以查询某个app下所有的tag
- 请求参数: 
```javascript
{
  "app_key": "app_key", //string 要查询的app的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "tag_key": "tag_key", //string tag的key
      "tag_name": "tag_name", // string tag名称
      "tag_description": "这是对tag的描述", // string tag描述
      "create_time": "" // string tag创建时间
    }
  ] // array 如果没有查询到就是空数组
}
```

### 0x03. 修改某个tag的信息
- 请求方式: PUT
- 接口地址: `/v1/tag`
- 接口说明：通过本接口可以修改命名空间的信息
- 请求参数: 
```javascript
{
  "tag_key": "tag_key", //string tag的key
  "tag_name": "tag_name", // string tag名称
  "tag_description": "这是对tag的描述", // string tag描述
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若修改成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```

### 0x04. 删除tag
- 请求方式: DELETE
- 接口地址: `/v1/tag`
- 接口说明：通过本接口可以删除app
- 请求参数: 
```javascript
{
  "tag_key": "tag_key", //string tag的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若删除成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```
## Version

## Publish