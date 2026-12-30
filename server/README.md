# Server

Receives recordings, stores them in ClickHouse, gives them back for the
comparison, and shows the shared reviews. How to run it is described in
[Deployment](../deployment.md).

It knows only the [recording format](../spec/README.md), not Java or any other
language that was recorded.

## Parts

| Module in `arachna-trace-infra/` | Role |
|---|---|
| `record-collector-server` | receives batches at `POST /records` and passes them on unchanged |
| `record-processor-server` | decodes them, pairs the start and the end of each call, adds content hashes, stores the result |
| `record-review-server` | gives stored calls to the review tool, stores shared reviews, shows the list and the pages |
| `record-standalone-server` | all three in one process, without Kafka, for the company deployment |
| `clickhouse-init` | the tables |

`record-standalone-server` contains no processing of its own. It connects the
collector to the processor through the interface `RecordForwarder`; in the
cloud the same place is taken by Kafka. Kafka takes up the burst of a large
scenario, and recordings wait there while processors are restarted.

The code that makes complete calls of the records is in
`arachna-trace-shared/processing`. The review tool uses the same code when it
works without a server.

## From a program to the page

1. The agent sends its records to the review tool on the same computer. The
   tool writes them to the disk and passes them on to the collector, unchanged.
   The server's password never reaches the recorded program.
2. When the program has ended, the tool sends one more request with the header
   `X-Arachna-Trace-Run-Ended`. The processor then stores the calls that never
   ended as `UNFINISHED`.
3. The tool asks for the number of stored calls and values until all are there.
4. It loads them from the review server and compares both versions. Only the
   review server and the processor have access to the database.
5. `keep` sends the finished page to the review server and marks its
   recordings, so that they are not deleted after 30 days.

## Addresses of the review server

| Address | Content |
|---|---|
| `GET /`, `GET /?q=<words>` | the list of shared reviews |
| `GET /reviews/<project>/<year>/<name>/` | a page; `change.diff` and `review.json` lie next to it |
| `POST /reviews` | shares a review; used by `keep` |
| `GET /connect` | where recordings go; used by the review tool at its start |
| `GET /runs/<id>/counts`, `/calls`, `/values` | what is stored of one program run |
| `GET /health` | needs no password |

All others need the password, as HTTP Basic authentication with any user name.
Without a configured password, only the same computer can reach the server.

## Settings

All options are explained in the configuration files:
[standalone](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-infra/record-standalone-server/arachna-server.cfg),
[collector](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-infra/record-collector-server/arachna-collector.cfg),
[processor](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-infra/record-processor-server/arachna-processor.cfg),
[review server](https://github.com/gabert/arachna-trace/blob/main/deploy/cloud/reviews.cfg).

The review server tells the tool to send recordings to port 8099 of the host
it was reached at. Set `records_url` if that is not right, for example behind a
web server with TLS.

## Tables

| Table | One row for |
|---|---|
| `calls` | each method call: method, start and end, thread, session, request, kind of result, calling call, where the class was loaded from |
| `payloads` | each recorded value of a call: `AR` arguments, `AX` arguments at the end, `RE` result, `TI` the object itself |
| `reviews` | each shared review with its page |
| `requests_view` | each request: first method, number of calls and exceptions |
| `agent_runs` | each start of a program with the agent: computer, version, environment |
| `sessions` | each session |

`calls` and `payloads` are deleted after 30 days unless `retain` is set.
`reviews` is never deleted.

The full definition is in
[01-schema.sql](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-infra/clickhouse-init/01-schema.sql).
It is applied when the database starts for the first time. After a change of
the tables, delete the volume (`down -v`) or change them by hand.

## Build and test

```bash
mvn -f arachna-trace-shared clean install
mvn -f arachna-trace-infra clean install
```

The tests start Kafka and ClickHouse in Docker. To work on one server from
your IDE, start only these two:

```bash
docker compose -f arachna-trace-infra/docker-compose.yml up -d
```

## If something fails

The recorded program is never stopped or changed. The tool tries to reach a
busy or restarted server for five minutes. The processor tries to store rows
five times and then logs an error. If anything is missing in the end, the tool
reports it and does not compare.
