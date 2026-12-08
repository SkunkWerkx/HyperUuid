# Changelog

All the packages in this repository — the `hyperuuid` crate, the C#, Java, Go, Python, Ruby,
PHP, Swift, TypeScript and R bindings, and the C and C++ archives — share one coordinated version, so one changelog covers
all of them. Each entry marks which packages it actually affects.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **PHP — thread-safe (ZTS) builds.** Every platform and minor now ships a ZTS zip beside the
  NTS one, 36 in all, for FrankenPHP, Apache's threaded MPMs and thread-safe Windows PHP; PIE
  picks the one matching the PHP it installs into, and `composer.json` declares
  `support-zts`. On a ZTS PHP the extension loads from php.ini only (the `extension=` line PIE
  writes): a `dl()` there stops the script with a warning naming that line. NTS is unchanged.
  *(PHP)*
- **TypeScript — `bun add` is a tested install.** On every OS the consumer tests install the
  package with Bun, run it under Node and hold each package's integrity to npm's lock.
  *(TypeScript)*

### Changed

- **Go — the core is translated with wasm2go's `-unsafe`,** the same as HyperCast and HyperTabular.
  Against the same wasm translated without it, `NewV5String` is 15% faster, the other single calls
  are level, and **the batches lose about 3%** (`NewV7BatchAt(1000)` 2.92 against 2.83 µs, each
  fill 2.15 against 2.10), a loss taken so the three libraries translate their cores the same way.
  Every memory access is still bounds-checked, which `go/internal/core/bounds_test.go` now pins, and
  the whole suite runs on s390x under QEMU to prove the big-endian path. *(Go)*
- **The JavaScript toolchain is Bun.** Every dependency tree here (`typescript/`, its browser
  smoke and consumer-test harness, `ruby/wasm-smoke/`) is locked by `bun.lock` and installed with
  `bun install --frozen-lockfile`, and CI, the local loop and Dependabot follow. Bun packs the
  npm tarballs too, with no Node set up, and CI's native addon builds run the napi CLI on it. npm keeps `npm publish`, the path to OIDC trusted
  publishing and provenance that Bun lacks, and the consumer scenarios that install as an npm
  user does. Node still runs the suite, and the packages install from npm with either tool.
- **TypeScript — the Node floor is 22.14 (`^22.14.0 || >=23.6.0`), up from 22.13.** The
  addon now builds against Node-API 10, the first releases with it, and so takes Node-API 8's
  type tags: a method called on another class's instance is refused by Node itself before the
  native cast. Node 22.13.x and 23.5.x no longer install it (`EBADENGINE` under
  engine-strict); 23 is past end of life, and 22.14 shipped in February 2025. Bun is
  unchanged. *(TypeScript)*

### Fixed

- **R — the constants document their value.** `uuid_nil`, `uuid_max`, `uuid_namespaces` and
  `uuid_v7_max_batch` each have a Value section, and the package description spells out its
  acronyms and cites RFC 9562 in CRAN's reference form. *(R)*
- **Ruby — `require "hyperuuid"` is silent under `ruby -w`.** 1.1.0 printed "method
  redefined; discarding old new_v4" and "previous definition of new_v4 was here" for each of
  the thirteen `Runtime` doors whenever the Magnus extension loaded, 26 lines on every require
  with warnings on: the Fiddle definitions sat on `Runtime`'s singleton class, where the
  extension then defined its own. They now live in `Runtime::FiddleBackend`, a module
  `Runtime` extends, so the extension's definitions go in front of them through the ancestor
  chain and nothing is redefined. Method lookup and both backends' behaviour are unchanged;
  `spec/native_backend_spec.rb` runs a `-w` require and requires an empty stderr. *(ruby)*

## [1.1.0] — 2026-11-01

### Security

