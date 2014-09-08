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

### No DiscoveryClient? Add in your own host supplier

Note that Dyno needs a host supplier so that it knows how to connect to your dynomite cluster. 
This tells is where the dynomite hosts are, so that it can bootstrap it's connection pool. At Netflix, we use the [**Eureka based HostSupplier**](https://github.com/Netflix/dyno/blob/master/dyno-contrib/src/main/java/com/netflix/dyno/contrib/EurekaHostsSupplier.java) The EurekaHostsSupplier needs the **DiscoveryClient** to be inited. 

If you don't use any of this, no problem! Just add in your own host supplier. 
Here is a simple example on how to do that. 
**Note the dc being supplied to the hosts. That is imp for dyno so that it can do dc aware load balancing for you**

```java
		
final HostSupplier customHostSupplier = new HostSupplier() {

final List<Host> hosts = new ArrayList<Host>();
				
   @Override
   public Collection<Host> getHosts() {
				
             
	hosts.add(new Host("ec2-54-89-67-154.compute-1.amazonaws.com", 8102, Status.Up).setDC("us-east-1c"));
	hosts.add(new Host("ec2-54-221-69-251.compute-1.amazonaws.com", 8102, Status.Up).setDC("us-east-1c"));
	hosts.add(new Host("ec2-54-91-236-164.compute-1.amazonaws.com", 8102, Status.Up).setDC("us-east-1c"));
	hosts.add(new Host("ec2-54-89-200-97.compute-1.amazonaws.com", 8102, Status.Up).setDC("us-east-1c"));
             
	return hosts;
   }
};
			
DynoJedisClient dynoClient = new DynoJedisClient.Builder()
                                 .withApplicationName("MY APP")
            .withDynomiteClusterName("MY CLUSTER")
            .withHostSupplier(customHostSupplier)
            .build();
             
            dynoClient.set("foo", "puneetTest");
            System.out.println("Value: " + dynoClient.get("foo"));
            
            dynoClient.stopClient();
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