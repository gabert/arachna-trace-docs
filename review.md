# Compare two versions

Shows what a code change does when the program runs. The tool runs one scenario on the old and on the new code, records both with the Arachna Trace agent, and writes a page that compares them call by call. It is meant to be read next to the code diff before a change is approved.

It needs git, a JDK 17 or newer, and whatever your project needs to run. Without a server, everything stays on your computer. The [quick start](quick-start.md) explains how to build it.

## Use

Run it inside your project, with the command that normally starts your application.

### The cockpit

Started without a command, the tool shows a screen in the terminal from which you manage everything:

```bash
java -jar arachna-review.jar
```

| Key | What it does |
|---|---|
| `s` | starts the application, or stops it. The command is asked for once and remembered. |
| `l` | starts logging, or ends it. Each time gives one run, with a name if you want. Nothing is recorded in between. |
| `c` | sets a checkpoint: it gives a name to this moment in the running program, for example when you reach the next screen. |
| `n` | names the selected request or run |
| `v` | compares two runs: press it on the first and then on the second one. The page opens in the browser. |
| `Enter` | shows the requests of a run, or opens a comparison again |
| `d` | deletes a run or a comparison, after a question |
| `q` | stops the application and leaves |

The usual way: start the application, log your case, change the code, restart the application, log the same case again, compare the two runs. The application can keep running between several runs. The screen says when Java files were changed after it was started.

While logging is on, only the newest request, the named ones and the checkpoints are listed. All requests are shown when you open the saved run.

The following commands do the same without the screen.

### Before and after a change

Record the application before you change the code:

```bash
java -jar arachna-review.jar before --app "mvn spring-boot:run"
```

Change the code, by yourself or with an agent. This can take days, and you can commit or switch branches meanwhile. Then, in the same folder:

```bash
java -jar arachna-review.jar after
```

It starts the application with the same command, records it again and opens the page. `after` can be repeated when the code changes again; it always compares with the last `before`. It stops if the Java code has not changed. The command has to build the changed code, as it does when you start the application yourself.

### Record only your case

Each time the application was started for you, nothing is recorded at first:

1. Wait until the application is ready and go to the screen where your case begins.
2. Press Enter in the terminal. The recording starts.
3. Click through your case.
4. Press Enter again. The recording ends and the tool stops the application.

Repeat the same steps after the change; the recording does not have to start at exactly the same click. Both times, the application should start with the same data. A request that is still running when you end the recording is recorded to its end, for up to 10 seconds. The tool has to start the application itself; it cannot record one that is already running.

### When the change is already there

The tool can also run both versions one after the other. It takes the old code from git into a separate folder. With a test as the scenario, everything runs by itself:

```bash
java -jar arachna-review.jar --scenario "mvn test -Dtest=RenewalTest"
```

Clicking through the application yourself, first in the old and then in the new version:

```bash
java -jar arachna-review.jar --app "mvn spring-boot:run"
```

The old code is taken from the point where your branch left the main branch, or from the last commit when you work on the main branch. `--base <commit>` selects another one. `--help` lists all options.

### Projects with several modules

Run the command in the top folder and let it build the needed modules, for Maven with `-am`:

```bash
java -jar arachna-review.jar --scenario "mvn test -pl policy-service -am -Dtest=RenewalTest -Dsurefire.failIfNoSpecifiedTests=false"
java -jar arachna-review.jar --app "mvn package -DskipTests -pl policy-app -am && java -jar policy-app/target/policy-app.jar"
```

Without `-am`, Maven takes the other modules from the local repository. Both runs would then use the same copy and a difference would be missed. The tool stops when a changed module was used without being built. It also refuses `mvn install`, because that would leave the old version in the local repository. A script that calls `mvn install` is not recognised.

## Where the evidence is kept

Each review has its own folder in `<home>/.arachna-trace/review/`, outside of your project and of git:

| File | Content |
|---|---|
| `review.html` | the comparison; one file that can be opened or sent on its own |
| `change.diff` | the code change, including uncommitted and new Java files |
| `review.json` | commits, branch, scenario, date and who ran it |
| `recordings/` | the recorded calls of each run; with a server they are stored there instead |
| `before.log`, `now.log` | output of the program |

Each run of the cockpit, of `before` and of `after` is kept in `<home>/.arachna-trace/runs/`, with its recording and a copy of the code as it was.

`java -jar arachna-review.jar list` shows earlier reviews. Nothing is deleted automatically.

Recordings and pages contain the real argument values in plain text. Use test data only.

## Share and keep a review

