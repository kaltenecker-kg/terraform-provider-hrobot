# Changelog

## Unreleased

BUG FIXES:

- **resource/hrobot_firewall**: the mail-port discard rules the Robot API prepends to every posted output ruleset
  no longer show as drift on each plan, and no longer fail the apply as inconsistent. A configuration can now
  declare only `Allow all`. Configured rules that go missing are still drift

## 1.4.0 - 2026-11-28

FEATURES:

- **Resource identity** for all eight resources (Terraform 1.12+ and OpenTofu 1.12+): import with an
  `import { identity = { ... } }` block using typed attributes instead of a composite string ID. Import by string
  ID keeps working, and older CLIs are unaffected

BUG FIXES:

- **resource/hrobot_ssh_key**: importing a key configured with `file()` no longer plans a replacement; a
  whitespace-only `public_key` difference is an in-place update that does not touch the key
- **resource/hrobot_vswitch**: the first plan after an import no longer shows a `cancellation_date` change

- **resource/hrobot_ssh_key**: `public_key` read with `file()` (trailing newline) no longer fails the apply as
  inconsistent or forces a replacement on every plan
- **resource/hrobot_firewall**: changing `server_number` now replaces the resource instead of configuring the new
  server and leaving the old server's rules untracked
- **resource/hrobot_firewall**: a firewall whose server no longer exists is removed from state instead of failing
  every refresh, and destroying it no longer fails
- **resource/hrobot_storagebox_subaccount**: removing `comment` now clears it instead of failing the apply
- **resource/hrobot_storagebox_subaccount**, **resource/hrobot_storagebox_snapshot**: `comment = ""` no longer
  fails the apply as inconsistent
- **resource/hrobot_vswitch**, **resource/hrobot_storagebox_subaccount**, **resource/hrobot_storagebox_snapshot**:
  a create that fails after the object exists saves it as tainted instead of orphaning it. For sub-accounts this
  keeps the one-time password in state
- Not-found detection uses `hrobot.IsNotFoundError`, which also recognises per-resource codes such as
  `SERVER_NOT_FOUND`

ENHANCEMENTS:

- Plan-time validation for firewall `status`, rule `action` and `ip_version`, and the 10 input rule limit; vSwitch
  `vlan` (4000-4091) and `cancellation_date`; snapshot plan `status` and schedule ranges; traffic `type`

DEPENDENCIES:

- Building from source now requires Go 1.27 (was 1.26), because `hrobot-go` v2.5.0 requires it. Release binaries
  are unaffected
- Bump `hrobot-go` from v2.4.0 to v2.5.0 (Go 1.27 and dependency updates, no API changes)
- Bump `govulncheck` to v1.10.0 and indirect `golang.org/x/net` (v0.63.0), `golang.org/x/tools` (v0.53.0), and
  `golang.org/x/telemetry`

## 1.3.0 - 2026-11-11

DEPRECATIONS:

- **data sources**: `traffic_warnings`, `traffic_hourly`, `traffic_daily`, and `traffic_monthly` on `hrobot_ip`,
  `hrobot_ips`, `hrobot_subnet`, and `hrobot_subnets` are deprecated. Hetzner removes the traffic warning fields from
  the Robot API on 12 January 2027; after that date they are always `false`/`0`

SECURITY:

- Bump indirect `golang.org/x/net` from v0.59.0 to v0.62.0 (fixes GO-2026-6603, GO-2026-6610, GO-2026-6611,
  GO-2026-6612, and GO-2026-6617, HTTP/2 issues reachable through the plugin server and the API client, plus
  GO-2026-6860 and GO-2026-6866 in `html`, which the provider does not call)

DEPENDENCIES:

- Bump `hrobot-go` from v2.3.0 to v2.4.0: API errors with an unexpected JSON body are reported with code `UNKNOWN`
  and the body instead of an empty message, 404 responses are recognised as not-found for every endpoint, and
  timestamps no longer depend on the host's time zone database
