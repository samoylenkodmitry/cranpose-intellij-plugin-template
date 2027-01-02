# Bundled Showcase starter

`showcase.zip` is the unmodified source archive of
[samoylenkodmitry/cranpose-showcase v0.1.40 at 5b7c92ba8775b9a3dfbadc703ed4fdc18127d412](https://github.com/samoylenkodmitry/cranpose-showcase/tree/5b7c92ba8775b9a3dfbadc703ed4fdc18127d412).
It uses Cranpose 0.37.0 and includes its Apache-2.0 LICENSE, README, assets,
platform projects and original executable permissions. These are upstream
files; the plugin never executes starter scripts during project creation.

Source: `git archive --format=zip --prefix=cranpose-showcase-5b7c92ba8775b9a3dfbadc703ed4fdc18127d412/ 5b7c92ba8775b9a3dfbadc703ed4fdc18127d412`

SHA-256: `58f14a6035dd15e202a58685b9ba76656fcb43d8adecc23eb47a6e2dd0d41317`

The SDK embeds this archive in its native host so New Project works without
Git, download utilities or an internet connection. The hash is checked before
extraction. Updating the starter requires reviewing a new pinned archive and
updating both the revision and checksum in `starter.rs`; generation never
silently switches to the latest upstream code. Studio instead offers each
project the newest Cranpose on crates.io once it is open. This does not bundle
a Rust toolchain or Cargo dependencies, which are needed to build the generated
app.
