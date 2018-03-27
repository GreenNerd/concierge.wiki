# 预约项目接口

## 创建预约项目 
* POST /projects?tel=''&token=''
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
{
    "state":"success"
}
```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```
* 之后会增加更多搜索方面的字段

## 预约项目列表

* GET /projects?tel=''&token=''(&page=1)

* return:

```JSON
#success:
{
    "state": "success",
    "count": "2(总预约数量 num类型)",
    "projects": [
        {"id":111,"name":"标题","image":"图片url","state":"open"},
        {"id":208,"name":"标题","image":"图片url","state":"close"}
    ]
}
```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```

## 修改页面，获得原始信息

* GET /projects?tel=''&toekn=''&project_id=1

* return:

```JSON
#success:
{
    "state":"success",
    "name": "项目名称",
    "des": "项目详情",
    "image": "项目图片url",
    "address":"详细地址",
    "latitude":"经度(float)",
    "longitude":"纬度(float)",
    "time_state": "未经处理的时间表JSON(详见**创建预约项目**)",
    "check_mode":"auto or manual",
}
```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```

## 提交更改信息

* PUT /projects?tel=''&toekn=''&project_id=1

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
    "time_state":"未经处理的时间表JSON(详见**创建预约项目**)",
    "check_mode":"auto or manual",
}
```
* return:
```JSON
#success:
{
    "state":"success"
}
```

```JSON
#fail:
{
    "state":"fail",
    "reason":"str"
}
```

