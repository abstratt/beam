# Migration Notes

Curated analysis of the sites `scan_usages.py` flagged for the
`g94-to-PAPI-20260204` distro pair that task 06 did **not** rewrite. Two static
rewrites the scanner flagged *were* applied in task 06 and are therefore not
listed here:

- `buildSrc/.../BeamModulePlugin.groovy` `filter { setFailOnNoMatchingTests(false) }`
  → `getFailOnNoMatchingTests().set(false)` (TestFilter.setFailOnNoMatchingTests is a
  genuinely removed boolean accessor).
- `buildSrc/.../BeamModulePlugin.groovy` `options.compilerArgs -= [...]`
  → `options.compilerArgs.set(options.compilerArgs.get() - [...])` (Groovy has no `-=`
  operator on `ListProperty`).

Everything below is grouped by root cause. Each group names the concrete construct at
the call site that makes it a false positive or a deliberately-preserved surviving form.

---

## Group 1 — Cat-B generic getter name collisions on non-Gradle receivers (false positives)

The scanner matches bare getter *names* (`getName`, `getVersion`, `getGroup`, `getPath`,
`getTags`, `getProperties`) against migrated Gradle properties, but at every site below the
**receiver is not** the migrated Gradle type. These compile and behave identically under the
preview distribution; rewriting them would be wrong.

- `getVersion()` / `getGroup()` / `getName()` on an `org.gradle.api.artifacts.Dependency`
  returned by `dependencies.create(...)` — `Dependency` accessors are not lazy-migrated. Not
  `MavenPublication`/`IvyArtifact`. Sites:
  - `maven-archetypes/examples/build.gradle` lines 30-50
  - `maven-archetypes/gcp-bom-examples/build.gradle` (every `dependencies.create(...).getVersion()`)
  - `maven-archetypes/starter/build.gradle` (every `dependencies.create(...).getVersion()`)
  - `job-server/flink_job_server.gradle` line 86 `dependencies.create(...).getVersion()`
  - `sdks/java/javadoc/build.gradle` line 58 `dependency.getGroup()/getName()/getVersion()` on a `Dependency`
- `project.getVersion()` returns the `Project` version `Object`, not `MavenPublication.version`:
  - `gradle/BeamDockerPlugin.groovy` line 104
