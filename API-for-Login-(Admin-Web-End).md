# 登录接口 V0.3

V0.3改动：

经过修改后，token现在在后台不进行保存，后台只进行其存活更新的服务

前端应每次将token随请求的header “AUTHORIZATION”字段 将后台给予的token发送，并且从后台回传请求的header中“AUTHORIZATION”字段获得更新存活日期后的token

example：
curl http://localhost/test -H "Authorization: eyJI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiZXhwIjoxNTIyMzUyNDI3fQ.54Y_0NHFHZxefGnC7i_mx5l5lIlKIUfrMug610vdU7Y"

改动后，不再在body中返回state字段，浏览器应从http status code中获得请求状态，若返回错误代码（401/404等），则从body中error可获得原因

---------

## 请求短信登录服务： 

* GET /login?tel=''

* return:

```JSON
#success:

#http status code: 200

#成功则发送短信到手机

#body:空
```

```JSON

#fail:

#http status code: 403

{
    "error":"error"
}

```

## 验证短信是否正确： 

* GET /login?tel=''&code=''

* return:

```JSON
#success:

#http status code: 200

#body:空
```

```JSON

#fail:

#http status code: 403

{
    "error":"error"
}

```


## 登出: 

* 登出现在不由后台负责处理，通过前端删除cookie进行。