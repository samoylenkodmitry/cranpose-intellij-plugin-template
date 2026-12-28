# Bundled Showcase starter

`showcase.zip` is the unmodified source archive of
[samoylenkodmitry/cranpose-showcase v0.1.38 at 96d9748bdf7d1379fd6fff191ee56b91976e665e](https://github.com/samoylenkodmitry/cranpose-showcase/tree/96d9748bdf7d1379fd6fff191ee56b91976e665e).
It uses Cranpose 0.35.0 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: `git archive --format=zip --prefix=cranpose-showcase-96d9748bdf7d1379fd6fff191ee56b91976e665e/ 96d9748bdf7d1379fd6fff191ee56b91976e665e`

SHA-256: `3634d36375b33a2358d13c2cb8ee685cbbc4d67f0a5aafa488e6f0b9b9f8f7b6`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
