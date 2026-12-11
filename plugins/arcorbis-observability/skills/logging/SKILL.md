---
name: logging
description: 'The logging rules of the arcorbis services (owner decisions, 2026-12-10). Use before writing, changing, reviewing or testing a log line, a logger setup, a log level, an error report, a request log, or anything that a log collector such as Grafana Alloy, Loki or an OpenTelemetry Collector reads: in Go (log/slog), Python and Django (logging), shell or JavaScript actions.'
---
# logging

Every service, daemon and job of the organization writes its logs in one format: JSON lines that follow the OpenTelemetry log data model and semantic conventions (https://opentelemetry.io/docs/specs/otel/logs/data-model/, https://opentelemetry.io/docs/specs/semconv/). Grafana, Datadog, Elastic and other vendors ingest this model without a custom parser. A rule that does not fit is a question to the owner, never a silent exception.

## 1. Lines

- One JSON object per line, UTF-8, with no pretty printing and no other text on the line.
- A service in a container writes to standard output. A command-line daemon, such as a scaler, may write to standard error and keep standard output for its results.
- A log line is never split, and a multi-line value, such as a stack trace, stays inside one JSON string.

## 2. Fields

| Field | Type | Rule |
| --- | --- | --- |
| `timestamp` | string | RFC 3339 in UTC with nanoseconds: `2026-12-10T08:14:03.123456789Z` |
| `severity_text` | string | `DEBUG`, `INFO`, `WARN`, `ERROR` or `FATAL` |
| `severity_number` | integer | OpenTelemetry number: `DEBUG` 5, `INFO` 9, `WARN` 13, `ERROR` 17, `FATAL` 21 |
| `body` | string | A short sentence that states what happened, with no variable data inside it |
| `event_name` | string | A stable dotted name of the event, such as `runner.exited` or `backup.uploaded`. Dashboards and alerts select on it |
| `trace_id`, `span_id` | string | Lowercase hex, from the W3C `traceparent` of the request when one exists; absent otherwise |
| `resource` | object | Who wrote the line (section 3) |
| `attributes` | object | The variable data of the event, under semantic-convention names (section 4) |

- Variable data never goes into `body`: `{"body": "runner exited", "attributes": {"runner.name": "…", "process.exit.code": 0}}`, not `"runner x exited with 0"`.
- A field without a value is left out, not written as `null` or `""`.

## 3. Resource

| Key | Rule |
| --- | --- |
| `service.name` | The repository name, such as `action-runner-scaler` or `budget` |
| `service.version` | The released version, such as `v1.1.0`, or the commit for a development build |
| `service.instance.id` | An opaque identifier of the running instance, random at start. Never a host name |
| `deployment.environment.name` | `production`, `development` or `ci` |

The standard variables `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` override these values when set.

## 4. Attributes

- Use the semantic-convention name when one exists. The names are dotted, lower case, with `_` between words:
  - HTTP: `http.request.method`, `http.route`, `http.response.status_code`, `url.path` (never the query string);
  - errors: `error.type`, `exception.type`, `exception.message`, `exception.stacktrace`;
  - processes: `process.exit.code`;
  - durations: `<thing>.duration` in seconds, as a number.
- A name that is specific to the service starts with the service's own prefix, such as `runner.class` or `budget.import.id`.
- Identifiers are the public opaque ids of the API, never a database primary key.

## 5. Levels

- `DEBUG`: detail for a developer, off in production by default.
- `INFO`: a normal event that someone may count or follow, such as a start, a stop or a finished job.
- `WARN`: something wrong that the service recovered from by itself, such as a retry or a fallback.
- `ERROR`: an operation failed and needs attention, such as a repair step failing or a request answering 5xx. An alert can fire on it.
- `FATAL`: the process stops right after the line.
- A 4xx answer is the client's error. It is `INFO`, never `ERROR`.

## 6. Never in a log

- Secrets: tokens, passwords, keys, JIT configurations, cookies, `Authorization` and `Cookie` headers, signed URLs.
- Host names, IP addresses, ports of private services, and file paths under a home directory.
- Personal data: names, e-mail addresses, and identities from an identity provider.
- Financial data: amounts, balances, payees, account numbers, and the content of imported files.
- Request and response bodies, and query strings.

A value that might be one of these is left out. A test checks that the redaction holds (section 8).

## 7. Setup

- **Go:** `log/slog` with `slog.NewJSONHandler` and a `ReplaceAttr` that renames `time` to `timestamp` (UTC, nanoseconds), `level` to `severity_text` (adding `severity_number`), and `msg` to `body`. A handler wrapper adds `resource`, and moves other attributes under `attributes`. Libraries that log on their own, such as a vendored SDK, go through the same handler.
- **Python and Django:** a `logging.Formatter` subclass kept in the repository that writes the same fields. It is installed through `LOGGING` with one root handler on standard output. Django's request log uses `http.*` attributes, and a request id or trace id joins the lines of one request.
- **Actions and scripts:** vanilla JavaScript prints each line with `JSON.stringify`, never by hand-built strings. A workflow writes no log lines in shell.
- **Export:** a collector (Grafana Alloy or the OpenTelemetry Collector) reads the lines from the container or file and sends them on. Direct OTLP export from the code (`OTEL_EXPORTER_OTLP_ENDPOINT`) is allowed later, as an addition to the lines, never instead of them.

## 8. Tests

- A test captures the log of one operation and checks `timestamp`, `severity_text`, `severity_number`, `body`, `event_name` and the expected `attributes`.
- A test passes a secret, a host name and a personal value into an operation, and checks that none of them appears in the captured lines.
- The tests are tried by mutation like every other test of the repository.

## Example

```json
{"timestamp":"2026-12-10T08:14:03.123456789Z","severity_text":"ERROR","severity_number":17,"body":"class paused after repeated early exits","event_name":"runner.class.paused","resource":{"service.name":"action-runner-scaler","service.version":"v1.1.0","service.instance.id":"6f1c2a9e","deployment.environment.name":"ci"},"attributes":{"runner.class":"small","runner.early_exits":3,"runner.pause.duration":60}}
```

## Review list

For each change that writes or touches a log, check:
- one JSON line per event (1);
- the fields, with variable data kept out of `body` (2);
- the resource, with no host name (3);
- semantic-convention names (4);
- the level (5);
- nothing from the never list (6);
- the setup for the language (7);
- the log tests and their mutations (8).
