# `rattle-otlp`

CNCF **OpenTelemetry Protocol (`OTLP/Protobuf` v1)** binary wire encoder and decoder (`application/x-protobuf`) for `/v1/traces`, `/v1/metrics`, and `/v1/logs` written in 100% pure Rattle.

## Features

- **`/v1/traces` (`ExportTraceServiceRequest`)**: Direct binary Protobuf serialization and deserialization of `rattle-trace` `Span` batches (`ResourceSpans` -> `ScopeSpans` -> `Span`, 16-byte `trace_id`, 8-byte `span_id`, `fixed64` nanosecond timestamps, `Event`s, `Status`, and typed `KeyValue` attributes).
- **`/v1/metrics` (`ExportMetricsServiceRequest`)**: Supports `Gauge`, monotonic/delta `Sum`, and explicit-bucket `Histogram` (`HistogramDataPoint`) metrics.
- **`/v1/logs` (`ExportLogsServiceRequest`)**: Structured `LogRecord` batches with severity numbers (`TRACE`..`FATAL`), correlated `trace_id` / `span_id`, and `AnyValue` payloads.

## License

Apache-2.0
