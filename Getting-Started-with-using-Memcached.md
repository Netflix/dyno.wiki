Dyno uses the [spy memcached client](https://code.google.com/p/spymemcached/) underneath when talking to a dynomite-memcached setup. 

### Dyno client setup

Here is how you can init the dyno client

1. First get the dyno client
```
dependencies {
        compile "com.netflix.dyno:dyno-memcache:{LATEST VERSION}"
}
```

2. Build and init the client
```java
DynoMCacheClient dynoClient = DynoMCacheClient.Builder.withName({YOUR APP NAME})
			                      .withDynomiteClusterName({DYNOMITE CLUSTER NAME})
			                      .build())
```

### Dyno Memcached reads
```java
String value = client.<String>get("foo");
```

### Dyno Memcached writes
``` java
// Set with indefinite expiration
client.<String>set("foo", "bar");

// Set with expiration in 1 hr
client.<String>set("foo", "bar", 3600);
```

### Dyno Memcached deletes
``` java
// Set with indefinite expiration
client.<String>set("foo", "bar");

// Set with expiration in 1 hr
client.delete("foo");
```

