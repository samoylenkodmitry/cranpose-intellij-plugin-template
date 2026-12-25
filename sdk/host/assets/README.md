# Bundled Showcase starter

`showcase.zip` is the unmodified GitHub source archive of
[samoylenkodmitry/cranpose-showcase v0.1.36 at 3f3eab8e5914d4974c291b0050973104772b5b27](https://github.com/samoylenkodmitry/cranpose-showcase/tree/3f3eab8e5914d4974c291b0050973104772b5b27).
It uses Cranpose 0.33.1 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: https://codeload.github.com/samoylenkodmitry/cranpose-showcase/zip/3f3eab8e5914d4974c291b0050973104772b5b27

SHA-256: `a4af0ae7cf5dfb5dd81ae2de4ad79bda0d596733314a232e84fb6c05aa485b38`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
