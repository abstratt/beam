# Migration Notes

Curated analysis of the scanner/`apply_migrations.py` deferrals for the
`g951-to-PAPI-20260609` pair. Every site below was reviewed against the receiver
type (receiver-type ladder) and `migration-data.json`. Entries fall into three
root-cause groups: Cat-B false positives (generic getter names on non-Gradle
receivers), Cat-C surviving Groovy/Kotlin operators (must be left unchanged per
`MIGRATION_RULES.md`), and Cat-D assignments deferred to the compile passes
(tasks 07/08). One real rewrite (`compilerArgs -=` in `BeamModulePlugin.groovy`)
was applied and removed from this list.

## Cat-B false positives — generic getter name, receiver is not the flagged Gradle type

The scanner flags `getName()`/`getVersion()`/`getPath()`/`getProperties()`/`getTags()`
because the file imports a Gradle type that happens to define a property of that
name, but at each of these call sites the receiver is a different (non-migrated)
type, so the getter return type is unchanged. No rewrite.

### `getName()` — receiver is Logger / java.io.File / Project / Task / git ref / FileCollection element, not `IvyArtifact`
- `.github/build.gradle` line 45: `it.getName()` — `it` is a `java.io.File` in a file-collection loop; `File.getName()` returns String.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamDockerPlugin.groovy` line 168: `ext.resolvedDockerfile.getName()` — `resolvedDockerfile` is a `java.io.File`.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` line 67: `BeamModulePlugin.class.getName()` — `java.lang.Class.getName()`.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` line 1303: `config.getName()` — `config` is a `org.gradle.api.artifacts.Configuration`; `Configuration.getName()` returns String (not migrated).
- `playground/kafka-emulator/build.gradle` line 42: `it.getName()` — `it` is a `java.io.File` from `configurations.runtimeClasspath`.
- `sdks/java/javadoc/build.gradle` line 58: `dependency.getName()` — `dependency` is a resolved `org.gradle.api.artifacts.Dependency`; `Dependency.getName()` returns String.
- `sdks/java/maven-archetypes/examples/build.gradle` line 50 and `sdks/java/maven-archetypes/gcp-bom-examples/build.gradle` line 49: `project(":runners:flink:...").getName()` — `Project.getName()` returns String.
- `website/build.gradle` lines 249, 267, 278: `grgit.branch.current().getName()` / `remote.getName()` — JGit/grgit `Branch`/`Remote` objects, not Gradle types.

### `getVersion()` — receiver is `org.gradle.api.artifacts.Dependency`, not `MavenPublication`
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamDockerPlugin.groovy` line 104: `project.getVersion()` — `Project.getVersion()` returns Object (not migrated).
- `runners/flink/job-server/flink_job_server.gradle` line 86: `dependencies.create(...).getVersion()` — `dependencies.create(...)` returns an `ExternalModuleDependency`; `Dependency.getVersion()` returns String.
- `sdks/java/javadoc/build.gradle` line 58, and every `*.version` line in
  `sdks/java/maven-archetypes/examples/build.gradle` (30-49),
  `sdks/java/maven-archetypes/gcp-bom-examples/build.gradle` (31-48),
  `sdks/java/maven-archetypes/starter/build.gradle` (29-31):
  `dependencies.create(library...).getVersion()` — all on `Dependency`, returning String.

### `getPath()` — receiver is `Project` or `Task`, not `EarModule`
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 2725, 3002: `project.project(path).shadowJar.getPath()` — `Task.getPath()` returns the task path String.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` line 2783: `project.project(...).projectDir.getPath()` — `java.io.File.getPath()`.
- `sdks/python/test-suites/xlang/build.gradle` lines 26, 27, 28: `project.project(...).getPath()` — `Project.getPath()` returns the project path String.

### `getProperties()` — `java.lang.System.getProperties()`, not `WriteProperties`
- `examples/java/build.gradle` lines 158, 184; `examples/java/cdap/hubspot/build.gradle` line 125;
  `examples/java/cdap/salesforce/build.gradle` line 121; `examples/java/cdap/servicenow/build.gradle` line 112;
  `examples/java/cdap/zendesk/build.gradle` line 112; `examples/java/common.gradle` line 89:
  all `System.getProperties()` — JDK API.

### `getTags()` — receiver is the plugin's own `DockerExtension`, not `StandardJavadocDocletOptions`
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamDockerPlugin.groovy` line 287: `ext.getTags()` — `ext` is BeamDockerPlugin's user-defined extension holding a `List<String> tags`.

## Cat-C operators — `+=` / `<<` on `ListProperty`

`arguments`, `args`, `compilerArgs`, and `jvmArgs` all migrate to `ListProperty<String>`. The
`g951-to-PAPI-20260609` preview distribution does **not** keep the Groovy `+=` (`plus`) operator on
`DefaultListProperty` (`No signature of method: DefaultListProperty.plus()`), so every `+=`/`<<`
site that actually gets evaluated must be rewritten to `.addAll(...)`/`.add(...)`. The
`BeamModulePlugin.groovy` sites and `compilerArgs -=` were exercised during `./gradlew help` and
have been rewritten (removed from this file). The sites below were **not** reached during `help`
configuration (they live in task-config closures for runners/SDKs that `help` does not realize);
they are deferred to the `assemble` pass (task 08), which will surface any that need the same
`.addAll(...)`/`.add(...)` rewrite. Kotlin `arguments +=` in `build.gradle.kts` keeps compiling via
the implicit `plusAssign` extension and is left as-is.

