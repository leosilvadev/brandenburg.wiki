# Config Dependency

## Gradle

```groovy
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/public"
    }
}

dependencies {
    compile 'com.github.leosilvadev:brandenburg:0.1.0-SNAPSHOT'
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
  <version>0.1.0-SNAPSHOT</version>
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
In this example this Middleware will intercept all requests.
You should anotate your class to be registered as spring bean, like `@Component`.

```java
package proxy;

import org.springframework.stereotype.Component;
import com.github.leosilvadev.proxy.middlewares.AbstractMiddleware;
import io.vertx.ext.web.RoutingContext;

@Component
public class AuthorizerMiddleware extends AbstractMiddleware {

	@Override
	public void handleRequest(RoutingContext context) {
		context.next();
	}

}

```

#### src/main/java/proxy/UsersAuthorizerMiddleware.java
In this example this Middleware will intercept all requests that points to `/users/*`.
You should anotate your class to be registered as spring bean, like `@Component`.

```java
package proxy;

import org.springframework.stereotype.Component;
import com.github.leosilvadev.proxy.middlewares.AbstractMiddleware;
import io.vertx.ext.web.RoutingContext;

@Component
public class UsersAuthorizerMiddleware extends AbstractMiddleware {

	@Override
	public void handleRequest(RoutingContext context) {
		context.next();
	}

	@Override
	public String path() {
		return "/users/*";
	}


}
```

#### src/main/java/proxy/UsersCORSMiddleware.java
In this example this CORS Middleware will intercept all requests that points to `/users/*`.
You should anotate your class to be registered as spring bean, like `@Component`.

For CORS middleware you can configure it using the methos:
- path
- allowedOriginPattern
- allowCredentials
- allowedHeaders
- allowedMethods
- exposedHeaders

Check out with details how all properties works at [Vert.x docs](http://vertx.io/docs/apidocs/io/vertx/ext/web/handler/CorsHandler.html)

```java
package proxy;

import org.springframework.stereotype.Component;
import com.github.leosilvadev.proxy.middlewares.CORSMiddleware;
import io.vertx.ext.web.RoutingContext;

@Component
public class UsersCORSMiddleware extends CORSMiddleware {

	@Override
	public String path() {
		return "/users/*";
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

#### Api-based Binding configuration

**api.url (required):** Base url used to be forwarded to

**api.timeout (optional, default none):** Timeout for the forwarded request, this will be applied to all requests to this api/server

**api.bind.path (required):** Path used for client to access this api/server

**api.bind.active (optional, default true):** Status of api binding

**api.bind.append_path (optional, default true):** All requests to eg. **/images** will be forwarded to **http://myserver:9000/images**


#### Endpoint-based Binding configuration

**api.url (required):** Base url used to be forwarded to

**api.timeout (optional, default none):** Timeout for the forwarded request, this will be applied to all requests to this api/server

**api.endpoints.timeout (optional, default none):** Timeout for the forwarded request, this will override the timeout from api-level for this endpoint

**api.endpoints.from (required):** Configurations of proxy endpoint (where the client will request)

**api.endpoints.to (required):** Configurations of target endpoint (where the proxy will forward to)

**api.endpoints.from.method/api.endpoints.to.method (required):** Method of endpoint

**api.endpoints.from.path/api.endpoints.to.path (required):** Path of endpoint, will append to api/server url


#### src/main/resources/myroutes.json
```json
{
	"my-static-files": {
		"url": "http://mystaticserver:9000",
		"bind": {
			"active": true,
			"path":"/images",
			"append_path":false
		},
		"endpoints": []
	},
	"my-products-api": {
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