Dyno configuration can be used to tweak it's individual components like 
* Connection Pooling
* Load Balancing
* Error Handling (retries etc)
etc 

Here is a list of the config available in Dyno
###Config table 

| Config  | Description | Default Value | Config Impl Override Example | Property Name | 
| :------------- | :---------------------------------------- | :------------- | :------------- |:------------ |
| ConnectionPort  | Dynomite_Server_Side_Port  | 8102 | setPort(8080) | dyno.{APP}.connection.port |
| MaxConnsPerHost  | Num conns to each dynomite node | 1 | setMaxConnsPerHost(3) | dyno.{APP}.connection.maxConnsPerHost |
| SocketTimeout | Max socket timeout (millis)| 12000 | setSocketTimeout(2) | dyno.{APP}.connection.socketTimeout |
| ConnectTimeout | Max connect timeout when creating connection to server| 3000 | setConnectTimeout(2) | dyno.{APP}.connection.connectTimeout |
| MaxFailoverCount | Max failovers when getting a fallback connection | 3 | setMaxFailoverCount(2) | dyno.{APP}.connection.maxFailoverCount |
| MaxTimeoutWhenExhausted  | Max time in millis to wait for a connection from entire conn pool | 2000 | setMaxTimeoutWhenExhausted(5000) | dyno.{APP}.connection.maxTimeoutWhenExhausted |
| LoadBalancingStrategy  | Round Robin or Token Aware lb | TokenAware | setLoadBalancingStrategy(..) | dyno.{APP}.lbStrategy |
| RetryPolicyFactory |Factory for vending RetryPolicy| RunOnce | setRetryPolicyFactory(..) | dyno.{APP}.retryPolicy |
| HostSupplier | Supplier for List<Host> | EurekaBasedSupplier | withHostSupplier(..) | n/a |
|TokenMapSupplier | Dynomite Topology Supplier | localhost:22222/cluster_describe | withTokenSupplier(..) | n/a |
|ErrorMonitorFactory | Error Monitors for tracking connection errors | 10 consecutive errors cause conn pool recycle | withErrorMonitorFactory(..) | n/a |

   