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


#### src/main/java/proxy/Application.java
```java
package proxy;

import org.springframework.boot.SpringApplication;
import com.github.leosilvadev.proxy.server.EnableBrandenburgProxy;

@EnableBrandenburgProxy
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
	
}
```

#### src/main/resources/application.yml
```yml
server:
  port: 8080

proxy:
  routes:
    path: myroutes.json
```

#### src/main/resources/myroutes.json
```json
{
	"my-prodcts-api": {
		"url": "http://myserver:9000",
		"timeout": 2000,
		"bind": {
			"active": true,
			"path":"/products",
			"append_path":true
		},
		"endpoints": []
	},
	"my-users-api": {
		"url": "http://myserver:9001",
		"timeout": 2000,
		"endpoints": [{
			"timeout": 1000,
			"from": {
				"method":"GET",
				"path":"/users"
			},
			"to": {
				"method":"GET",
				"path":"/users"
			}
		}, {
			"from": {
				"method":"PUT",
				"path":"/users"
			},
			"to": {
				"method":"POST",
				"path":"/users"
			}
		}]
	}
}
```