# 安装
## 1. 创建相关表
* 创建数据表tbl_transMonitor、tbl_laneVerCtrl、tbl_laneUpgVerMsg，表结构详见温总的"设计文档"
* 创建DTP任务表，表名固定为：DTP_TASK_VERSION
## 配置config/application.yml

```
spring:
  datasource:
    driver-class-name: com.ibm.db2.jcc.DB2Driver
    url: jdbc:db2://localhost:50000/test
    username: db2inst1
    password: Hello123#
  servlet:
    multipart:
      #单个文件大小
      max-file-size: 100MB
      #总上传的数据大小
      max-request-size: 100MB
mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  configuration:
    cache-enabled: false
version:
  system:
    user: admin
    password: admin
server:
  port: 9568
ftp:
  #Passive或Active
  mode: Passive
  charset: UTF-8
pagehelper:
  row-bounds-with-count: true
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always
```