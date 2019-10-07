In this step  we show how add resiliency and  implement high availability using the Circuit Breaker pattern. We do that by implementing the Netflix Hystrix.


Open the `blogreader` project in your favorite IDE (IntelliJ, Visual Studio Code, Eclipse etc.)

### Tolerance and Recovery
![](Resiliency.png)

### Add Hystrix Dependency
Edit the `build.gradle` file and add the following dependencies

```
implementation 'io.pivotal.spring.cloud:spring-cloud-services-starter-circuit-breaker'
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-hystrix'
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-hystrix-dashboard'

```

### Enable Hystrix

1. Edit the `src/main/java/com/cts/reader/blogreader/BlogreaderApplication.java`, and add the annotations as below.

   ```
   import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;
   import org.springframework.cloud.netflix.hystrix.dashboard.EnableHystrixDashboard;
   ```


   ```
   @SpringBootApplication
   @EnableCircuitBreaker
   @EnableHystrixDashboard
   public class BlogreaderApplication {
       ...
   }
   ```

2. Edit the `src/main/java/com/cts/reader/blogreader/service/BlogreaderService.java`, and add hystrix command as follows.

   ```
   @HystrixCommand(fallbackMethod = "defaultGreeting")
   public String getGreeting(String username) {
      ...
   }
   ```
   ```
   @HystrixCommand(fallbackMethod = "getBlogsFromSecondary")
   public Iterable getBlogs() {
      return getBlogsFromEndpoint(configs.getPrimaryEndpoint());
   }

   @HystrixCommand(fallbackMethod = "defaultNotAvailable")
   public Iterable getBlogsFromSecondary() {
      return getBlogsFromEndpoint(configs.getSecondaryEndpoint());
   }

   @HystrixCommand(fallbackMethod = "getBlogSecondaryById")
   public Map getBlogById(String id) {
      return getBlogFromEndpointById(configs.getPrimaryEndpoint(), id);
   }

   @HystrixCommand(fallbackMethod = "defaultNotFound")
   public Map getBlogSecondaryById(String id) {
      return getBlogFromEndpointById(configs.getSecondaryEndpoint(), id);
   }
   ```

3. Add the fallback methods

   ```
   // return a default message
   private Iterable defaultNotAvailable() {
      return IterableUtils.getIterableFromIterator(defaultNotFound().entrySet().iterator());
   }

   // return a default message
   private Map defaultNotFound() {
      return defaultNotFound("No server available to get blog(s)!");
   }

   // return a default message
	private Map defaultNotFound(String msg) {
		Map<String, String> amap = new HashMap<String, String>();
		amap.put("500", msg);
		return amap;
	}

	private String defaultGreeting(String username) {
		return "Hello User!";
	}
   
   ```

After adding resiliency to the Blog Reader service, the service will makes REST calls to the CRUD Service instances based on their availability and retrieves blog entries. If all CRUD service instances are not responding, then the service will default to the fallback methods and return default message.

### Run It

* Start a new terminal window and run the Circuit Breaker enabled blogreader.

    ```
    $ cd ~/<workspace>            # this is the project location
    $ cd blog/blogreader

    $ ./gradlew clean build                # build the service
    or
    $ gradle clean build                # build the service

    $ ./gradlew bootRun -PjvmArgs="-Dserver.port=8888 -Dblog.primary.endpoint=http://localhost:8080 -Dblog.secondary.endpoint=http://localhost:8090"
    or
    $ gradle bootRun -PjvmArgs="-Dserver.port=8888 -Dblog.primary.endpoint=http://localhost:8080 -Dblog.secondary.endpoint=http://localhost:8090"

    ```


### TL;DR

If you wish not to do the changes and you can skip forward to the `resilient-blogreader`.

The `resilient-blogreader` has the above Neflix Hystrix functionality implemented.


* Kill the `blogreader` running on port 8888.
* Start a new terminal window and run resilient blogreader instance.

    ```
    $ cd ~/<workspace>            # this is the project location
    $ cd blog/resilient-blogreader

    $ ./gradlew clean build                # build the service
    or
    $ gradle clean build                # build the service
        
    $ ./gradlew bootRun -PjvmArgs="-Dserver.port=8888 -Dblog.primary.endpoint=http://localhost:8080 -Dblog.secondary.endpoint=http://localhost:8090"
    or
    $ gradle bootRun -PjvmArgs="-Dserver.port=8888 -Dblog.primary.endpoint=http://localhost:8080 -Dblog.secondary.endpoint=http://localhost:8090"

    ```

## Monitor using Hystrix Dashboard (Optional step)

Please download Hystrix dashboard application from below link

`https://github.com/s1p19-cts/blog/blob/master/blogreader/src/main/resources/hystrix-dashboard-0.0.1.BUILD-SNAPSHOT.jar`

Reference: `https://github.com/spring-cloud-samples/hystrix-dashboard`

Deploy Hystrix dashboard with below command

`java -jar hystrix-dashboard-0.0.1.BUILD-SNAPSHOT.jar`

Access Hystrix dashboard application at `localhost:7979`

Monitor application performance by adding Hystrix stream. Please note that you need to complete next step to enable Hystrix stream in blogreader application.

### Next Steps

* [Induce Chaos](https://github.com/s1p19-cts/blog/wiki/Chaos-CRUD).