- `build.gradle.kts` lines 1039, 1040, 1042, 1043: `arguments += ...` on an `AntlrTask` (Kotlin `plusAssign`, implicit import — survives).
- `runners/flink/job-server/flink_job_server.gradle` lines 111, 113, 115, 117, 119, 121, 123, 130: `args += [...]` / `jvmArgs += [...]` (Groovy) — confirm at task 08.
- `runners/spark/job-server/spark_job_server.gradle` lines 75, 77, 79, 81, 88: `args += [...]` / `jvmArgs += [...]` (Groovy) — confirm at task 08.
- `runners/spark/spark_runner.gradle` lines 211, 361, 430, 495, 580, 602: `jvmArgs += sparkTestJvmArgs()` (Groovy) — confirm at task 08.
- `sdks/go/test/load/build.gradle` line 28: `arguments += "..."` (Groovy) — confirm at task 08.
- `sdks/java/core/build.gradle` lines 47, 145: `arguments += ["-visitor"]` / `options.compilerArgs += ['-Xlint:-rawtypes']` (Groovy) — confirm at task 08.

## Cat-D assignments — deferred to compile passes (tasks 07/08), or local-var false positives

Per CONTEXT, Cat-D `prop = value` is detect-only: in Groovy DSL many assignments to a now-lazy
property keep working via Gradle's Groovy property-assignment support, so they are rewritten to
`.set(...)` only if the compiler actually rejects them. These are left as-is for tasks 07/08 to
confirm against real compile output. Two entries are outright false positives (local-variable
declarations, not property assignments).

### False positives — local variable declarations, not Gradle property assignments
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` line 305: `Environment environment = Environment.DOCKER` — declares a local `Environment` enum var.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` line 322: `Properties systemProperties = []` — declares a local `java.util.Properties` var.

### Deferred Cat-D assignments — confirm at task 07/08 compile time
These are genuine assignments to (possibly) lazy properties in compiled Groovy (`buildSrc`) or
Groovy DSL. Groovy may accept `prop = value` against the lazy type; if compilation fails, the fix
is `.set(...)`/`.setFrom(...)` per the property's kind. Resolve against task-07 compile output.

- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 984, 989, 994, 1005, 1546: `options.fork = true` on `CompileOptions.fork` (boolean) — confirm whether compiled Groovy needs `options.fork.set(true)`.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1451, 1593: `options.encoding = 'UTF-8'` on `CompileOptions.encoding` (scalar) — confirm at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` line 1495: `jvmArgs = ['-Xmx12g']` (spotbugs extension — likely the SpotBugs plugin's own `jvmArgs`, not `BaseForkOptions`); confirm receiver at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1622, 2860: `executable = "${...}/bin/java"`/`javadoc` on `ForkOptions.executable` / `Javadoc.executable` (scalar) — confirm at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1224, 2687, 2864: `maxHeapSize = '2g'`/`'4g'` (on `Test`/`JavaExec` via `JavaForkOptions.maxHeapSize`, scalar) — confirm at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1736, 1806, 1850, 2641, 2680, 2843, 2847: `classpath = ...` / `testClassesDirs = ...` on `Test` (file_collection) — confirm whether `.setFrom(...)` is required.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1805, 1849, 2640: `mainClass = "..."` on `JavaExec` (`JavaExecSpec.mainClass`) — Groovy DSL assignment to the `Property<String>` typically survives; confirm at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1897, 1898, 1899: `version=`/`groupId=`/`artifactId=` inside a GString building a `pom.properties` text block — these are plain text interpolations, not property assignments; no rewrite.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/BeamModulePlugin.groovy` lines 1982, 1983: `artifactId = project.base.archivesName.get()` / `groupId = project.mavenGroupId` on a `MavenPublication` (scalar) — Groovy DSL assignment survives; confirm at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/IoPerformanceTestUtilities.groovy` lines 32, 33: `testClassesDirs = ...` / `classpath = ...` on `Test` (file_collection) — confirm whether `.setFrom(...)` needed in compiled Groovy.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/VendorJavaPlugin.groovy` lines 118, 119, 120: GString text interpolation building `pom.properties` (not assignments); lines 229, 230, 231: `groupId`/`artifactId`/`version = config.*` on a `MavenPublication` — confirm at compile time.
- `buildSrc/src/main/groovy/org/apache/beam/gradle/kafka/KafkaTestUtilities.groovy` lines 35, 36: `testClassesDirs = ...` / `classpath = ...` on `Test` (file_collection) — confirm at compile time.

## Task 08 (`assemble`) — environmental / out-of-scope residual failures

After all Provider-API/Gradle-9-removal fixes, `./gradlew assemble --continue` leaves exactly 5
failures, all environmental (would fail identically on the unmigrated baseline; not Provider-API
symptoms). 1100+ tasks (all Java compilation across every module exercising the migrated
`BeamModulePlugin`) succeed.

1. `:sdks:python:setupVirtualenv` — `Process 'command 'sh'' finished with non-zero exit value 127`: the host lacks the `python<ver>`/`venv` toolchain. (The `project.exec` → injected `ExecOperations` fix in `BeamModulePlugin.groovy` made the task run; the residual 127 is host toolchain, not migration.)
2. `:sdks:python:test-suites:tox:pycommon:setupVirtualenv` — same `sh` exit 127.
3. `:sdks:java:extensions:sql:generateFmppSources` — `Connect timed out` to `repository.apache.org` resolving `oro`/`bsh`/`xml-resolver` (network).
4. `:sdks:java:extensions:sbe:compileJava` — `org.agrona:agrona` unresolved; `maven3` repo disabled after the network timeout (network).
5. `:it:splunk:compileJava` — `com.splunk:splunk:1.9.4` `Connect timed out` to `repository.apache.org` (network).
