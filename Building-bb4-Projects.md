These are detailed instructions on how to build bb4 projects.
If you want to create a new bb4 project, see [bb4-project-template](https://github.com/bb4/bb4-project-template).

For releasing and publishing artifacts to Maven Central, see [Publishing bb4 Projects](Publishing-bb4-Projects).

## Prerequisites

If you have not already done so, install the following:

- **[Java SE Development Kit (JDK) 25](https://adoptium.net/)** (not the JRE). All bb4 projects
  now build with a **Java 25 toolchain**, enforced by the `com.barrybecker4.bb4.base` Gradle
  plugin — Gradle will fetch/select a matching JDK automatically via toolchains, but having a
  JDK 25 installed locally makes IDE setup simpler. After installing, set `JAVA_HOME`.
- **[Git](http://git-scm.com/)** — accept the installer defaults. Consider creating your own
  GitHub account if you plan to contribute.
- **An IDE** like [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) or [Cursor](https://cursor.com/)

You do **not** need to install Gradle — every repo includes the Gradle wrapper
(currently **Gradle 9.8.2**), which downloads the correct version automatically.

## Building

1. Clone the repo, e.g.:
   ```
   git clone https://github.com/bb4/bb4-common.git
   ```
   Substitute the repo name for whichever bb4 project you're building.
2. Run `./gradlew build` at the root (`gradlew build` on Windows). This compiles and tests
   everything.
3. Run `./gradlew tasks` to see what's available. Non-library projects expose tasks to run
   applications directly (see `bb4-simulations`/`bb4-puzzles`/`bb4-games` for examples with many
   runnable apps per repo).
4. To work in IntelliJ, just open the repo's root folder (or its `build.gradle`/`build.gradle.kts`
   file) directly — IntelliJ's Gradle import handles the rest. If prompted about an unregistered
   Git root, click "configure" and add it.

## How the build system works

Since early 2026, bb4 projects use **published Gradle convention plugins** from
[bb4-gradle](https://github.com/bb4/bb4-gradle) instead of the old model (a JAR of `apply from`
Groovy scripts). You apply plugin IDs directly in `build.gradle`:

| Plugin ID | Purpose |
|---|---|
| `com.barrybecker4.bb4.base` | Java 25 toolchain, shared repositories, Central Portal credential wiring |
| `com.barrybecker4.bb4.scala-library` | `java-library` + Scala (3.10.0 by default), bb4 source layout, test deps (JUnit 5, ScalaTest) |
| `com.barrybecker4.bb4.publish` | `maven-publish` + signing, Central Portal publishing, sources/javadoc/scaladoc jars, optional `jarMap` multi-artifact mode |
| `com.barrybecker4.bb4.application` | `application` plugin, `run` task, website deploy tasks |

A typical downstream `build.gradle`:

```groovy
plugins {
    id 'com.barrybecker4.bb4.scala-library' version '2.1-SNAPSHOT'
    id 'com.barrybecker4.bb4.publish' version '2.1-SNAPSHOT'        // if this module publishes
    id 'com.barrybecker4.bb4.application' version '2.1-SNAPSHOT'    // optional, for runnable apps
}

group = 'com.barrybecker4'
version = '2.1-SNAPSHOT'

dependencies {
    implementation 'com.barrybecker4:bb4-common:2.1-SNAPSHOT'
}
```

**Source layout** expected by `bb4.scala-library`:
- Scala: `scala-source/`, tests in `scala-test/`
- Java: `source/`, tests in `test/` (for Java-only or mixed projects)

Most bb4 projects have been fully ported to Scala and use only `scala-source/` and `scala-test/`.
If a project is mid-migration it may have both directory pairs present.

Full plugin details, options, and the dependency-version policy live in the
[bb4-gradle README](https://github.com/bb4/bb4-gradle#readme) — that's the source of truth for
build tooling; this page focuses on the workflow.

## Using a local snapshot of one bb4 library from another

If you're developing on multiple bb4 libraries simultaneously and need to test changes in one library from another, there are two approaches:

### Recommended: Publish snapshot to Central (simplest)

1. In the upstream library (e.g. `bb4-common`), while on a `-SNAPSHOT` version, run:
   ```
   ./gradlew publish
   ```
   This uploads to the Central snapshots repo (`https://central.sonatype.com/repository/maven-snapshots/`), which the `bb4.base` plugin already configures for every consumer — so the downstream repo needs **no build-file change**.

2. In the downstream library (e.g. `bb4-ui`), run:
   ```
   ./gradlew build --refresh-dependencies
   ```
   The `--refresh-dependencies` flag is needed because Gradle caches changing modules for 24 hours by default; without it, the downstream repo may keep using an older snapshot.

**Requirements**: Publishing credentials configured in `~/.gradle/gradle.properties` (see [Publishing bb4 Projects](Publishing-bb4-Projects#one-time-setup) for setup). The snapshot becomes visible to everyone and to downstream CI, so only publish when the upstream change builds and is in reasonable shape.

**Note**: Pushing the upstream library to `master` also publishes the snapshot automatically via CI (see `.github/workflows/ci.yml`).

### Fully local alternative: publishToMavenLocal

Use this for experimental/broken changes you don't want others to pick up, when you're offline, or don't have publishing credentials:

1. In the upstream library (e.g. `bb4-common`), run:
   ```
   ./gradlew publishToMavenLocal
   ```
   This installs the current `-SNAPSHOT` version into your local Maven repository (`~/.m2/repository`).

2. In the downstream library (e.g. `bb4-ui`), temporarily add `mavenLocal()` to make Gradle check your local Maven repository first. Add this to your `build.gradle`:
   ```groovy
   repositories {
       mavenLocal()
   }
   ```
   Then run:
   ```
   ./gradlew clean build --refresh-dependencies
   ```

3. When you're done testing, remove the `mavenLocal()` line from `build.gradle`

## Deploying to a Website

From 2000–2016, projects were deployed to [barrybecker4.org](https://barrybecker4.org) using
applets and Java Web Start. Both are long gone from modern browsers/JDKs, so deployment is now
static: HTML + a zip per project, built with the Gradle `deploy` task from the
`com.barrybecker4.bb4.application` plugin. Users download the zip, unzip it, and run a command —
more friction than a single click, but it works with no browser plugins.

- Non-library bb4 projects can run `./gradlew deploy` to produce a `dist/bb4-<project>` directory.
- Use [FileZilla](https://filezilla-project.org/) (or similar) to FTP the output to your website
  docroot.
- Because [InfinityFree](https://infinityfree.net/) hosting caps file size at 10MB, larger zips
  go into a [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
  instead, linked from the generated `index.html`.

If deploying to barrybecker4.org, follow the readme in the
[bb4-website](https://github.com/bb4/bb4-website) project.

## Dependency hierarchy

```
(bb4-gradle)

 bb4-math      __bb4-common____
         \   /                 \
          bb4-ui             bb4-sound     bb4-A-star
          /  \                /\              \
         /    \______________/__\______________\____________________
     bb4-optimization       /    /    \         \    \              \
       /          \        /    /      \         \  bb4-adventure   bb4-aikido-app
 bb4-imageproc     \      /    /        \         \
   |         bb4-experimentation         \         \    bb4-expression
   |                         /            \         \     /
   |                   bb4-puzzles    bb4-games     bb4-simulations

 bb4-shortest-paths → depends on bb4-common, bb4-math
 bb4-Q-learning      → standalone, no bb4 library dependencies
 bb4-discrete-optimization → depends on bb4-common, bb4-math, bb4-optimization, bb4-shortest-paths
                             (also pulls in Google OR-Tools and scala-parallel-collections)
```

All modules are open-source on GitHub (<https://github.com/bb4>).
Pure library projects: `bb4-common`, `bb4-math`, `bb4-expression`, `bb4-ui`, `bb4-sound`,
`bb4-A-star`, `bb4-optimization`, `bb4-imageproc`, `bb4-Q-learning`, `bb4-shortest-paths`.

`bb4-games` is currently the only repo still being ported from Java to Scala; it uses both
`scala-source/` and `test/` (legacy Java tests) during the transition.

## IntelliJ troubleshooting

- After changing Gradle config, `./gradlew cleanIdea idea` refreshes IntelliJ's project files
  if it doesn't pick up changes automatically.
- Under Project Structure, confirm the Project SDK points at a JDK 25 install — this usually
  happens automatically via Gradle toolchains.
- Runnable classes can be run/debugged directly from IntelliJ by right-clicking them.

## Linux tips

- Install a JDK 25 build (e.g. Temurin from [Adoptium](https://adoptium.net/)). As root, extract to somewhere like
  `/usr/local/java` and set `JAVA_HOME`/`PATH` in `~/.bashrc`:
  ```
  export JAVA_HOME=/usr/local/java/jdk-25
  export PATH=$HOME/.local/bin:$HOME/bin:$JAVA_HOME/bin:$PATH
  ```
- If a script won't execute, `chmod +x <filename>`.
- Under Cygwin, you may need `dos2unix gradlew` before it will run.

## Contact

Contact barrybecker4<at>gmail.com with questions or comments.
