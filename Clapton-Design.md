## 时序图

![](https://github.com/asyuanbo/clapton/blob/master/docs/u8.png)
![](https://github.com/asyuanbo/clapton/blob/master/docs/u9.png)
![](https://github.com/asyuanbo/clapton/blob/master/docs/u10.png)
## mybatis修改

* XMLMapperBuilder 
* 取消对insert|update|delete支持 添加fql标签 
* TypeHandlerRegistry 默认添加ClobTypeHandler和SqlTimestampTypeHandler类型装换器 
* XMLScriptBuilder XMLConfigBuilder 
* 添加importTag功能，可以自定义添加节点功能
* 添加transformer转换器标签
* 支持spring2.5.6版本
## plugin插件
* StatementHandlerInterceptor 分页查询插件 
* SearchHandlerInterceptor 自动添加查询sql插件