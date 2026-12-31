# Bundled Showcase starter

`showcase.zip` is the unmodified source archive of
[samoylenkodmitry/cranpose-showcase v0.1.39 at bb7f209fe7532bf3b44e1489ac4d76c5a3713c64](https://github.com/samoylenkodmitry/cranpose-showcase/tree/bb7f209fe7532bf3b44e1489ac4d76c5a3713c64).
It uses Cranpose 0.36.0 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: `git archive --format=zip --prefix=cranpose-showcase-bb7f209fe7532bf3b44e1489ac4d76c5a3713c64/ bb7f209fe7532bf3b44e1489ac4d76c5a3713c64`

SHA-256: `4498f345cb821f117f430d8fce6987e24b5d41f3f5d18553f65dc294da4d179b`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
