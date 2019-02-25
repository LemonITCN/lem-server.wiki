# Rest API Docs

## Namespace
### 0x01. 创建命名空间
- 请求方式: POST
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以在系统中创建一个命名空间
- 请求参数: 
```javascript
{
  "spaceName": "my-namespace", // string 命名空间名称
  "spaceDescription": "这是对命名空间的描述" // string 命名空间描述
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 创建成功返回true，失败返回false
  "code": "", // string 若创建成功返回空字符串，否则返回具体的错误码
  "data": {
    创建的namspace信息
  } 
}
```

### 0x02. 查询所有的命名空间
- 请求方式: GET
- 接口地址: `/v1/namespace/list`
- 接口说明：通过本接口可以查询账号下的所有命名空间信息
- 请求参数: 
```javascript
{
  "page": 1, //number 分页
  "limit": 10 //number 每页数量
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "spaceKey": "space_key", //string 命名空间的key
      "spaceName": "my-namespace", // string 命名空间名称
      "spaceDescription": "这是对命名空间的描述", // string 命名空间描述（非必填）
      "createTime": "" //创建时间
    }
  ] // array 如果没有查询到就是空数组
}
```

### 0x03. 查询某个命名空间
- 请求方式: GET
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以某个命名空间信息
- 请求参数: 
```javascript
{
  "spaceKey": "space_key", //string 命名空间的key 
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": {
    "spaceKey": "space_key", //string 命名空间的key
    "spaceName": "my-namespace", // string 命名空间名称
    "spaceDescription": "这是对命名空间的描述", // string 命名空间描述（非必填）
    "createTime": "" //创建时间
  } //object 如果没有则为空对象
}
```

