# Linko

This is a toy URL shortener project, to be used as the starter repo for the Logging and Telemetry course on [Boot.dev](https://www.boot.dev/).

It's intentionally small, a little messy, and realistic enough to practice adding logs, metrics, and traces in Go.

Running the application:
>docker compose up
(brings up node-exporter, grafana, jaeger and prometheus)

> OTEL_EXPORTER_OTLP_TRACES_INSECURE=true go run .
(starts linko, with necessary flags for OpenTelemetry to function)
(other startup options:

LINKO_LOG_FILE=linko.access.log go run . // sets the output log file

go build \
  -ldflags "-X boot.dev/linko/internal/build.GitSHA=$(git rev-parse HEAD) -X boot.dev/linko/internal/build.BuildTime=$(date -u '+%Y-%m-%dT%H:%M:%SZ')" \
  -o linko // build the app with -ldflags injected at link time 

go build \
  -ldflags "-X boot.dev/linko/internal/build.GitSHA=$(git rev-parse HEAD) -X boot.dev/linko/internal/build.BuildTime=$(date -u '+%Y-%m-%dT%H:%M:%SZ')" \
  -o linko &&
LINKO_LOG_FILE=linko.access.log ENV=development ./linko //build with -ldflags and set ENV

go run . 2>out.log // redirect stderr to a file

)

Some Prometheus queries: (
node_memory_MemAvailable_bytes
node_filesystem_avail_bytes
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
go_gc_duration_seconds_sum{job="linko"}
)
