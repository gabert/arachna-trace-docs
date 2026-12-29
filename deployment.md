# Deployment

The comparison and its page are the same everywhere. The deployments differ in
where the recordings are stored and who can see the result:

| | On your computer | Company | Cloud |
|---|---|---|---|
| For | your own changes | colleagues, reviewers, managers | the same, on Kubernetes |
| Recordings | text files | ClickHouse | ClickHouse |
| You see | the page | the page, and a list of all shared reviews with a search | the same |
| Runs | nothing permanently | one server with its database | collector, Kafka, processor, review server, ClickHouse |
| Needs | Java, git | one machine with Docker | Kubernetes, Kafka, ClickHouse |

```
On your computer   program ──► review tool: processing ──► files ──────────────────────────────────► comparison ──► page

Company            program ──► review tool ──► server: processing ──► ClickHouse ──► server ──► comparison ──► page ──► list

Cloud              program ──► review tool ──► collector ──► Kafka ──► processor ──► ClickHouse ──► review server ──► comparison ──► page ──► list
```

The scenario always runs on the developer's computer, because it needs both
versions of the source code. Everything is recorded first and compared
afterwards. The agent in the program is the same in all three.

## On your computer

Follow the [quick start](quick-start.md). There is nothing else to set up.

## Company

On one machine with Docker:

```bash
git clone https://github.com/gabert/arachna-trace.git
cd arachna-trace
```

Create the file `deploy/company/.env` with one line. Use letters and digits:

```
ARACHNA_PASSWORD=choose-one
```

```bash
docker compose -f deploy/company/compose.yml up -d --build
```

The list of reviews is now at `http://your-server:8080`. The browser asks for
the password; the user name does not matter. Developers must also reach port
8099, which receives the recordings.

**Developers** add one line to `arachna-review.properties` in their project and
set the password once in the environment variable `ARACHNA_PASSWORD`:

```properties
server=http://your-server:8080
```

From then on, recordings are stored on the server. The page opens on the
developer's computer as before. Nobody else sees it until it is shared:

```bash
java -jar arachna-review.jar keep
```

This prints the link for the pull request or the ticket. More about it in
[Share and keep a review](review.md#share-and-keep-a-review).

**Good to know**

- Everyone with the password can read all shared reviews and add new ones.
  Nobody can change or delete a review through the server.
- Shared reviews and their recordings stay. Other recordings are deleted after
  30 days.
- `http://your-server:8080/?q=INS-1234` lists all reviews of a ticket. This
  link can be put into the ticket before a review exists.
- The connections are not encrypted. Use the server inside the company network,
  or put a web server with TLS in front of both ports and set `records_url`,
  see [Server](server/README.md#settings).
- The password is set when the database starts for the first time. Changing it
  in `.env` later does not change it in the database.
- Everything is in the Docker volume `arachna-trace_clickhouse-data`. Include
  it in your backups.
- `docker compose -f deploy/company/compose.yml down` stops the server and
  keeps the data; `down -v` deletes it.

## Cloud

The files are in
[deploy/cloud](https://github.com/gabert/arachna-trace/tree/main/deploy/cloud).
Kafka and ClickHouse are yours to provide, managed or not.

1. Build the images and push them to your registry. Write their names into
   `deploy/cloud/kustomization.yaml`:

   ```bash
   docker build -f release/Dockerfile --target collector -t registry.example.com/arachna-trace-collector:1 .
   docker build -f release/Dockerfile --target processor -t registry.example.com/arachna-trace-processor:1 .
   docker build -f release/Dockerfile --target reviews -t registry.example.com/arachna-trace-reviews:1 .
   ```

2. Create the Kafka topic `arachna-trace-records` with
   `max.message.bytes=67108864`, because a single recorded value can be large.
   Its number of partitions is the highest useful number of processors. A
   retention of one day is enough.

3. Create the tables in ClickHouse with
   [01-schema.sql](https://github.com/gabert/arachna-trace/blob/main/arachna-trace-infra/clickhouse-init/01-schema.sql),
   and a user that may read, insert and update them.

4. Set the addresses in `collector.cfg`, `processor.cfg` and `reviews.cfg`. For
   a Kafka with a login, use the lines that start with `kafka.`; every setting
   of the Kafka client can be given this way.

5. Copy `secrets.env.example` to `secrets.env` and fill it in. Git ignores this
   file.

6. Start it:

   ```bash
   kubectl apply -k deploy/cloud
   ```

7. Put your ingress with TLS in front of the services `reviews` and
   `collector`, each on a host name of its own. Allow request bodies of 200 MB.
   `records_url` in `reviews.cfg` is the outside address of the collector.

Developers use the address of the service `reviews` as `server=`, as described
above.

**Good to know**

- Only ClickHouse and Kafka keep data. The other parts can be restarted, but
  scenarios that are being recorded at that moment have to be run again.
- More processors: `kubectl -n arachna-trace scale deployment processor --replicas=3`.
  All recordings of one program run go to the same processor.

## Large recordings

A complicated scenario can produce gigabytes. Then it matters that

- the review tool writes them to the disk of the developer's computer first,
  so it needs free space for them in the home folder, also when they go to a
  server. It deletes these copies at the end.
- memory is needed for the calls, but not for their values.
- nothing is compared unless every call and value has arrived. Otherwise the
  tool says what is missing.

It is quicker to record fewer packages (`packages=`) than to record everything.
