Dyno configuration can be used to tweak it's individual components like 
* Connection Pooling
* Load Balancing
* Error Handling (retries etc)
etc 

Here is a list of the config available in Dyno
| Config  | Description | Property Name  | Default Value |
| :------------ |:---------------|:---------------| -----:|
| Connection Port      | |dyno.{APP}.connection.port | 8102 |
| Num Connections to each dynomite node    | | dyno.{APP}.connection.maxConnsPerHost | 1 |
| Connection Timeout (ms)   | | dyno.{APP}.connection.connectTimeout | 2000 |
| Socket Timeout (ms)    || dyno.{APP}.connection.socketTimeout | 12000 |
| Prefer Local Zone    || dyno.{APP}.connection.localDcAffinity | true |
| Load Balancing Strategy  (TokenAware, RoundRobin)  || dyno.{APP}.lbStrategy| TokenAware |
| Retry Policy  (RunOnce, RetryNTimes:{n})  || dyno.{APP}.retryPolicy| RunOnce |