# Agents and plugins

There are two ways to extend recording:

- a **plugin** adds knowledge about a framework to the existing Java agent
- an **agent** records programs in another language

Neither needs a change in the server or in the review tool.

## Use a plugin

Plugins are small JARs. They belong on the classpath of *your application*,
not into the agent, because they need the classes of your framework. The
build in the [quick start](../quick-start.md) installs them into your local
Maven repository.

| Plugin | Setting | Purpose |
|---|---|---|
| `SessionResolverConfig` | `session_resolver=config` and `session_id=<text>` | a fixed session name, for batch jobs and command line tools |
| `SessionResolverSpring` | `session_resolver=spring-session` | the HTTP session, for Spring Boot and other Jakarta Servlet applications |
| `JpaProxyResolverHibernate` | `jpa_proxy_resolver=hibernate` | the data of Hibernate objects instead of `<proxy>` |

```xml
<dependency>
    <groupId>com.github.gabert</groupId>
    <artifactId>JpaProxyResolverHibernate</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

`SessionResolverSpring` also needs its filter. In Spring Boot, register it as a
bean:

```java
@Bean
public SessionIdFilter sessionIdFilter() {
    return new SessionIdFilter();
}
```

At the first recorded call, the agent writes `activated '<name>'` to the error
output, or a warning when the plugin was not found.

## Write a plugin

A plugin implements one of two interfaces. Both must be thread-safe, and they
are called often, so they should be fast.

| Interface | Method | Called |
|---|---|---|
| `SessionIdResolver` | `String resolve()` | at every recorded call; `null` means no session |
| `JpaProxyResolver` | `Object resolve(Object proxy)` | for every proxy object; `null` means it cannot be resolved |

1. Create a Maven module with one dependency, `SessionResolverApi` or
   `JpaProxyResolverApi`, both `com.github.gabert`, `0.0.1-SNAPSHOT`.
2. Implement the interface:

   ```java
   package com.example;

   import com.github.gabert.arachna.trace.spi.session.SessionIdResolver;
   import org.slf4j.MDC;

   public final class MdcSessionIdResolver implements SessionIdResolver {
       @Override
       public String name() {
           return "mdc";
       }

       @Override
       public String resolve() {
           return MDC.get("customerCase");
       }
   }
   ```

3. Register it in a file
   `src/main/resources/META-INF/services/com.github.gabert.arachna.trace.spi.session.SessionIdResolver`
   that contains the class name, here `com.example.MdcSessionIdResolver`.
4. Put the JAR on the classpath of the application and set
   `session_resolver=mdc`, the text returned by `name()`.

A session plugin can read its own settings from the agent configuration in
`init(Map<String, String> config)`.

The three modules in
[arachna-trace-jvm-extensions](https://github.com/gabert/arachna-trace/tree/main/arachna-trace-jvm-extensions)
are complete examples with one to three classes each.

## Write an agent for another language

The [recording format](../spec/README.md) is the whole contract. An agent that
follows it works with the existing server.

1. Read [SPEC.md](../spec/SPEC.md) for the overview.
2. Follow [PORTING-GUIDE.md](../spec/PORTING-GUIDE.md). It lists what to build,
   in which order, and what can wait.
3. Send the first recordings to the [server](../deployment.md#company)
   and check with SQL that calls, arguments and results are there.

The Java agent in
[arachna-trace-agents/jvm](https://github.com/gabert/arachna-trace/tree/main/arachna-trace-agents/jvm)
is the reference implementation.
