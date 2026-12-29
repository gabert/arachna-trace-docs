# Arachna Trace documentation

Arachna Trace shows what a Java code change does when the program runs. It runs
the same scenario on the old and on the new code, records the method calls with
their real values, and writes a page that compares both runs.

The source code is in [arachna-trace](https://github.com/gabert/arachna-trace).

## Use it

| Document | Content |
|---|---|
| [Quick start](quick-start.md) | build it, record a small program, compare two versions |
| [Compare two versions](review.md) | the review tool in your own project: options, marks, limits |
| [Record a single run](record.md) | the agent alone: settings and the files it writes |
| [Deployment](deployment.md) | on your computer, in the company, or in the cloud |

## Work on it

| Part | Content |
|---|---|
| [Agents and plugins](plugins/README.md) | write a plugin for a framework, or an agent for another language |
| [Server](server/README.md) | how recordings are received, stored and given back, and the tables |
| [Example application](example/README.md) | a sample application with the agent attached |
| [Recording format](spec/README.md) | the contract between agents and everything that reads recordings |

The three parts do not depend on each other. An agent and the server share only
the recording format, and the example application is not needed by either.

## Real values are recorded

Recordings contain arguments and return values in plain text, including
personal data and passwords if they pass through a recorded method. Use test
data, and limit the recorded packages.

---

The documentation was drafted with an AI assistant. If it does not match the
code, trust the code and open an issue. Licensed under the
[Apache License 2.0](LICENSE).
