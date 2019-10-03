In client situations, each region will have its own data store, and changes will be replicated from one store to another
at near real-time.

## 1. Blog CRUD Service
This service exposes end point to create, retrieve, and delete a blog entry.
This is a Spring Boot application, that uses JPA, and H2.

### Profiles

* The 'default' profile settings are used when running the application locally, standalone.
* The application uses settings from 'cloud' profile, when running on Cloud Foundry.
* The 'test' profile is used for testing only.

### Architecture
![](Architecture.png)

### Running Locally

#### Build the project

```
   $ cd ~/<workspace>            # this is the project location
   $ git clone https://github.com/s1p19-cts/blog.git
   $ cd blog/crud-service
   $ ./gradlew clean build
      or
   $ gradle clean build
```

#### Run it

1. Run a service instance in `central` region.

    Start a new terminal window

    ```
    $ cd ~/<workspace>/blog/crud-service
    $ ./gradlew bootRun -PjvmArgs="-Dserver.port=8080 -Dconfig.region=central"
      or
    $ gradle bootRun -PjvmArgs="-Dserver.port=8080 -Dconfig.region=central"
    ```

2. Run second instance in `west` region

    Start another terminal window and run 2nd instance.

    ```
    $ cd ~/<workspace>/blog/crud-service
    $ ./gradlew bootRun -PjvmArgs="-Dserver.port=8090 -Dconfig.region=west "     
      or
    $ gradle bootRun -PjvmArgs="-Dserver.port=8090 -Dconfig.region=west "     
    ```

#### Test the `central` instance

We will use [httpie](www.http.org) for testing. Please download and install on your machine.

* Make call to the `central` instance
    ```
    ○ → http ":8080/"
    HTTP/1.1 200
    Content-Length: 73
    Content-Type: text/plain;charset=UTF-8
    Date: Mon, 16 Sep 2019 17:43:38 GMT

    <h3> blog service - 'blog-crud-service' is running  region - central</h3>
    ```

0. Get all blogs from `central` instance

    ```
    ○ → http ":8080/blogs"
    HTTP/1.1 200
    Content-Type: application/json;charset=UTF-8
    Date: Mon, 16 Sep 2019 18:22:17 GMT
    Transfer-Encoding: chunked

    [
    {
        "content": "Lorem ......",
        "id": 1,
        "title": "lorem"
    },
    ..............]
    ```

### Test the `west` instance

* Make call to the `west` instance
    ```
    ○ → curl localhost:8090/
    <h3> blog service - 'blog-crud-service' is running  region - west</h3>
    ```

* Get all blogs from `west` instance

    ```
    ○ → curl localhost:8090/blogs
    [{"id":1,"title":"lorem","content":"Lorem ...."},
    ..............]
    ```

## 2. Check out the H2 database

For the blog,

* We use H2 database for persisting the blog entries.
* We have 2 instances running in 2 regions - the `central` and `west`.
* The H2 instance is file based and is created in `(<project>/../h2)` folder (with first run).
* All services instances, running locally, will share the same db instance.
* The CRUD Service contains sql scripts for schema and test data, which will be auto-created (with first run).
* To access H2, in the browser, open `H2 Console` by going to "http://localhost:8080/h2"
   - Please change the JDBC Url as ...
![](H2-Console.png)

## 3. Blog Reader

The Blog Reader service makes REST calls to the CRUD Service and to retrieve blog entries.


### Run It

* Start a new terminal window and run 2nd instance.

    ```
    $ cd ~/<workspace>            # this is the project location
    $ cd blog/blogreader

    $ ./gradlew clean build                # build the service
      or
    $ gradle clean build                # build the service

    $ ./gradlew bootRun -PjvmArgs="-Dserver.port=8888 \
        -Dblog.primary.endpoint=http://localhost:8080 \
        -Dblog.secondary.endpoint=http://localhost:8090 "

   or

    $ gradle bootRun -PjvmArgs="-Dserver.port=8888 -Dblog.primary.endpoint=http://localhost:8080 -Dblog.secondary.endpoint=http://localhost:8090 "


    ```

#### Test the `blogreader` instance

We will use [httpie](www.http.org) for testing. Please download and install on your machine.

* Make call to the blogreader instance

   ```
   ○ → http ":8888/"
   HTTP/1.1 200
   Content-Length: 73
   Content-Type: text/plain;charset=UTF-8
   Date: Mon, 16 Sep 2019 17:53:38 GMT

   <h3> blog service - 'blog-crud-service' is running  region - central</h3>
   ```

0. Get all blogs from blogreader instance

   ```
   ○ → http ":8888/blogs"
   HTTP/1.1 200
   Content-Type: application/json;charset=UTF-8
   Date: Mon, 16 Sep 2019 18:32:17 GMT
   Transfer-Encoding: chunked

   [
   {
      "content": "Lorem ......",
      "id": 1,
      "title": "lorem"
   },
   ..............]
   ```

### Next steps

* [Regression testing with JMeter](https://github.com/s1p19-cts/blog/wiki/JMeter).
