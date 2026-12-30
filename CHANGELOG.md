# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.2] - 2026-12-30

Security patch: Go 1.26.12. No configuration changes.

### Security
- **Go 1.26.12** (was 1.26.10 in the 0.9.1 image): fixes four HIGH CVEs in the standard library — CVE-2026-97044 (`net/http`), CVE-2026-97048, CVE-2026-97049, CVE-2026-97053; `golang:1.26-alpine` base image digest refreshed.

### Fixed
- CI: `helm-docs` is pinned to v1.15.1 instead of `@latest` — 1.16.0 requires Go 1.27 and broke the `chart-lint` job; `charts/alertly/README.md` regenerated with it.

## [0.9.1] - 2026-11-02

Security patch: Go 1.26.10 and a faster Slack Socket Mode shutdown. No configuration changes.

### Security
- **Go 1.26.10** (was 1.26.9 in the 0.9.0 image): fixes HIGH CVE-2026-111943 in `crypto/x509` (man-in-the-middle); `golang:1.26-alpine` base image digest refreshed.

### Changed
- GitHub Actions bumped: codeql-action 4.39.1, docker/login-action 4.7.0, helm/chart-releaser-action 1.8.0 (bundles `cr` 1.9.0 instead of 1.6.1).

### Fixed
- Slack Socket Mode shutdown no longer waits up to 5 s for a close handshake: when the stop signal arrived between two reads, the WebSocket library returned without closing the connection and the graceful close waited for a peer reply (indefinitely silent on a dead network). The socket is now closed immediately on shutdown.

## [0.9.0] - 2026-10-19

Resolve linking: the resolve of an Alertmanager alert can answer or rewrite its firing message. Off by default (`resolve.mode: new`) — without a `resolve` block alertly behaves as 0.8.0.

### Added
- **Resolve as a reply** (`resolve.mode`: `new` | `reply` | `edit`, default `new`): the resolve of an Alertmanager alert can answer its firing message — a Telegram reply (`reply_parameters`, sent even if the original is gone) or a Slack thread reply (`resolve.slack_broadcast` to also show it in the channel) — while the firing message is rewritten as resolved and its buttons removed; `edit` only rewrites (one message per incident, no notification). Incidents are keyed by cluster, fingerprint, `startsAt` and chat; repeated firing messages (`repeat_interval`) are all rewritten, the newest answered. Links are in memory (`resolve.ttl` 168h, `resolve.max_entries` 10000): an unknown firing message — restart, eviction, another replica — falls back to a new message. Metrics `alertly_resolve_total{sink,outcome}`, `alertly_resolve_links_entries`; `/status` shows the link count.
- Builtin layout: the resolved status line says how long the alert fired (`Resolved after 12m`); `.StartsAt` in the template data.

### Changed
- Builtin layout (Telegram and Slack): a resolved alert leads with ✅ (`:white_check_mark:` in the Slack header) instead of its severity emoji. Custom templates are unaffected — `severity_emoji` still maps the severity.

## [0.8.0] - 2026-10-19

Slack as a second messenger — delivery, silence buttons and `/alertly status` — and multi-cluster routing. Backward compatible for existing configs: without `slack`, `clusters` and `updates.slack` blocks alertly behaves as 0.7.x (same routes, message format, silence button data). One breaking detail for dashboards: see *Changed → metrics*.