The page exists only on your computer until you share it. For that, set the [server](deployment.md#company) once in `arachna-review.properties`:

```properties
server=http://your-server:8080
```

Recordings are then stored on the server, too. After the change was committed:

```bash
java -jar arachna-review.jar keep
```

This sends the last review of the project and prints its link. Put it into the pull request or the ticket; it still works years later. The server delivers exactly the same page.

- The reviewed code must be committed. You can run the review first and commit afterwards; the tool finds the commit with exactly the same code. If the code changed in between, it refuses, and the review has to be run again.
- The ticket is taken from the branch name, for example `INS-1234` from `feature/INS-1234-renewal`. `--ticket` sets another one. `--pull-request 17` or its full address is noted too.
- `--review <name>` shares an earlier review.
- A shared review contains the recorded values. Share only reviews that were made with test data.
- Recordings of a shared review stay on the server; the others are deleted after 30 days. If a review was made without the server, only its page can be shared.

Without a server, `--evidence ../review-evidence` (or `evidence=` in the properties) keeps the review in a folder, for example a git repository of its own:

```
policy-service/2026/INS-1234-renewal-discount/
  review.html       the page; needs no server, no internet and not this tool
  change.diff       the code change
  recordings.zip    all recorded values, also those the page shortens
  review.json       ticket, pull request, commits, scenario, date
```

`--without-recordings` leaves out `recordings.zip`, which can be large.

## Settings

Options can be kept in `arachna-review.properties` in the project. Lines that start with `agent.` are passed to the agent:

```properties
scenario=mvn test -Dtest=RenewalTest
packages=com.acme.renewal,com.acme.rating
copy=config/local.properties
agent.jpa_proxy_resolver=hibernate
```

`copy` names files the scenario needs but git does not have. Resolvers must be on the application's classpath; see [Agents and plugins](plugins/README.md). All agent options are explained in [arachna-agent.cfg](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-agents/jvm/arachna-agent.cfg).

## Requests

A request is one entry into the program: a click in the application or a call from a test. The page lists the requests of both runs, before and after the change, in the order in which they were made. Each has a number and the date and time when it started.

Select one request in each list and press **Compare**. The runs can have different numbers of requests, for example because one was recorded later. When you select a request of the old run, the one that belongs to it is selected as well; you can select any other one instead. Requests are matched by the calls that ran inside and by their arguments, not by the method they started with. The order is kept.

**Name** gives a request a name of your own. Without one, only its number and time are shown. Names and comparisons are saved in `review.html` at once, so everyone you share the review with sees them. This works while the tool runs. Afterwards the page can only be read. With `--no-open`, or when a test scenario runs without a terminal, the tool ends at once.

If the two selected requests start with different methods, and one of them contains the start of the other, they are compared from there. Otherwise only the calls they have in common are compared.

Checkpoints are shown as dividers between the calls, at the moment you set them. The switch **Checkpoints** shows or hides them; the calls stay the same.

## Same input, same data

Results are compared only when both versions received the same input:

- **Orange**: same input, different result.
- **other input**: the values are shown, but not judged.

"Input" means the recorded parameters. The tool does not look into the database. Start both runs with the same data; the command can reset it:

```bash
java -jar arachna-review.jar --app "reset-test-data.cmd && mvn spring-boot:run"
```

## Values next to the code

Each line of code shows the calls made there with their recorded results, for example `isIsbn13: false`. "Did not run" is shown for methods of the same class, where the source leaves no doubt about which method is meant. A call to another class without a value either did not run or is not recorded, for example because it belongs to a library.

## How the page reaches its conclusions

Calls of both runs are paired by method and arguments. For each pair three facts are compared: did the code change, was the input the same, was the result the same. A result is the return value, an exception, or a change made to a parameter.

| Mark | Meaning |
|---|---|
| filled dot | The code changed, the input is the same and the result is different. The difference starts here. |
| hollow dot | The code changed, and the input or a called method differs too. Its own share is unknown. |
| hollow dot, "Cause not recorded" | Same code, same input, different result. |
| green line with + | This call runs only after the change: the method is new, or it is now called here. |
| red line with − | This call ran only before the change. |

Without `--once`, the old code runs twice. Values that differ between those two runs, such as timestamps, are left out and named at the bottom of the page. When you click by hand there is only one old run; then only times within the run and random UUIDs are left out.

### Renamed and moved methods

A method that is gone is compared with a new one when the name was kept or the parameter types and most of the code are the same. The page shows "was loyalty" or "was in RenewalService". It says "probably" when the code was changed as well. Methods without a counterpart are shown as new or removed. New names of parameters and of renamed or moved methods do not count as a code change.

If changed code calls another method whose result differs too, the caller gets a hollow dot: its own share is unknown.

### Modules

In a project with several modules, the top of the page says how many changes each module contains. The call tree names the module where a call enters another one. The module is taken from the place the running application loaded the class from; when that does not tell it, from the folder of the source file. Each module has its own color as long as there are no more than 36; the colors stay the same between reviews until modules are added or removed.

## Limits

- The page describes this scenario only. A page without differences does not show that a change is safe.
- The database, static fields, constructors, getters, setters and changes a method makes to its own object are not recorded.
- The left side shows only calls. Code that changed without a recorded call is listed on the right, under **Changes outside this flow**.
- The old code runs in a separate folder. A scenario that needs files outside of git must name them with `copy`.
