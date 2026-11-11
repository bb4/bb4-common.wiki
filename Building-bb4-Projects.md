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

## Distributing applications

Desktop apps are shipped as native installers built with JDK `jpackage`.
[bb4-games](https://github.com/bb4/bb4-games), [bb4-simulations](https://github.com/bb4/bb4-simulations),
and [bb4-puzzles](https://github.com/bb4/bb4-puzzles) each include a `gradle/jpackage.gradle` script
and a **Build Installers** GitHub Actions workflow. This is separate from the
`com.barrybecker4.bb4.application` plugin, which provides the website `deploy` tasks described below.

### Native installers

On a machine with JDK 25, from the app repo:

```
./gradlew jpackageAllApps
```

Or build one app, for example `./gradlew jpackageChess`. Apps with `deploy: false` in `appMap`
are skipped. Each task writes a single installer under `build/jpackage/<appId>/`, named
`bb4-<appId>-<version>.dmg` on macOS, `.msi` on Windows, or `.deb` on Linux. Icons must already
exist in `packaging/icons/<appId>/`. `jpackage --app-version` cannot use `-SNAPSHOT`; the scripts
strip that suffix (and fall back to `0.0.1` if what remains is not `x[.y[.z]]`).

To publish installers, create a GitHub Release. The `Build Installers` workflow
(`.github/workflows/release.yml`) runs `./gradlew jpackageAllApps` on Ubuntu, macOS, and Windows
and uploads the installers to that release. Users download from the repo's **latest release**
page (macOS `.dmg`, Windows `.msi`, Linux `.deb`, one installer per app).

### Website pages

The `com.barrybecker4.bb4.application` plugin provides a `deploy` task that builds the project's
static HTML pages:

- Non-library projects can run `./gradlew deploy` to produce a `dist/<project-name>` directory
  (for example `dist/bb4-games`). It depends on `build`, `deployHtml`, `deploySchemas`, and `deployZip`.
- In bb4-games the HTML lives under `scala-source/html`, so `deployHtml` is disabled and `deploy`
  also runs `deployScalaHtml`.
- To update [barrybecker4.org](https://barrybecker4.org), copy the `dist` output into
  [bb4-website](https://github.com/bb4/bb4-website) under `source/html/barrybecker4/bb4-projects`
  and commit. The site is published with GitHub Pages; see the
  [bb4-website README](https://github.com/bb4/bb4-website#readme).

## Dependency hierarchy

All bb4 projects are built with Gradle convention plugins from [bb4-gradle](https://github.com/bb4/bb4-gradle). The diagram shows library dependencies with transitive edges removed for clarity (e.g., if A depends on B and B depends on C, the diagram omits A→C). Arrows point from dependency to dependent: `common --> ui` means "ui uses common."

```mermaid
graph TD
    subgraph plugin["Build Infrastructure"]
        gradle["bb4-gradle<br/><small>provides convention plugins</small>"]
    end
    
    subgraph core["Core Libraries"]
        common["bb4-common"]
        math["bb4-math"]
        expression["bb4-expression"]
        astar["bb4-A-star"]
        qlearning["bb4-Q-learning"]
    end
    
    subgraph mid["Mid-tier Libraries"]
        sound["bb4-sound"]
        ui["bb4-ui"]
        optimization["bb4-optimization"]
        shortestpaths["bb4-shortest-paths"]
        imageproc["bb4-imageproc"]
    end
    
    subgraph apps["Applications"]
        games["bb4-games"]
        puzzles["bb4-puzzles"]
        simulations["bb4-simulations"]
        adventure["bb4-adventure"]
        aikido["bb4-aikido-app"]
        experimentation["bb4-experimentation"]
        traffic["bb4-traffic-simulation"]
        colormixer["bb4-color-mixer"]
    end
    
    subgraph legend["Legend"]
        direction LR
        L1["Core Library"] ~~~ L2["Mid-tier Library"]
        L2 ~~~ L3["Application"]
        L4["dependency"] --> L5["dependent"]
    end
    
    %% bb4-gradle used by all projects (single dashed edge to represent this)
    gradle -.->|"all projects use<br/>bb4-gradle plugins"| core
    
    %% Core to mid-tier (only direct, non-transitive)
    common --> sound
    common --> ui
    math --> ui
    common --> shortestpaths
    math --> shortestpaths
    
    %% Mid-tier dependencies (transitive reduction)
    ui --> optimization
    
    %% Mid-tier to applications (transitive reduction)
    optimization --> imageproc
    sound --> adventure
    ui --> adventure
    common --> aikido
    sound --> experimentation
    ui --> experimentation
    common --> traffic
    math --> traffic
    ui --> colormixer
    
    %% Major applications (transitive reduction)
    astar --> games
    optimization --> games
    sound --> games
    games --> sgf["bb4-sgf<br/><small>external</small>"]
    
    astar --> puzzles
    optimization --> puzzles
    sound --> puzzles
    
    expression --> simulations
    optimization --> simulations
    sound --> simulations
    
    classDef coreLib fill:#e1f5e1,stroke:#4caf50,stroke-width:2px
    classDef midLib fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
    classDef app fill:#fff3e0,stroke:#ff9800,stroke-width:2px
    classDef plugin fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
    classDef legendNode fill:#ffffff,stroke:#999999,stroke-width:1px
    classDef external fill:#fce4ec,stroke:#c2185b,stroke-width:1px
    
    class common,math,expression,astar,qlearning coreLib
    class sound,ui,optimization,shortestpaths,imageproc midLib
    class games,puzzles,simulations,adventure,aikido,experimentation,traffic,colormixer app
    class gradle plugin
    class L1 coreLib
    class L2 midLib
    class L3 app
    class L4,L5 legendNode
    class sgf external
```

**Legend:**
- 🟢 **Green**: Core libraries (no bb4 dependencies)
- 🔵 **Blue**: Mid-tier libraries (depend on core)
- 🟠 **Orange**: Applications (end-user deliverables)
- 🟣 **Purple**: Build infrastructure (bb4-gradle plugins)
- 🔴 **Pink**: External published artifacts
- **Solid arrow** (`A --> B`): B depends on A (B uses A)
- **Dashed arrow**: Build-time dependency (bb4-gradle plugins)

**Note:** Transitive edges are omitted from the diagram for readability. For example, `bb4-games` depends on `bb4-optimization`, which depends on `bb4-ui`, which depends on `bb4-common` and `bb4-math`, so the direct `bb4-games → bb4-common` and `bb4-games → bb4-math` edges are not shown. The table below lists all direct dependencies from build files.

### Dependency table

The **Version** column shows each project's version. All dependencies listed are direct (declared in that project's build file).

| Repository | Version | Direct bb4 Dependencies |
|------------|---------|------------------------|
| **Core libraries** | | |
| bb4-common | 3.0-SNAPSHOT | (none) |
| bb4-math | 3.0-SNAPSHOT | (none) |
| bb4-expression | 3.0-SNAPSHOT | (none) |
| bb4-A-star | 3.0-SNAPSHOT | (none) |
| bb4-Q-learning | 3.0-SNAPSHOT | (none) |
| **Mid-tier libraries** | | |
| bb4-sound | 3.0-SNAPSHOT | bb4-common |
| bb4-ui | 3.0-SNAPSHOT | bb4-common, bb4-math |
| bb4-optimization | 3.0-SNAPSHOT | bb4-common, bb4-math, bb4-ui |
| bb4-shortest-paths | 3.0-SNAPSHOT | bb4-common, bb4-math |
| bb4-imageproc | 3.0-SNAPSHOT | bb4-common, bb4-optimization, bb4-ui |
| **Applications** | | |
| bb4-games | 2.1-SNAPSHOT | bb4-A-star, bb4-common, bb4-math, bb4-optimization, bb4-sgf (1.1.3), bb4-sound, bb4-ui |
| bb4-puzzles | 2.1 | bb4-A-star, bb4-common, bb4-math, bb4-optimization, bb4-sound, bb4-ui |
| bb4-simulations | 2.1-SNAPSHOT | bb4-common, bb4-expression, bb4-math, bb4-optimization, bb4-sound, bb4-ui |
| bb4-adventure | 2.1-SNAPSHOT | bb4-common, bb4-sound, bb4-ui |
| bb4-aikido-app | 3.0-SNAPSHOT | bb4-common |
| bb4-experimentation | 2.1-SNAPSHOT | bb4-common, bb4-math, bb4-sound, bb4-ui |
| bb4-traffic-simulation | 2.0-SNAPSHOT | bb4-common, bb4-math |
| bb4-color-mixer | 2.0-SNAPSHOT | bb4-common, bb4-ui |

All modules are open-source on GitHub (<https://github.com/bb4>).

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
