# Clapton用户指南
## 简述

**Clapton**是列表工具，通过页面配置的方式实现快速开发列表。

主要为了快速开发列表，提升开发效率。主要特性：
* **基于mybatis**：可以用mybatis语法标签
* **在线配置**：有web页面提供快速开发
* **列表配置刷新**
* **sql优化**

**Java 运行环境要求**：1.6 or later 

**spring**：2.5.6以上
## 客户端接入
### pom
```xml
<dependency>
        <groupId>com.yuanbo</groupId>
        <artifactId>clapton</artifactId>
        <version>1.1.2</version>
</dependency>
```
最新版本见仓库
### 依赖pom(可选)
```xml
<dependency>
    <groupId>org.apache.velocity</groupId>
    <artifactId>velocity</artifactId>
    <version>1.7</version>
</dependency>
<dependency>
    <groupId>ognl</groupId>
    <artifactId>ognl</artifactId>
    <version>3.1.7</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.3.2</version>
</dependency>
<!-- 下载excel 无需则可以不引入 -->
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi</artifactId>
    <version>3.14</version>
</dependency>
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>3.14</version>
</dependency>
```
### web.xml
```xml
<servlet>
    <servlet-name>UiListView</servlet-name>
    <servlet-class>com.yuanbo.clapton.http.UiListServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>UiListView</servlet-name>
    <url-pattern>/uiList/*</url-pattern>
</servlet-mapping>
```
### 服务化配置
根据实际项目而定
### spring xml配置
```xml
<bean id="uiFieSqlSessionFactory" class="com.yuanbo.clapton.spring.MyBatisSessionFactoryBean">
    <!-- 数据源 多数据源配置多个SqlSessionFactory -->
    <property name="dataSource" ref="dataSource" />
    <!-- 超时时间 -->
    <property name="timeout" value="38" />
    <!-- 配置文件路径 -->
    <property name="configLocation" value="/WEB-INF/sqlmap/config.xml" />
    <!-- sql文件路径 -->
    <property name="mapperLocations" value="/WEB-INF/sqlmap/*/ui-*.xml" />
    <!-- 插件 -->
    <property name="interceptors">
        <list>
            <ref bean="UiStatementHandlerInterceptor"/>
            <ref bean="UiSearchHandlerInterceptor"/>
        </list>
    </property>
</bean>
<!-- 插件 -->
<bean id="UiStatementHandlerInterceptor" class="com.yuanbo.clapton.ibatis.plugin.StatementHandlerInterceptor">
    <property name="dialect">
        <ref bean="UiOracle9iDialect" />
    </property>
</bean>
<bean id="UiSearchHandlerInterceptor" class="com.yuanbo.clapton.ibatis.plugin.SearchHandlerInterceptor">
    <property name="dialect">
        <ref bean="UiOracle9iDialect" />
    </property>
</bean>
<!-- 数据库方言，目前只支持oracle -->
<bean id="UiOracle9iDialect" class="com.yuanbo.clapton.dialect.Oracle9iDialect"></bean>
<!-- 系统通用查询参数添加入口 -->
<bean id="addListParameter" class="com.yuanbo.uitool.impl.AddListParameter"></bean>
<!-- 权限验证过滤器 -->
<bean id="authorityFilter" class="com.yuanbo.uitool.filter.AuthorityFilter"></bean>
<!-- 额外class，可在页面模板中使用 -->
<bean id="externalClass" class="com.yuanbo.clapton.extend.ExternalClass">
    <property name="clazzPackage">
      <map>
         <entry key="LocaleMessageUtils"><value>com.yuanbo.uitool.web.LocaleMessageUtils</value></entry>
      </map>
    </property>
</bean>
<!-- 下载excel配置文件 -->
<bean id="excelUtil" class="com.yuanbo.clapton.util.ExcelUtil">
    <property name="configPath" value="/WEB-INF/sqlmap/excel-config.xml" />
</bean>
```
### config配置文件(可选)
```xml
<?xml version="1.0" encoding="UTF-8" ?>
     <!DOCTYPE mapper          PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"         "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<configuration >
    <!-- 引入自定义标签节点 -->
    <import name="roleData" class="com.yuanbo.uitool.uitool.sqlNode.RoleDataHandler"/>
    <import name="dataRange" class="com.yuanbo.uitool.uitool.impl.DataRangeHandler"/>
</configuration>
```
### excel-config配置文件说明(可选)
```xml
<excels>
    <excel id="uiData" class="$clazz" sheetname="$LocaleMessageUtils.convertToLocaleContent($!{entity.title})">
        #foreach( $field in $entity.showFields)
            #if(${field.isHidden}!=1&&$field.fieldName!="_OPER_")
            <field name="$!{field.fieldName}" title="$LocaleMessageUtils.convertToLocaleContent($!{field.showText})"/>
            #end
        #end
    </excel>
</excels>
```
### 日志文件
```xml
<appender name="xxx_clapton" class="org.apache.log4j.RollingFileAppender">
    <param name="File"        value="/home/log/xxx/clapton.log" />
    <param name="append" value="true" />
    <param name="MaxFileSize" value="100MB" />
    <param name="MaxBackupIndex" value="10" />
    <param name="ImmediateFlush" value="true" />
    <layout class="org.apache.log4j.PatternLayout">
        <param name="ConversionPattern" value="%d{yyyy-MM-dd HH:mm:ss} [%t] %-5p %C - %m%n" />
    </layout>
</appender>
<appender name="as_clapton" class="org.apache.log4j.AsyncAppender">
    <param name="BufferSize" value="512" />
    <appender-ref ref="xxx_clapton" />
</appender>
<logger name="clapton" additivity="false">
  <level value="debug"/>
  <appender-ref ref="as_clapton"/>
</logger>
```
log4j的配置，logback可同理参考