# 安装
## 1. 创建相关表
* 创建数据表tbl_transMonitor、tbl_laneVerCtrl、tbl_laneUpgVerMsg，表结构详见温总的"设计文档"
* 创建DTP任务表，表名固定为：DTP_TASK_VERSION
## 2. 解压version-tool.zip压缩包
## 3. 配置config/application.yml
  服务端口默认配置为9567，默认配置如下，可根据实际需求修改
```
spring:
#服务端口配置
server:
  port: 9567
  #数据源配置
  datasource:
    driver-class-name: com.ibm.db2.jcc.DB2Driver
    url: jdbc:db2://localhost:50000/test
    username: db2inst1
    password: Hello123#
  #文件大小配置
  servlet:
    multipart:
      #单个文件大小
      max-file-size: 100MB
      #总上传的数据大小
      max-request-size: 100MB
 #登录用户配置
version:
  system:
    user: admin
    password: admin

#FTP参数配置
ftp:
  #Passive或Active
  mode: Passive
  charset: UTF-8
```
## 3. 启动
进入到解压目录，执行命令
java -jar version-tool-1.0-SNAPSHOT.jar
访问地址：http://localhost:9567
# 功能说明
1、