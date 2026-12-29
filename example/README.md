# Example application

Two sample programs show the agent in use. They are not needed for anything
else.

| Program | Shows |
|---|---|
| `demo-plain` | the smallest case: two classes, no framework. Used in the [quick start](../quick-start.md) |
| `demo-spring-boot` | a small library application with Spring Boot, Hibernate and HTTP sessions |

Both are in
[arachna-trace-demos/jvm](https://github.com/gabert/arachna-trace/tree/main/arachna-trace-demos/jvm).

## Run it

```bash
mvn install -DskipTests
cd arachna-trace-demos/jvm/demo-spring-boot
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-javaagent:../../../arachna-trace-agents/jvm/core/agent/target/arachna-trace-agent.jar=config=./arachna-agent.cfg"
```

Set `session_dump_location` in `arachna-agent.cfg` to a folder on your computer
first. Then call `http://localhost:8080/api/books`, or send
`POST http://localhost:8080/api/library/demo-scenario`.

## Copy it into your own application

The example contains everything a Spring Boot application needs:

1. the two plugins as dependencies in `pom.xml`
2. the `SessionIdFilter` bean in `LibraryApplication.java`
3. `arachna-agent.cfg` with the recorded packages and the two plugin settings
4. the `-javaagent` option at the start

The plugins are explained in [Agents and plugins](../plugins/README.md).
