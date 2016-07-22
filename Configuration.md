Dyno client's configuration settings can be used to modify its runtime behavior for things such as:

* Connection Pooling
* Load Balancing
* Error Handling (retries etc) 

For configuration changes to take effect you must restart the client.

Below is a list of configuration options available in Dyno. These can be set either programmatically via a ```ConnectionPoolConfigurationImpl``` instance passed to the client when constructing it or via [Archaius](https://github.com/Netflix/archaius/wiki) properties. 

Note that the value of ```{APP}``` below is the value passed to ```DynoJedisBuilder.withApplicationName()```.

###Config table 

| Configuration Option                                 | Default Value                    | Archaius Property Name | 
| :----------------------------------------------------| :------------------------------- | :--------------------- |
| [CompressionStrategy](#CompressionStrategy)          | NONE                             | dyno.{APP}.compressionStrategy |
| [CompressionThreshold](#CompressionThreshold)        | 5120                             | dyno.{APP}.config.compressionThreshold |
| [ConnectionPort](#ConnectionPort)                    | 8102                             | dyno.{APP}.connection.port |
| [ConnectTimeout](#ConnectionTimeout)                 | 3000                             | dyno.{APP}.connection.connectTimeout |
| [ErrorMonitorFactory](#ErrorMonitorFactory)          | SimpleErrorMonitorFactory        | N/A, can only be set programmatically |
| [HostSupplier](#HostSupplier)                        | EurekaHostsSupplier              | N/A, set when constructing client instance |
| [LoadBalancingStrategy](#LoadBalancingStrategy)      | TokenAware                       | dyno.{APP}.lbStrategy |
| [MaxConnsPerHost](#MaxConnsPerHost)                  | 3                                | dyno.{APP}.connection.maxConnsPerHost |
| [MaxFailoverCount](#MaxFailoverCount)                | 3                                | dyno.{APP}.connection.maxFailoverCount |
| [MaxTimeoutWhenExhausted](#MaxTimeoutWhenExhausted)  | 2000                             | dyno.{APP}.connection.maxTimeoutWhenExhausted|
| [RetryPolicyFactory](#RetryPolicyFactory)            | RunOnce                          | dyno.{APP}.retryPolicy |
| [SocketTimeout](#SocketTimeout)                      | 12000                            | dyno.{APP}.connection.socketTimeout |
| [TokenMapSupplier](#TokenMapSupplier)                | localhost:22222/cluster_describe | N/A, can only be set programmatically |

####CompressionStrategy
Specifies what type of strategy to use when determining if data should be compressed prior to sending to Dynomite. This is expressed in **bytes** and by default is off.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl()
    .setCompressionStrategy(CompressionStrategy.THRESHOLD)
    .setCompressionThreshold(1000) // specified in bytes
```
Use this with care since, once compression is turned on you cannot simply switch it off (unless all of your data has TTL'd out or has been removed). To turn compression off change the threshold the a value higher than your max payload size to effectively disable it and once your compressed data TTLs out or has been removed you can then switch it off.

####CompressionThreshold
Specifies the threshold in **bytes** upon which a payload will be compressed. See example above.

####ConnectionPort
Port that dyno client communicates with Dynomite server nodes.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().setPort(8080)
```

####ConnectTimeout
Specifies the number of **milliseconds** allowable to establish a connection to a Dynomite server node.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().setConnectTimeout(5000)
```

####ErrorMonitorFactory
Tracks connection errors. A simple implementation is used by default, which is threshold based. After 10 connection errors the host connection pool is recycled. You can plug in a more sophisticated implementation by injecting it into the configuration prior to startup.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().withErrorMonitorFactory(new ErrorMonitorFactory() {
    @Override
    public ErrorMonitor createErrorMonitor(<your error monitor implementation>);
});
```

####HostSupplier
Supplier that provides a collection of [Host](https://github.com/Netflix/dyno/blob/master/dyno-core/src/main/java/com/netflix/dyno/connectionpool/Host.java) objects so that Dyno client can resolve Dynomite server node locations. See [EurekaHostSupplier](https://github.com/Netflix/dyno/blob/master/dyno-contrib/src/main/java/com/netflix/dyno/contrib/EurekaHostsSupplier.java) and [Netflix / eureka](https://github.com/Netflix/eureka/wiki) for more information as well as [DynoDemo](https://github.com/Netflix/dyno/blob/master/dyno-demo/src/main/java/com/netflix/dyno/demo/redis/DynoJedisDemo.java) for example code.


####LoadBalancingStrategy
Specifies the load balancing strategy for the client. By default the client is Token Aware with rack affinity. Valid values are ```TokenAware``` or ```RoundRobin```.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().setLoadBalancingStrategy(LoadBalancingStrategy.RoundRobin)
```

####MaxConnsPerHost
The number of connections to each Dynomite server node that are maintained. Note that there is no setting for the minimum number of connections, only a max which the client will keep alive and persistent at all times. 

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().setMaxConnsPerHost(25)
```

####MaxFailoverCount
Specifies the number of failover attempts when getting a fallback connection.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().setMaxFailoverCount(2)
```

####MaxTimeoutWhenExhausted
Max time to wait for a connection from a host connection pool. This is specified in **milliseconds**.

####RetryPolicyFactory
Factory for vending a [RetryPolicyFactory](). Dyno client comes with two implementations:

* RunOnce - no retries
* RetryNTimes - retry N times, where N is specified during construction of the instance. Another attribute of the this policy is whether to allow cross-zone (rack) fallback. 

To set a retry for two retries (up to 3 total attempts) with cross-zone failover enabled:
```
dyno.{APP}.retryPolicy=RetryNTimes:2:true
```


####SocketTimeout
Expressed in **milliseconds**, this specifies the amount of time to wait after which an exception will be thrown.

```
ConnectionPoolConfigurationImpl config = new ConnectionPoolConfigurationImpl().setSocketTimeout(2000)
```

####TokenMapSupplier
Supplies the Dynomite server topology to Dyno client. 
