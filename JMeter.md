## Installation

Please download and install JMeter from below link

    https://jmeter.apache.org/

### MAC OS

`brew install jmeter`

### Windows OS

Download Apache JMeter Binary from below link

https://jmeter.apache.org/download_jmeter.cgi

### Simulation
![](Simulation.png)

## Import JMeter blog-test

Download sample JMeter script for Blog application from below link.

https://github.com/s1p19-cts/blog/tree/master/blogreader/src/main/resources

Please follow below steps to run sample load test.

1. Open JMeter
2. Menu: File -> Open -> Select BlogTest.jmx and click open
3. Menu: Run -> Start to commence sample load test



## Induce failure

Let's induce simple failure by manually killing front-end service "Central" instance. 

We should observe impact of backend service failure impacting front-end service. 

The JMeter load test will indicate errors returned by `blogreader` service.


### Next Steps

* [Add Resiliency To Blogreader](https://github.com/s1p19-cts/blog/wiki/Resilient-Blog).
