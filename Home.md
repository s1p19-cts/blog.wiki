Welcome to the `blog` wiki!

We will create a simple blog. The blog has 2 services

1. Blog CRUD Service
    - Fine grain service to create, retrieve, and delete a blog entry    

2. Blog Reader
    - Calls the Blog CRUD Service to retrieve blog entries.

### Architecture
![](Architecture.png)
### Pre-requisites
Please make sure, following pre-requisites are installed on your laptop / workstation.

* JDK 1.8+
* GIT Client [for Windows you can consider Git Bash]
* IntelliJ / Eclipse IDE / Visual Studio Code
* Apache JMeter
* Gradle (optional)
* Rest Service Tester (Postman / Soap UI / Chrome Arch Rest Client)
* CF CLI (optional)
* Docker (optional)
* Httpie (optional | https://httpie.org)

Here are the exercises, to be completed, as a part of this workshop.

## Step 1: Deploy blog application

Let's commence hands-on session by cloning blog -> crud-service (sample backend service) from Github repository. Let's build this application locally and run it as 2 instances (Central & West). Let's execute few HTTP requests to verify if application is working fine.

Please build and deploy blog -> blogreader (sample front-end webservice) locally which should interact with primary backend instance.

Please see [Spring Boot Blog](https://github.com/s1p19-cts/blog/wiki/Spring-Boot-Blog) for step-by-step instructions.


## Step 2: Simulate load

Let's download sample JMeter script which can post http traffic to front-end service. Let's monitor http response for any errors or service degradation.

Please see [JMeter](https://github.com/s1p19-cts/blog/wiki/JMeter) for step-by-step instructions.

### Simulation
![](Simulation.png)
## Step 3: Induce failure

Let's induce simple failure by manually killing front-end service "West" instance. We should observe impact of backend service failure impacting front-end service. The JMeter load test will indicate errors returned by frontend service.

### Failure injection
![](Failure.png)
## Step 4: Build resiliency

Let's build resiliency to frontend service by implementing Hystrix.

Please see [Resilient Blog](https://github.com/s1p19-cts/blog/wiki/Resilient-Blog) for step-by-step instructions.

### Tolerance and Recovery
![](Resiliency.png)
## Step 5: Validate resiliency

Let's repeat steps 2 & 3 and validate if our services are more resilient.    

## Step 6: Induce Chaos

Let us induce more failure conditions like latency, exceptions, etc.

We add Chaos Monkey for SpringBoot to Backend service and induce Chaos through actuator end-point. Let's switch to `chaos-crud-service`.

Please see [Chaos CRUD Service](https://github.com/s1p19-cts/blog/wiki/Chaos-CRUD) for step-by-step instructions.

## Step 7: Validate resiliency

Let's repeat step 5 and validate impact of failures.