- **Python — PyPI shows a change of provenance on 1.0.0.** Its 25 wheels were uploaded by a
  one-off workflow, `pypi-recovery.yml`, not by `release.yml` as every earlier release was.
  `release.yml` at `v1.0.0` calls `pypa/gh-action-pypi-publish` from inside the Forge's
  `publish-pypi` composite action, and nested there the action cannot find its own container
  image (the runner leaves `github.action_repository` empty, actions/runner#2473), so the
  release's PyPI upload failed before sending anything. The recovery workflow uploaded the same
  bytes the `v1.0.0` tag run had packed and attested, after the same checks the release runs:
  the inventory, every wheel's build provenance and the release attestation. Only the workflow
  named in the wheels' PEP 740 publish attestations differs, and a tag's workflow cannot be
  replaced, so PyPI flags 1.0.0 (`release.yml` → `pypi-recovery.yml`) and will flag the next
  release once more, the other way, when `release.yml` uploads again (below). Every wheel still
  verifies from the tag:
  `gh attestation verify <wheel> --repo SkunkWerkx/HyperUuid --source-ref refs/tags/v1.0.0
  --predicate-type https://github.com/SkunkWerkx/.github/predicates/release/v1`. *(Python)*

### Added

- **Java runs on JDK 21.** The jar is multi-release: its base reaches the core through
  JNI, from a library built from the core for every platform, and JDK 25+ keeps FFM. The API
  and exceptions are the same on both, with two exceptions: the load failure's message and
  cause name the path's own library, and a fill above 64 KiB can throw `OutOfMemoryError` on
  JNI. A `null` argument is a `NullPointerException` naming the parameter on both. *(Java)*
- **Python: a source distribution.** `hyperuuid-<version>.tar.gz` now ships with the wheels,
  so where no wheel fits, pip falls back to building from source (Rust 1.89 or newer and a
  C linker); CI proves that build on x86-64 glibc 2.17 and musl. Attested like the wheels.
  *(PyPI)*
- **C: one archive per platform on the GitHub Release.** `hyperuuid-<version>-<rid>.tar.gz`
  (`.zip` on Windows) for the eight desktop RIDs, android-arm64, android-x64, iOS, the iOS
  simulator, Mac Catalyst on both architectures, and wasi-wasm32 (the Apple mobile and
  WebAssembly ones static only):
  the generated header, the shared and static libraries (Windows adds the DLL's import
  library), `hyperuuidConfig.cmake` for `find_package` and `FetchContent`, and `hyperuuid.pc`
  for pkg-config, every path relative so an archive works wherever it is unpacked. The static
  library needs nothing past the C runtime. Packed and attested at the tag from the CI run's
  attested libraries and named in the release attestation; CI builds a consumer against each
  desktop archive through CMake and pkg-config, shared and static, and against the Apple
  mobile ones on a Mac (an iOS device link, the simulator, Mac Catalyst). *(C)*
- **C++: `hyperuuid.hpp` in every C archive.** A header-only C++23 binding over the C header,
  linked against the same targets: `std::expected<T, hyperuuid::errc>` from every generating
  call (`errc` is a `std::error_code` enum), a `uuid` value type with `parse`, `to_string` and
  ordering, `std::chrono` overloads for v7 and timestamps, `std::span` fills, the SQL Server
  order and inspection in either layout, and the RFC namespaces. CI builds and runs a C++
  consumer beside the C one on every desktop archive and the Apple mobile ones. *(C++)*
- **Core on big-endian.** CI runs the core's test suite, conformance corpus included, on
  s390x under QEMU. *(repository only)*
- **A TypeScript binding for Node and Bun, on npm as `@skunkwerkx/hyperuuid`.** A Node-API addon built
  with napi-rs, the core linked into the `.node` file, published as eight platform packages
  (`@skunkwerkx/hyperuuid-<platform>`, one per RID) that the root package picks through
  `optionalDependencies`, so nothing compiles at install. Node 22.13 or newer and Bun, CommonJS
  and ESM, ids in and out as strings or 16-byte `Uint8Array`s, and the doors every binding
  has: v4, v5 and v7, v7 batches and buffer fills, the SQL Server order, inspection in either
  layout, and `isAvailable()`/`nativeVersion()`. Where no platform package fits
  (`--omit=optional`, a platform outside the eight) the root falls back to a tenth package,
  `@skunkwerkx/hyperuuid-wasm32-wasip1`, the core built for `wasm32-wasip1` and run through
  `node:wasi`, a plain dependency of the root so it is always installed: the whole suite passes
  on it on Linux x64 (glibc), macOS arm64 and Windows x64, the consumer smoke on Alpine at the
  exact Node floor, 22.13.0, and its browser entry in Chromium. Big-endian hosts (s390x
  under QEMU) are a printed loss: the smoke's checks pass and the process then never exits, the
  runtime reading its reference counts host-endian over little-endian wasm memory.
  Bun 1.4.4 cannot load it and stays on the addon; a panic aborts there rather than being
  caught. The Node floor is the runtime's, `^22.13.0 || >=23.5.0`. *(TypeScript)*
- **An R binding, as the source package `hyperuuid`.** A C shim over the core's C ABI,
  reached through `.Call`, with the core built as a static library from the Rust crates
  vendored into the tarball, so an install needs Rust but no network. Every function is
  vectorised and propagates `NA` element-wise through character, integer, logical and
  `POSIXct` results; arguments and the raw doors are strict and error. R 4.2 or newer.
  *(R)*
- **Release plumbing for npm and CRAN.** The tag run packs, attests and preserves ten npm
  tarballs (the root package, its `optionalDependencies` injected at pack time, the eight
  platform packages and the WebAssembly package, whose runtime dependencies are pinned from the
  lockfile) and the R source tarball; the publish dispatch uploads the npm packages
  through Trusted Publishing, platform packages before the root. No job uploads the R tarball:
  it is submitted to CRAN by hand from the preserved bytes. CI builds the addon on every RID
  and runs its suite on Node there, and on Bun on every RID but win-arm64 and osx-x64 (the
  cross-build leg runs Node alone), runs the suite on the WebAssembly fallback on Linux, macOS
  and Windows and the consumer scenarios against the packed tarballs from a local registry
  (`typescript/consumer-tests/`), and runs `R CMD check --as-cran` on linux-x64,
  linux-arm64, osx-arm64 and win-x64. Dependabot covers the TypeScript binding's npm and
  cargo manifests (the R wrapper crate's only dependency is the core itself at the release
  version, and its lock is derived from `rust/Cargo.lock` by `r/tools/vendor.sh`, never
  committed), and
  `.gitattributes` keeps `r/` and `typescript/` out of the archive Packagist serves.
  *(repository only)*
- **Every binding reports an exhausted v7 stream as its own error.** The core's new
  `NewV7Error::CounterExhausted` (return code 6 over the C ABI) reaches each binding as a
  state error, never as a random source failure, at the single and the batch site alike, with
  the core's message: Python raises `RuntimeError`, Ruby `HyperUuid::CounterExhaustedError`,
  PHP `CounterExhaustedException`, TypeScript an error with code
  `ERR_HYPERUUID_COUNTER_EXHAUSTED`, R a plain error condition, Go `ErrCounterExhausted`, Java
  `IllegalStateException`, C# `InvalidOperationException` (the `Try` forms return false) and
  Swift `UuidGenerator.Error.counterExhausted`. *(C#, Java, Go, Python, Ruby, PHP, Swift,
  TypeScript, R)*
- **Rust — `uuid1` feature.** `From<uuid::Uuid> for Uuid`, `From<Uuid> for uuid::Uuid`,
  `From<&Uuid> for uuid::Uuid` and `==` across the two types, behind an off-by-default feature
  that adds `uuid` 1.29 or newer without its default features. The bodies carry `#[no_panic]`
  and are linked into the no-panic proof. *(Rust)*

### Changed

- **v7 timestamps stop at 9999-12-31T23:59:59.999Z, in both directions.** A version 7 is
  minted with a timestamp up to 253,402,300,799,999 ms, the last instant .NET's `DateTime` and
  Python's `datetime` can name, so every binding's time type states the whole accepted range;
  one millisecond more is the out-of-range error every binding already had for a negative or
  48-bit overflowing value. The version-agnostic timestamp door (`GetTimestamp` and its
  spellings) answers for a version 7 dated past that cap as it answers for a version 6: no
  timestamp. C# and Python used to throw from that door for such a value, since their time types
  stop at 9999; every binding now agrees without an exception. The 48-bit field itself reaches
  10889, so the per-version millisecond reader (`V7UnixMillis` and its spellings) still reads a
  UUID another generator dated past 9999 as the field says. Go's `NewV7AtTime` also guards the
  `time.Time` itself: `time.Time.UnixMilli` wraps silently past the year 292 million, and a date
  in year 584,556,019 used to come back as a valid id stamped 1970-01-01T00:00:00.384Z. Every
  out-of-range message now names the cap; for PHP, whose exceptions are otherwise 1.0's, the
  new wording and the cap are listed under "Differences from 1.0" in `php/README.md`. *(all)*
- **Go — one backend: the core translated to Go source, no cgo, no binary in git.** The Rust
  core built for `wasm32-wasip1` is translated to one Go file by
  [wasm2go](https://github.com/ncruces/wasm2go) and committed as `go/internal/core/core.go`;
  `go generate` in `go/` regenerates it with a pinned rustc (1.99.1, a reproducibility
  constraint) and a 64 KiB guest stack, CI regenerates and diffs it on every push, and
  `prepare-release.yml` regenerates it at the version. cgo, the thirteen committed archives
  under `go/staticlib/`, the `hyperuuid_local` tag and the core freshness check are gone:
  `go get` is the whole install, `CGO_ENABLED=0` is fine, and the module builds for every
  GOOS and GOARCH Go has (a 23-pair cross-compile sweep in CI; iOS and `android/amd64` need
  a C linker because Go's own ports link externally there). The whole suite now runs under
  TinyGo on wasip1 and under stock Go on `js/wasm` and `wasip1/wasm` in CI, beside the
  TinyGo browser page. The core's `random_get` is served from an AES-256-CTR keystream,
  keyed from `crypto/rand` and rekeyed after 1 MiB or one second, where
  `golang.org/x/sys/cpu` reports the CPU features Go's own AES assembly requires (amd64,
  arm64, s390x; never under `purego`, TinyGo or FIPS 140 mode), and from `crypto/rand` per
  call everywhere else; a failed or short read is `ErrRandomSource`, never a UUID.
  `golang.org/x/sys` is the module's second dependency. v7 calls run on one primary instance
  behind its mutex; v4, v5 and inspection run on the primary when its lock is free, else on a
  pooled instance. A v7 batch lives in the primary's guest memory, which grows to the largest
  batch asked for and never shrinks (1 GiB at `MaxV7Batch`, out of reach on 32-bit
  WebAssembly hosts); `NewV5` takes a name of at most `MaxV5Name` bytes (2,147,483,647 on a
  64-bit host) and returns the new `ErrNameTooLong` past it. On the Apple M6 a `NewV4` is 37.0
  ns against `google/uuid`'s 167 and a `NewV7At` 37.3 against 202; the batch of 1000 is 2.84
  µs against the cgo binding's 1.84 on the same machine, the batch loss; the README prints
  the others beside it (2x under contention on Linux arm64, `V7Timestamp` 4.8x behind
  `id.Time()`). *(Go)*
- **R — the wrapper crate depends on the `hyperuuid` crate by exact version, as any
  crates.io consumer does, instead of a copy of `rust/` staged into the package.**
  `tools/vendor.sh` resolves that version from the checkout's `rust/` (a command-line patch,
  never a committed file; it refuses a pin that differs from `rust/Cargo.toml`), vendors the
  core as `cargo package` writes it beside the other crates (15 in `src/rust/vendor.tar.xz`),
  and rewrites the lock offline so it names the crates.io source; the pin is a version file
  `prepare-release.yml` bumps with `DESCRIPTION`. The Rust build is offline from that tarball
  only, and stops without it rather than fetch the published core. The release's R tarball
  check reads the pin and the vendored core's version. `cran-comments.md` states the core's
  `no_std`, allocation-free and panic-free guarantees, and what is left to the binding and
  to R. *(R)*
- **PHP — breaking: the package is a native extension, installed with PIE.**
  <!-- owner's words -->
  `pie install skunkwerkx/hyperuuid` downloads a prebuilt Zend extension, `hyperuuid`, built
  from the core with ext-php-rs, from the GitHub Release: 18 zips, PHP 8.3, 8.4 and 8.5 (NTS
  only) on six platforms (Linux x64 and arm64 on glibc and on musl, macOS arm64,
  Windows x64), each attested and named in the release attestation. `composer require` no
  longer installs it, and no FFI package is kept. `ext-ffi`, `ffi.enable` and preloading,
  `HYPERUUID_NATIVE_LIBRARY` and `HyperUuid::isAvailable()` are gone;
  `extension_loaded('hyperuuid')` is the check. The classes, methods, defaults, exceptions and
  messages are 1.0's otherwise, `==` on two `Uuid`s is still PHP's loose property comparison,
  and a `Uuid` serialized by 1.0 unserializes unchanged (and the other way). Arguments are
  taken as 1.0's userland methods took them: weak-mode callers get PHP's coercion
  (`newV7("1700000000000")` still works), strict callers get the same `TypeError`s, and a
  `DateTimeInterface` whose `getTimestamp()` returns a non-int goes through 1.0's arithmetic.
  What does differ: a call with too many arguments is an `ArgumentCountError` (1.0 ignored the
  extras), and one with too few is worded as for a built-in function; the private `bytes`
  property is untyped and not `readonly` in reflection; and a `DateTimeInterface` past the
  64-bit millisecond range is a `TimestampOutOfRangeException` rather than a `TypeError`. Errors
  name the caller's file and line, and `isRfc()` never matches a version outside 0–15.
  `php/README.md` lists them under "Differences from 1.0". Stubs for IDEs
  and PHPStan are in the repository, in `php/stubs/`. No PHP binary is left in git: `php/src/`
  is gone, and nothing stages one. After every publish,
  `release.yml` has PIE install the release on every platform and minor. *(PHP)*
- **The v7 counter is re-seeded on every new millisecond.** The stream used to be one 26-bit
  counter, seeded once per process and never reset, so two ids revealed how many were minted
  between them, and it wrapped every 67,108,864 UUIDs, rolling a batch's tail a millisecond
  forward and leaving individual calls either side of the wrap in reverse order. Now each
  millisecond holds 2^20 steps, the stream is re-seeded at random whenever a timestamp moves it
  forward (RFC 9562 §6.2 Method 1), a single call takes one step and a batch of n takes ⌈n/64⌉.
  A timestamp up to 11 s behind the stream is clamped onto the stream's millisecond, and a
  millisecond that runs out splits into the next, up to 1000 ms ahead of the supplied
  timestamp; a split that would go further, or past 2^44 − 2, fails with the new
  `NewV7Error::CounterExhausted` (return code 6 over the C ABI) and reserves nothing. The
  layout is untouched and the corpus unchanged. The contract is README "v7 ordering,
  precisely". Targets without 64-bit atomics keep the old never-reset counter. Measured on the
  Apple M6 on 2026-10-27 (Criterion, the same harness against both cores, one process per
  case), the change is level within 1%, and its small losses are these: a single v7 costs
  600.3 ns a call against 600.7 ns before, 592.3 against 592.2 ns on the real clock, and 1000
  singles 590.0 against 585.7 µs (+0.7%); singles from eight contending threads cost 360.5
  against 357.1 ns per call in wall time over the eight (+0.9%); a batch of 1000 costs 18.18
  against 18.08 µs alone (+0.6%) and 13.17 against 13.23 µs per batch in wall time over eight
  threads. The contended figures include the harness's own shared call counter, which all eight
  threads increment, so the cores' own difference under contention is somewhat larger than the
  wall time shows. A single id draws 11 random bytes, the seed, its low counter bits and its
  tail, where it drew 6; the same build drawing 16 cost 720.5 ns single and 511.3 ns contended,
  because on macOS a `getentropy` of 12 bytes or more is slower. The TypeScript and R tables
  were re-measured there; the linux-x64 tables predate the change. *(Rust, and through it every
  binding)*
- **v7 calls more than 11 s behind the stream are no longer ordered.** A timestamp more than
  11 s behind the newest one the stream has reserved at, or past 2^44 − 2, is minted at
  itself, outside the stream: it succeeds, carries its own timestamp exactly, leaves the
  stream alone and is ordered against nothing. Callers who mint for ordering at a fixed
  historic millisecond in a process that has also minted at the present used to get strictly
  increasing ids and now get unordered ones; a batch is still strictly increasing within
  itself. *(Rust, and through it every binding)*
- **Python — the `cp314-cp314t` wheel is gone.** Each platform ships two wheels where it
  shipped three, `cp311-abi3` for CPython 3.11 and newer with the GIL and `cp315-abi3.abi3t`
  for 3.15 and newer with or without it: 17 wheels a release where 1.0.0 had 25. The
  free-threaded 3.14 wheel proved the GIL-free path, and it was bound to one interpreter
  version, too narrow an ABI to carry. Free-threaded 3.14 now gets no wheel, and pip builds
  the sdist (see Added), which a report-only CI job builds and tests there; free-threaded 3.13
  cannot build it, since PyO3 0.30 refuses free-threaded CPython below 3.14. Free-threading
  starts at 3.15. *(Python)*
- **The release flow, after its first run.** `release.yml` uploads the wheels as a step of
  its own `pypi-publish` job again, so their PEP 740 publish attestations name it; the Forge
  commit's step output is `revision`, which clears CodeQL's
  `actions/cache-poisoning/poisonable-step`; and `pypi-recovery.yml` is gone. *(repository only)*
- **Rust, R — minimum Rust is now 1.89** (was 1.85), the floor of current `uuid` 1.x. Source
  installs of the R package and builds from this repository need `rustc` 1.89. *(Rust, R)*
- **C# — .NET 10 is supported, on desktop, server and in the browser.** The package builds
  `net10.0` and `net11.0` from one source, and package validation holds their public APIs
  identical. On .NET 10 it covers Windows, Linux (glibc and musl) and macOS, framework-dependent
  and Native AOT, and Blazor WebAssembly; iOS, Mac Catalyst and Android stay .NET 11 and later,
  and a .NET 10 project for any of them stops at build with the new error `HYPERUUID003`, which
  names the platform.
  `HyperUuid.targets` moves to `build/net10.0/` (and `buildTransitive/net10.0/`), one copy NuGet
  selects for both frameworks. CI runs the suite and the Native AOT smoke test on both
  frameworks on every desktop and musl leg, and a new `test-nuget-package` job proves from the
  packed package that a .NET 10 Native AOT publish links the core in. *(C#)*
- **PHP: the floor is 8.3.** 8.2 reaches end of life on 2026-12-31. A project on 8.2 keeps
  resolving 1.0.x. *(Packagist)*
- **Faster ids on macOS.** The core draws its random bytes from `CCRandomGenerateBytes`,
  Apple's user-space CSPRNG seeded by the kernel, the generator Rust's standard library uses
  on Apple platforms. It replaces a `getentropy` syscall per id: a single v7 on an Apple M6
  went from 594 to 60 ns. iOS, tvOS, watchOS, visionOS and Mac Catalyst already used it through
  `getrandom`. The TypeScript and R tables are re-measured with it: on Node, `newV7()` now beats
  the `uuid` package's `v7()` (2.3x), and R's `uuid_v4()` is 12.7x faster than `uuid`'s
  `UUIDgenerate()`, up from 7.1x. *(core, and every binding on macOS)*
- **C# — the iOS and Mac Catalyst smoke test runs on the SDK's defaults.** Its Mac Catalyst
  build set `Registrar` to `managed-static`, after a Release app on .NET 11's default,
  `trimmable-static`, aborted before `Main`, a fault then put down to the SDK. It was the
  test's own: its code touches no Apple API, so the trimmer dropped the platform assembly the
  runtime calls into at startup, and the iOS device build, linked in CI but never run, dropped
  it as well. One UIKit symbol used in a module initializer, as every real app uses UIKit,
  keeps that assembly and puts UIKit back in the native link, so the hand-added UIKit
  framework is gone too. The package is unchanged. *(repository only)*
- **C# — the benchmarks float to BenchmarkDotNet's prereleases.** 0.15.x, the newest
  stable, knows no runtime past .NET 10 and stops in its SDK validation on net11.0; the 0.16
  previews know .NET 11, and the harness takes them (`*-*`) until 0.16.0 ships stable.
  The harness had stopped there since the C# floor moved to .NET 11, so the C# tables
  predate that move. *(repository only)*
- **Swift — the core comes from the GitHub Release, not from git.** The root `Package.swift`
  names two zips by URL and checksum, the static-library artifact bundle and the XCFramework,
  and SwiftPM downloads them and refuses one whose SHA-256 differs; the 22 committed files
  under `swift/` are gone. Nothing changes in a consumer's manifest. In a checkout, the bundle
  is build output: `.github/scripts/local-core.sh` builds the host's into it, `swift test`
  links it, and `HYPERUUID_LOCAL_CORE` and the Swift core freshness check are gone. *(Swift)*
- **The C header is generated.** `include/hyperuuid.h` comes from `rust/src/ffi.rs`'s doc
  comments through cbindgen, and a test fails when the committed copy differs; the Swift
  bundle carries the same file. The hand-written header it replaces never mentioned return
  code 6. *(repository only)*
- **WebAssembly builds assemble a v7 batch without byte swaps.** WebAssembly has no byte-swap
  instruction, so each item's big-endian stores were chains of shifts and masks; on it, each
  item is now one 8-byte load and two 8-byte stores built in little-endian order. The bytes
  are the same, and every other target keeps the walk it had, which measured faster natively.
  Through the core translated to Go by wasm2go, a batch of 1000 went from 7.7 to 5.4 µs on
  Linux x86-64 and from 7.5 to 5.6 µs on Windows (i9-11900H), and from 2.9 to 2.1 µs on an
  Apple M6. The raw module gains less: in V8 (Node 24) its batch went from 2.65 to 2.11 µs,
  under wasmtime 50 from 13.7 to 13.0 µs. The one loss is the translated core compiled to
  WebAssembly a second time, by Go itself (`GOOS=js`): there the same batch went from 36.0 to
  41.5 µs with the AES stream and from 5.8 to 10.6 µs with no entropy at all. The binding
  takes the OS source there, where its batch is 13.0 µs (11.6 in the spike with the old
  walk). All on the M6, interleaved A/B (`walk-ab.sh`). A test holds the two walks to each other, and the no-panic proof links the
  WebAssembly one on the host (`--cfg hyperuuid_words_walk`), since `no-panic` cannot see an
  aborting panic. *(crate, C# Blazor, Go TinyGo, Swift WebAssembly)*
- **The pull-request board runs only what the pull request could have broken.** The one
  native matrix that built and tested every binding on every host on every push is now one job
  per concern: the Rust core on all seven hosts first, with its export check and the C and C++
  consumers, then one job per host and binding, each binding's suite started only when its
  tree, the core or the workflows changed, after its lint passed once on a Linux arm64 runner.
  A classifier reads the pull request's files and fails closed (an unknown path, an empty list
  or an API failure runs everything), and one aggregate job is the status to read, red when a
  job failed or was skipped while its gate said run. A pull request touching `.github/` runs
  the whole grid: 104 jobs in 19m52, against 84 jobs and 24 min before. The release-mode
  board, on dispatch and on the Monday schedule, is unchanged in coverage, and the Forge's
  release workflows are untouched. The runner labels name the toolchain (`xcode-27`,
  `windows-2025-vs2026`, `windows-11-vs2026-arm`, `ubuntu-26.04` and its arm64 twin), and the
  Go, Swift, Python, Ruby, Java and .NET toolchains the images carry at the pinned versions are
  used as installed. *(repository only)*
- **One dispatch prepares and attests, one tag publishes.** *(repository only)* `prepare-release.yml`
  bumps, dates the CHANGELOG heading, runs the full board, packs every registry input, attests each
  package and the inventory, preserves them for 90 days and commits the staging commit; pushing
  `vX.Y.Z` at it verifies the preserved bytes, signs the release attestation from the tag and
  publishes to the six registries. A retry is the same workflow dispatched at the tag, so the PyPI
  and npm publisher is `release.yml` from 1.1.0 on and never changes again (1.0.0's wheels went up
  from a one-off workflow after the tag run's upload failed, which PyPI shows as a change of
  provenance). `stage-native-binaries.yml` is gone; CodeQL runs on the preparation commit inside
  that run and must leave no open alert before the staging commit exists.

### Fixed

- **The shared library names itself.** On macOS its install name is
  `@rpath/libhyperuuid.dylib`, not the build machine's path, and on Linux and Android its
  soname is `libhyperuuid.so`, so a program linked against it finds it through its rpath or
  the loader's search path. Bindings open it by path and see no difference. *(core)*
- **C# — a Debug Blazor WebAssembly build loads** ([#50](https://github.com/SkunkWerkx/HyperUuid/issues/50)).
  Chromium refused an unstripped Debug build's `dotnet.native.wasm` with "module uses a mix
  of legacy and new exception handling instructions": the package translated the archive's
  legacy exception handling with a `wasm-opt` pass that rides the SDK's post-link step, and the
  SDK skips that step for an unstripped module. The archive no longer needs translating: it is
  built with `-Zbuild-std`, on stable Rust with `RUSTC_BOOTSTRAP=1` for that one build, for
  plain wasm, so it holds no exception-handling instructions and none of the features .NET
  10's toolchain rejects (dotnet/runtime#132858), and the package's `--translate-to-exnref`
  item is gone. The same build is what lets .NET 10 link it, and the archive in the package
  shrinks from 3.3 MB to 265 KB. *(C#)*
- **A v7 batch past 64 MiB of random bytes no longer traps on WASI.** `getrandom` handed
  the host the whole request in one `random_get`, and wasmtime refuses one past 64 MiB, so a
  batch of more than about 11 million v7 ids (a `MAX_BATCH` draws 402 MB) aborted the
  process. The draw now goes a 64 KiB chunk at a time on WASI; every other target is
  unchanged. *(Rust, the Ruby and Swift WebAssembly builds, which link its
  `wasm32-wasip1` archive, and Go, whose core is that build translated)*

## [1.0.0] — 2026-10-25

The first stable release. Every package's public API and the platforms in the README's
[Platform support](README.md#platform-support) table are now a commitment under Semantic
Versioning: breaking or dropping either takes a new major version. To get there, what was
deprecated or never used goes (Java's GraalWasm backend, Go's `ErrNativeUnavailable`, Swift's
`NativeLibraryError`, Ruby's 0.3.0 aliases, Python's `BACKEND`), reading the core's version
can no longer fail in Go or Swift, Rust's `Timestamp::from_unix` rejects an invalid
subsecond, and every shipped file verifies from the release tag alone.

### Added

- **A core freshness check for the Go, Swift and PHP suites.** Outside CI they link the
  binaries committed under `go/staticlib`, `swift/HyperUuidCore.artifactbundle` and
  `php/src/native`, which are refreshed only at release, so a suite run after a core change
  tested the core as it was at the last staging. Each suite now finds the commit that staging
  was built from and, when `rust/` differs from it, stops (Go and PHP) or fails a named test
  (Swift) with the command that runs it against the checkout's own core. CI, the local-core
  switches, a tree holding freshly written binaries and a checkout without the history skip
  it. `.github/scripts/local-core.sh` finds the Forge at `../HyperForge` when `../.github` is
  not there. *(repository only)*

### Changed

- **Swift — `UuidGenerator.nativeVersion()` does not throw.** It declared
  `throws` and never threw, since the core is linked in. The generators keep `throws`: they
  report a random source failure or a timestamp out of range. *(Swift)*
- **Breaking — Go: `NativeVersion()` returns a `string`.** It returned `(string, error)`,
  and the error was always nil: the core is linked into the binary, so reading its version
  cannot fail. It now matches HyperCast's and HyperTabular's `NativeVersion()`. *(Go)*
- **Rust — `Timestamp::from_unix` returns `Option<Timestamp>`.** Nanoseconds must be
  below one billion; an invalid subsecond component is rejected rather than
  creating unequal timestamps for the same instant. Millisecond construction
  (`Timestamp::from_unix_millis`) stays infallible, and generated UUID bytes are
  unchanged. *(Rust)*
- **C# — `HyperUuid.targets` no longer lists an `EmccExportedFunction` per entry point.** The
  `NativeFileReference` is the whole Blazor WebAssembly wiring: the SDK's generated pinvoke
  table calls each native function by symbol, so the link resolves them against the archive
  and `LibraryImport("*")` reaches them through that table. The smoke test calls all thirteen
  entry points with the list gone (on SDK 11.0.100-rc.2) and fails at the link with the
  archive unlinked, so the list was dead weight. `uuid_variant` was never listed, to keep it
  clear of Emscripten's libuuid JavaScript stub; now nothing is. *(C#)*
- **The release is two acts at one tag, and every shipped file verifies from the tag.**
  Pushing `vX.Y.Z` packs every registry input, attests each package and the release as a
  whole, preserves the bytes and plans every upload without publishing; a dispatch of
  `release.yml` with `prepared_run_id` publishes from the preserved bytes through what was
  the recovery path. The release attestation is one statement signed at the tag whose
  subjects are every registry package and every native library committed for Go, Swift and
  PHP, and whose predicate is the release inventory, so
  `gh attestation verify <file> --repo SkunkWerkx/HyperUuid --source-ref refs/tags/vX.Y.Z
  --predicate-type https://github.com/SkunkWerkx/.github/predicates/release/v1` answers for
  any of them, including the wheels and the committed natives that build provenance alone
  tied to the preparation commit on master (#35). The GitHub Release notes come from this
  file's section for the version plus the verification commands, and a tag whose CHANGELOG
  lacks the section is refused before anything publishes. The job bodies of `release.yml`,
  `prepare-release.yml`, `stage-native-binaries.yml` and every static check in `ci.yml`
  moved to the Forge (`SkunkWerkx/.github`, called at master, composite actions where the
  repository's own identity signs or publishes), with this repository described to it by
  `.github/hyper.json` and `.github/scripts/abi_probe.c`. Dependabot bumps every ecosystem in
  one monthly pull request, every third-party action is pinned to a commit, and CodeQL runs
  weekly. *(repository only)*
- **C# — .NET 11 is the floor.** The package targets `net11.0` and nothing older, on every
  platform: the native ones, which took net10.0 until now, as well as Blazor WebAssembly,
  which was .NET 11 and later already. `HyperUuid.targets` moves from `build/` to
  `build/net11.0/` (and `buildTransitive/net11.0/`), so NuGet refuses the package to an
  older project at restore (NU1202) instead of restoring it and gating the WebAssembly
  wiring on the consumer's framework; that gate, and its `HYPERUUID001` warning, are gone.
  The smoke tests follow (`net11.0-ios`, `net11.0-maccatalyst`), and CI's Apple job runs on
  the `xcode-27` image, which the .NET 11 iOS and Mac Catalyst workloads require. .NET 11
  reaches GA in November 2026. *(C#)*

- **PHP — no API or behaviour change.** The package reaches 1.0.0 as 0.9.0 left it; its
  committed libraries are restaged from this release's core, and the release attestation
  names each one. *(PHP)*

### Removed

- **Java — the GraalWasm backend.** The jar no longer carries the core a second time as a
  `wasm32-wasip1` module, and `UuidGenerator.backend()`, `BACKEND_PROPERTY`, the
  `hyperuuid.backend` property and the fall-back to the module on a platform without a
  native build are gone: the binding is FFM downcalls into the bundled library, and a JVM
  on a platform the jar has no build for has no core. It never ran Java in a browser, no
  consumer asked for it, and replaying the suite through GraalWasm's interpreter on every
  CI leg had become the longest step in each. `cargo wasm-module` and the `wasm32-wasip1`
  export flags leave `rust/.cargo/config.toml` with it, as do `./gradlew testWasm`,
  `-Pwasm` on the JMH and Native Image smoke tasks, and the GraalWasm rows of the Java
  README's tables. *(Java)*
- **Go — `ErrNativeUnavailable`.** Deprecated and never returned since the core was linked
  into every binary. *(Go)*
- **Swift — `NativeLibraryError`.** Deprecated, case-less and never thrown since the core was
  linked into the executable on every platform. `UuidGenerator.isAvailable` stays, always
  `true`, as the probe every binding has under that name. *(Swift)*
- **Ruby — `HyperUuid::Runtime::RandomSourceError` and
  `HyperUuid::Runtime::TimestampOutOfRangeError`.** The aliases kept for code written against
  0.3.0 and earlier; rescue `HyperUuid::RandomSourceError` and
  `HyperUuid::TimestampOutOfRangeError`. `HyperUuid::BACKEND` stays. *(Ruby)*
- **Python — `hyperuuid.BACKEND`.** It was always `"native"`, the only backend, so it told a
  caller nothing; `hyperuuid.native_version()` still names the loaded core. *(Python)*

### Fixed

- **Rust — `ParseUuidError` implements `core::error::Error`**, so ordinary UUID
  parsing composes with `?` into a boxed standard error, including without `std`. *(Rust)*
- **Java — `UuidGenerator.isAvailable()` answers `false` when the core cannot load, rather
  than throwing.** Every door wrapped the load failure (the jar carrying no core for the
  platform, or native access denied with `--illegal-native-access=deny`) in an
  `AssertionError`, which the probe did not catch, so it threw instead of answering, and the
  generating methods threw that wrapper instead of the documented
  `ExceptionInInitializerError` and then `NoClassDefFoundError`. The load failure now passes
  through unwrapped, and a test runs a JVM with no core on its classpath to pin both. *(Java)*

## [0.9.0] — 2026-10-20

Consumer feedback from Norse Architecture's Blazor WebAssembly integration, and two breaking
changes that make this a minor release: SQL Server order is now an RFC 9562 version 8, the
version the RFC gives any byte order but its own, and version 6 is gone. HyperUuid now covers
v4, v5, v7, and v8 as the SQL Server order of a v7. Python gains free-threaded wheels.

### Upgrade note

A v7 converted to SQL Server order by 0.8.x is not one 0.9.0 reads. `FromSqlOrder` refuses it,
and the SQL Server layout reads answer version 0 with no timestamp. A stored column needs a
one-off rewrite of one nibble per value: the wire octet 7's top nibble goes from 7 to 8, and the
other 15 bytes stay as they are. In T-SQL, where that octet is the 8th byte of the
`uniqueidentifier`'s binary form:

```sql
UPDATE t SET id = CAST(
    SUBSTRING(CAST(id AS binary(16)), 1, 7)
    + CAST((CAST(SUBSTRING(CAST(id AS binary(16)), 8, 1) AS tinyint) & 0x0F) | 0x80 AS binary(1))
    + SUBSTRING(CAST(id AS binary(16)), 9, 8) AS uniqueidentifier);
```

Code calling the conversions gains an error path: they now refuse a value of the wrong version
(the entry under Changed has each binding's error). The two C-ABI conversion exports return
`int32_t` where they returned `void`. Code calling a v6 API has no 0.9.0 replacement for it;
new IDs come from v7 (see Removed).

### Removed

- **Breaking — UUID version 6.** Every v6 API is gone from every binding: generation (single,
  batch, at a timestamp, byte fills), the v6 timestamp readers, and the v6 SQL Server
  conversions, along with their six C-ABI exports and `corpus/v6_layout.json`. RFC 9562 keeps v6
  for systems that already speak v1, and says "Systems that do not involve legacy UUIDv1 SHOULD
  use UUIDv7 (Section 5.7) instead" (§5.6); v7 sorts the same way and carries a counter v6
  lacks. A v6 minted elsewhere still reports version 6, and now has no timestamp:
  `GetTimestamp` and its spellings return null for it, as they do for v1. *(all packages)*

### Fixed

- **Windows — a thread writing a buffer while a batch fill filled it no longer aborts the
  process.** The core handed the caller's buffer straight to Windows' `ProcessPrng`, which
  fail-fasts the whole process (`0xC0000409`) when another thread writes the memory it is
  filling. C#'s `FillV7(Span<byte>)`, Java's `fillV7(byte[])` on the FFM backend and every
  binding's byte fill pass the caller's own memory, so a thread clearing the same array
  mid-fill took the process down with it, and free-threaded Python could do it from pure
  Python through a `memoryview`. The core now draws the random bytes into a buffer of its own
  (3 KiB a chunk, under a page so no stack probe is emitted) and copies them out, so a race on
  the caller's bytes costs the bytes, not the process. That adds about 0.4 ns a UUID to a
  Windows batch (1.33 against 0.97 ns for the random bytes, measured on win-x64). Only Windows changes: elsewhere the random source is the kernel or a
  ChaCha20 keystream, and a racing write there costs only bytes. CI's free-threaded Python run
  on both Windows legs caught it. *(all packages)*
- **C# — the browser-wasm archive carries build provenance, and the package checks it.** Every
  native in the 0.8.0 package verified with `gh attestation verify` except
  `runtimes/browser-wasm/nativeassets/net10.0/libhyperuuid.a`, the archive a Blazor
  WebAssembly app links: the forge's `hyper-build-wasm.yml` never attested it, and nothing
  checked natives before packing, so the gap went unnoticed. The archive is now attested
  where it is built, and `hyper-pack-nuget.yml` verifies every native it packs, failing
  the release on one without provenance. Verify it like the other natives, with
  `--signer-repo SkunkWerkx/.github`. Closes #34. *(C#)*
- **C# — `uuid_variant` is no longer exported from a Blazor WebAssembly runtime.** Emscripten
  ships a libuuid compatibility library with a JavaScript `uuid_variant`, a stub that always
  returns 1. A name listed in `EXPORTED_FUNCTIONS` that the JavaScript library also defines is
  filled from the library, so the export put that stub in the glue as `Module._uuid_variant`,
  and the wasm export was dropped. `UuidGenerator.Variant` was never affected: the runtime's
  P/Invoke table calls the Rust function inside the module, and the smoke test checks the
  answer in the browser. JavaScript calling the export got the stub. The export is now left
  off the list, which keeps the stub out of the glue. No other export collides with an
  Emscripten JavaScript library. *(C#)*
- **README examples that did not run as written.** Every README example in both repos was
  compiled and run against the local build. Five needed fixing:
  - Go: the intro imported `github.com/google/uuid` without using it, which does not compile.
    It now declares the `unixMillis` it passes, as the `uint64` `NewV7BatchAt` takes.
  - Java: the intro used `Instant` and `Optional` without importing them.
  - Ruby: the fallback example called `SecureRandom.uuid` without `require "securerandom"`.
  - Rust: a consumer running the `no-panic` proof needs `codegen-units = 1` beside fat LTO. Fat
    LTO alone still fails the link for the generators.
  - PHP: the inspection example converted a v4 to SQL order, which throws. It now mints a v7.
  *(Go, Java, Ruby, Rust, PHP)*

### Added

- **Python — free-threaded CPython, with the GIL off.** Each platform now gets three wheels
  where it had one: `cp311-abi3` for CPython 3.11+ with the GIL as before, `cp314-cp314t` for
  free-threaded 3.14, and `cp315-abi3.abi3t`, PEP 803's stable ABI for 3.15+, which serves 3.15
  with or without the GIL. PyO3 0.30's modules declare they need no GIL, so a free-threaded
  interpreter keeps it off after `import hyperuuid`, and every function is safe to call from
  many threads at once. `fill_v7` now holds the `bytearray`'s own lock and a buffer export of
  it while it writes, so two threads filling the same `bytearray` take turns, and another
  thread resizing it meanwhile waits or gets `BufferError` instead of freeing the memory being
  written; a GIL build was kept safe by the GIL alone. PyPI gets 25 wheels per release where it
  got 9. CI installs each wheel on its own interpreters and checks the GIL stays off, and runs
  the whole suite on free-threaded 3.15 on every platform. A build from a checkout needs
  maturin 1.15 or newer. *(PyPI)*
- **`corpus/sql_order_refused.json`.** The conversions' refusals as vectors, replayed by every
  binding: the direction and the value. *(all packages)*
- **Rust — `SqlOrderError` and the `sql` module**, which documents the SQL Server layout bit by
  bit. *(crates.io)*
- **C# — error `HYPERUUID002` when the `wasm-tools` workload is missing.** Without the workload
  a Blazor WebAssembly publish skipped linking the native core with nothing louder than the
  SDK's own warning, and shipped a runtime with no `uuid_*` symbols; `NETSDK1147` never fires
  for this. The package's targets now stop the build instead. An app that gates on
  `UuidGenerator.IsAvailable` and keeps a managed fallback can set
  `HyperUuidRequireWasmWorkload` to `false`. *(C#)*

### Changed

- **Breaking — SQL Server order is an RFC 9562 version 8.** RFC 9562 defines v7's layout in
  network byte order and sends any other byte order to version 8 (§6.11, §5.8).
  `V7ToSqlOrder` kept the 7, though the bytes no longer had a v7's layout. So SQL Server's text
  form, a .NET `Guid` and every driver's UUID type showed a valid v7 whose timestamp field held
  random bits, and any tool reading it took that for the creation time. The conversion now
  writes an 8 and the RFC variant where those readers look (the wire octet 7's top nibble and
  octet 8's top bits), and the bytes are otherwise the ones 0.8.x wrote: the v7's timestamp,
  counter and 48 random bits in `SqlGuid`'s compare order. So HyperUuid now differs from
  SequentialGuid's permutation by that nibble. A v7 and a v8 both have 122 free bits, so every
  v7 converts and the conversion back is exact, and the SQL Server layout reads (`Version`,
  `IsRfc`, `GetTimestamp`, `V7UnixMillis`/`V7Timestamp`) still answer 7 and the timestamp. The
  conversions now refuse a value of the wrong version, in either direction: anything but an RFC
  9562 v7 going in, anything without the layout's 8 and variant coming back, which includes
  0.8.x's form. Each refusal leaves the value as it was:
  - Rust: `to_sql_order`/`to_rfc_order` return `Result<Uuid, SqlOrderError>`
    (`WrongVersion`).
  - C ABI: the two exports return `int32_t`: `0`, or `5` for the wrong version.
  - C#: `ArgumentException`. Through the overloads without a layout, a SQL-ordered `Guid` is a
    version 8 with no timestamp, so `GetTimestamp(Guid)` returns `null` for it where it read
    random bits before. Closes #36.
  - Java: `IllegalArgumentException`.
  - Go: the existing signatures return the new `ErrWrongVersion`.
  - Python: `ValueError`.
  - Ruby: `ArgumentError`, with the core's message.
  - PHP: `\InvalidArgumentException`.
  - Swift: `UuidGenerator.Error.wrongVersion`.

  The corpus pins the new bytes, derived by the oracle from RFC 9562's field table in bit
  strings and checked against SequentialGuid's permutation. *(all packages)*
- **Docs — how to bind a SQL-ordered UUID outside .NET, measured.** SQL Server stores a UUID
  string's first three groups byte-reversed. Against SQL Server 2022, every driver tested
  outside .NET sends its UUID type the same way it sends text: mssql-jdbc 13.6, go-mssqldb 1.11
  (by default), pyodbc 5.3, mssql-python 1.15, pymssql 2.4, tiberius 0.13, pdo_sqlsrv 5.13 and
  tiny_tds 3.4. Binding `to_sql_order`'s result as a UUID therefore stored other bytes than it
  produced, and the column did not sort by creation. Binary keeps the bytes. Each binding's
  README now has a "Binding to SQL Server" section with its driver's binary form and the
  `CAST(id AS binary(16))` read-back, and the root README explains why. This replaces the Java
  README's caveat that JDBC was unverified. *(Rust, Python, Ruby, Java, Go, Swift, PHP)*

- **C# — the browser-wasm archive moves to `runtimes/browser-wasm/nativeassets/net11.0/`**
  from `net10.0/`, matching the only framework that links it. The package's targets name the
  path directly, so nothing a consumer sets changes. The archive was already linked by the
  .NET 11 toolchain (Emscripten 6.0.2). The folder name had only made that look like a
  mismatch. *(C#)*
- **Docs.** The C# README now shows the SQL Server wire bytes as
  `Convert.ToHexStringLower(guid.ToByteArray())`, which is the hex `corpus/sql_order.json`
  holds, and the corpus README says so too. The C# README also notes that the Blazor WebAssembly
  link happens even when the trimmer removes `HyperUuid.Managed`. *(C#, corpus)*

## [0.8.0] — 2026-10-08

### Added

- **Version and variant inspection, from the core.** `Uuid::variant()` (a new `Variant`
  enum: `Ncs`, `Rfc9562`, `Microsoft`, `Future`) and `Uuid::is_rfc(version)` join
  `Uuid::version()`; the C ABI gains `uuid_version`, `uuid_variant` and `uuid_is_rfc`; and
  every binding exposes `Version`, `Variant` and `IsRfc` in its own spelling. `IsRfc(id, 7)` is
  the one-call guard a wrap constructor or deserializer runs on every value: the RFC variant
  and version nibble 7, which a platform's own nibble-only `Version` property does not check.
  Swift had no version or variant accessor before. Requested by Norse Architecture, which is
  replacing its own `GuidVersionBits` with these (#29). *(all packages)*
- **Inspection and timestamps straight from SQL Server order.** A new `Layout` (`Rfc9562`,
  `SqlServer`) is taken by `Uuid::version_in`, `Uuid::is_rfc_in`, `v6::unix_millis_in`,
  `v7::unix_millis_in` and `get_timestamp_in`, by the C exports `uuid_version`, `uuid_is_rfc`,
  `uuid_v6_unix_millis_in`, `uuid_v7_unix_millis_in` and `uuid_get_timestamp`, and by every binding's
  `Version`/`IsRfc`/`V6UnixMillis`/`V7UnixMillis`/`V6Timestamp`/`V7Timestamp`/`GetTimestamp`.
  A value read back from a `uniqueidentifier` column is validated and dated in one native call
  from its permuted bytes, instead of a permute back and then a read. In SQL Server layout only
  versions 6 and 7 exist, and the core tells them apart by the variant bits as well as the
  version nibble. A SQL-ordered v6 shows a v7 nibble one time in 16, and the core still never
  confuses the two. Ruby's `#from_sql_order` and PHP's `->fromSqlOrder()` now detect the
  version with this read, replacing two different in-binding detectors (#30). *(all packages)*
- **C# — Android, for .NET MAUI.** The package carries the core for `android-arm64` and
  `android-x64`, so a MAUI app has it on every platform MAUI targets (Windows, macOS
  through Mac Catalyst, iOS and Android) with nothing but the package reference. On
  CoreCLR, .NET 11's Android runtime, the SDK puts
  `runtimes/android-{rid}/native/libhyperuuid.so` in the APK and the ordinary import opens
  it. The libraries are NDK-built for API level 21 and 16 KB-aligned, as Android 15 devices
  and Google Play require. A Native AOT publish links the core in from
  `staticlibs/android-{rid}/libhyperuuid.a` instead. CI builds `HyperUuid.AndroidSmokeTest`
  both ways for both RIDs from a package packed in the same run, runs the x64 pair in a
  16 KB-page emulator and checks the arm64 APKs' contents and alignment. The Native AOT
  smoke test's body moved into `SmokeTest.Run()` so the Android Activity (and the Apple
  app) can call it. *(NuGet)*
- **Go and Swift — Android.** The same arm64 and x86_64 archives the C# Native AOT publish
  links. Go links `go/staticlib/android_{arm64,amd64}` under `GOOS=android`, with the
  NDK's clang as `CC`; Swift links the artifact bundle's `*-unknown-linux-android` variants
  with the Swift SDK for Android (Swift 6.3+, API 28+). CI cross-builds both suites and runs
  them, corpus included, in the same 16 KB-page emulator, through
  `.github/scripts/android_build_suite.sh` and `android_device_test.sh`; both also run
  against a local emulator (`ANDROID=1 .github/scripts/local-core.sh` builds the archives).
  The suites' 1 GiB batch tests are left to the other platforms there. *(`go get`, SwiftPM)*
- **`MaxV7Batch`**, and its spelling in each binding (`v7::MAX_BATCH` in Rust): 67,108,864,
  the 26-bit counter space, the most UUIDs one v7 batch takes (#32). *(all packages)*
- **A shared conformance corpus.** `corpus/*.json` pins v5 derivation, the v6 and v7 field
  layouts, both SQL Server permutations in both directions, timestamp extraction in both
  layouts, and inspection. The Rust suite replays all of it (the layout files inside the
  crate, since they pin the deterministic half of generation), and every binding's suite
  replays the rest through its public API. The vectors come from `corpus/oracle.py`, which
  shares no code with the core: SHA-1 from `hashlib`, and the v7 SQL Server permutation
  ported line for line from Norse Svartálfheim's `SequentialGuidBytes`, which derives it from
  .NET's mixed-endian `Guid` layout. The core matches it byte for byte. CI's new
  `check-corpus` job re-derives every file, so an edited vector fails even if a replay was
  changed to agree with it (#31). *(repository)*

### Changed

- **Breaking (PHP): `Uuid::variant()` returns a `UuidVariant` enum instead of an int.** The int
  was the top two bits of octet 8, which cannot tell the Microsoft variant (`110`) from
  Future (`111`) and gives NCS two values. The enum comes from the core like every other
  binding's. `UuidVariant::Rfc9562->value` is `0b10`, so `$id->variant()->value === 0b10` is
  the drop-in replacement for the old comparison, which now quietly compares an enum with an
  int and is always false. *(Packagist)*
- **Breaking (Swift, source): `UuidGenerator.Error` gains `batchTooLarge(count:)` and
  `batchNotAddressable(count:)`.** The first is a v7 batch past `maxV7Batch`. The second
  replaces a trap: a v6 count past `UInt32.max` crashed the process converting it, and code 3
  was reported as `randomSourceFailure`. A `switch` over the enum with no `default` needs the
  two cases. *(SwiftPM)*
- **Breaking (Ruby): `Uuid#variant` returns a Symbol.** It returned the top two bits of octet
  8, an Integer that gave NCS two values and Microsoft and Future the same one. It now returns
  `:ncs`, `:rfc9562`, `:microsoft` or `:future`, from the core, matching the Symbols the new
  `layout:` keyword takes. `variant == 0b10` becomes `variant == :rfc9562`; the old
  comparison is now always false rather than an error. *(RubyGems)*
- **A v7 batch is strictly increasing however it lands on the counter.** The counter is one
  process-wide sequence that wraps every 2^26 values, so a batch could straddle the wrap and
  its second half sort before its first, at any batch size once a process had minted about
  67 million v7 UUIDs. A batch that crosses the wrap now stamps the UUIDs from there on with
  the supplied timestamp plus one millisecond, as RFC 9562 §6.2 allows on counter overflow,
  so no embedded timestamp is more than a millisecond ahead. A batch larger than `MaxV7Batch`,
  which would have to reuse counter values within a millisecond, is refused with an argument
  error in every binding before anything is allocated, and with the new code 4 at the C ABI
  (`NewV7Error::BatchTooLarge` in Rust). Individual `new_v7` calls keep their documented wrap
  behavior. The roll-forward orders one batch, not the stream: the next batch or call in the
  same real millisecond starts just past the wrap at the supplied timestamp, so it sorts
  before the previous batch's tail, at most once per 2^26 UUIDs. The README's new
  [v7 ordering, precisely](README.md#v7-ordering-precisely) section sets out all of it,
  including that the core trusts the caller's clock. In C#,
  `FillV7(Span<Guid>)` past the limit now throws `ArgumentOutOfRangeException` (an
  `ArgumentException`, as before) instead of renting a scratch buffer of up to 2 GiB first
  (#32). *(all packages)*
- **The version-agnostic timestamp read requires an RFC 9562 version 6 or 7.** `get_timestamp`
  in Rust, and `GetTimestamp` and its spellings in every binding, read the version nibble
  alone. So a value with a 6 or 7 nibble under the NCS, Microsoft or Future variant, which has
  no RFC version at all, came back with a "timestamp" decoded from whatever its bits held. It
  now gets `None`/`null`, the answer the SQL Server layout gives too. Python already
  answered that way, through the standard library's variant-aware `UUID.version`; every
  binding now gets it from the core instead, through the new `uuid_get_timestamp` export,
  which returns the version and writes the milliseconds in one call. The per-version doors
  (`V7UnixMillis` and the rest) are unchanged: they read the field for a caller who already
  knows. *(all packages except PyPI, whose behavior is unchanged)*
- **CI derives the expected export count from `rust/src/ffi.rs`** instead of hard-coding 13,
  and `cdylib_smoke.py` calls all nineteen exports. *(repository)*

### Fixed

- **C-ABI bindings reported an unaddressable batch as a random-source failure.** Return code
  3 (`count * 16` overflows `usize`, reachable only on a 32-bit target) fell through to each
  binding's RNG error in C#, Go, Java, PHP, Ruby's Fiddle backend and Swift; it is now an
  argument error, as Python and Ruby's Magnus backend already reported it. *(all bindings
  except Python)*
- **The corpus replay where a runner carries only the binding's tests.** Go's `go_ios_exec`
  carries only the module into the iOS simulator, so `test-apple-mobile` stages the corpus
  as `go/testdata/corpus`, which the test also reads. The Pyodide pass copies `python/tests/`
  alone into the interpreter's filesystem, so `python/tests/corpus` is a committed symlink to
  the root `corpus/` (HyperCast's arrangement), and the vectors travel with it. *(repository)*
- **C# Blazor smoke test: rebuilds from clean.** `check.sh` now clears the project's
  `obj`/`bin` first. The .NET wasm SDK recompiles `runtime.c` only when that file changes, not
  when the interop signature header it includes gains an entry. So after a P/Invoke with a new
  signature shape (here `ulong f(byte*, uint)`), a rerun in a used checkout linked a stale
  `runtime.o`, and the first such call aborted the runtime. CI's fresh checkouts never hit
  this. *(repository)*
- **Ruby — the Magnus extension survives a compacting garbage collection.** It kept
  `RandomSourceError` and `TimestampOutOfRangeError` in a Rust static, which a compacting
  collection could move without updating, so raising either after one used whatever object
  had taken its place — a segfault, reproduced with `GC.verify_compaction_references`. Both
  are pinned when the extension loads, and a new spec moves every movable object before
  raising one. *(RubyGems)*

## [0.7.0] — 2026-10-06

### Added

- **C# — iOS and Mac Catalyst.** A .NET iOS, MAUI or Mac Catalyst app can reference the
  package and nothing else. Those platforms load no libraries, so the package now carries the
  core as a static library for `ios-arm64`, `iossimulator-arm64`, `maccatalyst-arm64` and
  `maccatalyst-x64` (about 7 KB each, 12 KB on x64), `build/HyperUuid.targets` hands the one
  for the RID being built to the SDK as a static `NativeReference`, and `UuidGenerator`
  declares every entry point a third time against `__Internal`, the name a P/Invoke reaches
  the app's own executable by, picked by `OperatingSystem.IsIOS()`. One wiring covers Mono's
  AOT compiler, the interpreter and Native AOT, because the native link is the SDK's in all
  three. CI builds `HyperUuid.AppleSmokeTest` on a Mac from that run's archives: run as a
  Mac Catalyst process, installed and launched in an iOS simulator, and linked for an iOS
  device. Android, tvOS and the iOS simulator on Intel Macs remain unsupported. *(NuGet)*
- **Swift — iOS and Mac Catalyst.** The package builds for iOS, the iOS simulator and Mac
  Catalyst on arm64, linking the core from a second binary target,
  `swift/HyperUuidCoreApple.xcframework`: an app for those platforms is built by Xcode, which
  links a static library out of an XCFramework and does not read the static-library artifact
  bundle the other platforms use. Both targets define the one `HyperUuidCore` module, and
  the manifest declares the XCFramework only on a Mac, so Linux, Windows and WebAssembly
  builds see the package they saw before. CI runs the suite on an iOS simulator and as a
  Mac Catalyst process, and builds the package for an iOS device. *(SwiftPM)*
- **Go — iOS and Mac Catalyst.** A cgo build for an iOS device, the iOS simulator on Apple
  silicon, or Mac Catalyst on either architecture links the core from its own archive under
  `go/staticlib/`. Go builds all of them as `GOOS=ios`, so build tags choose: none for a
  device, `iossimulator` for the simulator (nothing sets it, so it is passed by hand), and
  `maccatalyst`, which `gomobile` sets for that target. CI holds every platform and tag
  combination to the archive it should select, runs the suite in an iOS simulator through
  Go's own `go_ios_exec` wrapper, and links a device build. *(`go get`)*
- **Every binding's C ABI is checked against the core on each PR.** Each binding declares the
  core's thirteen exports by hand (C#'s `LibraryImport`s, Java's downcalls, Go's cgo
  prototypes, the Swift header, PHP's `cdef`, Ruby's Fiddle handles, and the Python and Ruby
  extensions' registrations), and `.github/scripts/check_exports.py`, CI's `check-exports`
  job, holds each to the list in `rust/src/ffi.rs`. An export added to the core and missed in
  one binding now fails in seconds, not on the one leg whose suite happens to call it. C#'s
  three import sets (native, Blazor WebAssembly, and iOS and Mac Catalyst) are each held to
  it. *(repository)*
- **PHP, Go and Swift can be tested against a core built from the checkout.** Their suites
  otherwise run against committed binaries. `.github/scripts/local-core.sh` builds the
  shared library and the static archives under `rust/target/`, touching none of the committed
  ones, and each binding has a switch that picks them up: PHP loads the library named by the
  `HYPERUUID_NATIVE_LIBRARY` environment variable in place of the bundled one, Go links the
  local archive under the `hyperuuid_local` build tag, and `swift/Package.swift` links the
  local bundle when `HYPERUUID_LOCAL_CORE` is set (the root `Package.swift`, which consumers
  resolve, has no such switch). *(Composer, `go get`, repository)*

### Changed

- **`new_v4` is 1.7x faster on Linux, and 9x on musl; `new_v6` 1.3-1.4x.** `new_v4`,
  `new_v6` and `new_v7` called `getrandom` for every UUID: 15-30 ns on glibc, whose
  `getrandom` runs in the vDSO, and over 200 ns on musl, where it is a real syscall. On Linux
  they now draw from a pool of buffered ChaCha20 generators in user space, built like the
  kernel's own vDSO generator: each kilobyte of keystream makes the next key and the old one
  is gone (fast key erasure), bytes are zeroed as they are handed out, and every slot takes a
  fresh `getrandom` key every megabyte. Threads take slots with a try-lock and never wait.
  On linux-x64, `new_v4` went from 38 to 23 ns on glibc and from 228 to 24 ns on musl,
  `new_v6` from 26 to 20 ns, and `new_v7` from 31 to 30 ns; handed the current time, as a
  `now` door hands it, `new_v6` takes 19 ns and `new_v7` 28. Other platforms are unchanged.
  Buffered keystream is safe only while nothing else holds the same bytes, and two things
  copy a process's memory:
  - *A fork.* The pool's memory is marked `MADV_WIPEONFORK`, so a forked child starts
    unseeded instead of repeating its parent's bytes. A kernel without it (before 4.14)
    keeps plain `getrandom`, and so does a `madvise` that cannot be believed: one that
    accepts advice that does not exist, as qemu's user-mode emulation once accepted
    everything and applied nothing.
  - *A snapshot.* A cloned virtual machine, AWS Lambda SnapStart, and a CRaC or CRIU
    checkpoint all restore a process with the memory it had, possibly many times over, and
    nothing tells the process. The kernel's generator is told and reseeds; a pool in user
    space is not. So no key is used for more than a second of wall-clock time: a slot is
    stamped when it draws a key from the OS, every draw checks the stamp against a coarse
    clock read (3 to 4 ns, in the figures above), and a key more than a second old, or
    stamped ahead of the clock, is discarded with everything buffered under it. A snapshot
    taken more than a second after a slot's last key therefore restores a slot that is
    already stale by its own clock. `new_v6` and `new_v7` skip the read when the timestamp
    they are handed is within a second of the key's, which is where their second pair of
    figures comes from; any other timestamp sends them to the clock, which alone retires a
    key. What remains open: a snapshot taken within a second of a key being drawn and
    restored onto a clock that has not moved on, where the copies share bytes until that
    second runs out.

  *(all packages)*
- **Batches are about 2.5x faster on Linux, and 3.5x on musl.** `new_v6_batch` and
  `new_v7_batch` drew all their entropy from `getrandom`, and on Linux that was 83-91% of the
  call. A batch of 32 v7 or 24 v6 UUIDs or more now takes one 32-byte `getrandom` draw and
  stretches it with a SIMD ChaCha20 keystream, the construction the kernel uses behind
  `getrandom` itself. The key is used once and nothing outlives the call, so there is no state
  to reseed, share between threads or duplicate across a `fork`. A 1000-UUID v7 batch went from
  10.6 to 4.4 µs on linux-x64 with glibc 2.43, and from 12.5 to 3.4 ns per UUID on musl, where
  each `getrandom` is a real syscall. Windows (`ProcessPrng` was already faster than ChaCha20
  there) and wasm (the two came out level) keep `getrandom` for everything, so `chacha20` is a
  dependency on Linux and Android only. The batch API, its errors and its zero-allocation,
  no-panic guarantees are unchanged; every binding that calls the batch functions on Linux gets
  the speedup. *(all packages)*
- **`new_v5` is about 13% faster.** It pads SHA-1 itself and calls the `sha1` crate's
  compression function directly instead of going through `Digest`, whose streaming buffer was
  a fifth of the call: 54.7 to 47.3 ns on linux-x64. A new test checks it against the `uuid`
  crate for every name length from 0 to 300 bytes, which covers every padding boundary.
  *(all packages)*
- **`new_v7_batch` writes each UUID's header as two big-endian stores instead of ten byte
  stores**, about 6% fewer cycles per item. *(all packages)*
- **Every benchmark table re-measured against the new core**, on the same linux-x64 box,
  one harness at a time. What the bindings gained, single calls against the platform's own:
  C# 7.5-10x faster than `Guid.NewGuid()` (was 5.7-8.1x), Java 2.8-6.2x faster than
  `UUID.randomUUID()` (was 2.4-4.5x), Swift 11-16x faster than `Foundation.UUID()` (was
  9.5-13x), Ruby 5.5x faster than `SecureRandom.uuid` for v4 (was 4.9x), PHP 1.2-1.4x faster
  than a naive inline v4 (was level to 1.2x), and Go's cgo calls 15-25% cheaper. A
  1000-UUID byte fill now costs 3.6-4.9 µs in every binding, down from 9-12 µs. Most
  harnesses pass `new_v6` and `new_v7` a fixed timestamp from 2022, so their rows include
  the pool's clock read; Swift's pass the current time and do not. The Python, Ruby and PHP
  tables and Java's two Native Image cells were measured before the pool's one-second key
  limit, which adds 3 to 4 ns to a v4 call there and to a v6 or v7 call on an old timestamp,
  about 2% of a call in those three bindings. The Java GraalWasm rows and PHP's
  native-extension spike table were not re-measured: the first is unaffected by the entropy
  change, the second can no longer be run. *(repository)*
- **CI compiles the crate for Android.** Its entropy path, ChaCha20 for batches and no pool,
  is code no other job built; `lint-rust` now runs clippy over `aarch64-linux-android`.
  *(repository)*
- **Every language is formatted, and CI holds it there — library, tests, benchmarks and
  smoke tests alike.** Rust (`cargo fmt`) already was; Go now runs `gofmt` beside revive.
  New: ruff format and the docstring rules over all of `python/` (100 columns); PSR-12 via
  phpcs over php's src, tests and bench (the doc rules stay on the public API); RuboCop,
  layout cops only, over every Ruby file; `dotnet format whitespace` against
  `csharp/.editorconfig` (tabs); Spotless with palantir-java-format (4 spaces, 120
  columns) over every Java source set; and `swift format` against `swift/.swift-format`
  (4 spaces, 120 columns, lint rules off). Whitespace and line breaks only — no behavior
  changed. *(repository)*

### Fixed

- **Go — Android and iOS no longer link another platform's archive.** Go counts
  `GOOS=android` as satisfying `linux` and `GOOS=ios` as satisfying `darwin`, so a cgo build
  for either got past the unsupported-platform compile error and was handed the Linux or the
  macOS archive on its link line. iOS now selects its own archive (above), and Android and
  the iOS simulator on amd64, which have none, stop at the same named compile error as every
  other unsupported build. *(`go get`)*

## [0.6.1] — 2026-10-03

### Added

- **Ruby — in the browser, through ruby.wasm: the `hyperuuid-wasm` gem.** ruby.wasm links
  extensions into the interpreter when `rbwasm build` makes it, so a browser app lists
  `hyperuuid-wasm` instead of `hyperuuid` in that Gemfile and gets the same Magnus extension,
  prebuilt for `wasm32-wasip1` for Ruby 3.4 and 4.0, with no Rust toolchain on the consumer's
  machine. It links into the same interpreter as HyperCast's `hypercast-wasm`. CI builds each
  minor's archive from the commit, attests it, and runs the gem packed around it under Node and
  in headless Chrome; the release packs the published gem from those archives. Unblocked by
  Magnus 0.8.3/0.9.2, which fixed the two bugs that kept it off WASI
  ([magnus#186](https://github.com/matsadler/magnus/issues/186),
  [#187](https://github.com/matsadler/magnus/issues/187)). *(RubyGems)*

### Changed

- **Ruby — Magnus 0.9.** The extension builds on Magnus 0.9.2 (from 0.8.2), with no change to
  the gem's API. *(RubyGems)*

### Fixed

- **Ruby — the platform gems no longer depend on `fiddle`.** They carry no library for Fiddle
  to open, but 0.6.0's still declared it, so Bundler on Alpine with Ruby 3.4 resolved the
  newest `fiddle` and compiled it — or failed to, without `build-base` and `libffi-dev` — for a
  gem that never loads it. `fiddle` is now autoloaded the first time the Fiddle backend runs
  rather than required at load, so a platform gem never touches it, and only the universal gem
  declares it. The README's advice for the universal gem's case is corrected: pinning
  `fiddle` in `Gemfile.lock` does not stop the build; `bundle install --prefer-local` does on
  Ruby 3.4's Bundler, and otherwise the compiler and headers are needed. *(RubyGems)*
- **Python — a non-UUID where a `uuid.UUID` belongs is a `TypeError`.** `new_v5`, the
  timestamp readers and the SQL-order conversions read the argument's `int`, so a `str` or
  `None` there raised `AttributeError`, where the README promises a `TypeError` for every
  wrong-typed argument. It now raises `TypeError: expected a uuid.UUID, not str`; anything
  with an integer `int`, as before, still works. *(PyPI)*

## [0.6.0] — 2026-10-02

Three themes. *One way in*: every binding reaches the core one way per platform. Go links it
statically through cgo on Linux, macOS and Windows and nothing else — purego, the loading cgo
backend, the wasmtime backend and the nine embedded libraries are gone — and Swift now links
it on macOS and Windows as well as Linux and WebAssembly, so it has no loader and nothing to
deploy. Ruby gets Magnus platform gems for Alpine and keeps Fiddle only in the universal gem,
as the last resort; Python and Ruby drop the wasmtime backend that reached no platform their
native backends did not. *In the browser*: C#, Rust, Python (a Pyodide wheel on PyPI), Go
(through TinyGo) and Swift (through a WASI shim) all run HyperUuid in a web page, and CI runs
each in headless Chrome on every PR; PHP and Ruby are proven and documented but not shipped.
*Smaller*: every shipped library is stripped, the Ruby platform gems carry only their own
platform's extensions, Go's module and the Composer package lose their embedded libraries,
and a Blazor app no longer carries a 3 MB archive it never reads. Around those, the Rust
crate declares its minimum Rust (1.85) and gains clippy, semver and round-trip checks.

### Added

- **Go — Windows links the core in, like Linux and macOS.** A cgo build on Windows now names
  `go/staticlib/windows_amd64` (or `windows_arm64`) on its link line: the same MSVC archive,
  17 KB, that the C# package links under Native AOT. MinGW's linker reads MSVC's objects, and
  the archive carries its own import stub for `ProcessPrng`, so the link line names nothing
  else and there is one Windows archive per architecture for both bindings. The suite passes
  on windows/amd64 built with MinGW-w64 gcc. *(`go get`)*
- **Go — in the browser, through TinyGo.** [TinyGo](https://tinygo.org) 0.42+ compiles the
  module to WebAssembly with the core linked in, the way Blazor links it for C#:
  `tinygo build -target=wasm` picks up `backend_tinygo.go`, which names
  `go/staticlib/wasm/libhyperuuid.a` — the `wasm32-wasip1` archive, the same bytes as Swift's —
  on its link line, and TinyGo's own `wasm_exec.js` supplies the core's randomness from
  `crypto.getRandomValues`. The core and binding add about 43 KB to an `-opt=z` build.
  `-target=wasip1` works the same way under a WASI runtime. CI builds
  `go/internal/tinygosmoke` this way on every PR, with that run's archive, and runs v4–v7, the
  v5 known answer, both batches, the SQL-order round trip and the core's version against
  `rust/Cargo.toml` in headless Chrome. Stock Go on `GOOS=js`/`wasip1` is still a compile
  error, whose name now points at TinyGo. *(`go get`)*
- **Python — in the browser, under Pyodide.** A ninth wheel,
  `cp311-abi3-pyemscripten_2026_0_wasm32` (~74 KB), is the same PyO3 extension built for
  Pyodide 314.x's Emscripten target, so `await micropip.install("hyperuuid")` finds it on
  PyPI the way pip finds the native wheels — the native backend, no JavaScript bridge. CI
  runs the package's whole pytest suite inside Pyodide on every run, under Node and in
  headless Chrome, before the wheel is attested and uploaded. *(PyPI)*
- **Swift — in the browser, through a WASI shim.** What swift.org's WebAssembly SDK builds
  from the binding is a plain `wasm32-wasip1` command module with the core linked in, so a
  page runs it with [`@bjorn3/browser_wasi_shim`](https://github.com/bjorn3/browser_wasi_shim),
  whose `random_get` is `crypto.getRandomValues` — no JavaScriptKit, no change to the
  package. CI builds the smoke executable for WebAssembly on Swift 6.4 with that run's
  archive and runs it in headless Chrome on every PR, failing unless it exits 0; it also now
  builds and runs it as a glibc consumer on 6.4, the path a downstream package takes, which
  `swift test` inside this package does not. *(`.package(url:)`)*
- **C# and Rust in the browser, run in one on every PR.** The Blazor WebAssembly smoke app,
  which links the `wasm32-unknown-emscripten` archive through the package's own targets file,
  is published and loaded in headless Chrome against the archive that run built; until now it
  was a local check. The crate gets the same for `wasm32-unknown-unknown`: `rust/browser-test`
  depends on it the way a browser consumer does (getrandom's `wasm_js` backend switched on
  from the consumer's side) and `wasm-pack test --headless --chrome` runs v4–v7, a batch,
  parsing and the version export in a real browser. *(repository only)*
- **Rust — `rust-version = "1.85"`.** The lowest toolchain the crate builds on, edition 2024's
  own floor, now declared: an older rustc says so by name instead of failing somewhere in
  the compile, and Cargo's resolver picks dependency versions that build on it. CI checks
  the library and the `no_std` shared library on exactly that version. *(crates.io)*
- **Rust — the parser is checked against a reference, not just for panics.** Every value
  formats to the canonical form and parses back to itself, and every one-character edit of
  a valid string (replaced, removed or inserted, multi-byte UTF-8 included) parses exactly
  when a deliberately naive reference parser says it should, to the same bytes — about
  3,000 strings, the 0.5.0 stray-hyphen case among them. *(repository only)*
- **Rust — clippy and semver checks on every PR.** `lint-rust` runs clippy with warnings as
  errors over each configuration that compiles different code (default with tests, the
  bare-metal `no_std` rlib, the `no_std` shared library, the Python extension), beside
  `cargo fmt --check`, which it replaces as a job. `check-semver` runs `cargo-semver-checks`
  against the latest crates.io release. *(repository only)*

### Removed

- **Go — every backend but the linked one.** The purego backend (`CGO_ENABLED=0`, and all of
  Windows until now), the loading cgo backend (`-tags hyperuuid_dynamic`) and the wasmtime
  backend (`-tags hyperuuid_wasm`) are gone, and with them `go/native/`: the nine shared
  libraries and the wasm module every non-linked build embedded, the copy each process wrote
  to a temp directory and never removed, and the libc detection that picked one. None of them
  reached a platform the linked build does not — wasmtime-go needs cgo itself and ships
  engines only for the same five platforms — and stock Go compiled to WebAssembly never
  worked: its toolchain has no cgo and no external linker. (TinyGo's does; see Added.) `go.mod` requires only
  `github.com/google/uuid`, and `go/` (which the Composer archive carries too, for the Go
  proxy) is about a third of its 0.5.0 size. *(`go get`, Packagist)*
- **Python and Ruby — the in-process wasm backend.** `hyperuuid._wasm` and the `[wasm]` extra,
  `lib/hyperuuid/wasm_runtime.rb` and the Gemfile's `wasmtime` group, the `HYPERUUID_WASM`
  variable that forced either, and the `wasm32-wasip1` module inside every wheel and every gem
  are gone. Neither reached a platform the native backends do not: only platform wheels are
  published, each carrying the PyO3 extension, and no sdist, so a Python with no matching
  wheel had nothing to fall back from; and the Ruby backend's only extra reach was a platform
  with no Fiddle library, where the `wasmtime` gem itself has to be built from source with a
  Rust toolchain. `hyperuuid.BACKEND` is now always `"native"`, and `HyperUuid::BACKEND` is
  `:native` or `:fiddle`. Java's GraalWasm backend stays, since it is plain Java and reaches
  every JVM platform, and the jar keeps the module. *(PyPI, RubyGems)*

### Changed

- **Every shipped library is stripped.** The release profile now drops the symbol table and
  debug info from what it links, never the exports, and leaves the machine code byte-identical.
  The linux-x64 shared library ships at 16,168 bytes (0.5.0's was 19,048); measured on local
  builds, the wasm32-wasip1 module goes 48,986 → 40,617 and the Linux Magnus extension
  390,624 → 313,680 (a platform gem carries two). Windows is unchanged — MSVC keeps symbols in
  a PDB, not the DLL. The static libraries keep their symbols,
  since a consumer's linker resolves the core through them, and `cargo bench` keeps its own
  for profilers. *(every package that carries a native library)*
- **Ruby — Magnus platform gems for Alpine, glibc gems named for their libc, and Fiddle only
  in the universal gem.** Alpine gets platform gems of its own, `x86_64-linux-musl` and
  `aarch64-linux-musl`, whose extensions are built and tested inside each Ruby's
  `ruby:*-alpine` image. The glibc gems are now `x86_64-linux-gnu` and `aarch64-linux-gnu`
  (0.5.0's `x86_64-linux` and `aarch64-linux`): beside a plain `*-linux` gem, `gem install`
  on RubyGems before 4.0 resolves that one on Alpine, even under `--platform
  x86_64-linux-musl`, while naming the libc on both sides makes every supported RubyGems and
  Bundler pick right — Nokogiri's scheme, for the same reason. With `arm64-darwin`,
  `x64-mingw-ucrt` and `aarch64-mingw-ucrt` that is seven platform gems, each carrying its
  Ruby 3.4 and 4.0 extensions and no Fiddle library at all; through 0.5.0 every platform gem
  also carried every RID's library, though one only installs where its own platform matches.
  Fiddle is now the last resort, in the universal gem alone, which still bundles all eight
  libraries: Ruby 3.3, a Ruby newer than the release, Intel macOS (which has no platform gem
  and no CI leg), or a platform with no build. Built locally with stripped extensions,
  `x86_64-linux-gnu` is 339,456 bytes (0.5.0's `x86_64-linux` was 459,264) and
  `x86_64-linux-musl` 372,736. *(RubyGems)*
- **Swift — the core is linked in on macOS and Windows too, so there is nothing to deploy.**
  The SwiftPM binary target that already linked a static core on Linux and WebAssembly now
  carries macOS (`arm64-apple-macosx`, `x86_64-apple-macosx`) and Windows
  (`x86_64-unknown-windows-msvc`, `aarch64-unknown-windows-msvc`) archives as well — the same
  8–17 KB archives the C# package links under Native AOT and Go links through cgo — and
  every platform depends on it unconditionally. The shared libraries, the
  `HyperUuid_HyperUuid.resources` directory they travelled in, and the `dlopen`/`LoadLibraryW`
  loader are gone: an executable copied on its own works on every platform, and a Linux or
  WebAssembly build no longer carries 104 KB of dylibs and DLLs it never loaded.
  `isAvailable` is always `true`. `NativeLibraryError` is deprecated and has no cases, since
  there is no load left to fail; a platform with no prebuilt core (iOS, Android, …) now fails
  to compile, with no `HyperUuidCore` module, instead of at an `#error`. *(`.package(url:)`)*
- **PHP — the `ext-php-rs` extension spike is on ext-php-rs 0.16, and proven in the browser.**
  0.16 replaced `PhpException::default` with `from_message`; the extension builds and loads on
  PHP 8.5 as before. Built as a side module, the same extension runs in WordPress Playground's
  prebuilt PHP for the browser (`@php-wasm/web`, PHP 8.5, JSPI), checked in node and headless
  Chrome. It is not shipped — a module per PHP minor and a large build image in CI, waiting on a
  request — and `php/README.md` now carries the whole recipe, including the two upstream issues
  it found ([ext-php-rs#800](https://github.com/extphprs/ext-php-rs/issues/800),
  [wordpress-playground#4377](https://github.com/WordPress/wordpress-playground/issues/4377)).
  *(repository only)*

### Fixed

- **C# — a Blazor WebAssembly app no longer gets the 3 MB wasm archive in its output.**
  Restore resolves `runtimes/browser-wasm/nativeassets/` as a copy-local native asset, so
  through 0.5.0 `libhyperuuid.a` was copied into `bin/` and the publish root of every
  browser-wasm consumer, outside `wwwroot`, never served and never read. The package's
  targets take it back out of the copy-local list; the link, which names the archive by
  path, is unchanged. *(NuGet)*
- **Python — v6/v7 timestamps a millisecond early under Pyodide, fixed before it shipped.**
  Emscripten's clock hands back whole milliseconds as a double nanosecond count that can land
  just under the millisecond, and truncating it put about one v6/v7 in four a millisecond
  early. The extension rounds on Emscripten, so the new Pyodide wheel embeds the same
  millisecond `Date.now()` reads. *(PyPI)*
- **Rust — the `no-panic` proof from a consumer's crate is documented.** It needs `lto = true`
  in the consumer's own release profile: Cargo ignores a dependency's profile, and without
  fat LTO the generators fail the link. *(crates.io docs)*

### Upgrade note

Go has the breaking change, and it is the reason this is a minor release. Three smaller ones
follow it: Swift drops the `NativeLibraryError` cases (second paragraph), Ruby renames its glibc
platform gems (third), and Python and Ruby lose an opt-in backend (last). The Go module now builds only under cgo, on Linux, macOS and Windows on amd64 and arm64, which takes
a C compiler where it is built: gcc or clang on Linux (`build-base` on Alpine), the Xcode
command-line tools on macOS, MinGW-w64 gcc on Windows (llvm-mingw on arm64). A build with
`CGO_ENABLED=0`, for stock Go's `GOOS=wasip1` or `js`, or for any other platform stops at
compile time on `undefined: hyperuuid_needs_cgo_and_a_C_compiler_…`, which names the fix; drop
`-tags hyperuuid_dynamic` and `-tags hyperuuid_wasm`, which no longer select anything.
Cross-compiling needs a C cross-compiler, e.g. `CC=x86_64-w64-mingw32-gcc GOOS=windows
CGO_ENABLED=1`. The API is unchanged: `Available` is always `true`, `LoadError` always `nil`,
and `ErrNativeUnavailable`, which nothing returns any more, is deprecated. Stock Go compiled
to WebAssembly cannot use this module; build with TinyGo 0.42+ instead, which links the core
there, browser included (go/README's "In the browser (TinyGo)").

Swift on macOS and Windows has nothing to deploy beside the executable any more: delete the
step that copied `HyperUuid_HyperUuid.bundle` (or `.resources`) from deployment scripts and
Dockerfiles. Code that matches `NativeLibraryError` cases (`.openFailed`, `.symbolNotFound`)
no longer compiles — those cases are gone with the loader; a plain
`catch let error as NativeLibraryError` still compiles, with a deprecation warning, and can be
deleted. A Swift build for a platform with no prebuilt core now fails at compile time
instead of throwing at run time. Nothing changes on Linux and WebAssembly.

Ruby on Alpine moves from `BACKEND == :fiddle` to `:native` on Ruby 3.4 and 4.0 with no
action, through the new musl platform gems; Intel Macs stay on Fiddle. The glibc platform
gems are renamed `x86_64-linux-gnu` and `aarch64-linux-gnu`: RubyGems and Bundler resolve
them by themselves, but anything that names the old `x86_64-linux`/`aarch64-linux` platform
string explicitly — a `gem install --platform`, a pinned gem file name — needs the new one. A
platform gem has no Fiddle library any more, so `HYPERUUID_PURE` inside one makes the first
call raise a `LoadError` that names the universal gem (`gem install hyperuuid --platform
ruby`, or Bundler's `force_ruby_platform`) instead of running on Fiddle.

Python and Ruby users who set `HYPERUUID_WASM` should unset it: both packages now ignore it
and load their native backend as though it were not set. `pip install hyperuuid[wasm]` still
installs, with pip's warning that the package has no `wasm` extra; drop the extra.

## [0.5.0] — 2026-10-02

Three themes. *Proven panic-free*: every public function in the crate and every C export
is checked at link time, and the panics that check turned up are fixed — among them a
36-character string with a stray hyphen that made `Uuid::from_str` index past its input,
and a short batch buffer that panicked instead of returning an error. *A twentieth the
size*: the shared library every binding loads no longer carries Rust's standard library,
and link-time optimization finally reaches it, so linux-x64 goes from 427 KB to 19 KB.
*Python's wheels are tested before they ship*: they are built, installed and attested on
every CI run, and the release publishes those exact files. One change breaks Rust code
that matches on the batch errors exhaustively (see the upgrade note); every other package
is a drop-in.

### Added

- **Rust — the public API is proven panic-free at link time.** A new `no-panic` feature puts
  [`#[no_panic]`](https://docs.rs/no-panic) on every generation, parsing and conversion
  function and every C export, and CI's new `check-no-panic` job links a release binary that
  calls each one (`examples/no_panic.rs`) on Linux and Windows, so a panic path the optimizer
  cannot remove fails the build and names the function. That includes `v7::now_v7`, which on
  Unix now reads the clock with `clock_gettime` directly (`libc`, already a dependency through
  `getrandom`) because std's `SystemTime::now` unwraps that call. The feature is off by
  default and changes no code a consumer runs. *(crates.io)*
- **Rust — `NewV6Error::BufferTooSmall` and `NewV7Error::BufferTooSmall`**, returned by
  `new_v6_batch`/`new_v7_batch` when `out` is shorter than `count * 16` bytes, which used to
  panic (see Fixed). Both enums are now `#[non_exhaustive]`, so a later variant is not a
  breaking change. *(crates.io)*
- **C ABI — return code `3`** from `uuid_new_v6_batch`/`uuid_new_v7_batch` when
  `count * 16` overflows `usize`. Only a 32-bit target can reach it, and only with a count no
  buffer in its address space could hold, so no binding sees it: each one allocates the
  buffer before the call. *(every package that carries a native library)*

### Changed

- **The native libraries are a twentieth the size.** The shared library every binding
  loads is now built `#![no_std]`, with the same abort-on-panic handler the static
  libraries already had. What std added was its runtime — the unwinder, the backtrace
  symbolizer and the allocator — which no C ABI export can reach. And link-time
  optimization now reaches it: Cargo only passes `-C lto` for a cdylib built as an
  invocation's one crate type, so `lto = true` never applied while the manifest listed
  `["cdylib", "rlib"]` (see the next entry). As shipped, linux-x64 goes from 426,856 bytes
  to 19,048 (346,544 with LTO alone) and win-x64 from 124,928 to 17,920, and the Linux
  libraries depend on libc alone, so the musl builds no longer need libgcc_s. The exports
  are the same 13 symbols over the same code: every one takes its timestamp from the
  caller, and `getrandom` reads the OS entropy source the same way without std. They are
  proved panic-free, so the abort handler is never even linked. The LTO step alone was
  measured at the same speed (v4, v5 and v7 through the C ABI, alternating runs, within
  noise). The wasm32-wasip1
  module keeps std, whose allocator its hosts call into, and the Python, Ruby and PHP
  extensions keep std and unwinding, so a panic in one still surfaces as a host exception.
  *(every package that carries a native library)*
- **Rust — the shared library is built by naming its crate type, not listed in the
  manifest.** `[lib]` now declares only the rlib, which is what fixes `default-features =
  false` (see Fixed). The library every binding loads is built with `cargo cdylib` (an
  alias for `cargo rustc --release --crate-type cdylib` with std off and the `cdylib`
  feature on), the way the static libraries already were; the new `cdylib` feature is that build's no_std panic
  handler, off by default and never for an rlib consumer. In this repository `cargo cdylib`
  replaces `cargo build --release` in every dev loop, and the new `cargo wasm-module` builds
  the wasm32-wasip1 module; a plain `cargo build` now produces the rlib and no shared
  library. *(crates.io, and every dev loop)*
- **Python — the wheels are built, installed and attested in CI, and the release publishes
  them unchanged.** Through 0.4.0 they were built in `release.yml` at the tag, so the first
  time a wheel was ever installed was after other registries had published; 0.4.0's osx-x64
  wheel failed there. All eight are now built on every CI run by the forge's
  `hyper-build-wheels.yml`, installed on their own platform and called into, and
  `release.yml` verifies their count, version and provenance before uploading them. Because
  the forge signs them, `gh attestation verify` on a wheel now takes
  `--signer-repo SkunkWerkx/.github` (or `--owner SkunkWerkx`); wheels up to 0.4.0 verify
  with `--repo` alone. *(PyPI)*
- **PHP — the Composer package no longer carries the other bindings.** A `.gitattributes`
  `export-ignore` list keeps the C#, Java, Python, Ruby, Rust and Swift trees, the
  workflows and PHP's own tests out of the archive Packagist serves: 2.6 MB against
  3.5 as downloaded, 6.1 MB against 8.5 unpacked. `go/` stays in, because
  the Go module proxy builds its zip from the same kind of archive. *(Packagist)*
- **Rust — the crate is rustfmt-clean and CI keeps it that way.** `cargo fmt` had drifted
  across most of `src`, the tests, the benchmarks and the no-panic example; it is applied
  throughout, and a new `check-fmt` job runs `cargo fmt --check` on every PR. The
  `clippy::chunks_exact_to_as_chunks` warnings are gone too: the Python batch path and the
  batch tests use `as_chunks::<16>()`, which also drops an `unwrap` from the former.
  Formatting only otherwise; no behavior changes. *(repository only)*

### Fixed

- **Rust — `default-features = false` builds on every target, not only bare metal.** Cargo
  builds every crate type a dependency lists, and a no_std cdylib has no panic handler, so
  through 0.4.0 a `default-features = false` consumer failed with "`#[panic_handler]`
  function required, but not found" on any target that can produce a cdylib: the
  developer's own machine and `wasm32-unknown-unknown`. Bare-metal targets drop the crate
  type, which is why the `thumbv7em` check in CI never saw it. CI now builds a real
  `default-features = false` consumer on the host and for `wasm32-unknown-unknown`.
  *(crates.io)*
- **Rust — `Uuid::from_str` no longer panics on a stray hyphen.** The parser skipped hyphens
  wherever they fell, so a 36-character string with an extra one in the last group shifted
  the hex pairing and read one byte past the end. `00000000-0000-0000-0000--00000000000` is
  the shortest example. The digit pairs are now read at their fixed offsets, so a misplaced
  hyphen is just a non-hex digit and the result is `ParseUuidError`. *(crates.io)*
- **Rust — a short buffer passed to `new_v6_batch`/`new_v7_batch` is an error, not a panic.**
  It returns the new `BufferTooSmall` and leaves the buffer untouched. The bindings were never
  exposed: each sizes its own buffer. *(crates.io)*
- **Rust — `v7::now_v7` no longer panics on a clock set before 1970.** It returns
  `TimestampOutOfRange`, the same as a clock so far ahead that its milliseconds overflow a
  `u64` (which used to be silently truncated). *(crates.io)*
- **Rust — `Timestamp::to_unix_millis` saturates instead of overflowing.** For more than
  `u64::MAX / 1000` seconds it panicked in a debug build, and in a release build it wrapped
  into a valid-looking timestamp, so `new_v6_at`/`new_v7_at` minted a UUID for the wrong
  time. It now saturates at `u64::MAX`, which both generators reject as out of range.
  *(crates.io)*
- **Ruby — the native extension cannot panic on an uninitialized exception cache.** It
  falls back to `RuntimeError` rather than panicking. `init` fills the
  cache before defining any method, so the fallback is unreachable in practice. *(RubyGems)*

### Upgrade note

The Rust crate is the one package with a breaking change, and the reason this is a minor
release rather than a patch: `NewV6Error` and `NewV7Error` gained a variant and became
`#[non_exhaustive]`, so a `match` on either one outside the crate needs a wildcard arm. Every
other binding is a drop-in: the C ABI only gained a return code no binding can receive, and
the bindings' own APIs are unchanged.

## [0.4.0] — 2026-10-01

Six themes. *A load probe everywhere*: the core now reports its own version, and every
binding fronts it with an availability check, the pair HyperCast already had. *musl*:
`linux-musl-x64` and `linux-musl-arm64` are built, attested and shipped, so Alpine gets a
native library instead of a glibc one that cannot load. *Only supported runtimes*: every
floor that had reached end of life is raised, and the floors are now tested. *The core
links in*: Swift on Linux, which is what adds musl and WebAssembly to that binding, and Go's
cgo build and C# Native AOT, which now carry no shared library to extract or load.
*Faster where it was slow for no reason*: Java's FFM calls are compiled rather than
interpreted in a GraalVM Native Image, and Python and Ruby calls cost about half what they
did. *Measured again*: every benchmark table is re-measured on x86-64, and most headline
ratios are smaller for it. Around those, the fixes from a full audit of all eight bindings,
and the test and dev-loop setup carried back from HyperCast's wasm port.

### Added

- **Python — `v6_unix_millis` and `v7_unix_millis`.** The embedded timestamp as the integer
  the core returns, Unix-epoch milliseconds, with no `datetime` built around it: 161 ns
  against 252 for `v7_timestamp` and 401 for stdlib's `UUID.time`. Unlike `v7_timestamp`
  it cannot overflow — the whole 48-bit field fits an `int`. Both backends. *(PyPI)*
- **Swift — musl Linux and WebAssembly.** The binding builds with Swift's static Linux SDK
  (`--swift-sdk x86_64-swift-linux-musl`, and arm64) and with its WebAssembly SDK
  (`wasm32-unknown-wasip1`). Neither target can open a shared library, so the core is
  linked in: `swift/HyperUuidCore.artifactbundle` carries one no_std static library per
  triple, about 20 KB each, built by `cargo staticlib` and attested like every other native
  binary. CI runs the suite under WasmKit and a smoke executable (`swift/StaticSmokeTest`)
  through the musl SDK, on Swift 6.4 and on the 6.2 floor. Through 0.3.0 a musl build
  stopped at a compile error. *(`.package(url:)`)*
- **`hyperuuid_version` — the load probe, in the core and in every binding.** A
  zero-argument export returning the core's version packed `major << 16 | minor << 8 |
  patch`, the same shape as `hypercast_version`, so a host can prove the library it loaded
  is the one its binding was built against before minting anything. Each binding fronts it
  with a check that never throws and the loaded version as text: C#
  `UuidGenerator.IsAvailable`/`NativeVersion`, Java `isAvailable()`/`nativeVersion()`, Go
  `Available()`/`LoadError()`/`NativeVersion()` with `ErrNativeUnavailable` for
  `errors.Is`, Swift `isAvailable`/`nativeVersion()` with a public `NativeLibraryError`,
  Ruby `HyperUuid.available?`/`native_version`, PHP `HyperUuid::isAvailable()`/
  `nativeVersion()`, Python `native_version()`, and `hyperuuid::hyperuuid_version()` in
  Rust. On every backend, wasm included. A library that predates the export (0.3.0 and
  earlier) reads as unavailable. *(every package)*
- **musl (Alpine): `linux-musl-x64` and `linux-musl-arm64`.** Built inside an Alpine
  container with the unwinder linked statically, so the library depends on musl's libc and
  nothing else and loads on a bare `alpine`, `python:alpine` or `golang:alpine` image. In
  the NuGet package, the jar, the gems, `go/native/` and `php/src/native/`, and as
  `musllinux_1_2` wheels. Each binding resolves it for a process that has a musl loader
  mapped; Ruby runs on its Fiddle backend there. Through 0.3.0 Alpine got the glibc library,
  which does not load under musl. Swift has no dynamic loader on musl and reaches it
  by linking the core in instead (above). *(every package)*
- **C# — `NewV5(Guid, ReadOnlySpan<char>)`.** The `string` overload's path for a name held
  as a slice; nothing is materialized first. *(NuGet)*
- **Java — `Automatic-Module-Name: io.github.skunkwerkx.hyperuuid`**, and a README section
  on `--enable-native-access`. *(Maven Central)*
- **Go — `ErrNegativeCount`.** The batch functions return it for a negative count instead of
  panicking in `make`. `Example*` tests for pkg.go.dev, and the zero-allocation claims held
  by `testing.AllocsPerRun` tests. *(`go get`)*
- **Swift — `fillV6(into:)`/`fillV7(into:)` over an `inout [UUID]` at the current time**,
  which the raw-buffer forms already had. *(`.package(url:)`)*
- **PHP — `Uuid` implements `JsonSerializable`**, so `json_encode` carries the string
  instead of `{}`. *(Packagist)*
- **Python — the package is typed.** `py.typed` ships with a stub for the extension module,
  so mypy and pyright see `uuid.UUID` and `datetime` instead of `Any`; a test type-checks a
  consumer under `mypy --strict`. *(PyPI)*
- **Ruby — `rake native:dev`.** Builds the Magnus extension for the running Ruby and stages
  it where `require` looks, the step `cargo ruby-ext` alone never did. *(dev only)*
- **The declared floors are tested, and so is every wheel.** CI's new musl job runs the PHP,
  Ruby and Python suites on the oldest version each package declares as well as the newest;
  the Go purego backend now runs on Linux and macOS, where only cgo did; and the release
  installs each wheel and calls into it before anything is published. *(dev only)*
- **The AOT and browser smoke tests cross every native entry point** in C#, and Java's AOT
  smoke test calls every public method; each covered about half before, while claiming
  more. *(dev only)*
- **A repeatable Native Image proof of the wasm path.** `./gradlew :aot-smoke-test:nativeRun
  -Pwasm` puts GraalWasm on the smoke test's classpath and runs the binary with
  `-Dhyperuuid.backend=wasm`; the binary prints which backend it took. The 0.3.0 receipt for
  this came from a one-off hand build against the published jar. *(dev only)*
- **JMH through the wasm backend.** `./gradlew :benchmarks:jmh -Pwasm` runs the same suite
  through GraalWasm, with the longer warmup Truffle's runtime compilation needs — HyperCast
  saw error bars wider than the values at the FFM suite's 3×1s — and `-PjmhInclude=<regex>`
  runs a subset. Under GraalVM CE 25.4's JIT that run puts `newV7` at 93 ns against 40 ns
  FFM in the same session, and the README's wasm table is now that run rather than a hand
  loop. *(dev only)*
- **A dev loop for the native library and the wasm module.** The Java build stages
  `rust/target/release` and `rust/target/wasm32-wasip1/release` onto the classpath when
  nothing has been placed under `src/main/resources/native` explicitly, and the Ruby and
  Python backends fall back to the same in-repo builds when the packaged file is absent, so
  `./gradlew test testWasm`, `HYPERUUID_WASM=1 bundle exec rspec` and `HYPERUUID_WASM=1
  pytest` need nothing copied by hand. The Ruby fallback also counts for backend selection:
  `fiddle_library_available?` sees the in-repo build too. Same dev trap as HyperCast's
  README already documents: an extension-feature build overwrites the plain cdylib, and the
  fallback will dlopen it and fail on unresolved `Py*` symbols until a plain
  `cargo build --release` puts it back. `cargo ruby-ext` and `cargo php-ext` (aliases in
  `rust/.cargo/config.toml`) and `python/.cargo/config.toml` now build the extensions into
  their own target directories, so that no longer happens. *(dev only)*
- **A browser proof of the C# WebAssembly package.** `csharp/HyperUuid.WasmSmokeTest` is
  rewritten to import the shipped `build/HyperUuid.targets` and call v4, v5, v6, v7
  and a 1000-id batch through the public `UuidGenerator` API (it previously declared its
  own P/Invokes and no longer worked). `./check.sh` publishes it, loads it in headless
  Chromium and requires `PASS`. *(dev only)*

### Changed

- **Every benchmark table was re-measured on x86-64, and most headline ratios are smaller.**
  The published figures came from an arm64 WSL2 machine whose wall-clock read cost about a
  microsecond and whose JDK random source ran six times slower than this one's — and both
  sat on the far side of the comparisons that produced the largest numbers. Re-measured on
  linux-x64 (an Intel Core i9-11900H) with each binding's own harness: against the `uuid`
  crate, 2x on v5 and v7 and level on v4 and v6 (was 13–16x on v6/v7); against
  `UUID.randomUUID()`, 2.4–4.5x (was 11–17x); against `Guid.NewGuid()`, 5.7–8.1x
  (unchanged); against `Foundation.UUID()`, 9.5–13x; against a naive inline PHP v4, level to
  1.2x (was 1.9–2x). Batch-over-loop multiples that included a clock read per call shrank
  the same way (Swift's from 42–50x to 6–7.5x), and PHP's byte batch is 8x its object batch,
  not 100x. Python and Ruby were measured after the two entries below and are stated
  there. Go's table gained the
  linked-in backend beside the loading one and purego. Every README names the machine and
  the runtime it measured. *(docs)*
- **Java — GraalWasm 25.4.4.1.1.** The wasm backend's optional engine moves from 25.3.4.1
  to the release that matches GraalVM 25.4, in the build, the benchmarks, the AOT smoke
  test and the README's dependency snippet. The two have to match: on a 25.4 JDK the older
  artifacts ran the module interpreted on the JVM, with no error, and failed a Native Image
  build outright. *(docs, dev only)*
- **Python — every call costs about half what it did.** Nearly all of a call was the
  `uuid.UUID` or `datetime` it returned, and the extension built those by calling Python
  callables: `UUID.__new__` and two `object.__setattr__` calls for one, the eight-argument
  constructor for the other. It now allocates the instance and sets its slots through the
  C API (`PyType_GenericAlloc`, `PyObject_GenericSetAttr`) and builds a `datetime` from the
  packed state its own pickling uses, all inside the stable ABI, so the wheels are
  unchanged; and `new_v6`/`new_v7` skip their argument conversion for no argument or a
  plain `int`. On CPython 3.14: `new_v4()` 540 ns to 243, `new_v7(ms)` 726 to 354,
  `v7_timestamp` 466 to 252. Against stdlib that is 3.0–4.2x on generation (was 1.4–2.2x)
  and 1.6–1.9x on timestamp extraction, which used to trail `UUID.time`. *(PyPI)*
- **Ruby — v6 and v7 cost what v4 does.** `Uuid.new` copied the sixteen bytes the core had
  just handed it, and the timestamp argument was range-checked against a 64-bit constant —
  a bignum comparison that cost more than the mint. `new_v4` 317 ns to 234, `new_v7` 512
  to 284 on the Magnus backend: 4.9x and 4.0x `SecureRandom.uuid` (was 3.1x and 1.9x).
  `Uuid.new` still copies a caller's String. *(RubyGems)*
- **Only upstream-supported runtimes.** PHP's floor is 8.2 (8.1 ended 2025-12-31), Ruby's is
  3.3 (3.2 ended 2026-03-31), and Java's is JDK 25 (22, 23 and 24 are end of life; 25 is the
  first LTS with the final FFM API, and the jar is compiled `--release 25`). A consumer on
  an older runtime keeps resolving 0.3.0. *(Packagist, RubyGems, Maven Central)*
- **Python — the floor is 3.11.** CPython 3.9 reached end of life in October 2025 and 3.10
  does on 2026-10-31, so `requires-python` is `>=3.11` and the wheels are built
  `abi3-py311`: still one wheel per platform, covering every CPython from 3.11 up, and the
  same floor HyperCast has. A 3.9 or 3.10 interpreter keeps resolving 0.3.0. A floor past
  3.10 also puts `PyUnicode_AsUTF8AndSize` in the stable ABI, so `new_v5` with a `str` name now hashes the string's own UTF-8 in place
  instead of encoding and copying it on every call. *(PyPI)*
- **A release rebuilds the native libraries at the version it ships.** The libraries now
  report their own version, so the last green CI run from before the version bump is no
  longer reusable: `prepare-release` dispatches CI on the bump commit, staging follows that
  run automatically, and `release.yml` refuses a tag whose CI run or committed libraries
  were built at any other version. *(release machinery)*
- **An architecture with no native build is no longer taken for x64.** Go and PHP report an
  unsupported platform, Swift refuses to compile for it, and Java resolves to no native
  build and falls back to wasm, as its README always said it would; Java also falls back
  when a bundled library will not load. PHP on Windows always loads the x64 library, since
  PHP there is an x64 process even on ARM hardware. *(Maven Central, `go get`,
  `.package(url:)`, Packagist)*
- **Caller errors are the same exception on every backend, and name the mistake.**
  Out-of-range timestamps and batch counts, wrong argument types and null names were
  whatever the backend happened to raise: `NullReferenceException` and `OverflowException`
  in C#, `RangeError`/`NoMemoryError` or a silent wrap in Ruby, `OverflowError` or silent
  coercion in Python, an FFI error in PHP. Each binding now checks once, above its backends.
  Ruby's exceptions are `HyperUuid::TimestampOutOfRangeError`/`RandomSourceError` (the
  `Runtime::` names remain as aliases). *(NuGet, RubyGems, PyPI, Packagist)*
- **`Uuid.parse` takes the 8-4-4-4-12 form only** in Ruby and PHP, matching the core. Both
  used to delete every hyphen first, so bare and misplaced-hyphen strings parsed.
  *(RubyGems, Packagist)*
- **Python — a `datetime` is truncated to its millisecond**, where it was rounded through a
  float and could stamp a UUID up to half a millisecond late. *(PyPI)*
- **Swift and Go open the native library `RTLD_LOCAL`**, and Swift opens it in place: every
  process used to copy it to a fresh temp file and leave it behind. A negative Swift batch
  count is a precondition failure, not an empty array. *(`.package(url:)`, `go get`)*
- **Swift — the floor is Swift 6.2, and Linux links the core in.** On Linux the package
  no longer loads a shared library: the core is a static library SwiftPM links into the
  consumer's executable (a binary target, SE-0482, which is what sets the floor). Nothing
  has to be deployed beside the executable, `UuidGenerator.isAvailable` is always `true` there, and
  `NativeLibraryError` is never thrown. macOS and Windows still load a bundled shared
  library, and find its resource directory under both names SwiftPM uses: `.bundle` (Swift
  6.4's default build system) and `.resources` (6.2 and 6.3 on Windows). A toolchain older
  than 6.2 keeps resolving 0.3.0. *(`.package(url:)`)*
- **Go — a cgo build links the core in.** On Linux and macOS, amd64 and arm64, the core
  is a static library on the cgo link line (`go/staticlib/`), not a shared library embedded
  for every platform, written to a temp file and `dlopen`ed on first use. A program that
  does nothing else is 3.1 MB instead of 6.2 MB, starts without touching the filesystem, and
  runs with no writable temp directory — including fully static, in an empty read-only
  container. One archive serves glibc and musl. `Available()` is always `true` in this
  build. `CGO_ENABLED=0`, Windows and cross-compiles still load through purego, unchanged;
  `-tags hyperuuid_dynamic` keeps cgo and loads the shared library as before. *(`go get`)*
- **C# — a Native AOT publish links the core in.** The package carries a static library
  per RID (`staticlibs/`), and its targets file hands the right one to the AOT linker and
  binds the P/Invokes as direct calls, so the publish directory is one executable with no
  `libhyperuuid` beside it. `<HyperUuidStaticLink>false</HyperUuidStaticLink>` restores the old
  behaviour; a JIT process is unaffected. *(NuGet)*
- **Intel macOS (`osx-x64`) is built and core-tested, with no CI leg of its own.** The
  library is cross-compiled on the Apple silicon runner, attested and shipped in every
  package as before, and the Rust core's own suite runs on it under Rosetta 2. No binding's
  suite runs there any more, and there is no `x86_64-darwin` precompiled gem: Ruby on an
  Intel Mac installs the universal gem and runs on Fiddle, the slower backend (2,299 ns
  against 416 ns per `new_v4` where both were last measured side by side, on win-arm64). The `osx-x64` wheel is cross-built on the same runner and still installed
  and called into, under an x64 Python, before it is published. The leg took 37 minutes
  against 8 on Apple silicon, on hardware Apple stopped selling in 2023.
  *(RubyGems; CI for everything else)*
- **CI builds on Ubuntu 26.04 and tests Swift on 6.4.** The Linux legs name `ubuntu-26.04`
  and `ubuntu-26.04-arm` rather than `ubuntu-latest`. The glibc floor of the shared
  libraries is unchanged at 2.34, and CI now fails a Linux leg whose library references
  anything newer.
- **C# — a Blazor WebAssembly project below .NET 11 gets warning `HYPERUUID001` and no
  native link**, instead of the wasm wiring applying to every browser project. *(NuGet)*

### Fixed

- **Java — every FFM call in a GraalVM Native Image went through the method-handle
  interpreter.** A native image built from this jar ran `newV7(long)` in 6.4 µs where the
  JVM takes 36 ns, 180 times slower and forty times slower than the wasm backend in the
  same binary. The downcall handles were `static final` but bound to the library's
  addresses, so their class initialized at run time, and Native Image only compiles a call
  through a handle that is a constant when the image is built. The handles are now one per
  C signature, created without an address in a holder class
  (`UuidGenerator.Downcalls`) that a `native-image.properties` in the jar initializes at
  image build time; each call passes the export's address as its first argument. The
  big-endian layout a UUID is read through moved with them for the same reason. In a native
  image: `newV7(long)` 78 ns, a 1000-UUID byte fill 12.8 µs (was 19), a `UUID[]` fill
  31 µs (was 162). Nothing changes on the JVM, and a consumer's `native-image` build
  inherits the setting with no configuration. *(Maven Central)*
- **PHP — the batch benchmark timed the library load.** `bench/UuidBatchBench.php` ran one
  unwarmed revolution per iteration, and phpbench runs each iteration in a fresh process,
  so the ~0.7 ms it takes to load the native library sat inside every figure: the README's
  batch table read 0.64 ms against 0.87 ms, a 1.4x gain, where the batch is 76 µs against
  285 µs for the loop, 3.8x. The suite now warms up before it measures and covers the byte
  batches too, so the README's bytes-versus-objects figure is reproducible from the repo.
  *(dev only)*
- **C# — a Blazor WebAssembly app could not use HyperUuid and HyperCast together.** Each
  package's wasm static library bundled its own copy of Rust's standard library, and the
  two collided at link time: `wasm-ld: duplicate symbol: rust_eh_personality`. The library
  is now built without std (`cargo wasm-staticlib`: `--no-default-features` plus a
  `staticlib` feature that supplies the panic handler std would have, with panics
  aborting), so there is nothing to collide. Proven by linking both packed
  packages into one Blazor app and running it in headless Chromium; CI fails the build if
  the library ever defines `rust_eh_personality` again. *(NuGet, `hyperuuid` crate)*
- **C# — a Blazor WebAssembly app that reached the package through a class library got no
  native link at all.** NuGet imports `build/` only into a project that references a package
  directly, so an app depending on a library that depends on HyperUuid received the managed
  assembly and none of the wasm wiring. The package now also ships `buildTransitive/`,
  which flows to every project downstream, and an app using both HyperUuid and HyperCast is
  handed the exception-handling translation flag once instead of twice. The file now sits at `build/HyperUuid.targets`, with no target-framework folder, since it gates itself. Proven with
  a packed `.nupkg`, a class library and a Blazor app in headless Chromium. *(NuGet)*
- **An empty v5 name crossed the C ABI as a null pointer.** C#, Go, Ruby's Fiddle backend
  and Swift's raw-buffer form hand over null for a zero-length name, and `uuid_new_v5` built
  a slice from it, which is undefined behaviour. The export no longer touches the pointer
  when the length is zero, and every binding pins the empty-name vector. *(every package)*
- **Java — a batch count past `Integer.MAX_VALUE / 16` wrote past a Java array.**
  `count * 16` wrapped to a small or zero length while the core still wrote the full batch.
  Such a count, or a negative one, is `IllegalArgumentException` on both backends.
  *(Maven Central)*
- **Python — `new_v6_batch`/`new_v7_batch` narrowed `count` to 32 bits.** `2**32 + 1`
  minted one UUID and returned it as the batch, and a count the allocator refused aborted
  the interpreter. Out of range is `ValueError`, unallocatable is `MemoryError`. On the wasm
  backend a failed buffer regrow left a dangling guest pointer. *(PyPI)*
- **Python — a `bytes` name cost about a microsecond more than a `str` one in `new_v5`.**
  The derived PyO3 extractor built and discarded a `TypeError` on every `bytes` call; a
  hand-written one checks the type directly. *(PyPI)*
- **Swift — `newV6(_: Date)`/`newV7(_: Date)` trapped on a date before 1970**, and a missing
  resource bundle crashed the process through SwiftPM's generated accessor. The first throws
  `timestampOutOfRange`; the second is a thrown `NativeLibraryError` and
  `isAvailable == false`, with the deployment requirement documented. *(`.package(url:)`)*
- **Go — a core missing a symbol panicked on the purego backend** and left the package
  half-initialised; it is a load error, as on cgo. `NewV5` could report `ErrRandomSource`,
  which version 5 cannot produce. *(`go get`)*
- **Ruby — on Alpine, 0.3.0 loaded the glibc library and the first call raised
  `Fiddle::DLError`**; the wasm backend failed with `NoMethodError` on a module missing an
  export. *(RubyGems)*
- **Java — selecting wasm without GraalWasm now says what to add.** The message naming the
  two artifacts existed but was unreachable. *(Maven Central)*
- **Docs that had drifted from the code.** C#'s shipped XML docs said the build "ships
  linux-arm64 only"; the Python READMEs described an sdist that is not published; the root
  README still said the batch functions allocate; Go's and PHP's READMEs gave commands and
  paths that do not exist. PHP's README now says how to enable FFI under a web SAPI.
  *(docs only)*
- **C# — Blazor WebAssembly on .NET 11 failed in the browser.** .NET 11 links browser-wasm
  with the new exception-handling encoding while the precompiled Rust standard library
  inside the static library uses the legacy one; the link succeeded and the browser then
  refused the module (`module uses a mix of legacy and new exception handling
  instructions`). `HyperUuid.targets` now appends Binaryen's translate-to-exnref pass to the
  SDK's post-link `wasm-opt`. WebAssembly is documented as .NET 11 and later only.

## [0.3.0] — 2026-09-03

Two themes. The first is *one core, one more way in*: Java, Ruby, Python and Go can now run
the Rust core as a `wasm32-wasip1` module inside the process, through a wasm engine the
ecosystem already has, so a platform with no native build in the package still has a working
backend and nothing has to be `dlopen`'d at all. The second is the carrier diet HyperCast
0.2.0 ran, ported back to the three bindings here that had the same shape underneath: a
confined arena or a heap array wrapped around a native call that never needed one. Measured
before and after on one machine in one session; the core and every UUID it produces are
untouched.

### Added

- **A wasm backend in Java, Ruby, Python and Go.** The core built as a `wasm32-wasip1`
  module, `hyperuuid.wasm`, ships beside the native libraries in the jar, the gems and the
  wheels, and is committed under `go/native/`; a wasm engine the ecosystem already has runs it
  in-process, behind each binding's existing backend switch, with the engine an optional
  dependency the consumer adds only if they want this path:
  - **Java** — [GraalWasm](https://www.graalvm.org/webassembly/), `-Dhyperuuid.backend=wasm`,
    or automatic when the jar has no native build for the platform. `org.graalvm.polyglot:wasm`
    is `compileOnly` and never in the POM; `UuidGenerator.backend()` reports which path won.
  - **Ruby** — the [wasmtime](https://rubygems.org/gems/wasmtime) gem, `HYPERUUID_WASM=1`, or
    automatic when no native library exists for the platform. `HyperUuid::BACKEND` reports
    `:wasm`; `spec/wasm_backend_spec.rb` pins the outputs byte-for-byte against Fiddle.
  - **Python** — [wasmtime-py](https://github.com/bytecodealliance/wasmtime-py) via
    `pip install hyperuuid[wasm]`, `HYPERUUID_WASM=1`, or automatic when the PyO3 extension
    fails to import. `hyperuuid.BACKEND` reports `"wasm"` or `"native"`.
  - **Go** — [wasmtime-go](https://github.com/bytecodealliance/wasmtime-go) behind
    `-tags hyperuuid_wasm`, opt-in only and never selected automatically; the tag compiles in
    exactly one backend. cgo throughout, so no win-arm64 build.

  Measured on one box, through each shipped binding: `new_v7` at 420 ns under GraalVM's JIT
  and 181 ns under Native Image (3.1 µs interpreter-only on a stock JDK), 867 ns from Ruby,
  6.2 µs from Python, 3.1 µs from Go, against 64 / ~450 / 850 / 142 ns native; the 1000-UUID
  byte fills land at 15.9 / 40.6 / 41 / 41 µs against 15.8 / 24 / 18.7 / 17.6 µs native. Every
  call is serialized under a lock, because neither a GraalWasm `Context` nor a wasmtime
  `Store` is safe for concurrent use; the native backends stay lock-free. The module exports
  wasi-libc's `malloc`/`free` through two linker flags in `rust/.cargo/config.toml`, because a
  host-picked offset into the guest's initial memory collides with dlmalloc and corrupted a
  batch mid-buffer. CI builds the module on every leg and runs the four suites a second time
  through it. *(Maven Central, RubyGems, PyPI, `go get`)*
- **`newV5(namespace:name:)` over an `UnsafeRawBufferPointer`** in Swift — the primitive the
  `String` and `[UInt8]` forms now wrap. *(`.package(url:)`)*
- **The wasm module is attested like every native library.** `hyperuuid.wasm` carries the
  same build-provenance attestation as the six native builds, signed by the reusable workflow
  in `SkunkWerkx/.github`, and `stage-native-binaries.yml` refuses to commit it under
  `go/native/` unless that attestation verifies. Every README now has a Verifying provenance
  section with the exact `gh attestation verify` command and flags for its artifact.
  *(all packages; docs and release machinery)*

### Changed

- **Java: nothing is copied on the way across.** Every downcall is linked
  `Linker.Option.critical(true)`, so a caller's `byte[]` — a v5 name, a batch destination,
  sixteen bytes to reorder in place — is pinned and handed to the native side directly; the
  single-UUID doors use one per-thread 16-byte in/out scratch instead of an
  `Arena.ofConfined()` opened and torn down per call, written and read as two big-endian
  longs. `reachability-metadata.json` registers the option and the GraalVM Native Image
  smoke test passes on it. JMH: `newV4` 155 → **102 ns**, `newV5` 230 → **102 ns**, `newV6`
  128 → **67 ns**, `newV7` 125 → **77 ns**, each 112 → 32 B/op; `fillV7(byte[])` now
  **0 B/op** — the caller's array is written in place. *(Maven Central)*
- **Go: the UUID crosses by value.** The cgo shims keep the sixteen bytes on their own stack
  and return them as a struct, and take a UUID argument the same way, so no Go pointer
  crosses except a caller's own slice: `NewV4`/`NewV6At`/`NewV7At` **1 → 0 allocs**,
  `NewV5String` 3 → 1 (Go's own `[]byte(name)`), `V6`/`V7UnixMillis` 75 → **58 ns, 0 allocs**.
  Per-call time on the generators barely moves, because entropy, not the crossing, is what
  those doors cost; the README's "structural floor" claim is corrected. purego is unchanged.
  *(`go get`)*
- **Swift: zero mallocs per call.** `uuid_t` on the stack is the scratch and the result —
  no heap `[UInt8]` for the out-value or the inputs — the v5 name crosses via `withUTF8`,
  the batch object doors fill their result array in place through the existing fill path,
  and the library handle is a class reference rather than a 13-field struct copied per call.
  `newV4` 1 → **0 mallocs**, `newV5` 3 → **0**, `newV7Batch(1000)` 86 → **17 µs** and 1002 →
  **1** malloc. *(`.package(url:)`)*
- **Ruby: the gemspec declares no wasmtime.** The engine is a Gemfile group for this repo's
  own suite, not a development dependency of the gem, so `gem install hyperuuid` and
  `bundle install` against the gem pull in nothing new. *(RubyGems)*

### Upgrade note

Drop-in for every binding. Nothing is removed or renamed. The wasm backends are opt-in and
change nothing until asked for: no new runtime dependency in any package (Java's GraalWasm
is `compileOnly`, Ruby's wasmtime a Gemfile group for the suite, Python's an extra, Go's behind a
build tag — though wasmtime-go does now appear in `go.mod`, so it enters a consumer's module
graph without entering their binary). The Rust crate's source is unchanged since 0.2.1; the
only addition under `rust/` is the `.cargo/config.toml` that exports `malloc`/`free` on
`wasm32-wasip1`, which applies to builds run from that directory and to nothing a consumer
compiles. The crate takes the coordinated version like every other package.

## [0.2.1] — 2026-09-02

A release-machinery fix. No API changes in any binding — but **0.2.0 did not reach Maven
Central**, so this is the version Java consumers want, and it is the first release whose crate
is signed.

### Fixed

- **The Java binding now builds its javadoc**, unblocking the Maven Central publish that
  failed on 0.2.0. Sixteen `@param` tags were missing from the destination-buffer and
  raw-byte SQL-order methods added in 0.2.0, and `javadoc -Xwerror` — set in
  `java/build.gradle.kts` — correctly refused them. **0.2.0 is absent from Maven Central and
  will stay absent**; it cannot be published now that the version is spent elsewhere. Java
  consumers should go straight from 0.1.1 to 0.2.1, which carries everything 0.2.0 added.
  *(Maven Central)*
- **The published crate is attested again.** On 0.2.0 the attestation step ran *after*
  `cargo publish` and could not find the packaged `.crate`, so the crate uploaded and the
  signing failed — and a crates.io publish is irreversible, which left 0.2.0 permanently
  unsigned. The release pipeline now packages, attests, and only then publishes, so the same
  failure would stop the release while it is still reversible. **The 0.2.0 crate has no
  provenance attestation and cannot be given one**; its integrity is still checkable against
  the index checksum cargo verifies on every download, and 0.2.1 restores full provenance.
  *(crates.io)*

### Changed

- **crates.io publishing is tokenless**, using Trusted Publishing over OIDC rather than a
  stored API token — short-lived credentials, minted per run and revoked when the job ends.
  Consumer-invisible; recorded because it changes what a compromise of this repository's
  secrets could reach. *(crates.io)*
- **CI runs `javadoc` on every pull request.** The gate that caught this existed all along —
  it simply never ran outside a release. C# and Rust get their doc enforcement from
  compilation CI already performs (`CS1591` with warnings-as-errors, `#![deny(missing_docs)]`);
  Java's `-Xwerror` only fired during the Maven publish, so undocumented members passed every
  PR and failed the release instead. *(CI only, no package change)*

### Upgrade note

Drop-in from 0.2.0 for every binding except Java, where it is the first available 0.2.x.
Nothing else changed: same API, same behaviour, same native core.

If you verify provenance, note the one gap this release closes and the one it cannot:

```sh
# 0.2.1 — every package attested, including the crate
gh attestation verify hyperuuid-0.2.1.gem --repo SkunkWerkx/HyperUuid

# 0.2.0 — the .crate alone has no attestation; every other package does
```

## [0.2.0] — 2026-09-02

The theme is *stop paying for objects you didn't ask for*. Every binding already made one
native call per batch; what cost real time was the per-item object construction wrapped around
it. Eight packages now expose the raw bytes directly, and the wins scale with how expensive
each language's object construction is — 73x in PHP, 35x in Python, ~11x in Ruby.

Alongside that: Ruby's compiled Magnus extension now ships for **both** Windows architectures,
so the slow `Fiddle` fallback is no longer the only option anywhere mainstream, and every
registry's package now carries build provenance rather than just NuGet's.

### Added

- **Raw-byte and destination-buffer APIs, across all eight packages.** One cross-binding parity
  pass, each shaped to what the language can actually do:
  - **C#** — a non-throwing `Try*` twin for every fallible operation (`TryNewV4`/`V6`/`V7`,
    `TryFillV6`/`V7`), so a `Result<T>`-shaped gateway no longer needs a `try`/`catch` per call;
    `Span<byte>` overloads for `V6`/`V7To`/`FromSqlOrder`; `Span<byte>` overloads for
    `FillV6`/`V7`. *(NuGet)*
  - **Go** — `FillV6`/`V7` and `FillV6`/`V7Bytes`, each with an `At` variant, plus
    `V6`/`V7To`/`FromSqlOrderBytes` rewriting a caller's 16 bytes in place. `uuid.UUID` is
    `[16]byte`, so a whole batch lands in the caller's slice in one native call with no
    per-element conversion: `FillV7At` measures 18,355 ns / **0 B / 0 allocs** per 1000, against
    138,646 ns and 1000 allocs for individual calls. *(`go get`)*
  - **Swift** — `fillV6`/`fillV7` over both an `UnsafeMutableRawBufferPointer` and an
    `inout [UUID]`, plus `v6`/`v7To`/`FromSqlOrder(bytes:)`. Foundation's `UUID` wraps `uuid_t`,
    already RFC 9562-ordered, so the array form needs no conversion either — asserted with a
    `precondition` on `MemoryLayout<UUID>` rather than assumed. Adds
    `Error.bufferNotWholeUUIDs`. *(`.package(url:)`)*
  - **Java** — `fillV6`/`fillV7` over both `UUID[]` and `byte[]`, plus
    `v6`/`v7To`/`FromSqlOrder(byte[])` in place. `java.util.UUID` is two `long`s rather than 16
    ordered bytes, so — like C# and unlike Go/Swift — the `UUID[]` form removes the allocation
    but still rebuilds each element; the `byte[]` form is the one that removes real work, and
    both say so. *(Maven Central)*
  - **Python** — `fill_v6`/`fill_v7` write into a caller's `bytearray`: **~35x** on a
    1000-UUID batch, 650 µs → 18.5 µs. The largest proportional gain of the typed languages,
    because `new_v7_batch` was building 1000 `uuid.UUID` instances around a single native call.
    Takes a `bytearray` specifically, not the general buffer protocol, which needs a
    `Py_buffer` that only entered the stable ABI in 3.11. *(PyPI)*
  - **Ruby** — `new_v6_batch_bytes`/`new_v7_batch_bytes`: **~11x**, 400 µs → 35 µs. No Rust
    change at all; the Runtime layer already had the native core's bytes as one binary `String`
    and was immediately slicing them into objects. *(RubyGems)*
  - **PHP** — `newV6BatchBytes`/`newV7BatchBytes`: **73x**, 2147 µs → 29.3 µs, the largest
    speedup in the repo. PHP's per-object construction cost is the steepest here, so removing
    it gains the most. *(Packagist)*
- **`Guid.Timestamp`** — a nullable extension property recovering the UTC timestamp embedded in
  a version 6 or 7 UUID, `null` for any other version. Written as a C# 14 `extension` block,
  the only form that can express a *property*: reading a timestamp out of bits the value
  already holds is a projection, not an action. It re-spells `UuidGenerator.GetTimestamp`,
  which keeps the logic, and a test pins the two to identical results on every version so they
  cannot drift. Works on any `Guid`, including one from `Guid.CreateVersion7()`. *(NuGet)*
- **Precompiled Ruby platform gems for Windows** — `x64-mingw-ucrt` and `aarch64-mingw-ucrt`,
  joining the existing linux and macOS ones. Windows is where the `Fiddle` fallback cost the
  most, and both architectures now get the compiled Magnus extension instead: measured on
  win-x64, `new_v4` in 406ns against Fiddle's 2407ns (**5.9x**) and `new_v7` 595ns against
  2759ns (**4.6x**); on win-arm64, 416ns against 2299ns (**5.5x**) and 621ns against 2474ns
  (**4.0x**). Windows-on-ARM had been the one mainstream platform still on the fallback.
  *(RubyGems)*
- **Fat platform gems.** A Magnus extension is bound to a single Ruby minor — there is no
  `abi3` equivalent to collapse that axis the way PyO3 does — so each platform gem now carries
  one compiled extension per supported Ruby, under `lib/hyperuuid/<minor>/`, and picks at
  `require` time. Ruby 3.4 and 4.0 today; anything outside that grid still resolves the
  universal zero-compile Fiddle gem automatically. *(RubyGems)*
- **Build provenance on every registry's package, not just NuGet's.** The gem, the wheel, the
  crate and the jars all shipped unsigned at 0.1.1 even though the native binaries inside them
  were signed. Each is now attested, and the gates that were missing on the way in are in
  place: the RubyGems job verifies all ten native artifacts before packing rather than
  trusting them, attests `pkg/*.gem` before the push so a failure stops the release while it is
  still reversible, then re-fetches each gem from the CDN and records attested-vs-served
  digests — turning "the registry stores an upload verbatim" into a per-release measurement
  instead of a belief. Verify with
  `gh attestation verify <file> --repo SkunkWerkx/HyperUuid`. *(all registries)*

### Changed

- **Both Windows Magnus extensions build the `gnullvm` Rust target rather than `gnu`** — same
  mingw-w64/UCRT ABI, LLVM instead of GCC. `rb-sys`'s own table maps `x64-mingw-ucrt` to
  `x86_64-pc-windows-gnu`, but that describes the toolchain it cross-compiles *with*, not an
  ABI requirement. The GCC target statically links libgcc; the LLVM one uses compiler-rt. Net
  effect on the shipped extension: **1,612,742 → 342,016 bytes, 79% smaller**, with `.text`
  landing next to the arm64 build's. Both the load into RubyInstaller's GCC-built Ruby and
  unwinding across the boundary (magnus turns Rust panics into Ruby exceptions, and this swaps
  the unwinder) were tested on real hardware rather than reasoned about. *(RubyGems)*
- **The release profile enables `lto = true` and `codegen-units = 1`.** Applies to builds of
  this repo — every binding's cdylib and the three extension features — and never to a
  downstream crates.io consumer, who gets their own workspace's profile. *(all packages)*
- **Ruby platform gems declare `required_ruby_version >= 3.4, < 4.1`**, narrower than the
  gemspec's own `>= 3.2`. A platform gem is only correct on the ABIs actually inside it, and
  RubyGems declining it is the only guard that runs *first* — a wrong-ABI extension must never
  be installed at all. On Windows it would at least fail to load cleanly, but Linux extensions
  don't link libruby, so one can load successfully against the wrong ABI and misbehave later.
  *(RubyGems)*

### Upgrade note

The new byte-returning forms are **only** faster when bytes are the destination — a database
bind parameter, a wire format, a bulk `COPY`. This inverts the usual "batch is faster" advice
and is worth reading before switching: in Python, filling and then constructing `uuid.UUID`
objects measures ~1210 µs against `new_v7_batch`'s 650 µs, roughly twice as slow, because the
extension's internal fast path beats anything callable from Python. Ruby and PHP are the same
story — slicing the returned string yourself only relocates the identical allocations into your
own code. If you want objects, keep using the existing batch methods. Nothing is deprecated.

## [0.1.1] — 2026-08-31

### Added

- **The Rust core is genuinely `#![no_std]`** under a new default-on `std` feature, so the
  `no-std` category the crate has published since 0.1.0 is compiler-enforced rather than
  asserted. Default-on rather than unconditional because the crate also builds the `cdylib`
  every other binding dlopens, and a linked artifact needs a `#[panic_handler]` only std
  supplies. *(`hyperuuid` crate)*
- **The crate no longer links `alloc` either**, and now carries the `no-std::no-alloc` category
  alongside `no-std`. *(`hyperuuid` crate)*
- LICENSE and README are now bundled inside every package that can carry them, so the license
  text ships with the artifact rather than only being named in its metadata.
  *(NuGet, Maven, PyPI, RubyGems)*
- CI gained a `check-no-std` job. Every other cargo invocation in the pipeline compiles the
  *std* configuration, so nothing else would notice a `use std::` creeping back into the core.
- New tests: `tests/v7_counter_race.rs` (the monotonic counter under 8-thread contention,
  including its first concurrent calls while the seed is landing) and per-item entropy
  placement assertions for both batch functions. *(`hyperuuid` crate)*

### Changed

- `NewV6Error`/`NewV7Error` implement `core::error::Error` instead of `std::error::Error`. These
  are the same trait — `std::error::Error` is a re-export — so callers see no difference.
  *(`hyperuuid` crate)*
- `getrandom`'s std-only error impl now rides the `std` feature instead of being pinned on
  unconditionally, so it is no longer forced into every consumer's dependency graph.
  *(`hyperuuid` crate)*
- `v7::now_v7` is compiled out without the `std` feature, joining the `wasm32` gate it already
  had. It is the only API that reads a system clock. *(`hyperuuid` crate)*
- `v7`'s process-global monotonic counter replaced `std::sync::OnceLock` with a lock-free seed
  fold over `core::sync::atomic`. The seed is *added* rather than stored, so it commutes with
  concurrent increments instead of clobbering one; the RFC 9562 §6.2 ordering guarantee is
  unchanged. *(`hyperuuid` crate)*
- `new_v6_batch`/`new_v7_batch` no longer allocate. Their single `getrandom` call now draws into
  the caller's own output buffer, and each item's entropy is moved to its final octets as the
  batch is written backwards — no scratch buffer on the heap, and no fixed stack frame either.
  Benchmarked against the previous implementation on the same machine: v7 slightly faster, v6
  within noise; the published batch speedups still hold. *(`hyperuuid` crate)*
- **Behavior change on an error path.** The batch functions draw entropy before assembling any
  UUID, so on `NewV6Error::Random`/`NewV7Error::Random` no UUID has been written but the front of
  `out` may hold partial bytes from the failed draw. Previously `out` was left untouched. Treat
  the buffer as clobbered rather than intact when a batch call returns `Err`.
  *(`hyperuuid` crate)*
- Documentation corrected across the bindings where it still described the retired ctypes
  backend, and each binding's README now stays about that binding. Registry and CI badges added
  to all of them. *(docs only, all packages)*

### Upgrade note

For essentially everyone this is a drop-in patch release: default features are on and the public
API is unchanged. The one exception is a `Cargo.toml` that already said
`default-features = false` — in 0.1.0 the crate had no default features, so that line was inert
and you still got a full std build. It now means what it says, and `v7::now_v7` disappears.
Either drop the line, or take the no_std path deliberately, which additionally needs a
`getrandom` custom backend and your own timestamps.

The C ABI is untouched — all 12 exported symbols are identical — so the seven non-Rust bindings
carry no API or behavior change beyond the packaging and documentation entries above.

## [0.1.0] — 2026-08-30

First coordinated release — all eight packages published together from one tag, and the first
tag to go out through the repository's own release pipeline rather than by hand. Full notes:
[v0.1.0 release](https://github.com/SkunkWerkx/HyperUuid/releases/tag/v0.1.0).

### Added

- One RFC 9562 UUID engine written in Rust and called directly from C#, Java, Go, Swift, Ruby,
  PHP and Python — published to crates.io, NuGet, Maven Central, PyPI, RubyGems, Packagist, and
  git tags for Swift and Go.
- v4 (random), v5 (deterministic, namespace-based), v6 and v7 (time-sortable, with a real
  monotonic counter for v7) on every binding, plus batch generation, timestamp extraction, and
  SQL Server byte-ordering for clustered `uniqueidentifier` columns.
- Go's module is tagged separately as `go/v0.1.0`, a Go modules requirement for a subdirectory
  module, pushed alongside the bare tag.

### Notes

- v1 and v3 are deliberately not implemented; RFC 9562 treats them as superseded by v6 and v5.
- Every binding was verified by pulling it from its real live registry into a fresh scratch
  project and generating a UUID — not by a passing CI job alone. The same `(DNS, "example.com")`
  input produces a byte-identical v5 UUID on all eight.
- Go is a deliberate control group and is *slower* per call than `google/uuid`, which is pure
  compiled Go with no FFI boundary. Reported rather than omitted.
- PHP's per-call cost roughly halved before this release (~570 ns to ~305 ns, where the diet was
  measured) purely by deleting wrapper — static scratch reused across calls, inputs crossing as
  zero-copy `const char *` strings — with no change of mechanism, which is what brought it level
  with a naive inline v4.
- Known gaps at this release: free-threaded CPython (3.13t/3.14t) unsupported; WebAssembly proven
  for Rust and C# only; PHP skips win-arm64, which PHP itself has never shipped a native build
  for.

[Unreleased]: https://github.com/SkunkWerkx/HyperUuid/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.9.0...v1.0.0
[0.9.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/SkunkWerkx/HyperUuid/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/SkunkWerkx/HyperUuid/releases/tag/v0.1.0
