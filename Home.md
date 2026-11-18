cheval is a consistent, verified APT repository mirror written in Rust, with a terminal UI, a daemon, offline bundles and a receiving side for data diodes. This page covers version 0.7.0.

## Installation

Download the `.deb` for your architecture from the releases page and install it:

```sh
sudo apt install ./cheval\_0.7.0\_amd64.deb     # dpkg --print-architecture tells you which
```

|Package|For|
|-|-|
|`cheval\_<version>\_amd64.deb`|64-bit x86 PCs and servers|
|`cheval\_<version>\_arm64.deb`|64-bit ARM: Raspberry Pi 3/4/5 on a 64-bit OS, ARM servers|
|`cheval\_<version>\_armhf.deb`|32-bit ARM: every Raspberry Pi on 32-bit Raspberry Pi OS (built for ARMv6 hard-float)|

The package holds a static binary, the man page (`man cheval`), systemd units (installed, not enabled), an example configuration and Apache and nginx site examples under `/usr/share/doc/cheval/examples/`. It creates an unprivileged `cheval` system user; give it ownership of your `base\_path`.

## Configuration

cheval reads one TOML file: `-c FILE`, else `$CHEVAL\_CONFIG`, else `./cheval.toml`, else `/etc/cheval/cheval.toml`. `cheval example` prints an annotated template; `cheval check` validates a file and shows where each repository will land.

```toml
\[global]
base\_path = "/srv/cheval"
architectures = \["amd64"]

\[\[repo]]
name       = "ubuntu"
url        = "http://archive.ubuntu.com/ubuntu"
suites     = \["noble", "noble-updates", "noble-security"]
components = \["main", "restricted", "universe", "multiverse"]
keyring    = "/usr/share/keyrings/ubuntu-archive-keyring.gpg"
```

### Layout on disk

Everything lives under `base\_path`: `mirror/` (the tree you serve, laid out as `mirror/<host>/<path>` like apt-mirror), `staging/`, `state/` (lock, `last-run.json`, bundle manifest), `snapshots/` and `log/cheval.log`.

### Main settings

|Section|Settings|
|-|-|
|`\[global]`|`threads`, `per\_host`, `repo\_parallel`, `retries`, `rate\_limit`, `proxy`, `ca\_bundle`, `user\_agent`, `verify` (require, auto, off), `clean` (delete, report, off), `clean\_max\_percent`, `recheck` (size, hash)|
|`\[\[repo]]`|`name`, `url`, `suites` (a suite ending in `/` is a flat repository), `components`, `architectures`, `keyring`, `source`, `installer`, `pdiffs`, `languages`, `include\_packages`, `exclude\_packages`, `exclude\_paths`, `ignore\_missing`, `mirror\_dir`|
|`\[repo.auth]`|`username`, `password\_env` or `password\_file`, `bearer`, `headers`, `client\_cert`|
|`\[daemon]`|`schedule` ("03:17", "03:17,15:17" or "6h"), `run\_on\_start`|
|`\[status]`, `\[\[status.sink]]`, `\[status.http]`|progress cadence, heartbeats, UDP or TCP sinks (JSON or syslog, optional HMAC), the read-only HTTP API|

Credentials are only ever sent to the repository's own host, never to a redirect target.

## Use

```sh
cheval check                 # validate, show what goes where
cheval sync --dry-run        # fetch indices, report download size, publish nothing
cheval sync                  # terminal UI on a terminal, plain log otherwise
cheval verify --full         # offline audit against the signed indices
cheval sources --base-url http://mirror.lan   # client sources.list lines
```

|Command|Purpose|
|-|-|
|`sync`|Mirror the configured repositories (`--only NAME`, `--recheck hash`, `--no-clean`, `--no-tui`)|
|`verify`|Check the mirror offline; `--full` hashes every file|
|`probe URL`|Inspect an unknown repository and print a configuration snippet|
|`import FILE`|Convert sources.list, deb822 .sources, apt-mirror or Refrapt configs|
|`snapshot create/list/delete`|Hard-linked point-in-time copies|
|`bundle create/apply`|Carry the mirror (or single repositories) across an air gap|
|`ingest DROP`|Apply bundles from a diode drop folder as they arrive|
|`daemon`|Run syncs on a schedule; keep status streams and the HTTP API up|
|`status listen`|Receive the status stream on the far side of a diode|

Exit codes: 0 success, 1 a suite failed (its previous state is kept), 2 configuration or usage error, 130 interrupted.

## Through a data diode

