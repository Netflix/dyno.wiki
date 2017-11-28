# Hashtags

## Motivation

The limitation of the Dyno pipelines is that they do not allow to perform pipelines across different keys (i.e. a pipeline can be extended across operations of the same key). This may affect projects that want to gain higher performance by using [Redis pipelines](https://redis.io/topics/pipelining).

To get around this limitation we want to add the support of [Hash Tags](https://github.com/Netflix/dynomite/blob/dev/notes/recommendation.md#hash-tags) such that we can do a pipeline operation in the value defined in the hashtag. This will bypass the limitation of Dyno that pipelines can be done in the same key as pipelines will be created on the hashtag, and therefore significantly improve the performance.

* To ensure the proper support of hashtags we have to make sure they are enabled on the server side. The first component is for Dyno to get information of the hashtag delimiter from [Dynomite-manager](https://github.com/Netflix/dynomite-manager). Dynomite-manager will write in Dynomite's YML the supported hashtag. See the `HttpEndpointBasedTokenMapSupplier`.
* Currently, in a normal operation when a hashtag is defined at the Dynomite layer, we will try to extra the key from the hashtag. For example, if the key is `foo-{bar}`, we will use the `bar` as the value on which to perform the murmur hash function and determine the node to send the data.
* The guarantees are that a hashtag can only be two characters, i.e. `{}` or `[]`. Dynomite-manager provides these guarantees. From that we perform `StringUtils.substringBetween(key,Character.toString(hashtag.charAt(0)), Character.toString(hashtag.charAt(1)));` to extract hash value to use to get the token (test cases added).
* In a pipeline operation we have added the proper checks such that when there is a hashtag we make sure that check that each pipeline uses the same hashed value (not the same key).
