## 管理API
可以去[在线MD5](http://tool.chinaz.com/tools/md5.aspx)将密码转成32位小写，然后在`config.properties`中填入MD5，即可访问管理API

<img src="https://github.com/dengyuhan/magnetW/blob/master/screenshots/6.png" width="700"/>

```
admin.password.md5=529ca8050a00180790cf88b63468826a
```

<img src="https://github.com/dengyuhan/magnetW/blob/master/screenshots/7.png" width="400"/>


#### 重载规则

```
/api/reload?p=[管理密码]
```
#### 清除缓存

```
/api/clear-cache?p=[管理密码]
```

## 数据API
支持返回数据JSON，可以用来扩展其它平台

#### 获取源站列表
```
api/source
```

#### 搜索
```
api/search?source=[源站名称]&keyword=[关键字]&sort=[排序类型]&page=[页码]
```

#### 详情信息
```
api/detail?source=[源站名称]&url=[源站详情URL]
```