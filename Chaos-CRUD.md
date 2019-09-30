# Chaos CRUD

Let's inject new flavors of chaos like

* Failure
* Latency
* Exceptions


## Inject Chaos Monkey for SpringBoot into CRUD service

Reference: https://codecentric.github.io/chaos-monkey-spring-boot/

Add the following dependency in `build.gradle`
```
compile group: 'de.codecentric', name: 'chaos-monkey-spring-boot', version: '2.1.0'
```

## Build and deploy

```$xslt
./gradlew clean build
java -jar ./build/libs/blog-crud-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=default,chaos-monkey -PjvmArgs="-Dserver.port=8080 -Dconfig.region=central"
```

## Let's inject chaos

Let's check if Chaos Monkey for SpringBoot is enabled

```$xslt
curl localhost:8080/actuator/chaosmonkey/
``` 

You should get a response with Chaos properties. 

Example:
```$xslt
{"chaosMonkeyProperties":{"enabled":false},"assaultProperties":{"level":5,"latencyRangeStart":1000,"latencyRangeEnd":3000,"latencyActive":true,"exceptionsActive":false,"exception":{"type":null,"arguments":null},"killApplicationActive":false,"memoryActive":false,"memoryMillisecondsHoldFilledMemory":90000,"memoryMillisecondsWaitNextIncrease":1000,"memoryFillIncrementFraction":0.15,"memoryFillTargetFraction":0.25,"runtimeAssaultCronExpression":"OFF","watchedCustomServices":null,"frozen":false,"targetSource":{"target":{"level":5,"latencyRangeStart":1000,"latencyRangeEnd":3000,"latencyActive":true,"exceptionsActive":false,"exception":{"type":null,"arguments":null},"killApplicationActive":false,"memoryActive":false,"memoryMillisecondsHoldFilledMemory":90000,"memoryMillisecondsWaitNextIncrease":1000,"memoryFillIncrementFraction":0.15,"memoryFillTargetFraction":0.25,"runtimeAssaultCronExpression":"OFF","watchedCustomServices":null},"static":true,"targetClass":"de.codecentric.spring.boot.chaos.monkey.configuration.AssaultProperties"},"targetClass":"de.codecentric.spring.boot.chaos.monkey.configuration.AssaultProperties","proxiedInterfaces":[],"advisors":[{"order":2147483647,"advice":{},"pointcut":{"classFilter":{},"methodMatcher":{"runtime":false}},"perInstance":true}],"proxyTargetClass":true,"exposeProxy":false,"preFiltered":false},"watcherProperties":{"controller":false,"restController":false,"service":true,"repository":false,"component":false}}MACLTUS66490:blog.wiki
```

Chaos Monkey for SpringBoot provides actuator end-points to update configurations. Lets enable Chaos using the below command

```$xslt
curl -X POST localhost:8080/actuator/chaosmonkey/enable/
```

Let's update Latency chaos properties

```$xslt

```