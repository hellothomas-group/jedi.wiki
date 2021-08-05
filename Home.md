## 客户端使用指南
### springboot应用
1. 依赖

```
<dependency>
    <groupId>LW12.04</groupId>
    <artifactId>jedi-client</artifactId>
    <version>0.0.5</version>
</dependency>
```

2. 配置

```
jedi:
    enable: true #必配置，不打开无法使用管理平台，但不影响以本地配置项运行
    url: http://jedi-config.paas.cmbchina.cn #必配置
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

3. 代码
示例代码

```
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

```
@Autowired
@Qualifier("xxx") 
private final Executor executor;
```

### 普通java

## 系统架构
![系统架构图](images/architecture.png)



## 服务端部署指南