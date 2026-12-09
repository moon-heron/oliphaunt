# oliphaunt (moon-heron fork)

The published `liboliphaunt-wasix-portable` and
`liboliphaunt-wasix-aot-x86_64-unknown-linux-gnu` 0.3.2 crates from
[oliphaunt](https://github.com/f0rr0/oliphaunt), plus one fix. Moon Heron
pulls them in through `[patch.crates-io]`.

**Why it exists.** The crates' build scripts write absolute `OUT_DIR` paths
into generated code, so each checkout compiles them, and everything above
them, separately. The fix reads the manifest through `env!("OUT_DIR")` and
records artifact sources relative to `OUT_DIR`, which lets a build cache
share the output between checkouts. Nothing else changes.

**Tracks** oliphaunt 0.3.2. These crates are generated at release, so they
are not in the upstream repository. The first commit holds them as published
on crates.io (checksums match the index); the second commit is the fix.

## Updating to a new oliphaunt release

1. Replace both directories with the new `.crate` contents (from
   `~/.cargo/registry/cache/…` after `cargo update -p oliphaunt-wasix`), after
   checking their sha256 against the crates.io index. Commit.
2. Cherry-pick the fix commit; resolve it in `build-support.rs` if needed.
3. Update the version above, push, and move the `rev` in Moon Heron's
   `[patch.crates-io]`.

## License

As upstream: MIT AND PostgreSQL AND Unicode-3.0. See `LICENSE`, and
`THIRD_PARTY_LICENSES/` and `THIRD_PARTY_NOTICES*.md` in each crate
directory. The fix is offered under the same terms.
