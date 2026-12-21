# sccache: shared R2-backed Rust compiler cache

The Rust and Tauri CI/release lanes run [mozilla/sccache](https://github.com/mozilla/sccache)
as a compiler cache backed by one shared Cloudflare R2 bucket, which sccache
reaches through R2's S3-compatible API. It **complements**
`Swatinem/rust-cache` — it does not replace it.

## Why

`Swatinem/rust-cache` stores the whole `target/` + cargo registry in the
**GitHub Actions cache**, which is *branch-scoped*: a feature branch can only
read caches it wrote itself or that the default branch wrote. With many
short-lived branches the cache is almost always cold, so every trivial PR pays
a full cold compile.

sccache caches at the **per-compilation-unit** level in a **global** R2 store.
The object key is a content hash of the compiler version, target triple, flags
and preprocessed source — so it is **shared across branches** (the branch is
*not* in the key) and platforms partition automatically (different target →
different key). Cold feature branches get warm dependency caches.

Both run together: Swatinem restores `target/`/registry where it can; sccache
fills the cross-branch gap.

## Infra (Cloudflare R2)

| Resource | Value |
|---|---|
| Bucket | `sccache` |
| S3 endpoint | `https://cd0cd119b809bc72c7b0f428db18c7cf.r2.cloudflarestorage.com` |
| Region | `auto` |
| Lifecycle | **Delete objects at age 30 days** — the only eviction mechanism (sccache has no server-side size cap for cloud backends) |
| Key partitioning | `SCCACHE_S3_KEY_PREFIX=${{ github.repository }}` — one prefix per repo |

### Cost notes

- **R2 charges nothing for downloads.** CI runners are never inside the
  bucket's own cloud, so each cache read is an internet download. On a bucket
  that bills egress those reads dominate the bill, because a warm cache is
  read far more often than it is written. On R2 the bill is storage (about
  $0.015 per GB-month) plus per-request fees.
- The 30-day lifecycle is the storage guardrail. `age` counts from object
  *creation*: sccache only writes on a cache miss and never re-touches reused
  entries, so a still-hot entry is deleted once a month and recompiled once —
  acceptable. Shorten the window (14 d) if storage grows; lengthen (45 d) if
  cold rebuilds hurt more than storage.

## Secret

`SCCACHE_R2_KEY` is the one secret. Its value is the base64 encoding of a JSON
object holding the S3 credentials of an R2 API token:

```json
{"access_key_id":"<32 hex chars>","secret_access_key":"<64 hex chars>"}
```

It lives in:

- **Doppler** `github/prd` — the source of truth.
- **GitHub repo secrets** — distributed by `release-core admin secrets install`,
  which picks up `SCCACHE_R2_KEY` from the env (optional slot, like
  `NPM_TOKEN`). Source it from Doppler first:

  ```bash
  export SCCACHE_R2_KEY=$(doppler secrets get SCCACHE_R2_KEY --plain \
    --project github --config prd)
  release-core admin secrets install            # whole fleet
  ```

## How the lanes wire it

- A composite action `.github/actions/setup-sccache` does all the work. It
  decodes the secret, masks the two credentials in the job log, and appends to
  `$GITHUB_ENV`: `RUSTC_WRAPPER=sccache`, `CARGO_INCREMENTAL=0` (sccache cannot
  cache incremental builds), `SCCACHE_BUCKET`, `SCCACHE_ENDPOINT`,
  `SCCACHE_REGION=auto`, `SCCACHE_S3_KEY_PREFIX`, `AWS_ACCESS_KEY_ID` and
  `AWS_SECRET_ACCESS_KEY`. Then it installs the sccache binary. sccache's S3
  backend reads and writes by default, so there is no mode variable.
- Every later step of the job sees `AWS_ACCESS_KEY_ID` /
  `AWS_SECRET_ACCESS_KEY`. A job that also talks to real AWS must set its own
  credentials on that step.
- `setup-rust` calls it, so `rust-ci` / `rust-cli` / `rust-lib` get it for free.
- The Tauri lanes (`tauri-ci`, `tauri-app`, `tauri-e2e`) wire the toolchain
  inline, so they call `setup-sccache` directly after their Swatinem step.
- **Graceful degradation:** an empty `sccache_r2_key` (fork PRs, repos that
  haven't onboarded the secret) makes the composite a no-op — the build falls
  back to plain Swatinem caching and never fails on a cache problem. A
  non-empty secret that does not decode to JSON with both fields fails the
  step with an error naming what is wrong.

## Enabling it on a consumer

- **arthur-debert/\*** callers using `secrets: inherit` get it automatically
  once the repo has the `SCCACHE_R2_KEY` secret.
- **Cross-org** callers (`phos-editor/*`, `lex-fmt/*`) must pass it explicitly
  in their `uses:` block, e.g.:

  ```yaml
  secrets:
    sccache_r2_key: ${{ secrets.SCCACHE_R2_KEY }}
  ```

## Verifying

Look for the `sccache` install step in the job log, and a non-zero hit rate as
the cache warms across runs. To debug a cold cache, the usual sccache levers
apply (`SCCACHE_LOG=debug`, `SCCACHE_ERROR_LOG`, `sccache --show-stats`); the
top footguns are `CARGO_INCREMENTAL` not `0`, or an R2 API token without
Object Read & Write permission on the bucket.

## Not cached

proc-macro / `bin` / `dylib` / `cdylib` crates, the linker step, and `build.rs`
execution are never cached (they aren't plain compiler invocations) — the final
binary always relinks. Dependency `lib` crates are where the wins are.
