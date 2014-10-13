## Initial Setup
```java
DynoJedisClient client = new DynoJedisClient.Builder()
		.withApplicationName("demo")
		.withDynomiteClusterName("MY DYNOMITE CLUSTER")
		.withHostSupplier(hostSupplier)
		.withCPConfig(new ConnectionPoolConfigurationImpl("MY APP NAME"))
		.withPort(port)
		.build();
```

## Simple SET and GET
```java
int numKeys = 11;

// write
for (int i=0; i<numKeys; i++) {
    client.set("DynoTest" + i, "" + i);
}

// read
for (int i=0; i<numKeys; i++) {
    String result = ;
    System.out.println("Key: " + i + ", Value: " + client.get("DynoTest"+i));
}
```

## Using OperationResult
There is an alternate api for every operation in Dyno. This gives some metadata about the call.
```java
for (int i=0; i<numKeys; i++) {
    OperationResult<String> result = client.d_get("DynoTest"+i);
    System.out.println("Key: " + i + ", Value: " + result.getResult() + " " + result.getNode());
}
```

