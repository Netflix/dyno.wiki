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
					.build();
```

### Default Config
See here for all the [default configuration for the connection pool](https://github.com/Netflix/dyno/blob/master/dyno-core/src/main/java/com/netflix/dyno/connectionpool/impl/ConnectionPoolConfigurationImpl.java)

### Overriding the default config
The DynoJedisClient Builder will construct a default ConnectionPoolConfigurationImpl object. If you want to override any of the configuration params, then it is easiest to just provide your own ConnectionPoolConfigurationImpl object to the builder. See example below

``` java
	DynoJedisClient	client = new DynoJedisClient.Builder()
                	                            .withApplicationName(APP)
                                                    .withDynomiteClusterName(CLUSTER)
			                            .withCPConfig(new ConnectionPoolConfigurationImpl(CLUSTER)
					                          .setPort(port)
					                          .setMaxTimeoutWhenExhausted(1000)
					                          .setMaxConnsPerHost(5)
                                                              .setLoadBalancingStrategy(LoadBalancingStrategy.TokenAware))
					.build());

```
