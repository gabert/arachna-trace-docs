# Quick start

You need git, JDK 17 or newer and Maven. Everything runs on your own computer;
no server and no Docker.

## 1. Build

```bash
git clone https://github.com/gabert/arachna-trace.git
cd arachna-trace
mvn install -DskipTests
```

This creates two files: the review tool
`arachna-trace-review/target/arachna-review.jar`, which contains everything it
needs and can be copied anywhere, and the agent
`arachna-trace-agents/jvm/core/agent/target/arachna-trace-agent.jar`.

## 2. Record a program

The small demo has two classes. Run it with the agent attached:

```bash
java "-javaagent:arachna-trace-agents/jvm/core/agent/target/arachna-trace-agent.jar=session_dump_location=recordings&matchers_include=com\.github\.gabert\.arachna\.trace\.demo\.plain\..*" -cp arachna-trace-demos/jvm/demo-plain/target/classes com.github.gabert.arachna.trace.demo.plain.Main
```

The folder `recordings/SESSION-<time>/` now has one text file per thread. It
lists every call with its arguments and its result, for example (shortened):

```
TS;1798558442110
MS;com.github.gabert.arachna.trace.demo.plain::Greeter.decorate(java.lang::String) -> java.lang::String [private]
TN;main
RI;1
CL;8
AR;{"name":"World"}
TE;1798558442115
RT;VALUE
RE;"[WORLD]"
```

`MS` is the method, `AR` the arguments and `RE` the result.
[Record a single run](record.md) explains the rest.

## 3. Compare two versions

Change something in the demo. In
`arachna-trace-demos/jvm/demo-plain/src/main/java/com/github/gabert/arachna/trace/demo/plain/Greeter.java`
replace `toUpperCase()` with `toLowerCase()`. Do not commit. Then run:

```bash
java -jar arachna-trace-review/target/arachna-review.jar --packages com.github.gabert.arachna.trace.demo.plain --scenario "mvn -q -f arachna-trace-demos/jvm/demo-plain compile && java -cp arachna-trace-demos/jvm/demo-plain/target/classes com.github.gabert.arachna.trace.demo.plain.Main"
```

The tool runs the last commit and your changed code, and opens a page in the
browser. The page marks `decorate` with a filled dot: the code changed, the
input is the same and the result is different.

Undo the change afterwards with `git checkout arachna-trace-demos`.

## 4. Your own project

Go to your project, on a branch with a change, and name a test that uses the
changed code:

```bash
java -jar path/to/arachna-review.jar --scenario "mvn test -Dtest=RenewalTest"
```

Or click through the application yourself, once in the old and once in the new
version:

```bash
java -jar path/to/arachna-review.jar --app "mvn spring-boot:run"
```

Next: [Compare two versions](review.md) for projects with several modules,
settings and limits, and
[Deployment](deployment.md) to share the pages with others.
