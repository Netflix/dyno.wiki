[[/images/conn_pool.jpg]]

Key components

#Dyno Jedis Client 
This is the top level client that is used by callers to execute operations against a Dynomite cluster backed by Redis. It uses the [https://github.com/xetorthio/jedis](Jedis Client) underneath which encapsulates a single connection to a single Dynomite node (also running Redis on that node). 
The Dyno Jedis Client just provides the implementation for the basic Redis command using the Jedis client and delegates all the heavy lifting of connection pooling / failover etc to the ConnectionPool component.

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

#ConnectionPool
