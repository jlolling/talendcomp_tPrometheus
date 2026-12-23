# Talend components for Prometheus
Run a Prometheus exporter inside a Talend job and feed it with gauge metrics.

| Component | Purpose |
|-----------|---------|
| tPrometheusExporter | Starts a server (exporter) that provides the Prometheus metrics |
| tPrometheusOutputGauge | Sets gauge metrics in the exporter |

## Compatibility
The components work with Talend Studio and with [Talaxie](https://talaxie.github.io/) ([talaxie.deilink.fr](https://talaxie.deilink.fr)), the open source alternative to Talend Studio.
They need a Studio and job runtime with Java 17 (Talend 8 or Talaxie).
