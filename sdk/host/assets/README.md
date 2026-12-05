# Bundled Showcase starter

`showcase.zip` is the unmodified GitHub source archive of
[samoylenkodmitry/cranpose-showcase v0.1.34 at 9b9c5f2499279bf4b78bbf38a6ef3da5b0ea3773](https://github.com/samoylenkodmitry/cranpose-showcase/tree/9b9c5f2499279bf4b78bbf38a6ef3da5b0ea3773).
It uses Cranpose 0.32.0 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: https://codeload.github.com/samoylenkodmitry/cranpose-showcase/zip/9b9c5f2499279bf4b78bbf38a6ef3da5b0ea3773

SHA-256: `3394ce43b8e8bf36084503ad56e75644bcf1be466b3846ca824cc1df3a8cc633`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
