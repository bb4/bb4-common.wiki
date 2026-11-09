# bb4-common Wiki

Welcome to the bb4-common wiki!

## About bb4-common

This Java/Scala library provides common source for all bb4 projects. 

The main features provided are:
- Internationalization
- Concurrency
- Basic string formatting
- Simple geometry like locations and boxes
- Performance profiling through instrumentation
- Parsing and manipulating XML documents

Common gradle files are retrieved from [bb4-gradle](https://github.com/bb4/bb4-gradle).
The artifacts have been deployed to Maven Central, so you do not need to build from source directly.

## Documentation

- **[Building bb4 Projects](Building-bb4-Projects)** — How to clone, build, test, and work with bb4 projects locally
- **[Publishing bb4 Projects](Publishing-bb4-Projects)** — How to release and publish bb4 artifacts to Maven Central
- [bb4-common project overview](bb4-common)
- [Jenkins CI Builds (old)](Jenkins-CI-Builds-(old))

## Quick Start

To use bb4-common in your project, add this to your `build.gradle`:

```groovy
dependencies {
    implementation 'com.barrybecker4:bb4-common:2.1-SNAPSHOT'
}
```

To build from source:

```bash
git clone https://github.com/bb4/bb4-common.git
cd bb4-common
./gradlew build
```

## Contact

Contact barrybecker4<at>gmail.com with questions or comments.
