# Config Dependency

## Gradle

```groovy
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/public"
    }
}

dependencies {
    compile 'com.github.leosilvadev:brandenburg:0.0.12-SNAPSHOT'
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
  <version>0.0.12-SNAPSHOT</version>
</dependency>
```

#### src/main/java/proxy/Application.java
Using `@EnableBrandenburgProxy` will scan your packages already (there is a `@ComponentScan` insinde that).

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

#### src/main/java/proxy/AuthorizerMiddleware.java
Using `@Middleware` will register your Middleware as a Spring Bean.
In this example this Middleware will intercept all requests.

```java
package proxy;

import com.github.leosilvadev.proxy.middlewares.Middleware;
import com.github.leosilvadev.proxy.middlewares.MiddlewareMapping;

import io.vertx.ext.web.RoutingContext;

@Middleware
public class AuthorizerMiddleware extends AbstractMiddleware {

	@Override
	public void handleRequest(RoutingContext context) {
		context.next();
	}

}

```

#### src/main/java/proxy/UsersAuthorizerMiddleware.java
Using `@Middleware` will register your Middleware as a Spring Bean.
In this example this Middleware will intercept all requests that points to `/users/*`.

```java
package proxy;

import com.github.leosilvadev.proxy.middlewares.Middleware;
import com.github.leosilvadev.proxy.middlewares.MiddlewareMapping;

import io.vertx.ext.web.RoutingContext;

@Middleware("/users/*")
public class UsersAuthorizerMiddleware extends AbstractMiddleware {

	@Override
	public void handleRequest(RoutingContext context) {
		context.next();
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