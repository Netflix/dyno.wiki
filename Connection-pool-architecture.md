### Here are the key components of the Dyno client architecture.

[[/images/conn_pool.jpg|align=center]]


###Dyno Jedis Client 
This is the top level client that is used by callers to execute operations against a Dynomite cluster backed by Redis. It uses the [Jedis Client](https://github.com/xetorthio/jedis) underneath which encapsulates a single connection to a single Dynomite node (also running Redis on that node). 

Main responsibilities include
* Provide basic implementation for the [Redis commands](http://redis.io/commands) using the Jedis client
* Delegate the Redis command executable to the ConnectionPool component which can use failover, load balancing etc to execute the command.

Here is an example 
```java
public Map<String, String> hgetAll(final String key)  {

	return connPool.executeWithFailover(new BaseKeyOperation<Map<String, String>>(key, OpName.HGETALL) {
	    @Override
	    public Map<String, String> execute(Jedis client, ConnectionContext state)  {
		return client.hgetAll(key);
	    }
	});
}
```

###ConnectionPool
This is the core of the library that brings everything together. It co-ordinates all the other components together to enable execution of **commands** against a backend system like Dynomite. 


***
Main responsibilities include
* Use provided configuration to control behavior of each of the component it co-ordinates.
* Accept input from an external HostSupplier, and init HostConnectionPool(s) for each host. 
* Manage HostConnectionPool(s) as Hosts go in and out of the Dynomite ring.
* Accept requests from the DynoJedisClient component and execute them with configurable retries.
* Use HostSelectionStrategy (RoundRobin or TokenAware) to select HostConnectionPool when executing a request from DynoJedisClient
* Provide metrics / stats about operation execution and operations on the connection pools.
* Provide feedback to the ConnectionPoolHealthTracker for HostConnectionPool(s) with high error rates