

The following are the exercises, that we will follow thru, as a part of this workshop.

# Step 1: Deploy blog application

Let's commence hands-on session by cloning blog -> crud-service (sample backend service) from Github repository. Let's build this application locally and run it as 2 instances (Central & West). Let's execute few HTTP requests to verify if application is working fine.

Please build and deploy blog -> blogreader (sample front-end webservice) locally which should interact with primary backend instance.

# Step 2: Simulate load

Let's download sample JMeter script which can post http traffic to front-end service. Let's monitor http response for any errors or service degradation.

# Step 3: Induce failure

Let's induce simple failure by manually killing front-end service "West" instance. We should observe impact of backend service failure impacting front-end service. The JMeter load test will indicate errors returned by frontend service.

# Step 4: Build resiliency

Let's build resiliency to frontend service by implementing Hystrix.

# Step 5: Validate resiliency

Let's repeat steps 2 & 3 and validate if our services are more resilient.    

# Step 6: Induce Chaos

Lets induce more failure conditions like Latency, exceptions, etc. Let's add Chaos Monkey for SpringBoot to Backend service and induce Chaos through actuator end-point.

# Step 7: Validate resiliency

Let's repeat step 5 and validate impact of failures. 
