# Config Dependency

## Gradle

```groovy
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/public"
    }
}

dependencies {
    compile 'com.github.leosilvadev:brandenburg:0.0.4-SNAPSHOT'
}
```

## Maven

```xml
<repository>
   <id>oss.sonatype.org.snapshot</id>
   <name>Oss Sonatype Snapshot</name>
   <url>https://oss.sonatype.org/content/repositories/public</url>
</repository>

<dependency>
  <groupId>com.github.leosilvadev</groupId>
  <artifactId>brandenburg</artifactId>
  <version>0.0.4-SNAPSHOT</version>
</dependency>
```
