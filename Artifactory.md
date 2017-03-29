There are two repositories that we use depending on the type of [release](https://github.com/Netflix/dyno/releases), Stable or Release Candidate (RC). The logic is if the name of release contains `rc.x` then this is considered an RC release. For example, [1.5.8-rc.2](https://github.com/Netflix/dyno/releases/tag/1.5.8-rc.2).

The following is the description of how the `build.gradle` should look in terms of the repositories to find the published artifacts.

## Stable releases
````
    repositories {
        jcenter()
    }
````

## RC releases
````
    repositories {
      jcenter()
      maven { url 'https://dl.bintray.com/netflixoss/oss-candidate/' }
    }
````