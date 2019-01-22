[zk/user/add](/zk/user/add)(用户添加)

### 请求参数

|参数名|是否必填|类型|默认值|示例|描述|
|:---:|:----:|:--:|:---:|:---:|:---|
|merchantId|是|int|NULL|1|所属商家|
|storeId|是|int|NULL|1|所属门店|
|account|是|int|NULL|1|账号|
|password|是|int|NULL|1|密码|
|roleId|是|int|NULL|1|角色|



### 返回参数
|参数名|类型|描述|
|:---:|:----:|:--|
|userName|string|用户名|
|token|string|登录状态|
|roleCode|string|角色|


### 返回示例
```
{
    "success": true, 
    "code": "SUCCESS", 
    "data": {
        "roleCode": "brandAdmin", 
        "userName": "111", 
        "token": "c1e5c8b507d41da4e7336965aae72d1b"
    }, 
    "message": "操作成功"
}
```