```sh
# sending side, after each sync
cheval bundle create /srv/diode-out/mirror-$(date +%F-%H%M).tar.zst --compress

# receiving side
systemctl edit cheval-ingest            # set your drop folder
systemctl enable --now cheval-ingest    # or: cheval ingest DROP --once from a timer
```

* Each bundle gets a `.sha256` file and a sequence number. Ingest takes a bundle only once its checksum matches, reads it end to end before writing, and applies bundles in order whatever order they arrive in.
* A repeated bundle is set aside. A missing one is waited for (`--gap-wait`, default 1 hour), then skipped with the gap recorded; a `--full` bundle closes the gap.
* Applied bundles move to `done/`, damaged ones to `failed/` with a `.reason` file. The record is `state/ingest/ingest.json`.
* Status (progress, results, heartbeats) can cross separately as UDP JSON and syslog. No mirror content travels on the status stream.

## Serving the mirror

Any static web server works. `examples/apache-cheval.conf` is an Apache 2.4 site: read-only, never serves half-written files, and stops Debian's defaults from re-encoding `.gz` files. Clients use the upstream host and path under your server, for example `deb http://mirror.lan/archive.ubuntu.com/ubuntu noble main`. Clients keep verifying the original archive signatures; no re-signing is needed.

## Pitfalls

* **No `dists/` during a first run.** `pool/` fills first; a suite's `dists/` appears only once every package it references is downloaded and verified. This is the consistency model, not a bug.
* **A failed suite keeps its old state.** If any package can't be fetched, that suite isn't published and the run exits with 1. Use `ignore\_missing` for files that are listed upstream but really gone.
* **Filters don't hide packages.** `include\_packages` and `exclude\_packages` reduce downloads, but the signed indices still list filtered packages; clients get a 404 if they try to install one.
* **Signatures need a keyring.** Without `keyring`, Release signatures are not checked (`verify = "auto"` warns). Key expiry and revocation are not evaluated; keep keyrings current.
* **Size checks miss same-size corruption.** The default `recheck = "size"` trusts files whose size matches; run `sync --recheck hash` or `verify --full` now and then.
* **Repositories sharing a directory** (two `\[\[repo]]` entries on one upstream) sync one after another and must be bundled together with `--only`.
* **Bundle versions.** Bundles with hard links or compression need cheval 0.6.2 or later on the receiving side; ingest orders bundles by sequence only when the sender runs 0.7.0 or later.
* **Ingest without `-c`.** With `--to` and no `-c`, ingest reads no configuration and does not verify.
* **Mid-update clients.** While a bundle or sync is applied, a client running `apt update` at that exact moment can see a hash mismatch and must retry.
* **One run at a time.** A lock file prevents overlapping runs; `bundle create` also waits for it, so no bundle can be made during a sync.
* **Apache defaults.** Without the example's settings, Debian's Apache can label `.gz` files as compressed, and APT then sees bytes that don't match the Release checksums.
* **Untested upstreams.** GitLab, Microsoft, Mozilla, NVIDIA, Docker and Ubuntu Pro are covered only by test fixtures. Start with `cheval probe` and `sync --dry-run`.
* **TUI on 80-column terminals.** The key-hint line is 81 columns, so its last character is cut.

## Future plans

The decision (November 2026) is one cheval product with separate repository-format backends, rather than a second tool for RPM. The diode pipeline (bundles, ingest, status) works for any format and stays shared.

|Phase|Scope|Status|
|-|-|-|
|0 (v0.7.0)|Split the code into a Cargo workspace with no behavior change|Released|
|1|Experimental `cheval-rpm` backend: Rocky 9/10, Oracle Linux 9/10, CentOS Stream 9/10, EPEL. Verbatim mirroring, `repomd.xml` published last, previous metadata kept, metalink checks for Fedora and EPEL, RPM failures isolated from APT|Waiting on v0.7.0 verification|
|2|Fedora (two current releases, zchunk metadata, release retirement), an `.rpm` package for RPM ingest hosts, SELinux labelling docs|After Phase 1|
|3|RHEL through entitlement client certificates, only after Red Hat confirms subscription coverage for air-gapped hosts|Needs licence review|

Other ideas on the list: checking key expiry, refetching Release when an index changes mid-run, and feeding ingest status into the status stream. CentOS 7 and 8 are end-of-life and would be a one-time archive pull.

### Open questions

* Which ports the diode passes for the status stream, and whether HMAC signing is required on the receiving side.
* How the diode writes into the drop folder: temporary names, whether it keeps modification times, and whether files may be moved out of it.
* The results of the first real run and of v0.7.0 verification.