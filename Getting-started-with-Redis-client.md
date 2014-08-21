Dyno integrates with [Jedis client](https://github.com/xetorthio/jedis) underneath when talking to a dynomite-redis setup. 

### Dyno client setup

Here is how you can init the dyno client - [DynoJedisClient](https://github.com/Netflix/dyno/blob/master/dyno-jedis/src/main/java/com/netflix/dyno/jedis/DynoJedisClient.java)

1. First pull the dyno client into your build
```
dependencies {
        compile "com.netflix.dyno:dyno-jedis:{LATEST VERSION}"
}
```

2. Build and init the client
```java
			DynoJedisClient jClient = new DynoJedisClient.Builder()
					.withApplicationName(YOUR APP NAME)
					.withDynomiteClusterName(YOUR DYNOMITE CLUSTER NAME)
                                        .withDiscoveryClient(discoveryClient) 
					.build();
```

### Default Config
See here for all the [default configuration for the connection pool](https://github.com/Netflix/dyno/blob/master/dyno-core/src/main/java/com/netflix/dyno/connectionpool/impl/ConnectionPoolConfigurationImpl.java)

### Overriding the default config
There are 2 ways to do this. One using the java object within code. The other is via fast properties.

**_Note that in both mechanisms, if you don't override anything, then the default is used. Defaults are listed below._
**

#### Using the connection pool builder pattern (java object)
The DynoJedisClient Builder will construct a default ConnectionPoolConfigurationImpl object. If you want to override any of the configuration params, then it is easiest to just provide your own connection pool object to the builder. The connection pool object uses a builder pattern that helps you explore all the overrides available. 
See example below

``` java
	DynoJedisClient client = new DynoJedisClient.Builder()
									.withApplicationName(APP)
									.withDynomiteClusterName(CLUSTER)
									.withCPConfig(new ArchaiusConnectionPoolConfiguration(APP)
												  .setPort(port)
												  .setMaxTimeoutWhenExhausted(1000)
												  .setMaxConnsPerHost(5)
									.build());

```

#### Using Fast Properties
| Property  | Name  | Default Value |
| :------------ |:---------------| -----:|
| Connection Port      | dyno.{APP}.connection.port | 8102 |
| Num Connections to each dynomite node     | dyno.{APP}.connection.maxConnsPerHost | 1 |
| Connection Timeout (ms)    | dyno.{APP}.connection.connectTimeout | 2000 |
| Socket Timeout (ms)    | dyno.{APP}.connection.socketTimeout | 12000 |
| Prefer Local Zone    | dyno.{APP}.connection.localDcAffinity | true |
| Load Balancing Strategy  (TokenAware, RoundRobin)  | dyno.{APP}.lbStrategy| TokenAware |
| Retry Policy  (RunOnce, RetryNTimes:{n})  | dyno.{APP}.retryPolicy| RunOnce |
