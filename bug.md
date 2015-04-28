http://ohmyrepo.ml/show?u=grantjenks&r=sorted_containers
这个数据库内明明是33个数据， 为什么group之后就成了5个数据了呢
原来过了一阵之后，就能全部显示出来了。难道是因为缓存的问题？？

还有比如这个 https://api.github.com/repos/no13bus/musicnote/events
github直接输入网址的时候 数据也是空的 是[]。也就是说 这个时候github把这个项目的event消息给去掉了。这个要注意。github不会完全给你保留信息，不知道是不是项目的时间比较久了

需要特别注意的是：
组织成员对组织的项目都具有修改，添加，删除全部的权限。这个要特别注意。
如果需要分析用户的组织的项目，需要用户重新赋予权限，增加admin:org_hook的权限，否则不能对用户的组织进行分析。当然这个这个权限是针对hook的权限的。



注意:

`http://api.geonames.org/searchJSON?q=Earth&maxRows=1&username=no10bus` 这个请求里面返回的数据里面没有 `countryCode` 这个key。这个使得程序出现了501错误。
返回数据:
```
 {"totalResultsCount":687,"geonames":[{"lng":"0","geonameId":6295630,"name":"Earth","fclName":"parks,area, ...","toponymName":"Earth","countryName":"","fcodeName":"area","adminName1":"","lat":"0","fcl":"L","fcode":"AREA","population":6814400000}]}
```



sentry的配置注意事项:
sentry的版本是6.4.4  7.x版本总是会报错 2006 mysql connection
此外与之想配对的raven的版本也需要配对，不能是最新的，否则sentry不能接受到任何exception日志信息。
raven的版本号是4.0.0(4.2.2)也可以用的

如果出现 `SuspiciousOperation: Invalid HTTP_HOST header (you may need to set ALLOWED_HOSTS): localhost` 这样的错误，那么就修改sentry的配置文件 里面加一行  ALLOWED_HOSTS=['*']