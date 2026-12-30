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
| `l` | starts logging, or ends it. Each time gives one session, with a name if you want. Nothing is recorded in between. |
| `c` | sets a checkpoint: it gives a name to this moment in the running program, for example when you reach the next screen. |
| `n` | names the selected request or session |
| `v` | opens the page with all sessions in the browser. Select two of them there and press Compare. |
| `Enter` | shows the requests of a session, or opens a comparison again |
| `d` | deletes a session or a comparison, after a question |
| `q` | stops the application and leaves |

The usual way: start the application, log your case, change the code, restart the application, log the same case again, compare the two sessions. The application can keep running between several sessions. The screen says when Java files were changed after it was started.

While logging is on, only the newest request, the named ones and the checkpoints are listed. All requests are shown when you open the saved session.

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

The old code is taken from the point where your branch left the main branch, or from the last commit when you work on the main branch. `--base <commit>` selects another one. A module whose own repository does not know that commit is compared from where its branch began. `--help` lists all options.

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
| `recordings/` | the recorded calls of each session; with a server they are stored there instead |
| `before.log`, `now.log` | output of the program |

Each session of the cockpit, of `before` and of `after` is kept in `<home>/.arachna-trace/runs/`, with its recording and a copy of the code as it was.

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

## Sessions and requests

The top of the page lists the saved sessions. Select two of them and press **Compare**. The page shows what the program did in each of them; the older session comes first. To select another one, clear one of the two first. **Add name** gives a session a name of your own.

A session is one recording of your case; it is not the HTTP session of the application. It consists of requests. A request starts when a thread enters the recorded code and ends when it leaves it again, so one click in the application can cause several. Calls that were handed over to another thread belong to the same request.

The code only explains the differences. Modules can have git repositories of their own inside the project folder. A session then notes the branch and commit of each repository, and the comparison lists which modules ran in which version. The list of sessions has one column for each repository. A module that comes as a finished JAR is not listed.

The list box **Request** contains the requests of both sessions as matched pairs, in the order in which they were made, with your checkpoints between them. Select one to see its calls.

The sessions can have different numbers of requests, for example because one was recorded later. Requests are matched by the calls that ran inside and by their arguments, not by the method they started with. The order is kept. "Request 29 → 26" was the 29th of the old session and is the 26th of the new one. A request that was made in one session only is listed, but not compared.

**Add name** next to the list box gives a request a name of your own; without one, only its numbers are shown. Names are saved in the session and in `review.html` at once, so everyone you share the review with sees them.

Other sessions can be selected on a page opened from the cockpit, while the cockpit runs. A saved page shows its own two sessions and can only be read. With `--no-open`, or when a test scenario runs without a terminal, the tool ends at once.

If two matched requests start with different methods, and one of them contains the start of the other, they are compared from there. Otherwise only the calls they have in common are compared.

Checkpoints are shown as dividers between the calls, at the moment you set them. The switch **Checkpoints** shows or hides them; the calls stay the same.

## Same arguments, same data

Results are compared only when a method was called with the same arguments in both versions:

- **Orange**: same arguments, different result.
- **argument …**: the arguments were different, for example `argument premium 472.50 → 525.00`. The result is shown, but not judged.

The tool does not look into the database. Start both sessions with the same data; the command can reset it:

```bash
java -jar arachna-review.jar --app "reset-test-data.cmd && mvn spring-boot:run"
```

## Values next to the code

The column next to the code shows the calls made in each line with their recorded results, for example `isIsbn13(…) returned false`. An object is shown with its class and its identity, for example `loadClaim(…) returned Claim #770`; the same number is the same object. Each session numbers its own objects, so a call of both sessions shows two numbers, `Claim #770 → #640`. That is not a difference. "Did not run" is shown for methods of the same class, where the source leaves no doubt about which method is meant. A call to another class without a value either did not run or is not recorded, for example because it belongs to a library.

## How the page reaches its conclusions

Calls of both sessions are paired by method and arguments. For each pair three facts are compared: did the code change, were the arguments the same, was the result the same. A result is the return value, an exception, a change made to a parameter, or a change made to another object.

