# Record a single run

The agent can be used alone, for example to look for the place where a value
becomes wrong. It is attached when the program starts and needs no change in
your code.

The [quick start](quick-start.md) builds it as
`arachna-trace-agents/jvm/core/agent/target/arachna-trace-agent.jar`.

## Settings

Create `arachna-agent.cfg`:

```properties
session_dump_location=/tmp/recordings
matchers_include=com\.example\.myapp\..*
```

`matchers_include` is a regular expression for the full class names to record.
Several can be separated with commas. All options are explained in
[arachna-agent.cfg](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-agents/jvm/arachna-agent.cfg).

## Attach the agent

```bash
java -javaagent:path/to/arachna-trace-agent.jar="config=path/to/arachna-agent.cfg" -jar your-app.jar
```

Spring Boot with Maven:

```bash
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-javaagent:path/to/arachna-trace-agent.jar=config=./arachna-agent.cfg"
```

Settings can also be given directly. They win over the file:

```bash
java -javaagent:agent.jar="config=arachna-agent.cfg&serialize_values=false" -jar app.jar
```

## The files

Each run creates `SESSION-<yyyyMMdd-HHmmss>/` with one `.dft` file per thread.
The files are written while the program runs. Each line is a tag and a value:

| Tag | Meaning |
|---|---|
| `MS` | method |
| `AR` | arguments |
| `RT`, `RE` | kind of result (`VOID`, `VALUE`, `EXCEPTION`) and the result or exception |
| `AX` | arguments at the end of the call; shows changes made to a parameter |
| `RI` | request; the same number for all calls of one request |
| `SI` | session, if a [session plugin](plugins/README.md) is used |
| `TS`, `TE` | start and end time in milliseconds |
| `CL` | line number of the caller |
| `TI` | the object the method was called on |
| `TN` | thread |
| `SQ` | order of the calls |

`AX` is off by default. To switch it on:

```properties
emit_tags=SI,TN,RI,TS,CL,TI,AR,AX,RT,RE,TE,SQ
```

[TAGS.md](spec/TAGS.md) describes all tags in full.

## Hibernate and HTTP sessions

Without a plugin, Hibernate objects appear as `<proxy>` and the session is
empty. See [Agents and plugins](plugins/README.md#use-a-plugin).
