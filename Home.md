Dyno is the Netflix home grown java client for [Dynomite](https://github.com/Netflix/dynomite). 

[[/images/dynomite-lg.png]]

Dynomite adds sharding and replication on top of Redis and Memcached as underlying datastores and the dynomite server implements the underlying datastore protocol and presents that as it’s public interface. Hence, one can just use popular java clients like Jedis, Redisson and SpyMemcached to directly speak to Dynomite. 

At Netflix, we see the benefit in encapsulating client side complexity and best practices in one place instead of having every application repeat the same engineering effort, e.g., topology aware routing, effective failover, load shedding with exponential backoff, etc.

We have leant a bunch from authoring and operating Astyanax (Cassandra client at Netflix) over the years and Dyno implements patterns inspired by Astyanax on top of popular clients like Jedis, Redisson and SpyMemcached.