- Bump `google.golang.org/grpc` from v1.83.2 to v1.85.0 and drop the Dependabot ignore for v1.84.x
- Bump `govulncheck` to v1.9.0 and indirect `golang.org/x/mod`, `golang.org/x/sync`, `golang.org/x/sys`,
  `golang.org/x/text`, `golang.org/x/tools`, `golang.org/x/telemetry`, `genproto`, `terraform-registry-address`,
  and `go-colorable`
- Bump the pinned `golangci-lint` in CI from v2.14.0 to v2.15.0

## 1.2.5 - 2026-09-28

BUG FIXES:

- **provider**: `base_url` (or `HROBOT_BASE_URL`) now also rejects URLs that embed credentials (`https://user:pass@host`)
  or carry a query string or fragment, at configure time with a clear diagnostic. Previously a userinfo component
  was silently dropped and a query would have swallowed every request path

SECURITY:

- Bump `google.golang.org/grpc` from v1.83.1 to v1.83.2 (fixes GO-2026-6443, a server panic on missing
  `:authority`/`Host` headers reachable through the plugin server; v1.84.0 was cut before the fix and is still
  affected, so Dependabot is configured to ignore v1.84.x until v1.85.0 is released)
- Bump `hrobot-go` from v2.2.1 to v2.3.0: response bodies are read with a 32 MiB cap so a misbehaving endpoint
  cannot exhaust memory, non-2xx responses are always reported as errors, and base URLs are validated in the client

DEPENDENCIES:

- Bump indirect `golang.org/x/net`, `golang.org/x/sys`, `golang.org/x/text`, `hashicorp/go-uuid`, and `genproto`
- Pin `golangci-lint` to a fixed version in CI instead of `latest`
- Bump `govulncheck` to v1.8.0 and declare it as a go.mod `tool` directive so its version is pinned in `go.sum`
  and tracked by Dependabot; CI and `task vulncheck` run `go tool govulncheck`
- Commit `pnpm-lock.yaml` so the husky dev dependency is pinned with an integrity hash

CI:

- Run the test workflow (including `govulncheck`) weekly on a schedule and on manual dispatch, so a vulnerability
  published between pull requests is surfaced without waiting for the next change
- Add a repo-local composite action (`.github/actions/setup-go`) used by every CI and release job. It derives the
  Go minor from `go.mod`, installs the newest patch via setup-go, and then asserts against go.dev that the installed
  toolchain *is* the newest patch, failing with one clear message otherwise. The toolchain had drifted to a stale
  patch more than once (most recently because the `go 1.26.0` directive, now required by dependencies, is treated
  by setup-go as an exact pin), each time surfacing only as `govulncheck` failing on already-fixed standard-library
  advisories, and it would have shipped silently in a signed release
