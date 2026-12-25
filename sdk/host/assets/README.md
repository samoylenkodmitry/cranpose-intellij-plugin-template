# Bundled Showcase starter

`showcase.zip` is the unmodified GitHub source archive of
[samoylenkodmitry/cranpose-showcase v0.1.35 at 010a5e6ca202ef4dce13d287e8423ec14e78bd39](https://github.com/samoylenkodmitry/cranpose-showcase/tree/010a5e6ca202ef4dce13d287e8423ec14e78bd39).
It uses Cranpose 0.33.0 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: https://codeload.github.com/samoylenkodmitry/cranpose-showcase/zip/010a5e6ca202ef4dce13d287e8423ec14e78bd39

SHA-256: `ac0368d70c8992ca4a262ff5969808f39c8691eff1ce07d1e2823faa2785097a`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
