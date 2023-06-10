**Java EE 架构与应用 Assignment 3 物流管理系统  系统设计报告** 

项目地址链接：[divergent020620/JavaEEProjectServer at Assignment_3 (github.com)](https://github.com/divergent020620/JavaEEProjectServer/tree/Assignment_3)

| 成员 | 组长     | 组员1    | 组员2    |
| ---- | -------- | -------- | -------- |
| 学号 | 20301182 | 20301168 | 20301174 |
| 姓名 | 袁毅堂   | 饶睿     | 万兴全   |



# 要求

Assignment 3, A shipping and transportation services development with Micro-services Architecture and Spring-Cloud
	 In this assignment, you are asked to refactor the shipping and transportation management server-end using spring cloud.

**_Requirements:_**
1, Re-structuring your shipping and transportation services as **micro-services**.
2, Service discovery with **Eureka** is necessary.
3, **Circuit breaker implementation with Resilience4j** or Hystrix.
4, **Oauth2** authorization server integrated.
5, Expose API to external users with **Gateway**
6, Centralized configuration and tracking with **Spring cloud** config server and sleuth.



# 系统的重构与部署

## 微服务



## 服务注册中心-Eureka



## 断路器的实现-Resilience4j

加入依赖：

```xml
           <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-spring-boot2</artifactId>
            <version>1.7.0</version>
        </dependency>
        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-core</artifactId>
            <version>1.7.0</version>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-timelimiter</artifactId>
            <version>1.7.0</version>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-retry</artifactId>
            <version>1.7.0</version>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-bulkhead</artifactId>
            <version>1.7.0</version>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-ratelimiter</artifactId>
            <version>1.7.0</version>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-circuitbreaker</artifactId>
            <version>1.7.0</version>
        </dependency>
```

在需要添加断路器的地方加上注释，并编写对应的备用fallback函数（举一例）

```java
    private static final String ADMIN_SERVICE = "adminService";

    @CircuitBreaker(name = ADMIN_SERVICE, fallbackMethod = "sendEmailFallback")
    @Override
    public Admin save(Admin admin) throws Exception {
        if (admin.getEmail().length() < 8 || admin.getPassword().length() < 5) {
            throw new Exception("请求参数异常");
        }
        admin.setCreateAt(DataTimeUtil.getNowTimeString());
        return adminRepository.save(admin);
    }

    public void sendEmailFallback(String email, Exception e) {
        // handle fallback behavior, for example:
        System.out.println("Fallback for sendEmail() method: " + e.getMessage());
    }
```

在application.yaml中编写resilience4j的断路器配置（举一例）

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        register-health-indicator: true # 是否注册断路器健康指标
        sliding-window-type: COUNT_BASED # 窗口类型，COUNT_BASED 或 TIME_BASED
        sliding-window-size: 10 # 窗口大小，根据配置的窗口类型不同，其含义也不同
        minimum-number-of-calls: 10 # 断路器的最小调用次数，在达到此次数之前，断路器始终关闭
        permitted-number-of-calls-in-half-open-state: 5 # 半开状态下允许的最大调用次数
        automatic-transition-from-open-to-half-open-enabled: true # 是否允许从打开状态自动转换到半开状态
        wait-duration-in-open-state: 30s # 断路器在打开状态下的等待时间，用于判断是否重新尝试调用原始方法
        failure-rate-threshold: 50 # 故障率阈值，达到该阈值时，断路器将打开
        slow-call-rate-threshold: 100 # 慢调用率阈值，达到该阈值时，断路器将打开
        slow-call-duration-threshold: 5s # 慢调用持续时间阈值，用于定义慢调用的时间
        writable-stack-trace-enabled: true # 是否启用断路器的可写堆栈跟踪
    instances:
      adminService:
        base-config: default # 选择默认配置
        register-health-indicator: true # 是否注册断路器健康指标
        event-consumer-buffer-size: 10 # 事件消费缓冲区大小
        ring-buffer-size-in-closed-state: 100 # 在关闭状态下使用的环形缓冲区大小
        ring-buffer-size-in-half-open-state: 10 # 在半开状态下使用的环形缓冲区大小
#        ring-buffer-size-in-open-state: 10 # 在打开状态下使用的环形缓冲区大小
      adminService2:
        base-config: default # 选择默认配置
        register-health-indicator: true # 是否注册断路器健康指标
        event-consumer-buffer-size: 10 # 事件消费缓冲区大小
        ring-buffer-size-in-closed-state: 100 # 在关闭状态下使用的环形缓冲区大小
        ring-buffer-size-in-half-open-state: 10 # 在半开状态下使用的环形缓冲区大小
#        ring-buffer-size-in-open-state: 10 # 在打开状态下使用的环形缓冲区大小
      adminService3:
        base-config: default # 选择默认配置
        register-health-indicator: true # 是否注册断路器健康指标
        event-consumer-buffer-size: 10 # 事件消费缓冲区大小
        ring-buffer-size-in-closed-state: 100 # 在关闭状态下使用的环形缓冲区大小
        ring-buffer-size-in-half-open-state: 10 # 在半开状态下使用的环形缓冲区大小
```

Resilience4j是一个轻量级的容错库，它提供了一组容错模式，如断路器、限流器、重试、缓存等，用于帮助开发人员构建可靠的、高可用的分布式系统。其中，断路器是Resilience4j中最常用的一种容错模式。

断路器模式是一种常用的容错模式，它可以在应用程序中实现自适应的故障处理。它通过监控外部服务的状态来决定是否打开断路器，当外部服务出现故障或者超时时，断路器会自动切换到开启状态，阻止请求转发到故障的服务上，从而减少了请求的响应时间和系统资源的消耗。当外部服务恢复正常时，断路器会自动切换到关闭状态，允许请求转发到服务上。

Resilience4j中的断路器模式包括以下几个组件：

1. CircuitBreaker（断路器）：用于对服务进行监控和控制，当服务出现故障或者超时时，自动打开断路器，阻止请求的转发，从而保护系统免受故障的影响。
2. CircuitBreakerRegistry（断路器注册中心）：用于管理和配置断路器实例，可以在应用程序中创建多个断路器实例，每个实例可以针对不同的服务进行监控和控制。
3. CircuitBreakerConfig（断路器配置）：用于配置断路器的参数，如故障率阈值、恢复时间、最大重试次数等。
4. CircuitBreakerEvent（断路器事件）：用于记录断路器的状态变化，如打开、关闭、半开等事件。

使用Resilience4j的断路器模式可以帮助开发人员构建可靠的、高可用的分布式系统，提高系统的容错能力和稳定性。



## Oauth2



## Gateway



## Spring Cloud



# 运行截图



# 其他内容

非本次作业内容见其他设计报告。
