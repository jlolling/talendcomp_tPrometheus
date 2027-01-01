# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Talend components that run a Prometheus exporter inside a job and feed it gauge metrics.

## Build

```bash
mvn clean install                      # test, assemble component(s), copy them to ${custom_component_folder}
mvn test -Dtest=SomeTest#someMethod   # single test class or method
```

Java 17 (`release` in the compiler plugin; needs Talend 8 or Talaxie); `cimt-talendcomp-maven-plugin` 5.2.1: the components are assembled in the phase `install`, `mvn package` only builds the jar. `custom_component_folder` is defined in `~/.m2/settings.xml`.

## Structure

- `src/main/java` (`de.jlo.talendcomp.prometheus`): the runtime library. Generated job code calls these classes by fully qualified name.
- `src/main/components/<Name>/`: `<Name>_java.xml` (descriptor), `*.javajet` (code-generation templates), `<Name>_messages.properties` (labels, `LONG_NAME` required) and the icon. A parameter change usually touches all three plus the library.
- Components: tPrometheusExporter, tPrometheusOutputGauge. Each has its own plugin `<execution>` in `pom.xml`.
  Only tPrometheusExporter bundles the jars; the others set `noJars` and need a jar-bundling component in the same job.
- tPrometheusExporterResponse exists in `src/main/components` without a plugin execution, so it is copied unprocessed (no IMPORTS/version update).
- Generated at `install`, do not hand-edit: the `<IMPORTS>` block and HEADER `VERSION`/`RELEASE_DATE` in `_java.xml`, and jars in the component folders. Bump the version in `pom.xml`.
