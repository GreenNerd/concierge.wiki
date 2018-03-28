# 预约项目接口 V0.2

V0.2

根据token与rest更新，通过http status code传输请求回馈

并且一律通过header传输token，不再使用变量验明身份

------------

## 创建预约项目 
* POST /projects
* post form:
```JSON
{
    "name": "项目名称",
    "des": "项目详情",
    "image": "(可选)封面图片(二进制文件)",
    "default_image":"(可选)封面图片(相对路径orUrl)",
    "address":"详细地址",
    "latitude": "经度(float)",
    "longitude":"纬度(float)",
    "time_state":"未经处理的时间表JSON(详见下)",
    "check_mode":"auto or manual",
}
```
* time_state(未经处理):
```JSON
{
    "normal":[
        {"time": "09:00-10:00", "limit": 10, "weekday": ["Sat","Sun"]},
        {"time": "11:00-12:00", "limit": 10, "weekday": ["Mon","Tues","Wed","Thur","Fri"]},
        {"time": "14:00-16:00", "limit": 10, "weekday": ["Holiday"]}
    ],
    "special":[
        {"Date":"2018-04-03","state": "open" , "time_table":[{"time":"9:00-10:30","limit": 100},{"time":"11:30-13:00","limit": 200}]},
        {"Date":"2018-05-01","state": "close" }
    ]
}
```
* return:
```JSON
#success:

#http status code: 201

#body:空
```

```JSON

#fail:

#http status code: 403

{
    "error":"error"
}

```

## 预约项目列表

* GET /projects?page=1

* TODO: 搜索字段

* return:

```JSON
#success:

#http status code: 200

{
    "count": "2(总预约数量 num类型)",
    "projects": [
        {"id":111,"name":"标题","image":"图片url","state":"open"},
        {"id":208,"name":"标题","image":"图片url","state":"close"}
    ]
}
```

```JSON

#fail:

#http status code: 403

{
    "error":"error"
}

```

## 修改预约项目

* GET /projects/:id

* 获得预约项目原来的信息

* return:

```JSON
#success:

#http status code: 200
{
    "state":"success",
    "name": "项目名称",
    "des": "项目详情",
    "image": "项目图片url",
    "address":"详细地址",
    "latitude":"经度(float)",
    "longitude":"纬度(float)",
    "time_state": "未经处理的时间表JSON(详见创建预约项目)",
    "check_mode":"auto or manual",
}
```

```JSON

#fail:

#http status code: 403

{
    "error":"error"
}

```

* PUT /projects/:id

* 提交更改信息

* form post:

```JSON
{
    "name": "项目名称",
    "des": "项目详情",
    "image": "(可选)封面图片（二进制文件)",
    "default_image":"(可选)封面图片(相对路径orUrl)",
    "address":"详细地址",
    "latitude": "经度(float)",
    "longitude":"纬度(float)",
    "time_state":"未经处理的时间表JSON(详见创建预约项目)",
    "check_mode":"auto or manual",
}
```
* return:
```JSON
#success:

#http status code: 201

#body:空
```

```JSON

#fail:

#http status code: 403

{
    "error":"error"
}

```

