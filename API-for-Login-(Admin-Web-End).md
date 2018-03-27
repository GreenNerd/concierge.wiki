# 登录接口 V0.2


## 请求短信登录服务： 

* GET /login?tel=''

* return:

```JSON
#success:
{
    "state":"success",
}

#成功则发送短信到手机
```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```

## 验证短信是否正确： 

* GET /login?tel=''&code=''

* return:

```JSON
#success:
{
    "state":"success",
    "token":"32位str"
}

```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```

## 登出: 

* GET /logout?tel=''&token=''

* return:
```JSON
#success:
{
    "state":"success",
}

```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```