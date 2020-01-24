## Getting Binaries

Binaries and dependency information for Maven, Ivy, Gradle and others can be found at [http://search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Ccom.netflix.zuul).

**Latest version:** [ ![Download](https://api.bintray.com/packages/netflixoss/maven/zuul/images/download.svg) ](https://bintray.com/netflixoss/maven/zuul/_latestVersion)

Example for Maven:

```xml
<dependency>
    <groupId>com.netflix.zuul</groupId>
    <artifactId>zuul-core</artifactId>
    <version>2.1.5</version>
</dependency>
```
and for Gradle:

```
compile "com.netflix.zuul:zuul-core:2.1.5"
```

## Building

To checkout the source and build:

```
$ git clone git@github.com:Netflix/zuul.git
$ cd zuul/
$ ./gradlew build
```

To do a clean build:

```
$ ./gradlew clean build
```

## Running

You can run the [sample app](https://github.com/Netflix/zuul/tree/master/zuul-sample) with this command:

```
$ ./gradlew run
```


