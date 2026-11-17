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
- Publishing to the Central Portal's staging API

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

**Do not start with `bb4-gradle` when library versions are changing.** That repo publishes the Gradle plugins *and* the `bb4-platform` / `bb4-catalog` artifacts, which pin versions of the published bb4 libraries (`bb4-common`, `bb4-math`, `bb4-xml`, `bb4-sound`, `bb4-ui`, and the rest) in [`gradle/libs.versions.toml`](https://github.com/bb4/bb4-gradle/blob/main/gradle/libs.versions.toml). Those library artifacts must already be on Maven Central before you bump the catalog pins and release `bb4-gradle`.

Typical order for a coordinated release:

1. **Core libraries** with no other bb4 library dependencies — e.g. `bb4-common`, `bb4-math`, `bb4-xml`, `bb4-expression`, `bb4-A-star` (any order among themselves).
2. **Mid-tier libraries** that depend on those — e.g. `bb4-sound` (→ common), `bb4-ui` (→ common, math), then `bb4-optimization`, `bb4-shortest-paths`, `bb4-imageproc`, and so on.
3. **`bb4-gradle`** — bump any updated library lines in `gradle/libs.versions.toml`, then publish plugins + platform + catalog.
4. **Apps / remaining consumers** that need a new release (many apps are not published to Central).

**Plugin-only `bb4-gradle` changes** (no library version pin bumps) can release `bb4-gradle` alone without waiting on library releases.

Libraries can build and publish against a local sibling checkout of `bb4-gradle` via `includeBuild`, so you do not need a new Central release of the plugins before cutting library releases.

### Steps to release a single repo

1. **Update version** — drop the `-SNAPSHOT` suffix from `version` in `build.gradle`:
   ```groovy
   version = '2.1.0'  // was '2.1-SNAPSHOT'
   ```

2. **Update dependencies** (for downstream repos) — bump the plugin versions and any
   `implementation 'com.barrybecker4:bb4-xxx:...'` dependencies to already-released versions
   of upstream libraries:
   ```groovy
   plugins {
       id 'com.barrybecker4.bb4.scala-library' version '2.1.0'
       id 'com.barrybecker4.bb4.publish' version '2.1.0'
   }
   
   dependencies {
       implementation 'com.barrybecker4:bb4-common:2.1.0'
   }
   ```

3. **Build locally** — verify everything compiles and tests pass:
   ```
   ./gradlew clean build
   ```

4. **Publish to staging** — upload artifacts to the Central Portal's staging API:
   ```
   ./gradlew publish
   ```
   
   **Important**: This only uploads the artifacts. The deployment will **not** appear in the Portal
   yet — you must complete the next step.

5. **Promote staging to Portal** — from the **same machine/IP** you just published from, run:
   ```bash
   TOKEN_USER=$(grep -E '^ossrhToken=' "$HOME/.gradle/gradle.properties" | cut -d= -f2-)
   TOKEN_PASS=$(grep -E '^ossrhTokenPassword=' "$HOME/.gradle/gradle.properties" | cut -d= -f2-)
   AUTH=$(printf '%s:%s' "$TOKEN_USER" "$TOKEN_PASS" | base64 | tr -d '\n')
   curl -sS -w "\nHTTP:%{http_code}\n" -X POST \
     "https://ossrh-staging-api.central.sonatype.com/manual/upload/defaultRepository/com.barrybecker4?publishing_type=user_managed" \
     -H "Authorization: Bearer ${AUTH}" \
     -H "accept: */*" \
     -d '' -4
   ```
   
   Expect `HTTP:200`. This makes the deployment visible in the Portal UI.<br>
   Note: the -4 param at the end is to make it use ipv4 instead of ipv6 because gradle used ipv4 when publishing.

6. **Publish in Portal UI**:
   - Go to [central.sonatype.com/publishing](https://central.sonatype.com/publishing)
   - Refresh until your deployment shows status **VALIDATED**
   - If status is **FAILED**, see [Troubleshooting](#troubleshooting) below
   - Click **Publish**

7. **Verify release is live** — wait roughly 2–10 minutes, then confirm the artifact appears at
   [search.maven.org](https://search.maven.org). Search for `com.barrybecker4:<artifact>:<version>`.
   
   Unlike a SNAPSHOT, a published release **cannot** be changed or removed.

8. **Commit release and bump version** — commit the release version, tag it, then bump to the next development version:
   ```
   git add build.gradle
   git commit -m "Release 2.1.0"
   git tag v2.1.0
   ```
   
   Now bump the version for the next development cycle. Edit `build.gradle`:
   ```groovy
   version = '2.2.0-SNAPSHOT'
   ```
   
   Commit and push both commits with tags:
   ```
   git commit -am "Bump version to 2.2.0-SNAPSHOT"
   git push origin master --tags
   ```

## Working with SNAPSHOTs

**Before** cutting a release, you'll typically work with `-SNAPSHOT` versions for day-to-day
development.

### Publishing a SNAPSHOT

The same `./gradlew publish` command works for SNAPSHOTs, and they go to Central's snapshot
repository. **No manual promotion step is needed** for SNAPSHOTs.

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

### Deployment not appearing in Portal ("No Components Found")

You skipped step 5 (the promote curl command). The staging API doesn't know when a deployment is
"done" until you call the promote endpoint. Re-run the curl command from step 5.

### Deployment status shows FAILED

1. Read the error details in the Portal UI at [central.sonatype.com/publishing](https://central.sonatype.com/publishing)
2. Common issues:
   - Missing or invalid POM metadata (URL, license, SCM, developers)
   - Unsigned artifacts on a release build
   - Invalid GPG signatures — public key not on a keyserver (see [GPG signing setup](#3-gpg-signing-setup))
   - Checksum mismatches
3. **Drop** the failed deployment in the Portal UI
4. Fix the issue locally
5. Re-run `./gradlew clean build publish` and the promote curl

For detailed troubleshooting, see:
[bb4-gradle/docs/publishing-sonatype.md](https://github.com/bb4/bb4-gradle/blob/main/docs/publishing-sonatype.md)

## CI-based publishing

The `.github/workflows/ci.yml` workflow in each bb4 repo automatically:
- Builds and tests on every push and PR
- Publishes SNAPSHOTs to Central on pushes to `master`
- Notifies downstream repos to rebuild when a SNAPSHOT is published

Release builds (non-SNAPSHOT versions) must still be published manually following the steps above,
as they require the manual promotion step and Portal UI approval.

## Contact

Contact barrybecker4<at>gmail.com with questions or comments.
