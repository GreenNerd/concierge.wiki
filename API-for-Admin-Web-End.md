# 登录接口 V0.2


## 请求短信登录服务： 

* GET /login?tel=''

* return:
```
{
    state:'success'\'fail'
    reason:'成功了就为空'
}

#成功则发送短信到手机
```

## 验证短信是否正确： 

* GET /login?tel=''&code=''

* return:

```
#success:
{
    state:'success',
    token:str
}
```

```
#fail:
{
    state:'fail',
    reason:str
}
```

## 登出: 

* GET /logout?tel=''&token=''

* return:
```
{
    state:'success'\'fail'
    reason:'成功了就为空'
}
```