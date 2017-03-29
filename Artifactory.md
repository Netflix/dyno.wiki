There are two repositories that we use depending on the type of release, Stable or Release Candidate (RC)

## stable releases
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