- Add `scripts/check-go-toolchain.sh` (run by the pre-commit hook and `task doctor`, a dependency of `task lint`).
  It explains the two local mismatches that were repeatedly "fixed" by editing the go directive, a pinned local
  Go older than `go.mod` and a `golangci-lint` built with an older Go ("the Go language version used to build
  golangci-lint is lower than the targeted Go version"), and names the real remedy: upgrade the tool. The go
  directive in `go.mod` carries a comment saying the same
- GoReleaser now fails on an untidy `go.mod` (`go mod tidy -diff` + `go mod verify`) instead of rewriting it
  during a signed release build
- Replace the Renovate config (Renovate does not run on the org's public repositories) with Dependabot
  version updates for Go modules (including indirect requirements), GitHub Actions, and npm

## 1.2.4 - 2026-08-25

BUG FIXES:

- **provider**: Reject a `base_url` (or `HROBOT_BASE_URL`) that would send the API credentials over cleartext:
  the URL must be absolute with a host and use `https`; `http` is allowed only for loopback hosts
  (e.g. a local API mock)

## 1.2.3 - 2026-07-16

BUG FIXES:

- **resource/hrobot_firewall**: Fix "Provider produced inconsistent result after apply" when Hetzner returns a
  normalized ruleset (rules declared without `ip_version` may be stored expanded into separate ipv4 and ipv6
  entries). Create/Update now keep the planned rules in state, and Read treats such an expanded live ruleset as
  equal to the configured one instead of reporting phantom drift

DEPENDENCIES:

- Bump `hrobot-go` from v2.0.1 to v2.1.0 (adds `FirewallRules.Equivalent`, used by the fix above)

## 1.2.2 - 2026-07-13

DEPENDENCIES:

- Bump `hrobot-go` from v1.2.0 to v2.0.1 (module path `github.com/kaltenecker-kg/hrobot-go/v2`). No provider-facing
  changes: the removed `GetWrappedList` and the retyped `Server.LinkedStorageBox` were not used

## 1.2.1 - 2026-07-12

DOCS:

- Add a "Getting started" guide (provider install, authentication, first configuration, import)
- Add the missing attribute descriptions on the `hrobot_server` / `hrobot_servers` data sources;
  every attribute across the provider is now documented and the docs pass `tfplugindocs validate`

## 1.2.0 - 2026-07-12

FEATURES:

- **resource/hrobot_storagebox_subaccount**: Manage a Storage Box sub-account; the generated password is exposed once as a sensitive attribute (import by `<storagebox_id>/<username>`)
- **resource/hrobot_storagebox_snapshot**: Take and manage a manual Storage Box snapshot (import by `<storagebox_id>/<name>`)
- **resource/hrobot_storagebox_snapshot_plan**: Manage the automatic snapshot plan, one per box; destroying disables it (import by Storage Box ID)
- **resource/hrobot_ssh_key**: Manage an SSH key (create, rename, delete; import by fingerprint)
- **resource/hrobot_rdns**: Manage the reverse DNS (PTR) entry for an IP (import by IP)
- **resource/hrobot_vswitch**: Manage a vSwitch and its attached servers (import by ID)
- **resource/hrobot_failover_ip**: Route a failover IP to a server (import by IP)
- **data-source/hrobot_ssh_key**, **hrobot_ssh_keys**: Look up an SSH key by fingerprint, or list all keys
- **data-source/hrobot_ip**, **hrobot_ips**: Look up a single IP (traffic-warning and separate-MAC state), or list all
- **data-source/hrobot_subnet**, **hrobot_subnets**: Look up a subnet by network address, or list all
- **data-source/hrobot_failover**, **hrobot_failovers**: Look up a failover IP and its routing target, or list all
- **data-source/hrobot_vswitch**, **hrobot_vswitches**: Look up a vSwitch (with attached servers/subnets), or list all
- **data-source/hrobot_storagebox**, **hrobot_storageboxes**: Look up a Storage Box, or list all
- **data-source/hrobot_storagebox_subaccounts**, **hrobot_storagebox_snapshots**: List a Storage Box's sub-accounts and snapshots
- **data-source/hrobot_rdns**: Look up the reverse DNS (PTR) entry for an IP
- **data-source/hrobot_boot**: Read a server's boot configuration
- **data-source/hrobot_traffic**: Query traffic statistics for an IP over a time range

## 1.1.0 - 2026-07-12

IMPROVEMENTS:

- **provider**: Identify the provider and client library in the API User-Agent via hrobot-go's `WithApplication`,
  reported as `terraform-provider-hrobot/<version> hrobot-go/<version>`

DEPENDENCIES:

- Bump `hrobot-go` from v1.1.0 to v1.2.0

## 1.0.0 - 2026-07-12

FEATURES:

- **provider**: Configure via the `username`, `password`, and `base_url`
  attributes, or the `HROBOT_USERNAME`, `HROBOT_PASSWORD`, and `HROBOT_BASE_URL`
  environment variables
- **data-source/hrobot_server**: Look up a single dedicated server by number
- **data-source/hrobot_servers**: List all dedicated servers on the account
- **resource/hrobot_firewall**: Manage inbound and outbound firewall rules, with
  import by server number

BUILD:

- Consume the published `hrobot-go` v1.0.0 release and drop the local
  `replace => ../hrobot-go` directive
- Add an MPL-2.0 `LICENSE` and a `terraform-registry-manifest.json` declaring
  protocol version 6.0
- Generate registry documentation under `docs/` with `tfplugindocs`
- Publish GPG-signed, cross-platform releases with GoReleaser on `v*` tags