- `Configuration.getName()` / `Task.getName()` / decorated-type / `grgit` `getName()` — not `IvyArtifact.name`:
  - `.github/build.gradle` line 45 (`it.getName()` over an iterable of `File`/`Configuration`)
  - `gradle/BeamModulePlugin.groovy` lines 67, 1304
    (`Logger.getLogger(...getName())`, `config.getName()` on a `Configuration`)
  - `gradle/BeamDockerPlugin.groovy` lines 168, 287
    (`ext.resolvedDockerfile.getName()` on a `File`; `ext.getTags()` on the plugin's own extension)
  - `playground/kafka-emulator/build.gradle` line 42 (`it.getName()` on a resolved `File`)
  - `website/build.gradle` line 249 (`grgit.branch.current().getName()` on a grgit `Branch`)
- `Task.getPath()` / `Project.getPath()` (returns the task/project path `String`) — not `EarModule.path`:
  - `gradle/BeamModulePlugin.groovy` lines 2727, 2785, 3004
    (`shadowJar.getPath()`, `projectDir.getPath()`)
  - `xlang/build.gradle` line 26 (`project.project(':sdks:java:io:google-cloud-platform:expansion-service').getPath()`)
- `System.getProperties()` (JDK) — not `WriteProperties.properties`:
  - `examples/java/build.gradle` lines 158, 184
  - `cdap/hubspot/build.gradle` line 125
  - `cdap/salesforce/build.gradle` line 121
  - `cdap/servicenow/build.gradle` line 112
  - `cdap/zendesk/build.gradle` line 112
  - `examples/java/common.gradle` line 89

## Group 2 — Cat-C Groovy `+=` on collection properties

NOTE: against this specific preview distribution (`g94-to-PAPI-20260204`), Groovy `+=`
(`DefaultListProperty.plus`) is **not** defined on `ListProperty`, so `compilerArgs += [...]`
and `forkOptions.jvmArgs += [...]` in `gradle/BeamModulePlugin.groovy` actually fail at
configuration time. Task 07 therefore **rewrote** those occurrences to `.addAll(...)` (and the
single `-=` site to a resolve/subtract/set, done in task 06). The remaining `+=` sites below
are *not* lazy Gradle properties and continue to compile:

- `build.gradle.kts` lines 1039-1043 — `arguments += ...` is a local `MutableList` passed to the
  linkage-checker `args(*arguments)`; `+=` on a Kotlin `MutableList` is unaffected by migration.
- `test/load/build.gradle` line 28 — `arguments += " --worker_binary=..."` is a `String +=`,
  not a Gradle property at this receiver.
- `sdks/java/core/build.gradle` lines 47, 145 — antlr-plugin `arguments += [...]` (the antlr
  `arguments` extension, not a Gradle `ListProperty`) and `options.compilerArgs += [...]` (this
  last one is left for task 08 if the `core` test/assemble path exercises it).
- `job-server/flink_job_server.gradle` lines 111-130, `job-server/spark_job_server.gradle`
  lines 75-88, `spark/spark_runner.gradle` lines 211/361/430/495/580/602 — `args += [...]` /
  `jvmArgs += [...]` inside `runShadow`/Test config; these modules were not configured by the
  passing `help` run and are revisited in task 08 if `assemble` exercises them.

## Group 3 — Cat-D Groovy property assignments that survive via Gradle's Groovy MetaClass

In Groovy (both `.gradle` DSL and compiled `buildSrc/*.groovy`), assigning `obj.prop = value`
on a Gradle-decorated object with a now-lazy `Property`/`ListProperty`/`ConfigurableFileCollection`
is routed through Gradle's `setProperty` MetaClass to `.set(...)`/`.setFrom(...)`, so the
existing `=` form keeps compiling. Per change-minimization, left unchanged unless 07/08 proves
otherwise. Sites (all Groovy):

- `gradle/BeamDockerRunPlugin.groovy` lines 67, 73 (`ignoreExitValue = true`), 79
  (`standardOutput = ...`); line 98 is a local `List<String> args = new ArrayList()` declaration,
  not a property.
- `gradle/BeamModulePlugin.groovy` lines 305 (local `Environment environment = ...` decl), 322
  (local `Properties systemProperties = []` decl), 984/989/994/1005/1547 (`options.fork = true`),
  1225/2689/2866 (`maxHeapSize = ...`), 1452/1594 (`options.encoding = ...`), 1496 (`jvmArgs = [...]`),
  1622/1652/2862 (`executable = ...`), 1736/1807/1851/2643/2682/2845 (`classpath = ...`),
  1806/1850/2642 (`mainClass = ...`), 1898/1899/1900/1983/1984 (`version=`/`groupId=`/`artifactId=`
  in a GString or on a `MavenPublication`), 2683/2849 (`testClassesDirs = project.files(...)`).
- `gradle/IoPerformanceTestUtilities.groovy` lines 32, 33 (`testClassesDirs = ...`,
  `classpath = ...` on a `Test` task).
- `gradle/VendorJavaPlugin.groovy` lines 118-120 (GString interpolation of
  `config.version`/`project.group`/`project.name`), 229-231 (`groupId`/`artifactId`/`version =`
  on a `MavenPublication`).
- `gradle/kafka/KafkaTestUtilities.groovy` lines 35, 36 (`testClassesDirs = ...`, `classpath = ...`
  on a `Test` task).

## Group 4 — Cat-A false positive on a third-party task type

- `build.gradle.kts` line 240 `setExcludes(exclusions)` — the receiver is the
  `org.nosphere.apache.rat.RatTask` configured by `tasks.rat { ... }`, whose `setExcludes(Iterable)`
  is the rat plugin's own method, not the migrated `JacocoTaskExtension.excludes`. Left unchanged.

## Group 5 — Out-of-scope standalone (included) builds

`learning/katas/java` and `learning/katas/kotlin` each have their **own `settings.gradle`** and are
separate Gradle builds, not part of the root build configured by `help`/`assemble`. Their hits are
therefore out of scope for this migration and are intentionally left untouched:

- `katas/java/build.gradle` line 98 `tasks.run.setStandardOutput(runOutput)` (Cat-A).
- `katas/kotlin/build.gradle` line 114 `tasks.run.setStandardOutput(runOutput)` (Cat-A).