### Added
- **Slack sink** (`slack.enabled`, `SLACK_BOT_TOKEN`): delivery via `chat.postMessage` with a global + per-channel rate limiter, retry of 429/5xx/network errors (and Slack's `ok:false` server-side codes) honouring `Retry-After`, deadline-aware backoff and dedup — the same delivery guarantees as Telegram. `slack.channel_allowlist` mirrors `telegram.chat_allowlist`. Channels are addressed by ID; names are rejected at startup.
- **Builtin layout** (`format.telegram` / `format.slack`: `builtin` | `template`): one structure in both messengers — title, `Firing · cluster · severity`, body, the `format.labels` keys, links; top-level Block Kit blocks in Slack with the severity as an emoji in the header (no coloured attachment: Slack collapses those behind "Show more", hiding the buttons). Defaults keep Telegram on your templates (`template`) and Slack on `builtin`. Slack templates are `templates["slack.<source>"]` with fallback `templates["slack.default"]`; new template function `escape_slack`; `.Cluster` in the template data. All Slack `mrkdwn` text is sent with `verbatim: true`, so a plain `@channel`/`@here` in alert text never pings the channel (explicit `<!here>` in a template still does).
- **Clusters and named destinations** (`clusters.<name>`): each cluster has its own webhook token (`auth_token_env`), Alertmanager (`alertmanager.url`, `auth_env_prefix`), Watchdog name and `destinations.<name>: [{telegram: "chat[:thread]"} | {slack: "channel[:thread_ts]"}]`, served on `POST /v1/clusters/{cluster}/{source}/{destination}`. A cluster token opens only its own path; an unknown cluster answers like a wrong token. Without `clusters` an implicit `default` cluster serves the legacy route.
- The legacy `/v1/{source}/{chats}` route accepts `tg:` and `slack:` target prefixes (`-100123:42,slack:C0123ABCDEF`).
- **Per-sink readiness**: `/readyz` stays ready while any sink is (one messenger's outage no longer takes the pod out of the Service), reports every sink in its body (`sinks.<name>.ready/reason`) and `alertly_sink_ready{sink}` exposes a single messenger being down. Each sink is probed continuously (`getMe` / `auth.test`).
- Webhook responses break attempts/errors down per sink (`"sinks":{…}`); sinks are delivered in parallel, so a slow messenger no longer eats another's share of the request budget.
- **Silence/Undo buttons and `/alertly status` in Slack** (`updates.slack`: `enabled`, `channel_allowlist`, `user_allowlist`, `command`; `SLACK_APP_TOKEN`) over **Socket Mode** — an outbound WebSocket, no public endpoint. Same silence semantics as Telegram (durations, `silence_matchers`, button TTL, undo window, strict window policy, fingerprint/cluster check); feedback via ephemeral messages, buttons swapped via `chat.update`. Envelopes are acked on receipt and handled sequentially; reconnect on `refresh_requested` and errors, and a 30 s ping / 10 s pong timeout detects a half-open connection (a silently dropped network otherwise left the socket "connected" and the buttons dead until the network came back). New dependency `github.com/coder/websocket` v1.8.15.
- **Multi-cluster `/status`** in both messengers: per-messenger readiness plus the Alertmanager/Watchdog/alerts pipeline of each cluster (queried in parallel); without arguments it covers the clusters whose destinations route to the chat, `/status <cluster|alias>` narrows to one of them (other clusters answer like unknown ones). Single-cluster output is unchanged.
- Helm chart: `GOMEMLIMIT` is set from `resources.limits.memory` (downward API) unless `env.GOMEMLIMIT` is given, so the Go GC tightens before the kernel OOM-kills the pod. Sizing note in `values.yaml`: ~4 KiB per message with live Slack buttons (a full 10000-entry tracker measured ~55 MiB RSS).
- `slack.response_url_hosts`: extra hosts trusted for slash-command `response_url` (GovSlack); `*.slack.com` always is.
- Metrics `alertly_slack_api_duration_seconds{method}`, `alertly_slack_retries_total{reason}`, `alertly_slack_rate_limited_total{channel}`, `alertly_slack_socket_reconnects_total{reason}`.
- Helm chart: `config.slack`, `config.format`, `config.clusters`, `config.telegram.enabled`, `config.updates.slack`; `secret.values.slackBotToken`, `secret.values.slackAppToken` and `secret.values.extra` (per-cluster tokens, AM credentials). Examples: `examples/config-multicluster.yaml`, `examples/values-multicluster.yaml`, `examples/slack-app-manifest.yaml` (Socket Mode, interactivity, `/alertly`).

### Changed
- **Metrics**: `alertly_notifications_received_total` gains `cluster`, `alertly_notifications_sent_total` gains `sink`, `alertly_dedup_skipped_total` gains `cluster` and `sink`, `alertly_callbacks_received_total` and `alertly_commands_received_total` gain `sink`. Queries that match exact label sets need a `sum by (…)`; label names that existed keep their meaning (`chat_id` now also carries Slack channel IDs).
- Dedup, the label cache and the silence-button tracker are keyed by cluster: identical Alertmanager fingerprints from different clusters no longer suppress each other. Silence buttons of named clusters carry the cluster alias (`s|<alias>|<fp>|<dur>`) and silence in that cluster's Alertmanager; the default cluster keeps the 0.7 format, so buttons already in chats keep working.
- `TELEGRAM_BOT_TOKEN` is required only while `telegram.enabled` (new, default `true`); `WEBHOOK_AUTH_TOKEN` only when no `clusters` are defined. `updates.enabled` needs an interactive messenger (Telegram or `updates.slack`) and an Alertmanager on at least one cluster.
- The Telegram long-poll loop runs only when `updates.chat_allowlist` is non-empty — with an empty list every button and command was refused anyway, and the idle poller still occupied the bot token (a Slack-only interactive setup would otherwise collide with another instance polling the same bot).
- The button tracker is keyed by messenger and keeps the message as sent (Slack's `chat.update` resends the whole body); the Helm guard against `replicaCount > 1` with `updates.enabled` now also covers Slack Socket Mode.
- **Go 1.26.9** (was 1.26.7 in the 0.7.4 image): fixes three HIGH denial-of-service CVEs in the standard library — CVE-2026-78667 (`net/http`), CVE-2026-78669 (`net/http` HTTP/2), CVE-2026-97031 (`crypto/tls`).
- Dependencies: `prometheus/client_golang` 1.24.1 → 1.25.0 (breaking changes only in `api/prometheus/v1`, unused here); GitHub Actions bumped: codeql-action 4.39.0, goreleaser-action 7.3.0, scorecard-action 2.5.0, helm/kind 1.15.1, upload-artifact 7.0.2.

### Fixed
- **An alert storm no longer takes the pod out of the Service.** When a webhook carries more messages than fit in the request budget, the rate limiter refuses to wait past the deadline with its own error (`rate: Wait would exceed context deadline`), which was classified as a server failure: ten in a row flipped readiness to unready (since 0.5 for Telegram) until the next successful probe, so Alertmanager's retries met a pod without endpoints. Such refusals are now treated as the request's own budget running out: readiness is untouched, the sink stops for this request, the response is `207` and the remaining notifications are delivered by the caller's retry (deduped). Refused sends no longer count as attempts or errors. The readiness reason no longer names Telegram for every sink.
- **The chart `.tgz` attached to GitHub Releases now verifies against its Sigstore bundle.** Since 0.7.2 the release workflow signed a second `helm package` of the chart instead of the tarball chart-releaser had attached to the release, and the two differ byte-wise — so `cosign verify-blob` against `alertly-<version>.tgz` failed with `invalid signature` for 0.7.2–0.7.4 (image and OCI chart signatures were never affected). The workflow now signs and pushes to OCI the exact release asset, verifies the bundle before publishing it, and fails the release if the OCI chart and the release asset differ. For 0.7.2–0.7.4, verify the chart via OCI instead.

## [0.7.4] - 2026-09-24

Hardening release for the interactive path plus a dependency refresh. Backward compatible; one action item: if your values override `templates.*`, escape link URLs as `href="{{ escape_html .URL }}"` — the quote fix below only applies to templates that do.

### Fixed
- **Silence buttons no longer break on a large Alertmanager.** Label lookup listed every alert in AM and read at most 1 MiB of the response; beyond roughly a thousand alerts the JSON was truncated, decoding failed and every press answered «Failed to query Alertmanager» — the label cache was consulted only for «not found». The lookup is now narrowed server-side by the cached `alertname` (`filter=alertname="…"`), the response cap is 8 MiB with an explicit «response exceeds» error, and any AM failure falls back to the cached labels.
- **Messages with a `"` in a link URL are no longer lost.** `escape_html` now also escapes `"` (`&quot;`), and the shipped templates (chart `values.yaml`, `examples/config.yaml`) escape `.URL` inside `href`. Previously a quote in `runbook_url` ended the attribute early and Telegram rejected the whole message with `can't parse entities` — a 4xx that is never retried.

### Security
- **A button press must match the message it came from.** The callback handler checked only that the message was tracked; the fingerprint (or Undo silence ID) in `callback_data` was trusted as-is. It is now compared with what alertly attached to that message, and a mismatch is refused without querying Alertmanager.

### Added
- **`409 Conflict` from `getUpdates` is reported as such** (previously a generic `api_4xx` warning). Telegram allows one poller per bot token; a second one silently splits button presses. The few conflicts of a rolling update (old and new pod overlap for seconds) are logged as warnings; a streak lasting over 2 minutes is logged as an error `another instance is polling this bot token`. Every conflict counts in `alertly_updates_poll_errors_total{reason="conflict"}` — alert on a sustained rate, not a single increment.
- Helm chart: rendering fails for `replicaCount > 1` with `config.updates.enabled=true`, for the same reason.

### Changed
- Go dependencies: `golang.org/x/time` 0.15.0 → 0.16.0, `prometheus/client_model` 0.6.2 → 0.6.3, `google.golang.org/protobuf` 1.36.11 → 1.36.12. `x/time` 0.16.0 requires Go 1.26, so the `go` directive moves 1.25.0 → 1.26.0 (only matters when building from source; the toolchain was already 1.26).
- `distroless/static-debian12:nonroot` base image digest refreshed (`f5b485e` → `afa5c87`).
- GitHub Actions bumped: codecov 7.1.1, docker/setup-buildx 4.4.1, docker/build-push 7.4.0, docker/setup-qemu 4.4.0, helm/kind 1.15.0, codeql-action 4.38.1.

## [0.7.3] - 2026-09-04

A single-fix release: a pod that hit the send-failure readiness window could stay unready forever, taking the whole webhook path down until someone restarted it by hand. Anyone running 0.7.x should upgrade.

### Fixed
- **A send-failure readiness window no longer locks the pod out permanently.** Ten consecutive server/network errors on the send path flip readiness off (`telegram api: too many consecutive 5xx errors`); until now only `RecordSendSuccess` could clear that, and a successful `getMe` probe was ignored because it only re-armed *probe-driven* unreadiness. That was self-locking: unready removes the pod from the Service endpoints, so Alertmanager cannot deliver a webhook, so no send can succeed — observed in a live cluster as a pod sitting unready for four days after a transient Telegram outage, with `getMe` succeeding every minute the whole time. A successful probe now clears unreadiness whoever set it.

## [0.7.2] - 2026-08-28

Second re-release attempt of 0.7.0 — runtime unchanged again. 0.7.1 still failed to publish its chart signature and OCI chart: opting out of the new bundle format is not possible under cosign 3.x keyless signing (`must provide --new-bundle-format or --bundle ... with --signing-config`).

### Changed
- **Chart tarball signatures are now Sigstore bundles.** The GitHub Release carries a single `alertly-<version>.tgz.bundle` asset instead of the previous `.tgz.sig` + `.tgz.pem` pair; verify with `cosign verify-blob --bundle alertly-<version>.tgz.bundle --new-bundle-format ...` (see README). Image and OCI chart signatures are unaffected.

## [0.7.1] - 2026-08-28

Re-release of 0.7.0: the runtime is byte-for-byte identical, only the release pipeline is fixed. The v0.7.0 tag run failed while signing the chart tarball, so that release shipped without a chart signature and without the OCI chart in ghcr — use 0.7.1 instead.

### Fixed
- Release workflow: chart tarball signing under cosign 3.x (`cosign-installer` v4) — the new default bundle format ignores `--output-signature`/`--output-certificate` and aborted the `chart-release` job; the step now opts out via `--new-bundle-format=false`, keeping the documented `.sig`/`.pem` artifacts.

## [0.7.0] - 2026-08-28

Hardening release: the Telegram delivery path loses three long-standing bugs (token in logs, a retry-deadline mechanism that never fired, message splitting Telegram could reject), every in-memory registry and API call gains a bound, and webhooks get an optional chat allowlist. Backward compatible: every new knob defaults to previous behaviour except the 100-alert payload cap (mirrors the generic source) and tightened HTTP header/timeout defaults.

### Added
- **`updates.button_tracker_max`** (default 10000) bounds the in-memory silence/undo button trackers with FIFO eviction — previously they grew without limit for the full `button_ttl` (8h default) under a steady stream of firing alerts. An evicted button behaves exactly like the restart case: it stays on screen, a click is rejected and the keyboard stripped.
- **`server.idle_timeout`** (120s) and **`server.read_header_timeout`** (5s): explicit HTTP server timeouts. Previously both fell back to `read_timeout` (10s), which silently churned Alertmanager's keep-alive connections every 10s of quiet; request headers are now also capped at 64 KiB (down from net/http's 1 MB default).
- **`telegram.chat_allowlist`** — optional list of chat IDs webhook URLs may target. Empty (default) keeps the current any-chat behaviour; non-empty rejects requests naming other chats with `403` before anything is sent. Since per-chat metric labels and rate-limiter state are keyed by whatever chat IDs callers put in the URL, the allowlist also bounds both.
- **Alertmanager payloads are capped at 100 alerts per request** (mirroring the generic source's existing cap): a larger group is rejected with `400` instead of fanning out into a message flood. Point Alertmanager's webhook `max_alerts` at or below the cap.

### Security
- Go toolchain 1.26.5 → 1.26.6 and `golang:1.26-alpine` base image digest refreshed: fixes the HIGH stdlib CVEs Trivy flags in the 1.26.5 image (CVE-2026-56853 net/http, CVE-2026-56858 html/template, CVE-2026-56859 encoding/xml, CVE-2026-56860 net/url, CVE-2026-56862 crypto/tls, plus the vendored x/net CVE-2026-39821/CVE-2026-46600).
- **Bot token no longer reaches the logs.** Telegram authenticates by carrying the token in the request path, and `net/http` puts the full URL into `*url.Error` — so every network-level failure (`http call: Post "https://api.telegram.org/bot<token>/sendMessage": dial tcp …`) printed the bot credentials into the `telegram retry` and `send failed` log lines. Transport errors from the Telegram client and the updates poller are now scrubbed (`<redacted>`) before they are logged or returned, while `errors.Is`/`errors.As` still reach the original error.

### Fixed
- **Deadline-aware retry actually has a deadline now.** `http.Server.WriteTimeout` only arms a socket write deadline; it never reaches `r.Context()`, so `ctx.Deadline()` in the Telegram client always reported «no deadline» in production and the retry abort (and its `alertly_telegram_retries_total{reason="deadline_skip"}` counter) could never fire. Webhook routes now carry an explicit request budget of `server.write_timeout - 1s`. When that budget runs out mid-payload the handler stops attempting further notifications, logs `request deadline reached`, and answers `207` instead of `200`/`204` so the caller retries what was not attempted (dedup keeps the retry from duplicating what already landed).
- **Split messages keep their HTML formatting.** A message longer than the limit was cut without regard for open tags, so a part could end inside `<b>…` and Telegram rejected it with `can't parse entities: Unclosed start tag`. Tags open at a cut are now closed at the end of the part and reopened verbatim (attributes included) at the start of the next one.
- **Message length is measured in UTF-16 code units**, the unit Telegram itself counts, instead of runes. A message of 4096 emoji is 8192 units and was previously sent unsplit, drawing `message is too long`. Surrogate pairs are never cut in half.
- **The rate limiter now covers every chat-addressed API call and every retry attempt.** `editMessageText`/`editMessageReplyMarkup` (keyboard strips, sweeper passes) and `answerCallbackQuery` went straight to the API — one sweep over a pile of expired buttons was an unthrottled burst; and retries inside a single send bypassed the quota taken once up front. The limiter wait now happens per attempt inside the retry loop; edits consume global + per-chat quota, callback answers global only. `getMe` (health probe) and `getUpdates` (long poll) stay unlimited.
- **A caller-supplied `X-Request-Id` is validated** (`[A-Za-z0-9._-]`, max 64 chars) before being echoed into logs and the response header; anything else is replaced with a generated UUID, so a client cannot inject structured-log noise or terminal escapes through the header.
- **A panic in a callback/command handler no longer kills the process.** The updates poller runs outside the HTTP stack, so `recoverMiddleware` never covered it; a panicking handler is now logged with its stack and the poll loop continues.

### Changed
- Dependencies: `prometheus/client_golang` 1.23.2 → 1.24.1; GitHub Actions bumped across workflows (checkout v7, setup-go v7, trivy-action 0.36, codeql-action 4.37.8, cosign-installer v4, buildx/login-action refreshes); `distroless/static-debian12` base digest refreshed.
- CI runs once per push: the `push` trigger for feature branches is gone (`pull_request` covers every push to an open PR), halving CI time per push. Superseded pushes to the same PR cancel the older run.

## [0.6.0] - 2026-07-30

`/status` grows delivery-pipeline diagnostics: one command now answers «the alert chat went quiet — is Alertmanager down, is Prometheus down, or is it genuinely quiet?».

### Added
- **/status pipeline diagnostics** (`updates.commands.status.*`): the reply now includes an Alertmanager section — AM version/cluster state via `GET /api/v2/status`, firing/silenced alert counts, a **Watchdog deadman check** (always-firing alert present and fresh in AM ⇒ Prometheus → AM pipeline alive; name configurable via `watchdog_alert`, stale threshold 15m) and last webhook received / last Telegram delivery timestamps. Distinguishes «AM down», «Prometheus down» and «genuinely quiet» when an alert chat goes silent. Per-call AM budget `pipeline_timeout` (default 4s).

### Fixed
- `/status` «Last Telegram check» now reflects the most recent getMe probe (previously it froze at the last readiness transition and grew unbounded).
- `/status` shows the short (8-char) commit hash instead of the full 40 characters.

## [0.5.0] - 2026-07-30

Read-only chat-ops (`/status`) and supply-chain/CI hardening. First tagged release since 0.3.0 — the 0.4.0 changelog entry below was merged to `main` but never tagged, so 0.5.0 artifacts are the first to include both feature sets. Backward compatible: commands are off by default.

### Added
- **`/status` chat-ops command** (`updates.commands.enabled`, requires `updates.enabled`): the long-poll loop additionally requests `message` updates and answers `/status` in allowlisted chats with alertly self-health — version/commit, uptime, readiness (with reason when unready), age of the last Telegram check and in-memory cache sizes (dedup, silence/undo buttons, label cache). Same `chat_allowlist`/`user_allowlist` as silence buttons; unknown commands and non-allowlisted chats are ignored silently; replies follow forum topic threads. New metric: `alertly_commands_received_total{command,status}`.
- `examples/values-minimal.yaml` — Helm quick-start values.

### Changed
- Go toolchain 1.26.4 → 1.26.5 and `golang:1.26-alpine` base image digest refreshed (fixes CVE-2026-39822, `os.Root` symlink traversal, HIGH).
- `release.yaml` workflow: top-level `GITHUB_TOKEN` permissions reduced to `contents: read`, write scopes moved to job level (OpenSSF Scorecard Token-Permissions).

## [0.4.0] - 2026-07-06

In-chat silence UX round-trip (create → undo, configurable scope) and a generic JSON source for arbitrary senders. Backward compatible: defaults preserve existing behaviour; undo only affects deployments with `updates.enabled=true`.

### Added
- **Generic webhook source** (`POST /v1/generic/{chats}`): alertly's own JSON contract (`title`, `body`, `severity`, `status`, `fingerprint`, `labels`, `annotations`, `links`, `timestamp`; single object or array up to 100). Any tool that can POST JSON — GitLab CI, Jira automation, ArgoCD notifications webhook, scripts — gets dedup, splitting, threads and rate limiting. Fingerprint is content-hashed when absent, so sender retries are absorbed. README documents the contract with GitLab/ArgoCD/Jira examples.
- **↩️ Undo button**: after a silence is created the keyboard is replaced with a short-lived Undo button that deletes the silence via `DELETE /api/v2/silence/{id}`. Window is `updates.undo_window` (default `5m`, `0` disables, max `1h`); state is in-memory with the same strict expire-on-restart policy. Metrics: `alertly_silences_deleted_total{status}`, gauge `alertly_undo_tracker_entries`.
- **Configurable silence scope** `updates.silence_matchers`: empty (default) keeps the current behaviour — matchers from all labels, narrowest silence; listing labels (e.g. `[alertname, namespace]`) creates a broader silence covering sibling alerts. A press producing zero matchers is refused.

## [0.3.0] - 2026-07-05

Reliability, observability and supply-chain hardening pass. No config changes required; all new chart features are opt-in.

### Added
- **Continuous Telegram health probe**: readiness is now driven by a periodic `getMe` (every 60s after startup, 3 consecutive failures flip unready), so a Telegram outage is detected even with no webhook traffic. Network-level send errors now count toward the readiness failure window (429 still does not, deliberately).
- **Alertmanager client retry**: `GET /api/v2/alerts` and `POST /api/v2/silences` retry network errors, 429 and 5xx (3 attempts, linear backoff) — a transient AM blip no longer fails a button press.
- Metrics: `alertly_label_cache_lookups_total{result}` and on-scrape size gauges `alertly_dedup_cache_entries`, `alertly_button_tracker_entries`, `alertly_label_cache_entries`.
- Helm chart: native `podDisruptionBudget.{enabled,minAvailable,maxUnavailable}` and `metrics.serviceMonitor.*` (interval, scrapeTimeout, labels, relabelings) — both off by default, previously only available via `extraManifests`.
- CI: `govulncheck` job (+ `make vuln`), CodeQL workflow, OpenSSF Scorecard workflow, kind-based chart install test (builds the image, `helm install --wait`, probes `/healthz` + `/readyz`).

### Changed
- **Callback processing is time-bounded** (15s per `callback_query`): a stuck Alertmanager or Telegram call no longer stalls the updates poller for minutes; the user still receives an answer.
- **Graceful shutdown waits for background workers** (poller, sweepers, health probe) up to `server.shutdown_timeout`, so an in-flight silence completes its ack/edit.
- **Kubewatch fingerprint now includes the event message**: dedup only absorbs identical redeliveries instead of collapsing distinct events on the same object for the whole TTL.
- Silence buttons whose `callback_data` would exceed Telegram's 64-byte limit are skipped at build time instead of failing the whole `sendMessage`.
- `getUpdates` long polling reuses a dedicated keep-alive HTTP client instead of building one per poll.
- Supply chain: all GitHub Actions pinned to commit SHAs; Docker base images pinned by digest; builder synced to Go 1.26 (was downloading the toolchain at build time).
- Internal: `LabelCache` eviction is O(1) (`container/list`), duplicated error-unwrap helpers replaced with `errors.As`.

### Fixed
- README: comparison table claimed inline buttons were «planned» (shipped in 0.1.0), metrics table was missing the callbacks/silences/poll-errors metrics, prerequisites mentioned a non-existent `startupProbe`.

## [0.2.0] - 2026-05-06

Reliability hardening for the Alertmanager-retry duplicate problem: when alertly successfully delivered a message to Telegram but did not ACK the webhook in time, Alertmanager would retry and the same alert was posted twice. Two complementary changes close that path. Defaults are safe — existing deployments get the fix on upgrade with no config changes required.

### Added
- **In-process deduplication** (`internal/dedup`). TTL cache keyed by `(fingerprint, chat_id, thread_id, status)`; `firing` and `resolved` are kept independent. Atomic `Reserve` / `Forget`: a reservation is rolled back only when **every** part for a target failed, so a partially-delivered multi-part alert is never re-delivered. Configurable via `dedup.enabled` (default `true`) and `dedup.ttl` (default `1h`). Per-process cache — see scaling notes in README.
- **Deadline-aware retry** in `internal/telegram`. Before sleeping for the next exponential backoff, the client checks `ctx.Deadline()` (driven by `server.write_timeout`); if the remaining budget is less than `wait + 500ms`, the retry is aborted and the current error is returned immediately. Prevents the «delivered to Telegram on a late attempt while Alertmanager already gave up» failure mode.
- Metrics:
  - `alertly_dedup_skipped_total{source,chat_id,status}`
  - new `reason` label value `deadline_skip` on `alertly_telegram_retries_total`
- Helm chart: `config.dedup.{enabled,ttl}` exposed in `values.yaml`.

### Changed
- Helm chart `version 0.1.0 → 0.2.0`, `appVersion "0.1.0" → "0.2.0"`.
- `replicaCount` documentation in the chart now spells out the per-pod cache constraint and recommends single-replica + PDB or path-based consistent hashing on Ingress for HA setups.
- README rewritten: new **Deduplication** section with behaviour table and scaling considerations, metrics table extended, troubleshooting entries for duplicate deliveries and growing `deadline_skip`, mermaid diagram updated.

### Fixed
- Stale README references to chart `0.0.1` updated to current version (regression from the `v0.1.0` cut).

## [0.1.0] - 2026-04-24

Phase 2b from the roadmap: in-chat silence actions for Alertmanager alerts. Off by default; existing deployments are unaffected until `updates.enabled=true` is set.

### Added
- Interactive inline **silence buttons** on firing Alertmanager messages (`🔇 Silence 1h/4h/24h`, durations configurable). Single row, no URL buttons — Runbook link remains in message body.
- **Telegram long polling** worker (`getUpdates` with `allowed_updates=["callback_query"]`) — no inbound HTTPS endpoint or Ingress changes required.
- **Alertmanager client** (`internal/alertmanager`): `GET /api/v2/alerts` (resolve labels by fingerprint), `POST /api/v2/silences` (exact-match matchers from all alert labels). Supports basic auth (`ALERTMANAGER_AUTH_USERNAME`/`_PASSWORD`) and bearer (`ALERTMANAGER_AUTH_TOKEN`).
- **LabelCache** — TTL+FIFO fallback so callbacks work even when AM has already forgotten about a resolved alert.
- **ButtonTracker + sweeper** — messages expire after `updates.button_ttl` (validated 2h..48h, default 8h); sweeper strips inline keyboards once per minute; late or orphaned clicks rejected with `⏰ Silence window expired.`
- Config sections `updates.*` and `alertmanager.*` with safe defaults (full validation refuses bad durations, missing AM URL, out-of-range `button_ttl`).
- Metrics:
  - `alertly_callbacks_received_total{action,status}` (statuses: `ok | invalid | auth_failed | expired | am_error | not_found`)
  - `alertly_silences_created_total{status}`
  - `alertly_updates_poll_errors_total{reason}`

### Changed
- `telegram.Client.SendMessage` now returns `(message_id int64, err error)` — required so the tracker can key by `(chat_id, message_id)`. Callers updated; `DryRun` path returns `(0, nil)`.
- Helm chart `version 0.0.2 → 0.1.0`, `appVersion "0.0.3" → "0.1.0"`.
- Helm chart exposes `config.updates.*`, `config.alertmanager.*`, and optional `secret.values.alertmanager{Username,Password,Token}` (rendered only when set — no change for existing installs).

### Security
- Silence actions gated by `updates.chat_allowlist` (empty ⇒ disabled) plus optional `user_allowlist`. Chat membership alone is **not** enough if `user_allowlist` is set.
- Tracker entries are in-memory; after a restart older messages' buttons reject clicks rather than silencing with guessed labels.

## [0.0.3] - 2026-04-21

Runtime behaviour unchanged vs `v0.0.2`. This release bumps the image tag to keep chart `appVersion` aligned with the code state after the following doc/test/example work.

### Added
- `examples/alertmanager-config.yaml` — Alertmanager receiver config with Bearer-token auth, multi-chat URL and per-chat forum-thread (`:thread_id`) routing.
- `examples/kubewatch-config.yaml` — robusta-dev/kubewatch ConfigMap + Deployment pointing at alertly with an `Authorization: Bearer` header.
- `examples/values-production.yaml` — production values for the Helm chart: external-secret (`secret.create=false`), Reloader, topology spread, PDB/PodMonitor/NetworkPolicy rendered via `extraManifests`.
- `testdata/alertmanager_long.json` — fixture with a >10 KB description to exercise the 4096-byte splitter end-to-end; verified locally that one notification produces 3 Telegram messages and increments `alertly_message_split_total`.

### Tests
- `internal/server` coverage raised from **62.7% → 90.8%**: new unit tests for `ReadinessTracker` (`MarkReady` / `MarkUnready` / `RecordSendFailure` — including the 10-failure window, client-error ignore path, and success-reset), handler multi-status (`207`) and all-failed (`500`) branches, `400` paths (invalid chat list, source parse error), `isServerError` table test (nil / non-api / 4xx / 429 / 5xx), `recoverMiddleware` panic path, and `Server.Run` graceful shutdown on ctx cancel.
- `alertly_source_parse_duration_seconds` histogram — new test asserts the sample count grows by 1 on both the happy path and the parse-error path, that the sum is positive, and that the `source` label does not leak between sources.

### Changed
- Helm chart bumped to `version: 0.0.2`, `appVersion: "0.0.3"`.
- `release.yaml`: dropped the standalone `anchore/sbom-action` step. SBOM is already produced by `docker/build-push-action` (`sbom: true`) and attached to the image as an OCI attestation, so the extra step was redundant and was failing on syft exit code 1.

## [0.0.1] - 2026-04-21

### Added
- Initial project scaffolding: Alertmanager + Kubewatch sources, Telegram client with retry/rate-limit/splitting, `text/template` renderer, Prometheus metrics, `/healthz` + `/readyz`.
- OSS scaffolding: CONTRIBUTING, SECURITY, CODE_OF_CONDUCT, dependabot, issue/PR templates.
- CI workflow (lint, test, build, trivy fs/image scan, chart-lint with `helm lint` + `helm template` + `helm-docs` check).
- Release workflow (goreleaser binaries, multi-arch container image, cosign keyless signing, SBOM attestation).
- Helm chart `charts/alertly` (version 0.0.1, appVersion 0.0.1): Deployment/Service/ConfigMap/Secret/ServiceAccount/Ingress (opt-in) + `extraManifests` escape hatch for PodMonitor/PDB/NetworkPolicy. Published to GitHub Pages (`helm repo add`) and OCI (`oci://ghcr.io/maksimrudakov/charts`). Both tarball and OCI manifest cosign-signed.
- New alertmanager template: `Alert Name`, `Severity`, `Runbook URL` formatting; `generatorURL` is no longer emitted.

[Unreleased]: https://github.com/MaksimRudakov/alertly/compare/v0.9.2...HEAD
[0.9.2]: https://github.com/MaksimRudakov/alertly/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/MaksimRudakov/alertly/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/MaksimRudakov/alertly/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/MaksimRudakov/alertly/compare/v0.7.4...v0.8.0
[0.7.4]: https://github.com/MaksimRudakov/alertly/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/MaksimRudakov/alertly/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/MaksimRudakov/alertly/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/MaksimRudakov/alertly/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/MaksimRudakov/alertly/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/MaksimRudakov/alertly/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/MaksimRudakov/alertly/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/MaksimRudakov/alertly/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/MaksimRudakov/alertly/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/MaksimRudakov/alertly/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/MaksimRudakov/alertly/compare/v0.0.3...v0.1.0
[0.0.3]: https://github.com/MaksimRudakov/alertly/compare/v0.0.1...v0.0.3
[0.0.1]: https://github.com/MaksimRudakov/alertly/releases/tag/v0.0.1
