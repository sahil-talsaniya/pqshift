# pqshift

pqshift scans repositories for quantum-vulnerable cryptography and unprotected TLS runtimes, ranks what to fix first, and uses AI to draft replacements. It checks every draft on a temporary copy, and writes nothing to your source files until a named reviewer approves it.

The repository includes `sample_bank`, a 10-module Python bank app with RSA and ECC wired into passports, card numbers, payments, statements, partner keys, the audit log, and login tokens.

## Set it up

You need Python 3.12 or newer, [uv](https://docs.astral.sh/uv/), Node.js 20 or newer, and Git if you scan GitHub URLs.

```
uv sync
```

On the first scan, pqshift installs the pinned `@quantakrypto/qscan` package from [pqshift/qscan/package-lock.json](pqshift/qscan/package-lock.json) into `~/.pqshift` using `npm ci --ignore-scripts`.

AI reads flagged files during triage and writes replacement drafts. By default, pqshift uses the official Antigravity ACP runtime with your Google Account, and downloads the binary from the official ACP registry with SHA-256 verification on first setup if `agy` or T3 Code's cache is not already present:

```
uv run pqshift login
```

You can also click **Set up and Sign in with Google** inside the web review page. If you do not want Antigravity, pqshift falls back to Claude when `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or Claude Code is configured, or runs scan-only with `--ai off`. You can pick `--ai auto`, `--ai antigravity`, `--ai api`, `--ai claude-code`, or `--ai off`, and override the model with `--model` or `PQSHIFT_MODEL`.

## Run in Docker

Run pqshift inside an isolated, read-only container with `qscan`, Node 24, and the Linux Antigravity CLI pre-installed:

```
docker compose up --build
```

Without `PQSHIFT_WORKSPACE`, the container seeds an isolated copy of `sample_bank` inside a container-only `/workspace` volume so nothing on your host changes. Point at a real host repository when ready:

```
PQSHIFT_WORKSPACE=/path/to/repo docker compose up --build
```

For completely ephemeral testing with memory-only `/data` and `/workspace` storage, or to run the full `pytest` suite completely inside Docker:

```
docker compose --profile sandbox run --rm --service-ports sandbox
docker compose --profile test run --rm test
```

Open `http://127.0.0.1:8420`, click **Sign in with Google**, follow the Google sign-in link in your desktop browser, and paste the authorization code or callback URL back into the page. The `pqshift-data` volume preserves Google credentials, cloned GitHub repositories, and logs across container rebuilds. You can also sign in from a terminal with `docker compose exec pqshift pqshift login --no-browser`.

When approving edits on a bind-mounted Linux repository under `/workspace` where your host user ID differs from `1000`, pass matching build arguments so both `/data` and `/workspace` stay writable:

```
UID=$(id -u) GID=$(id -g) docker compose up --build
```

## Use it

Point pqshift at a local folder or a GitHub URL to open the review page at `http://127.0.0.1:8420`:

```
uv run pqshift sample_bank
uv run pqshift https://github.com/owner/project
```

The same workflow runs in a terminal:

```
uv run pqshift setup
uv run pqshift login
uv run pqshift scan <target>
uv run pqshift plan <target> -o plan.md
uv run pqshift draft <target> --top 3 --run-tests
uv run pqshift show <target> <draft-id>
uv run pqshift approve <target> <draft-id> --by "Your name"
uv run pqshift reject <target> <draft-id> --by "Your name" --reason "Why"
uv run pqshift diff <target>
uv run pqshift reset <target>
uv run pqshift log <target>
```

For GitHub targets, pqshift clones into `~/.pqshift/repos` and stores state outside the clone so target repositories cannot ship pre-approved drafts or tamper with the log.

## How it works

**The scan.** [qScan](https://github.com/quantakrypto/pqc-tools) scans the tree while pqshift runs a second pass for patterns qScan misses, such as OpenPGP, Bouncy Castle, PyCryptodome, `@noble/curves`, `dalek`, and C Ed25519 calls, and filters out false DSA alarms on `ML-DSA`. For Python, an AST pass separates encryption, key agreement, and signing. For projects that rely on TLS, [platform.py](pqshift/platform.py) inspects `go.mod`, `Dockerfile`, Compose files, `package.json`, `pom.xml`, `build.gradle`, `Cargo.lock`, and `.csproj` files.

**Triage and ranking.** Each file gets a score out of 100 based on four factors:

| Points | What they measure |
| --- | --- |
| 40 | How sensitive the data is |
| 35 | Whether secrecy must outlast the break year, capped at 20 for signatures |
| 15 | Who can reach the endpoint |
| 10 | Severity of the worst finding |

You can override guesses in `pqshift.toml`. Undescribed files without filename clues default to restricted sensitivity so nothing drops to the bottom silently. The default break year is 2035, matching [NIST IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf). When AI is enabled, it reads up to the 120 highest-risk files to describe what they protect and move third-party dependencies into the waiting list.

**The draft and checks.** The model receives the target file, nearby callers and callees, and build files, with zero filesystem or shell tools enabled, then returns a replacement file and optional build dependency edits. Before anyone can approve a draft, pqshift runs automated checks in order:

1. Syntax validation, using AST for Python or language tools like `node`, `gofmt`, `javac`, `rustfmt`, `php`, and `ruby` when installed.
2. Public interface preservation so callers keep working.
3. Safety checks blocking unexpected imports, network or process calls, and unsafe build-file edits.
4. Replacement checks ensuring new data uses ML-KEM or ML-DSA and any remaining RSA or ECC code sits in legacy-only decryption or verification helpers.
5. A clean rescan of the file outside legacy helpers.
6. The project's own tests on a temporary copy, off by default unless you pass `--run-tests` or tick the box in the web UI.

**The approval.** Approval verifies that neither the draft nor the source file changed after review, re-runs the checks, writes atomically, and appends to a hash-chained `log.jsonl`.

## Limits to know before running on real bank code

- **Old records stay vulnerable.** Legacy readers keep RSA and ECC working for existing ciphertexts until you re-encrypt stored data.
- **Single-file drafting.** pqshift edits one source file plus build files per draft. Coupled files that share typed classical keys across modules still need coordinated changes noted in `before_release`.
- **Checks are not a sandbox.** Enabling `--run-tests` runs the target project's test suite and AI-written code on your machine. Run untrusted repositories inside an isolated VM or container.
- **Code goes to your AI provider.** Target files and related project files are sent to Google Antigravity or Anthropic unless you pass `--ai off`.
- **Reviewer names are unverified.** Anyone at the keyboard can enter any name, and anyone with disk write access can rewrite `log.jsonl`.

## Run the tests

```
uv run pytest
uv run --directory sample_bank --project .. python -m pytest
```

## Keys in the test data

`sample_bank/tests/fixtures/legacy_records.json` holds five test private keys generated for the sample app so tests can verify legacy decryption and signature verification. They protect nothing real.

## License

[MIT](LICENSE). qScan is licensed under Apache-2.0.
