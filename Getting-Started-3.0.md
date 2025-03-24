## Getting Binaries

Binaries and dependency information for Maven, Ivy, Gradle and others can be found at [http://search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Ccom.netflix.zuul).

**Latest version:** [ ![Download](https://img.shields.io/maven-central/v/com.netflix.zuul/zuul-core) ](https://central.sonatype.com/artifact/com.netflix.zuul/zuul-core)

Example for Maven:

```xml
<dependency>
    <groupId>com.netflix.zuul</groupId>
    <artifactId>zuul-core</artifactId>
    <version>3.0.0</version>
</dependency>
```
and for Gradle:

```
compile "com.netflix.zuul:zuul-core:3.0.0"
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


