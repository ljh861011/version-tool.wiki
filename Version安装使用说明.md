# 安装
## 1. 创建相关表
* 创建数据表tbl_transMonitor、tbl_laneVerCtrl、tbl_laneUpgVerMsg，表结构详见温总的"设计文档"
* 创建DTP任务表，表名固定为：DTP_TASK_VERSION
## 2. 配置config/application.yml

```
spring:
  **#数据源配置**
  datasource:
    driver-class-name: com.ibm.db2.jcc.DB2Driver
    url: jdbc:db2://localhost:50000/test
    username: db2inst1
    password: Hello123#
  **#文件大小配置**
  servlet:
    multipart:
      #单个文件大小
      max-file-size: 100MB
      #总上传的数据大小
      max-request-size: 100MB
 **#登录用户配置**
version:
  system:
    user: admin
    password: admin
 **#服务端口配置**
server:
  port: 9568
**#FTP参数配置**
ftp:
  #Passive或Active
  mode: Passive
  charset: UTF-8
```