| Mark | Meaning |
|---|---|
| filled dot | The code changed, the arguments are the same and the result is different. The difference starts here. |
| hollow dot | The code changed, and the arguments or a called method differ too. Its own share is unknown. |
| hollow dot, "Cause not recorded" | Same code, same arguments, different result. |
| green row with + | This call ran only in the second session. |
| red row with − | This call ran only in the first session. |

Each column next to a call has one meaning:

| Column | Meaning |
|---|---|
| Code | The source of the method differs: changed, new, removed, renamed, moved, other parameters or names changed. Select the call to see it on the right side. Empty: the code is the same. |
| Return value | What the call returned, or the exception it threw. A difference is shown as `old → new`. |
| Changed objects | Arguments and other objects that the method changed. A difference is shown as `old → new`, a name in grey was changed in the same way in both sessions. |

Arguments that were already different when the method was called are not in the list. Select the call to see them on the right side under **Arguments**.

The left side compares what ran; the right side compares the source of the selected method. They do not depend on each other. A call can be gone although its method is the same, because it is called from another place now or not at all.

Without `--once`, the old code runs twice. Values that differ between those two runs, such as timestamps, are left out and named at the bottom of the page. When you click by hand there is only one old session; then only times within the session and random UUIDs are left out.

### Changed objects

A method can load an object, change it and return nothing. The tool follows each object by its recorded identity: `loadClaim` returned the claim without a payout, the next call received it with one, so the method in between changed it. The page shows this under **Changed objects**, for example `Claim CLM-1004 › payout 4696.80 → 5031.20`. It counts as a different result of that method.

- The object has to be seen twice in the same request: before the change and after it, each time as a parameter or a returned value of a recorded call. Otherwise the change stays invisible.
- The change belongs to the innermost recorded method that was running all the time between the two moments. That can be the caller of the method that made it.
- When several threads work on the same object at once, the order of their changes is not certain.

### Renamed and moved methods

A method that is gone is compared with a new one when the name was kept or the parameter types and most of the code are the same. The page shows "was loyalty" or "was in RenewalService". It says "probably" when the code was changed as well. Methods without a counterpart are shown as new or removed. New names of parameters and of renamed or moved methods do not count as a code change.

If changed code calls another method whose result differs too, the caller gets a hollow dot: its own share is unknown.

### Modules

In a project with several modules, the top of the page says how many changes each module contains. The first column of the calls names the module, once for all calls of the same module that follow each other. The module is taken from the place the running application loaded the class from; when that does not tell it, from the folder of the source file. Each module has its own color as long as there are no more than 36; the colors stay the same between reviews until modules are added or removed.

## Code diff

The page has two reviews, selected at its top. **Execution diff** compares two sessions, as described above. **Code diff** compares two commits and needs no recorded session. Select a branch or a commit under "From" and "To", for each repository of the project, and press **Compare**. At first the current branch is compared with the point where it left the main branch. The lists contain all branches and the last 200 commits. Changes that are not committed are not compared.

The differences are listed by repository, module and class. Select a class to see its changes, and a change to see its code. A Java file is split into its methods, constructors and fields. The rest of it, such as imports and the header of the class, is one more entry of the class. Tests are listed the same way and marked "test". Any other file, for example a template or a README, is one entry.

The column "Code" says new, removed, changed, renamed or moved. "Names changed" means that only names of parameters or of called methods are different, "only comments or formatting" that the program is the same.

A saved page shows the code diff of the two versions it was made for. Other commits can be selected only while the review tool is running.

## Limits

- The page describes this scenario only. A page without differences does not show that a change is safe.
- The database, static fields, constructors, getters (also those of records), setters and changes a method makes to its own object are not recorded.
- The code diff leaves out blank lines and the order of methods in a class. Of a binary file only the name is shown, and of a very long difference the first 2,000 lines. On a page made from the working folder (`--scenario` or `--app`), a new file that is not Java is listed only after `git add`.
- The old code runs in a separate folder. A scenario that needs files outside of git must name them with `copy`.
