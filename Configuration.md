Dyno configuration can be used to tweak it's individual components like 
* Connection Pooling
* Load Balancing
* Error Handling (retries etc)
etc 

Here is a list of the config available in Dyno
###Config table 

| Config  | Description | Default Value | Config Impl Override Example | Property Name | 
| ------------- | ------------- | ------------- | ------------- |------------ |
| Connection Port  | Dynomite Server Side Port  | 8102 | setPort(8080) | dyno.{APP}.connection.port |
| Max Conns Per Host  | Num conns to each dynomite node | 1 | setMaxConnsPerHost(3) | dyno.{APP}.connection.maxConnsPerHost |
| Socket Timeout | Max socket timeout (millis)| 12000 | setSocketTimeout(2) | dyno.{APP}.connection.socketTimeout |
| Connect Timeout | Max connect timeout when creating connection to server| 3000 | setConnectTimeout(2) | dyno.{APP}.connection.connectTimeout |
| Max Failover Count | Max failovers when getting a fallback connection | 3 | setMaxFailoverCount(2) | dyno.{APP}.connection.maxFailoverCount |
| Max Timeout When Exhausted  | Max time in millis to wait for a connection from entire conn pool | 2000 | setMaxTimeoutWhenExhausted(5000) | dyno.{APP}.connection.maxTimeoutWhenExhausted |
| Load Balancing Strategy  | Round Robin or Token Aware lb | TokenAware | setLoadBalancingStrategy(LoadBalancingStrategy.RoundRobin) | dyno.{APP}.lbStrategy |
| Retry Policy Factory |Factory for vending RetryPolicy| RunOnce | setRetryPolicyFactory(new RetryNTimes.RetryFactory(3)) | dyno.{APP}.retryPolicy |
| Host Supplier | Supplier for List<Host> | EurekaBasedSupplier | withHostSupplier(new HostSupplier() {...} ) | n/a |
|Token Map Supplier | Dynomite Topology Supplier | curl "http://localhost:22222/cluster_describe" | withTokenSupplier(new TokenMapSupplier() {...} ) | n/a |
|Error Monitor Factory | Error Monitors for tracking connection errors | 10 consecutive errors cause conn pool recycle | withErrorMonitorFactory(new ErrorMonitorFactory() {...} ) | n/a |

   