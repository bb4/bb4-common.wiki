These are detailed instructions on how to release and publish bb4 projects to Maven Central.

For building and testing locally, see [Building bb4 Projects](Building-bb4-Projects).

## Overview

Since mid-2025, **Sonatype OSSRH is retired**. All publishing goes through the
**Central Publisher Portal** ([central.sonatype.com](https://central.sonatype.com)), using a
Portal **User Token**, not old OSSRH credentials.

The `com.barrybecker4.bb4.publish` Gradle plugin (from [bb4-gradle](https://github.com/bb4/bb4-gradle))
handles Maven Central publishing, including:
- Generating sources, javadoc, and scaladoc JARs
- Signing artifacts for release builds
- Uploading a signed deployment bundle via `./gradlew publishArtifacts` (Central Publisher API)

## One-time setup

If you have publishing authorization, you'll need credentials configured locally.

### 1. Generate a Portal User Token

1. Sign in at [central.sonatype.com](https://central.sonatype.com)
2. Go to **Profile → User Token**
3. Generate a Portal User Token (this is different from old OSSRH credentials)

### 2. Configure Gradle properties

Add your token to `~/.gradle/gradle.properties` (never commit this file to a repository):

```properties
ossrhToken=<token username>
ossrhTokenPassword=<token password>
```

Alternatively, you can set environment variables `OSSRH_USERNAME` and `OSSRH_PASSWORD`.

### 3. GPG signing setup

Release builds sign every published file (`.asc` sidecars). Your `~/.gradle/gradle.properties` should include:

```properties
signing.keyId=<last 8 chars of your GPG key>
signing.password=<your GPG key password>
signing.secretKeyRingFile=<path to your secring.gpg>
```

If you already released to Maven Central with the **same** signing key, this Gradle config is enough
for every bb4 repo — you do **not** repeat key setup per project.

#### Publish your public key to a keyserver (once per signing key)

Maven Central has always validated signatures by looking up your **public** key on a keyserver.
Sonatype does not get the public key from your machine; it queries servers such as
`keyserver.ubuntu.com`, `keys.openpgp.org`, and `pgp.mit.edu`
([GPG requirements](https://central.sonatype.org/publish/requirements/gpg/)).

Do this **once** when you generate or rotate a signing key, **before** the first release that uses it:

```bash
# Replace with your full 40-character fingerprint (gpg --list-keys --keyid-format long)
FPR=0123456789ABCDEF0123456789ABCDEF01234567

gpg --keyserver hkps://keys.openpgp.org --send-keys "${FPR}"
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys "${FPR}"
gpg --keyserver hkps://pgp.mit.edu --send-keys "${FPR}"
```

For [keys.openpgp.org](https://keys.openpgp.org/), confirm the verification email (or use
[Manage keys](https://keys.openpgp.org/manage)) so your user ID is visible.

After upload, allow roughly **15–60 minutes** (sometimes longer) for Sonatype’s key cache to update
before promoting a release.

If you skip this step for a **new** key, Portal validation fails with errors like:

`Invalid signature` / `Could not find a public key by the key fingerprint` on `.asc` files.

**Older keys:** if you set up Maven Central years ago, you probably uploaded the public key once then
and never thought about it again — that is why earlier bb4 releases did not mention this step.

For generating a new key pair, see
[Gradle signing](https://docs.gradle.org/current/userguide/signing_plugin.html) and the Sonatype
[GPG guide](https://central.sonatype.org/publish/requirements/gpg/).

#### `No keyserver available` (GnuPG 2.5+ on macOS)

Homebrew **GnuPG 2.5.x** no longer ships a default keyserver. With no `~/.gnupg/dirmngr.conf`, every
`--recv-keys` / `--send-keys` can fail immediately with:

`gpg: keyserver receive failed: No keyserver available`

Create or edit `~/.gnupg/dirmngr.conf`:

```
keyserver hkps://keys.openpgp.org
standard-resolver
```

Then reload dirmngr:

```bash
gpgconf --kill dirmngr
gpgconf --launch dirmngr
```

Retry your `gpg --keyserver … --recv-keys` or `--send-keys` command.

To import a key without the keyserver protocol (for a local check only):

```bash
curl -fsSL "https://keys.openpgp.org/vks/v1/by-fingerprint/<FINGERPRINT>" | gpg --import
```

Maven Central still needs the key published via `--send-keys` (or the keys.openpgp.org upload UI)
so Sonatype’s validators can see it.

#### Keyserver upload timeouts

`gpg: keyserver send failed: Operation timed out` on `keyserver.ubuntu.com` is usually network or
firewall related, not a bad key. Try:

1. Send to `keys.openpgp.org` and `pgp.mit.edu` first (Sonatype accepts both).
2. Retry Ubuntu later or from another network (VPN, hotspot).
3. Increase the timeout in `~/.gnupg/gpg.conf`:
   ```
   keyserver-timeout 120
   ```

You do not need success on all three servers; Central only needs your fingerprint on **at least one**
supported keyserver it can reach.

## Release workflow

Releases must be done **bottom-up** through the [dependency hierarchy](Building-bb4-Projects#dependency-hierarchy).

### Three version tracks (do not conflate them)

A coordinated release touches three different version lines. Opening the next development SNAPSHOT does **not** mean bumping all of them the same way:

| Track | Where it lives | What it means | After releasing libraries at `3.0` |
|---|---|---|---|
| Plugin / platform / catalog artifact | `bb4-gradle/gradle.properties` → `version=` | Version of the Gradle plugins, `bb4-platform`, and `bb4-catalog` | Tag `3.0`, then bump to `3.1-SNAPSHOT` |
| Each library’s own artifact | that repo’s `build.gradle` → `version=` | Version published for `bb4-common`, `bb4-math`, etc. | Tag `3.0`, then bump that repo to `3.1-SNAPSHOT` |
| Catalog library pins | [`bb4-gradle/gradle/libs.versions.toml`](https://github.com/bb4/bb4-gradle/blob/main/gradle/libs.versions.toml) lines like `common = "…"`, `math = "…"` | **Last released** library coords that consumers resolve when sibling `includeBuild` is not available (CI, or a lone checkout) | **Leave them on `"3.0"`** |

**Do not** change catalog pins to SNAPSHOTs after a release:

```toml
# Wrong — do not do this when opening 3.1-SNAPSHOT development
common = "3.1-SNAPSHOT"
math = "3.1-SNAPSHOT"
```

Those pins stay on the versions you just published (`common = "3.0"`, …). Local WIP still comes from sibling `includeBuild` substitution via `bb4.settings`. Bump a catalog pin only when that library has a **new release** on Central (e.g. `common = "3.0"` → `"3.1"`), as part of a later `bb4-gradle` release that republishes platform/catalog.

The top of that toml also has `bb4-gradle = "0.0.0"`. That is a **placeholder**: build/publish rewrites it to the real `gradle.properties` version. Do not hand-edit it to `3.1-SNAPSHOT`.

**Do not start with `bb4-gradle` when library versions are changing.** That repo publishes the Gradle plugins *and* the `bb4-platform` / `bb4-catalog` artifacts. Library artifacts must already be on Maven Central before you bump the catalog pins and release `bb4-gradle`.

Typical order for a coordinated release:

1. **Core libraries** with no other bb4 library dependencies — e.g. `bb4-common`, `bb4-math`, `bb4-xml`, `bb4-expression`, `bb4-A-star` (any order among themselves).
2. **Mid-tier libraries** that depend on those — e.g. `bb4-sound` (→ common), `bb4-ui` (→ common, math), then `bb4-optimization`, `bb4-shortest-paths`, `bb4-imageproc`, and so on.
3. **`bb4-gradle`** — set updated library pins in `gradle/libs.versions.toml` to the versions just published (e.g. `common = "3.0"`), then publish plugins + platform + catalog.
4. **Apps / remaining consumers** that need a new release (many apps are not published to Central).

**Plugin-only `bb4-gradle` changes** (no library version pin bumps) can release `bb4-gradle` alone without waiting on library releases.

Libraries can build and publish against a local sibling checkout of `bb4-gradle` via `includeBuild`, so you do not need a new Central release of the plugins before cutting library releases.

### Steps to release a single repo

1. **Update version** — drop the `-SNAPSHOT` suffix from `version` in `build.gradle` (or `gradle.properties` for `bb4-gradle`):
   ```groovy
   version = '3.0'  // was '3.0-SNAPSHOT'
   ```

2. **Update dependencies** (for downstream repos) — point at already-released upstream versions.
   Prefer catalog / settings pins over hard-coded coords:
   - `settings.gradle`: `id 'com.barrybecker4.bb4.settings' version '<released-bb4-gradle>'`
   - library deps via `bb4Libs.*` (versions come from the catalog pins above)
   - only use hard-coded `implementation 'com.barrybecker4:bb4-xxx:…'` when temporarily overriding

3. **Build locally** — verify everything compiles and tests pass:
   ```
   ./gradlew clean build
   ```

4. **Publish** — one task stages a signed deployment bundle and uploads it via the Central Publisher API:
   ```
   ./gradlew publishArtifacts
   ```

   Default `bb4.central.publishingType=AUTOMATIC` validates and releases without a Portal click or
   promote curl. Use `-Pbb4.central.publishingType=USER_MANAGED` only if you want to review the
   deployment at [central.sonatype.com/publishing](https://central.sonatype.com/publishing) and
   click **Publish** yourself after it shows **VALIDATED**. If status is **FAILED**, see
   [Troubleshooting](#troubleshooting) below.

5. **Verify release is live** — wait roughly 10–30 minutes, then confirm the artifact appears at
   [search.maven.org](https://search.maven.org). Search for `com.barrybecker4:<artifact>:<version>`.
   
   Unlike a SNAPSHOT, a published release **cannot** be changed or removed.

6. **Commit / tag the release, then open the next SNAPSHOT** — treat these as two phases. Order across repos still matters.

   #### 6a. Commit and tag the release (each repo you just published)

   ```
   git add build.gradle   # or gradle.properties for bb4-gradle
   git commit -m "Release 3.0"
   git tag v3.0
   git push origin master --tags   # main for bb4-gradle
   ```

   If this coordinated release included new library versions, also release `bb4-gradle` with those
   catalog pins set to the released versions (see overview step 3) before opening SNAPSHOTs.

   #### 6b. Open the next development SNAPSHOT

   Bump **project / plugin** versions to the next SNAPSHOT. **Do not** rewrite catalog library pins
   (`common`, `math`, `ui`, …) to `-SNAPSHOT` — leave them on the release you just published.

   **Bump and publish `bb4-gradle` first; bump consumers last.** CI has no sibling `includeBuild`, so every consumer resolves `com.barrybecker4.bb4.settings` from Maven Central / snapshots. If a library pins `3.1-SNAPSHOT` before that plugin SNAPSHOT exists on Central, its CI fails with “could not find” / unresolved plugin.

   | Order | Repo | What to change | What **not** to change | When it is safe |
   |---|---|---|---|---|
   | 1 | `bb4-gradle` | `gradle.properties` → `version=3.1-SNAPSHOT` | Library pins in `gradle/libs.versions.toml` — keep `common = "3.0"`, `math = "3.0"`, etc. Leave `bb4-gradle = "0.0.0"` alone (build rewrites it). | Immediately after the `bb4-gradle` release is tagged. Push to `main` and **wait for CI to finish publishing** the plugin SNAPSHOT. |
   | 2 | Core / mid-tier libraries (`bb4-common`, `bb4-math`, `bb4-xml`, …) | (a) `settings.gradle` → `id 'com.barrybecker4.bb4.settings' version '3.1-SNAPSHOT'`; (b) project `version` in `build.gradle` → `3.1-SNAPSHOT` | Do not reintroduce hard-coded `implementation '…:3.x'` unless temporarily overriding. Do not edit `bb4-gradle`’s catalog pins from these repos. | Only after step 1’s SNAPSHOT is on Central (CI green for `bb4-gradle`, or confirm under the snapshots repo). |
   | 3 | Apps / other consumers | Same `settings.gradle` plugin pin bump (and their own `version` if they version the project). | Same as step 2. | Same as step 2. |

   Example consumer `settings.gradle` pin (the line that must not race ahead of Central):
   ```groovy
   plugins {
       id 'com.barrybecker4.bb4.settings' version '3.1-SNAPSHOT'
   }
   ```

   After `bb4-gradle` publishes a SNAPSHOT, CI should `repository_dispatch` downstream repos so they rebuild with `--refresh-dependencies`. If a consumer was already pointing at the new plugin SNAPSHOT and failed earlier, that dispatch (or a manual re-run) picks it up once the artifact exists.

   **Do not** bump consumer plugin pins in the same push wave as `bb4-gradle`’s first SNAPSHOT publish — wait for the producer CI publish to succeed first.

   #### 6c. Later: bump catalog pins only for new library releases

   When libraries later publish a newer release (e.g. `3.1`), update the matching lines in
   `bb4-gradle/gradle/libs.versions.toml` (`common = "3.1"`, …) and release `bb4-gradle` again so
   `bb4-platform` / `bb4-catalog` advertise those versions. That is a catalog/platform release, not
   part of opening the post-`3.0` SNAPSHOT wave in 6b.
## Working with SNAPSHOTs

**Before** cutting a release, you'll typically work with `-SNAPSHOT` versions for day-to-day
development.

### Publishing a SNAPSHOT

The same `./gradlew publishArtifacts` command works for SNAPSHOTs; they deploy to Central's
maven-snapshots repository (no Portal UI step).

CI automatically publishes SNAPSHOTs on every push to `master` (see `.github/workflows/ci.yml`).

### Consuming a fresh SNAPSHOT

To pick up a freshly published SNAPSHOT in a downstream repo:

```
./gradlew clean build --refresh-dependencies
```

Add `idea` if you want IntelliJ project files regenerated:

```
./gradlew clean build idea --refresh-dependencies
```

Or click "refresh" in IntelliJ's Gradle panel.

## Troubleshooting

### 401 Unauthorized

You're using an old pre-2025 OSSRH token. Regenerate a Portal User Token at
[central.sonatype.com](https://central.sonatype.com).

### 403 Forbidden (snapshot publishing only)

"Enable SNAPSHOTs" isn't turned on for the `com.barrybecker4` namespace.

1. Go to [central.sonatype.com/publishing/namespaces](https://central.sonatype.com/publishing/namespaces)
2. Find `com.barrybecker4`
3. Enable SNAPSHOTs

### 405 Method Not Allowed

Something in `~/.gradle/gradle.properties` still points at the retired `oss.sonatype.org` or
`s01.oss.sonatype.org` hosts. Remove those entries — bb4-gradle automatically uses the correct
Central Portal URLs.

### Deployment status shows FAILED

1. Read the error details in the Portal UI at [central.sonatype.com/publishing](https://central.sonatype.com/publishing)
2. Common issues:
   - Missing or invalid POM metadata (URL, license, SCM, developers)
   - Unsigned artifacts on a release build
   - Invalid GPG signatures — public key not on a keyserver (see [GPG signing setup](#3-gpg-signing-setup))
   - Checksum mismatches
3. **Drop** the failed deployment in the Portal UI
4. Fix the issue locally
5. Re-run `./gradlew clean build publishArtifacts`

For detailed troubleshooting, see:
[bb4-gradle/docs/publishing-sonatype.md](https://github.com/bb4/bb4-gradle/blob/main/docs/publishing-sonatype.md)

## CI-based publishing

The `.github/workflows/ci.yml` workflow in each bb4 repo automatically:
- Builds and tests on every push and PR
- Publishes SNAPSHOTs to Central on pushes to `master`
- Notifies downstream repos to rebuild when a SNAPSHOT is published

Release builds (non-SNAPSHOT versions) must still be published manually with
`./gradlew publishArtifacts` (credentials + GPG on your machine).

## Contact

Contact barrybecker4<at>gmail.com with questions or comments.
