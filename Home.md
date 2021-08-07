## 客户端使用指南
### springboot应用
#### 1.依赖

maven

```xml
<dependency>
    <groupId>xyz.hellothomas</groupId>
    <artifactId>jedi-client</artifactId>
    <version>0.0.5</version>
</dependency>
```

gradle

```yml

```

#### 2.配置

```yaml
jedi:
    enable: true #必配置，不打开无法使用管理平台，但不影响以本地配置项运行
    url: http://jedi-config.hellothomas.xyz #必配置 config的地址
    namespace: dev #必配置，环境
    app-id: LG51.PXV9 #必配置，应用名
    executors: jedi-default-executor,test-pool1 #多个线程池使用逗号隔开，若不配置使用默认线程池jedi-default-executor
    #以下为每个线程池默认配置,可不配置，具体含义可以参考jdk java.util.concurrent.ThreadPoolExecutor
    jedi-default-executor:
        core-pool-size: 10
        max-pool-size: 20
        keep-alive-seconds: 60
        queue-capacity: 1000
        ticker-cycle: 5000 #本客户端向服务端打点周期ms
        allow-core-thread-time-out: false
        rejected-execution-handler: java.util.concurrent.ThreadPoolExecutor$AbortPolicy
    test-pool1:
        core-pool-size: 10
        max-pool-size: 20
        keep-alive-seconds: 60
        queue-capacity: 1000
        ticker-cycle: 5000 #本客户端向服务端打点周期ms
        allow-core-thread-time-out: false
        rejected-execution-handler: java.util.concurrent.ThreadPoolExecutor$AbortPolicy
```

#### 3.代码

示例代码

```java
@Autowired
@Qualifier("xxx") //多个JediThreadPoolExecutor，需指定bean
private JediThreadPoolExecutor executor;

executor.execute(new JediRunnable(executor, "任务名", () -> {
//业务逻辑
}));

executor.submit(new JediRunnable(executor, "任务名", () -> {
//业务逻辑
}));
```

需带返回值的任务可使用JediCallable
最小侵入，注入原生的Executor，此用法无法在管理平台上面显示具体任务的数据分析条目

最小侵入

```java
@Autowired
@Qualifier("xxx") 
private final Executor executor;
```

### 普通java



## 系统架构

![系统架构图](https://images.gitee.com/uploads/images/2021/0807/230610_b05006a8_5057838.png "Image001.png")



## 服务端部署指南

#### 数据库

申请两个数据库，分别执行doc/db/tables_jedi_config.sql，doc/db/tables_jedi_consumer.sql建表

#### 应用

1.jedi-config

修改配置文件

```yaml
swagger:
  enable: true #无需swagger,则置为false,以下无需配置
  base-package: xyz.hellothomas.jedi.config.api
  title: Jedi-Config-Service
  host: 127.0.0.1:8081 #替换config url
  description: Jedi-Config服务
  version: 1.0.0
  contact:
    name: Thomas
    url: https://www.hellothomas.xyz
    email: tyty2017@qq.com
    
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/my_monitor?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true
      &serverTimezone=Asia/Shanghai #替换数据库url
    username: root #替换数据库用户名
    password: 123456 #替换数据库密码

config-service:
  cache-enabled: true
  consumer-url: http://127.0.0.1:8080 #替换consumer url
  aspect.logging.enable: true
```

打包

```shell
mvn clean package -pl jedi-config -am
```

2.jedi-admin

修改配置文件

```yaml
swagger:
  enable: true #无需swagger,则置为false,以下无需配置
  base-package: xyz.hellothomas.jedi.config.api
  title: Jedi-Config-Service
  host: 127.0.0.1:8081 #替换config url
  description: Jedi-Config服务
  version: 1.0.0
  contact:
    name: Thomas
    url: https://www.hellothomas.xyz
    email: tyty2017@qq.com
    
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/my_monitor?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true
      &serverTimezone=Asia/Shanghai #替换数据库url
    username: root #替换数据库用户名
    password: 123456 #替换数据库密码

config-service:
  cache-enabled: true
  consumer-url: http://127.0.0.1:8080 #替换consumer url
  aspect.logging.enable: true
```

打包

```shell
mvn clean package -pl jedi-config -am
```

3.jedi-consmer

修改配置文件

```yaml
swagger:
  enable: true #无需swagger,则置为false,以下无需配置
  base-package: xyz.hellothomas.jedi.config.api
  title: Jedi-Config-Service
  host: 127.0.0.1:8081 #替换config url
  description: Jedi-Config服务
  version: 1.0.0
  contact:
    name: Thomas
    url: https://www.hellothomas.xyz
    email: tyty2017@qq.com
    
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/my_monitor?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true
      &serverTimezone=Asia/Shanghai #替换数据库url
    username: root #替换数据库用户名
    password: 123456 #替换数据库密码

config-service:
  cache-enabled: true
  consumer-url: http://127.0.0.1:8080 #替换consumer url
  aspect.logging.enable: true
```

打包

```shell
mvn clean package -pl jedi-config -am
```

4.jedi-ui

```shell
mvn clean package -pl jedi-admin -am
mvn clean package -pl jedi-config -am
mvn clean package -pl jedi-consumer -am
```