### 0x04. 修改某个命名空间的信息
- 请求方式: PUT
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以修改命名空间的信息
- 请求参数: 
```javascript
{
  "spaceKey": "", //string 命名空间的key
  "spaceName": "my-namespace", // string 命名空间名称
  "spaceDescription": "这是对命名空间的描述" // string 命名空间描述（非必填）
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

### 0x05. 删除命名空间
- 请求方式: DELETE
- 接口地址: `/v1/namespace`
- 接口说明：通过本接口可以删除命名空间，删除命名空间必须保证名下没有app，否则会删除失败
- 请求参数: 
```javascript
{
  "spaceKey": "" //string 命名空间的key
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
## App
### 0x01. 创建app
- 请求方式: POST
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以在一个命名空间中创建一个app
- 请求参数: 
```javascript
**formdata格式**
{
	"appName":"test123", // string 命名app名称（同平台下appname需要唯一，不同平台appname可以重复）
	"platform":"ios",// string 平台（ios/android）
	"spaceKey":"108c0ea6-e511-438e-bde2-a290bb351edd",// string 在哪个命名空间下创建
	"appDescription":"aaaaaaa"// string app描述（非必填）
  "appIcon":file //app图标
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 创建成功返回true，失败返回false
  "code": "", // string 若创建成功返回空字符串，否则返回具体的错误码
  "data": {
    app信息
  } 
}
```

### 0x02. 查询某个命名空间下所有的app
- 请求方式: GET
- 接口地址: `/v1/app/list`
- 接口说明：通过本接口可以查询某个命名空间下所有的app
- 请求参数: 
```javascript
{
  "spaceKey": "space_key", // string 命名空间的key
  "page": 1, //number 分页
  "limit": 10 //number 每页数量
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "appKey": "app_key", //string app的key
      "appName": "my_app_name", // string app名称
      "platform": "ios/android", // string 平台（ios/android）
      "appDescription": "这是对app的描述", // string app描述
      "createTime": "" // string app创建时间
    }
  ] // array 如果没有查询到就是空数组
}
```

### 0x03. 查询某个app的具体信息
- 请求方式: GET
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以查询某个app的信息
- 请求参数: 
```javascript
{
  "app_key": "app_key", //string app的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": {
    "appKey": "app_key", //string app的key
    "appName": "my_app_name", // string app名称
    "platform": "ios/android", // string 平台（ios/android）
    "appDescription": "这是对app的描述", // string app描述
    "createTime": "" // string app创建时间
  } // object 如果没有查询到就是空对象
}
```

### 0x04. 修改某个app的信息
- 请求方式: PUT
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以修改命名空间的信息
- 请求参数: 
```javascript
{
  "appKey": "app_key", // string app的key
  "appName": "my-appname", // string 命名app名称（同平台下appname需要唯一，不同平台appname可以重复）
  "appDescription": "这是对app的描述" // string app描述（非必填）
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

### 0x05. 删除app
- 请求方式: DELETE
- 接口地址: `/v1/app`
- 接口说明：通过本接口可以删除app，如果app下有tag和version，则不允许删除，除非先解绑所有的version以及删除所有tag
- 请求参数: 
```javascript
{
  "appKey": "app_key", // string app的key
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
  "appKey": "app_key", //string 在哪个app下创建
  "tagName": "my-tagname", // string tag名称（同app下不可重复）
  "tagDescription": "这是对tag的描述" // string tag描述（非必填）
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 创建成功返回true，失败返回false
  "code": "", // string 若创建成功返回空字符串，否则返回具体的错误码
  "data": {
    tag信息
  }
}
```

### 0x02. 查询某个app所有的tag
- 请求方式: GET
- 接口地址: `/v1/tag/list`
- 接口说明：通过本接口可以查询某个app下所有的tag
- 请求参数: 
```javascript
{
  "appKey": "app_key", //string 要查询的app的key
  "page": 1, //number 分页
  "limit": 10 //number 每页数量
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "tagKey": "tag_key", //string tag的key
      "tagName": "tag_name", // string tag名称
      "tagDescription": "这是对tag的描述", // string tag描述
      "createTime": "" // string tag创建时间
    }
  ] // array 如果没有查询到就是空数组
}
```
### 0x03. 查询某个tag的信息
- 请求方式: GET
- 接口地址: `/v1/tag`
- 接口说明：通过本接口查询某个tag的具体信息
- 请求参数: 
```javascript
{
  "tagKey": "tag_key", //string 要查询的tag的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若查询成功返回空字符串，否则返回具体的错误码
  "data": {
    "tagKey": "tag_key", //string tag的key
    "tagName": "tag_name", // string tag名称
    "tagDescription": "这是对tag的描述", // string tag描述
    "createTime": "" // string tag创建时间
  } // object 如果没有查询到就是空对象
}
```

### 0x04. 修改某个tag的信息
- 请求方式: PUT
- 接口地址: `/v1/tag`
- 接口说明：通过本接口可以修改tag的信息
- 请求参数: 
```javascript
{
  "tagKey": "tag_key", //string tag的key
  "tagName": "tag_name", // string tag名称
  "tagDescription": "这是对tag的描述", // string tag描述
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

### 0x05. 删除tag
- 请求方式: DELETE
- 接口地址: `/v1/tag`
- 接口说明：通过本接口可以删除tag，tag下绑定了version则不允许删除
- 请求参数: 
```javascript
{
  "tagKey": "tag_key", //string tag的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": {} // object 本接口无需特殊的返回值，始终返回空对象
}
```

## Version
### 0x01. 上传app version
- 请求方式: PUT
- 接口地址: `/v1/version`
- 接口说明：通过本接口可以在某个app下上传version
- 请求参数: 
```javascript
{
  "appKey": "app_key", //string app的key
  "file": file, //上传的app安装包(非必填)
  "versionIcon": file, //上传的app图标(非必填)
  "versionDescription": "" //(非必填)
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": {
    version信息
  } 
}
```
### 0x02. 修改version 信息
- 请求方式: POST
- 接口地址: `/v1/version`
- 接口说明：通过本接口可以修改某个version的信息
- 请求参数: 
```javascript
{
  "versionKey": "version_key", //string version的key
  "file": file, //上传的app安装包(非必填)
  "versionIcon": file, //上传的app图标(非必填)
  "versionDescription": "" //(非必填)
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": {
    version信息
  }
}
```
### 0x03. 查询某个app下所有version
- 请求方式: GET
- 接口地址: `/v1/version/list`
- 接口说明：通过本接口可以查询app下所有上传的version
- 请求参数: 
```javascript
{
  "appKey": "app_key", //string app的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": [
    {
      "versionKey": "version_key",
      "createTime": "create_time",
      "versionDescription": "version_description"
    }
  ] // array 如果没有返回空
}
```

### 0x04. 查询某个version的信息
- 请求方式: GET
- 接口地址: `/v1/version`
- 接口说明：通过本接口可以查询app下所有上传的version
- 请求参数: 
```javascript
{
  "versionKey": "version_key", //string version的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": {
    version信息
  }
}
```

### 0x05. 删除某个version
- 请求方式: DELETE
- 接口地址: `/v1/version`
- 接口说明：通过本接口可以删除某个version，如果version绑定了某个tag则不允许删除
- 请求参数: 
```javascript
{
  "versionKey": "version_key", //string version的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若删除成功返回空字符串，否则返回具体的错误码
  "data": {} // object 空
}
```


### 0x06. 下载某个version的安装包
- 请求方式: GET
- 接口地址: `/v1/version/download`
- 接口说明：通过本接口可以下载version对应的版本
- 请求参数: 
```javascript
{
  "versionKey": "version_key", //string version的key
}
```
- 响应结果(success):
```javascript
android：下载对应的文件
ios：下载plist文件
```

### 0x06. 下载某个version的图标
- 请求方式: GET
- 接口地址: `/v1/version/icon`
- 接口说明：通过本接口可以下载version对应的图标，如果version没有上传图标则返回app图标，如果app也没有图标则返回error：资源不存在
- 请求参数: 
```javascript
{
  "versionKey": "version_key", //string version的key
}
```
- 响应结果(success):
```
图片
```

## Publish
### 0x01. 关联app下的tag和version
- 请求方式: POST
- 接口地址: `/v1/publish`
- 接口说明：通过本接口可以将某个app下的tag和version关联起来，解除关联version_key填空字符串
- 请求参数: 
```javascript
{
  "tagKey": "tag_key", //string tag的key
  "versionKey": "version_key", //string version的key，为空字符串则是解除tag下的关联
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": {
    publish信息
  }
}

```
### 0x02. 根据tagKey查询此tag绑定的version信息，检查app是否需要更新
- 请求方式: GET
- 接口地址: `/v1/publish`
- 接口说明：根据tag查询此tag绑定的version信息，检查app是否需要更新
- 请求参数: 
```javascript
{
  "tagKey": "tag_key", //string tag的key
}
```
- 响应结果(success):
```javascript
{
  "success": true, // bool 成功返回true，失败返回false
  "code": "", // string 若成功返回空字符串，否则返回具体的错误码
  "data": {
    versionKey:versionKey
  }
}