# Bundled Showcase starter

`showcase.zip` is the unmodified GitHub source archive of
[samoylenkodmitry/cranpose-showcase v0.1.37 at 684c7397ce9018149323d0f49893d64d73ff1f40](https://github.com/samoylenkodmitry/cranpose-showcase/tree/684c7397ce9018149323d0f49893d64d73ff1f40).
It uses Cranpose 0.34.0 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: https://codeload.github.com/samoylenkodmitry/cranpose-showcase/zip/684c7397ce9018149323d0f49893d64d73ff1f40

SHA-256: `65133ef4bf7c88c0c0af564ec53c6c10f72a325dab14f232b18bdb309f51c1fc`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
