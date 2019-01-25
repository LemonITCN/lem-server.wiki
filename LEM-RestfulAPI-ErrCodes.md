# LEM RestfulAPI 错误码文档

## Common

### 0x01 服务器内部错误
- code: `common_server_internal_error`
- scene: 当服务器中发生了某些异常或错误的时候，不希望把具体的错误信息暴露给客户端的时候，返回此错误码

### 0x02 参数不合法
- code: `invalid_args`
- scene: 当参数缺失，或者类型不对的时候，返回此错误码

### 0x03 要删除的资源不存在
- code: `resource_does_not_exit`
- scene: 当调用删除接口删除不存在的资源时，返回此错误码

## Namespace

### 0x01 命名空间已存在
- code: `duplicate_namespace`
- scene: 当命名空间已存在时，返回此错误码

### 0x02 命名空间删除失败
- code: `namespace_has_apps`
- scene: 当要删除的命名空间下有app时，返回此错误码

## App

### 0x01 在指定的平台上，appname已存在
- code: `duplicate_appname`
- scene: 当app已存在时，返回此错误码

### 0x02 app删除失败
- code: `app_has_tag_or_version`
- scene: 当要删除的app下有tag或version时，返回此错误码

### 0x03 指定的命名空间不存在，创建失败
- code: `namespace_does_not_exits`
- scene: 当指定的命名空间不存在时，返回此错误码

## Version

### 0x01 上传version文件类型不合法
- code: `unsupport_filetype`
- scene: 当上传文件的类型不正确时，返回此错误码

### 0x02 指定的app不存在，创建失败
- code: `app_does_not_exits`
- scene: 当指定的app不存在时，返回此错误码

## Tag

### 0x01 在app中，tagname已存在
- code: `duplicate_tagname`
- scene: 当app已存在要创建的tag时，返回此错误码

### 0x02 tag删除失败
- code: `tag_has_related_version`
- scene: 当要删除的tag已关联version时，返回此错误码

### 0x03 指定的app不存在，创建失败
- code: `app_does_not_exits`
- scene: 当指定的app不存在时，返回此错误码

## Publish

### 0x01 tag不存在
- code: `tag_does_not_exit`
- scene: 指定的tag不存在，返回此错误码

### 0x01 version不存在
- code: `version_does_not_exit`
- scene: 指定的version不存在，返回此错误码