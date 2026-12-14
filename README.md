# FFmpegKit (community rebuild)

> A community-maintained rebuild of [`arthenica/ffmpeg-kit`](https://github.com/arthenica/ffmpeg-kit) for **Android** and **iOS**.

## Table of contents

- [About](#about)
- [Usage](#usage)
  - [iOS (CocoaPods)](#ios-cocoapods)
  - [iOS (Swift Package Manager)](#ios-swift-package-manager)
  - [Android (Gradle)](#android-gradle)
  - [React Native](#react-native)
- [Packages](#packages)
- [Package size](#package-size)
- [Releasing](#releasing)

## About

The original [`ffmpeg-kit`](https://github.com/arthenica/ffmpeg-kit) by Arthenica has been **officially retired** — the project is no longer maintained and all of its previously released prebuilt binaries are being removed from the package registries.

Because our applications still depend on it, this repository **rebuilds and republishes** the binaries so they remain installable.

A few important notes:

- **No GPL builds.** To avoid `GPL` licensing obligations, no `GPL`-licensed libraries (e.g. `x264`, `x265`, `xvidcore`, `vid.stab`) are enabled and no `-gpl` packages are published. Everything here is built under `LGPL v3.0`.
- **FFmpeg version.** Currently built against **FFmpeg 9.0**. Earlier lines (**8.1**, **7.1**, **6.0**) remain available as pinned / LTS releases.
- **Platforms.** Only **Android** and **iOS** are supported and published.

## Usage

Replace `min` with whichever package (`min`, `https`, `audio`, `video`, `full`) you need.
For the full API (running commands, sessions, callbacks, FFprobe, etc.) see the per-platform guides.

### iOS (CocoaPods)

```ruby
# Podfile
pod 'ffmpeg-mobile-min', '~> 9.0'
# pod 'ffmpeg-mobile-https', '~> 9.0'
# pod 'ffmpeg-mobile-audio', '~> 9.0'
# pod 'ffmpeg-mobile-video', '~> 9.0'
# pod 'ffmpeg-mobile-full',  '~> 9.0'
```

### iOS (Swift Package Manager)

Each package has its own repository: `ffmpeg-kit-spm-min`, `ffmpeg-kit-spm-https`, `ffmpeg-kit-spm-audio`, `ffmpeg-kit-spm-video` and `ffmpeg-kit-spm-full`. Add only one of them. In Xcode use **File → Add Package Dependencies…**, or in `Package.swift`:

```swift
dependencies: [
  .package(url: "https://github.com/maitrungduc1410/ffmpeg-kit-spm-min", from: "9.0.2"),
],
targets: [
  .target(
    name: "MyTarget",
    dependencies: [.product(name: "FFmpegKit", package: "ffmpeg-kit-spm-min")]
  ),
]
```

Then `import ffmpegkit`. The packages have the same version numbers as the pods.

See [`apple/README.md`](apple/README.md) for the iOS API.

### Android (Gradle)

Published to Maven Central under the `io.github.maitrungduc1410` group.

```groovy
dependencies {
    implementation 'io.github.maitrungduc1410:ffmpeg-kit-min:9.0.2'
    // implementation 'io.github.maitrungduc1410:ffmpeg-kit-https:9.0.2'
    // implementation 'io.github.maitrungduc1410:ffmpeg-kit-audio:9.0.2'
    // implementation 'io.github.maitrungduc1410:ffmpeg-kit-video:9.0.2'
    // implementation 'io.github.maitrungduc1410:ffmpeg-kit-full:9.0.2'
}
```

See [`android/README.md`](android/README.md) for the Android API.

### React Native

For React Native apps, use the **[`@mtd1410/react-native-ffmpegkit`](react-native/README.md)** package. It is built
for the **New Architecture** (TurboModule + Codegen) and wraps the same prebuilt binaries published here.

```sh
npm install @mtd1410/react-native-ffmpegkit
```

```js
import { FFmpegKit, ReturnCode } from '@mtd1410/react-native-ffmpegkit';

FFmpegKit.execute('-i file1.mp4 -c:v mpeg4 file2.mp4').then(async (session) => {
  const returnCode = await session.getReturnCode();

  if (ReturnCode.isSuccess(returnCode)) {
    // SUCCESS
  }
});
```

See [`react-native/README.md`](react-native/README.md) for installation, selecting a package variant,
and the full JavaScript API usage.

> Use the latest published version; the examples above may not reflect the most recent release.

## Packages

There are five packages, each enabling a different set of external and system libraries. Pick the smallest one that includes the features you need.

<table>
<thead>
<tr>
<th align="center"></th>
<th align="center"><sup>min</sup></th>
<th align="center"><sup>https</sup></th>
<th align="center"><sup>audio</sup></th>
<th align="center"><sup>video</sup></th>
<th align="center"><sup>full</sup></th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><sup>external libraries</sup></td>
<td align="center">-</td>
<td align="center"><sup>openssl</sup></td>
<td align="center"><sup>lame</sup><br><sup>libilbc</sup><br><sup>libvorbis</sup><br><sup>opencore-amr</sup><br><sup>opus</sup><br><sup>shine</sup><br><sup>soxr</sup><br><sup>speex</sup><br><sup>twolame</sup><br><sup>vo-amrwbenc</sup></td>
<td align="center"><sup>dav1d</sup><br><sup>fontconfig</sup><br><sup>freetype</sup><br><sup>fribidi</sup><br><sup>kvazaar</sup><br><sup>libass</sup><br><sup>libiconv</sup><br><sup>libtheora</sup><br><sup>libvpx</sup><br><sup>libwebp</sup><br><sup>snappy</sup><br><sup>zimg</sup></td>
<td align="center"><sup>dav1d</sup><br><sup>fontconfig</sup><br><sup>freetype</sup><br><sup>fribidi</sup><br><sup>kvazaar</sup><br><sup>lame</sup><br><sup>libass</sup><br><sup>libiconv</sup><br><sup>libilbc</sup><br><sup>libtheora</sup><br><sup>libvorbis</sup><br><sup>libvpx</sup><br><sup>libwebp</sup><br><sup>libxml2</sup><br><sup>opencore-amr</sup><br><sup>openssl</sup><br><sup>opus</sup><br><sup>shine</sup><br><sup>snappy</sup><br><sup>soxr</sup><br><sup>speex</sup><br><sup>twolame</sup><br><sup>vo-amrwbenc</sup><br><sup>zimg</sup></td>
</tr>
<tr>
<td align="center"><sup>android system libraries</sup></td>
<td align="center" colspan=5><sup>zlib</sup><br><sup>MediaCodec</sup></td>
</tr>
<tr>
<td align="center"><sup>ios system libraries</sup></td>
<td align="center" colspan=5><sup>bzip2</sup><br><sup>AudioToolbox</sup><br><sup>AVFoundation</sup><br><sup>iconv</sup><br><sup>VideoToolbox</sup><br><sup>zlib</sup></td>
</tr>
</tbody>
</table>

- On `iOS`, `iconv` is provided by the system, so `libiconv` listed above applies to the `Android` builds only.

## Package size

Approximate size **each variant adds to your app** per platform and FFmpeg version. Pick the smallest variant that has the features you need. Numbers are uncompressed unless noted.

> Measurement basis — Android: per-ABI native libs from the `.aar` (`arm64-v8a`); iOS: `.xcframework` device slice (`arm64`). Your final app-download size after store compression/thinning will be smaller.

> See more here: https://github.com/maitrungduc1410/ffmpeg-kit/releases

### Android

| Variant | v6.0.6 | v7.1.5 | v8.1.2 | v9.0.2 |
| ------- | -----: | -----: | -----: | -----: |
| `min`   | 13.4 MB | 14.3 MB | 14.7 MB | 14.8 MB |
| `https` | 15.5 MB | 16.4 MB | 16.9 MB | 17 MB |
| `audio` | 18.4 MB | 19.3 MB | 19.7 MB | 19.8 MB |
| `video` | 21.6 MB | 22.5 MB | 23 MB | 23 MB |
| `full`  | 25.4 MB | 26.2 MB | 26.7 MB | 26.8 MB |

### iOS

| Variant | v6.0.6 | v7.1.5 | v8.1.2 | v9.0.2 |
| ------- | -----: | -----: | -----: | -----: |
| `min`   | 68 MB | 72.8 MB | 75.2 MB | 77.7 MB |
| `https` | 78.2 MB | 82.9 MB | 85.5 MB | 88.3 MB |
| `audio` | 76.3 MB | 81 MB | 83.4 MB | 86.1 MB |
| `video` | 91.9 MB | 96.4 MB | 98.8 MB | 102 MB |
| `full`  | 109 MB | 113 MB | 116 MB | 120 MB |

## Releasing

> For maintainers. The platform builds run automatically on push (`android build scripts` / `ios build scripts`) and upload their artifacts. Releasing is a separate, **manual** step that reuses those artifacts — nothing is rebuilt.

Run **Actions → `publish` → Run workflow** and set:

- `release_version` — e.g. `6.0.6` (used for the release tags, the CocoaPods version, and the Maven version).
- `publish_ios` / `publish_android` — toggle either platform on/off.
- `publish_spm`: publish the Swift packages from the `ios-<version>` release. Untick it for an Android-only run. With `publish_ios` off it adds SwiftPM to a version that is already released (e.g. `6.0.6`).
- `ios_build_run_id` / `android_build_run_id` — optional; leave blank to use the latest successful build on `main`, or pin a specific build run to publish from.
- `source_repo` — optional; `owner/repo` to pull the prebuilt artifacts from instead of this repo (e.g. a clone repo where CI runs the long builds, so the main repo only spends quota on publishing). Requires a `CLONE_REPO_TOKEN` secret — a PAT that can read that repo's Actions (a classic PAT with `public_repo`, or a fine-grained PAT created under the source repo's owner with Actions: Read). Leave blank to use this repo.

What it does:

- **GitHub Releases** — iOS xcframework zips on tag `ios-<version>` (consumed by CocoaPods), Android `.aar`s on tag `android-<version>` (direct-download mirror).
- **CocoaPods** — pushes the five `ffmpeg-mobile-*` podspecs to trunk.
- **Swift Package Manager**: uploads one zip per xcframework to `ios-<version>` and commits a generated `Package.swift` (see [`spm/`](spm/)) to each `ffmpeg-kit-spm-<variant>` repository, tagged `<version>`. The newest version goes to `main`, an older line to a `<major>.x` branch. Published tags and zips are never replaced, because SwiftPM pins their checksums.
- **Maven Central** — publishes the five `io.github.maitrungduc1410:ffmpeg-kit-*` artifacts.

Required repository secrets: `COCOAPODS_TRUNK_TOKEN` (iOS), `SPM_REPOS_TOKEN` (see [Creating `SPM_REPOS_TOKEN`](#creating-spm_repos_token)) and `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`, `GPG_SIGNING_KEY`, `GPG_SIGNING_KEY_ID`, `GPG_SIGNING_PASSWORD` (Android). Optionally `CLONE_REPO_TOKEN` when `source_repo` is used. npm needs no secret: it uses [trusted publishing](https://docs.npmjs.com/trusted-publishers), configured on npmjs.com for this repository and `publish.yml` (enable **Allow npm dist-tag** for `npm_tag_only`).

### Creating `SPM_REPOS_TOKEN`

The `publish-spm` job pushes commits and tags to the `ffmpeg-kit-spm-*` repositories. The default `GITHUB_TOKEN` only works on this repository, so the job needs a personal access token:

1. Create the five repositories if they don't exist yet: `ffmpeg-kit-spm-min`, `ffmpeg-kit-spm-https`, `ffmpeg-kit-spm-audio`, `ffmpeg-kit-spm-video`, `ffmpeg-kit-spm-full` (public, they can be empty).
2. On GitHub: avatar → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. **Resource owner**: the account that owns the repositories. **Repository access**: **Only select repositories**, then pick the five `ffmpeg-kit-spm-*` repositories.
4. **Permissions** → **Repository permissions** → **Contents**: **Read and write**. Nothing else (Metadata: Read is added automatically).
5. Pick an expiration, generate the token and copy it.
6. In this repository: **Settings** → **Secrets and variables** → **Actions** → **New repository secret** (or edit the existing one), name `SPM_REPOS_TOKEN`, paste the token.

When the token expires, `publish-spm` fails in the "commit and tag the package repository" step at `git clone` with an authentication error. Regenerate it on the same page (**Regenerate token**) and update the secret. If you add a repository later, edit the token's repository access to include it.
