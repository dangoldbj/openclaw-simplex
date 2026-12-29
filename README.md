# @dangoldbj/openclaw-simplex

> **TL;DR:** An OpenClaw channel for SimpleX Chat: invite-based reachability, end-to-end encrypted messaging, and no public bot account or hosted bot platform in the middle.

---

Most agent chat channels in OpenClaw assume a platform bot identity: a bot username, a phone number, an app registration, or some other platform-managed endpoint.

This plugin takes a different route.

Within OpenClaw's channel ecosystem, it introduces a communication model where the contact path is created by a SimpleX invite or address link rather than by platform bot registration. You generate the link, you share it intentionally, and you revoke it when needed.

That changes where reachability comes from. The agent does not depend on a public bot-facing identity, and OpenClaw policy sits on top of that link-based contact surface instead of depending on platform-native bot identity.

---

## Why this matters

**Private, bounded agent access.** A lawyer spinning up an AI assistant for a single client engagement. An HR department running anonymous employee feedback. A therapist giving a patient after-hours access to a support agent. These all benefit from a channel where reachability starts with a link you intentionally shared, not with a public bot endpoint.

**Self-hosted transport, not only self-hosted inference.** If you're running OpenClaw on your own infrastructure and want the runtime and relay path under your control, SimpleX makes that possible. The CLI runs locally, the plugin connects to it over a local WebSocket, and SimpleX relays are self-hostable. If you run the runtime and relays inside your environment, the whole path can stay under your infrastructure.

**Agent-to-agent chat transport without a platform account layer.** Two OpenClaw instances, each with this plugin, can exchange ordinary chat messages over SimpleX without relying on a shared bot API platform, phone-number-based identity, or workspace app registration. This is not OpenClaw's native A2A/session protocol over SimpleX. If you run your own relays inside an isolated environment, the path can stay off third-party infrastructure.

**Peer access without platform account onboarding.** You can let someone interact with your agent without asking them to create an account on a platform you control. In the common case, a user installs SimpleX, scans your QR code, and the contact path exists.

---

## Quick Start

**Fresh install:**

1. Install `simplex-chat`:

```bash
curl -o- https://raw.githubusercontent.com/simplex-chat/simplex-chat/stable/install.sh | bash
```

2. Start the WebSocket runtime:

```bash
mkdir -p ~/.simplex/files ~/.simplex/tmp
simplex-chat -p 5225 --files-folder ~/.simplex/files --temp-folder ~/.simplex/tmp
```

3. Install and enable the plugin:

```bash
openclaw plugins install npm:@dangoldbj/openclaw-simplex
openclaw plugins enable openclaw-simplex
```

4. Configure the channel:

```bash
openclaw channels add --channel openclaw-simplex --ws-url ws://127.0.0.1:5225
```

Loopback is the default, so `--ws-url` can be omitted when the runtime is on the same host. For a
container or remote runtime, setup takes the endpoint (`--ws-url`, or `--ws-host`/`--ws-port`), the
shared staging directory for outgoing media (`--outbound-folder`), and an explicit
`--allow-unsafe-remote-ws` when the endpoint is plaintext `ws://` to a non-loopback host.

5. Generate an invite link:

```bash
openclaw simplex invite create --qr
```

Scan it with the SimpleX app. That's it: your agent is reachable over SimpleX without a public bot account.

**Upgrade from older `simplex` ids:**

```bash
openclaw simplex migrate
```

Full docs: https://openclaw-simplex.mintlify.app/

---

## How it works

```text
            +-------------------------+
            |        OpenClaw         |
            |  (agent + router/core)  |
            +------------+------------+
                         |
                         | channel plugin API
                         v
            +-------------------------+
            | @dangoldbj/openclaw-    |
            |        simplex          |
            | - inbound monitor       |
            | - outbound actions      |
            | - account/runtime state |
            +------------+------------+
                         |
                         | WebSocket API
                         v
            +-------------------------+
            |   SimpleX CLI Runtime   |
            |      (simplex-chat)     |
            +------------+------------+
                         |
                         | network
                         v
            +-------------------------+
            |      SimpleX Network    |
            +-------------------------+
```

The plugin connects OpenClaw to a locally running `simplex-chat` process via its WebSocket API. Incoming messages are normalized into the standard OpenClaw message context. OpenClaw applies your policies (`dmPolicy`, `allowFrom`, group policy), runs the agent, and sends the response back through SimpleX.

The key runtime boundary is explicit: OpenClaw does not own or supervise the `simplex-chat` process. You run it separately, point OpenClaw at its WebSocket endpoint, and the channel becomes operational. This gives you full control over the runtime lifecycle.

---

## What this plugin provides

- Direct and group messaging over SimpleX
- Media send/receive support
- Optional SimpleX-native live assistant text replies with in-place finalization
- Optional outbound message TTL configuration
- Pairing approval, exec approval auth, and allowlist enforcement
- Context visibility controls and OpenClaw security audit findings for broad access or unsafe WebSocket config
- Invite link, address link, and QR generation
- Shared `message` actions including `upload-file`, reactions, polls, edits, deletes, and group actions
- Plugin tools and gateway methods for invite/address management, runtime diagnostics, runtime users, verification, contact requests, group links, moderation, file receive/cancel, and link onboarding
- Runtime status reporting, command handling, heartbeat readiness, and Control UI configuration
- A plugin-owned **SimpleX tab** in Control UI showing per-account runtime status, the address link and QR, plus who is waiting: pending contact requests and pairing approvals, each with the command that acts on it
- Endpoint setup from the CLI (`--ws-url`, `--ws-host`/`--ws-port`, `--outbound-folder`, `--allow-unsafe-remote-ws`) instead of hand-edited config
- `openclaw doctor` integration: live runtime probes, plus detection and repair of pre-1.0 config
- External WebSocket runtime integration with explicit operator-managed lifecycle

---

## Install

Requirements:

- OpenClaw `2026.12.23` or newer
- Node.js as required by your OpenClaw release. `2026.12.23` needs `>=24.16.0 <25` or `>=26.1.0` — Node 22, 23 and 25 are **not** supported. Check with `npm view openclaw engines.node`
- an external `simplex-chat` runtime reachable over WebSocket

### 1. Install SimpleX CLI (`simplex-chat`)

Official installer:

```bash
curl -o- https://raw.githubusercontent.com/simplex-chat/simplex-chat/stable/install.sh | bash
```

If the official installer resolves the wrong Darwin/Linux target:

```bash
curl -o- https://raw.githubusercontent.com/dangoldbj/simplex-chat/install-arch-matrix/install.sh | bash
```

Verify:

```bash
simplex-chat -h
```

Start the long-running WebSocket process:

```bash
mkdir -p ~/.simplex/files ~/.simplex/tmp
simplex-chat -p 5225 --files-folder ~/.simplex/files --temp-folder ~/.simplex/tmp
```

---

### 2. Install in OpenClaw

```bash
openclaw plugins install npm:@dangoldbj/openclaw-simplex
```

OpenClaw asks you to confirm the npm source and the plugin's capabilities. In a script, add `--force --accept-capabilities`.

This release no longer requires the unsafe-install override because the plugin does not spawn `simplex-chat`.

Enable:

```bash
openclaw plugins enable openclaw-simplex
```

Trust the plugin **only if you already maintain an allowlist**:

> **Only if you already use an allowlist.** `plugins.allow` is *exclusive*: if it is unset, every
> plugin is allowed, and setting it to a single entry disables every other plugin. Check first with
> `openclaw config get plugins.allow --json`. If that prints `null`, skip this step — the plugin is
> enabled without it.

```bash
openclaw config set plugins.allow "$(
  (openclaw config get plugins.allow --json 2>/dev/null || echo '[]') \
  | jq -c '. + ["openclaw-simplex"] | unique'
)" --strict-json
```

This appends `openclaw-simplex` to the existing allowlist instead of replacing it.

**Important:**

- `openclaw plugins enable openclaw-simplex` only enables the plugin
- OpenClaw will not start the SimpleX channel until `channels.openclaw-simplex.connection` is configured
- Configure `channels.openclaw-simplex.connection.wsUrl` to point to the running SimpleX WebSocket endpoint
- If `simplex-chat` is not running at that endpoint, OpenClaw marks the channel disconnected and stores the error in channel status
- The interactive `openclaw channels add` picker may not list this external plugin yet. If it doesn't, add the account non-interactively: `openclaw channels add --channel openclaw-simplex --account default` (this writes a `default` account pointing at `ws://127.0.0.1:5225`; pass `--ws-url` for any other endpoint)
- The current Control UI SimpleX card is a config editor; it does not expose custom invite buttons for this plugin
- The plugin's own **SimpleX tab** is read-only: OpenClaw authenticates plugin tabs for reads only, so the tab shows state plus the command that acts on it rather than buttons
- Control UI can **delete** a channel account but cannot create one. If you delete the SimpleX account there, recreate it with `openclaw channels add --channel openclaw-simplex --ws-url ws://127.0.0.1:5225`

---

## Minimal configuration

```json
{
  "channels": {
    "openclaw-simplex": {
      "enabled": true,
      "connection": {
        "wsUrl": "ws://127.0.0.1:5225"
      },
      "streaming": {
        "nativeTransport": false
      },
      "allowFrom": ["*"]
    }
  }
}
```

Set `streaming.nativeTransport` to `true` only when you want SimpleX-native live assistant text previews. When enabled, the plugin sends an initial live message and updates it in place before finalizing the same message. Media and poll sends still use normal delivery.

After enabling SimpleX-native live replies or message TTL, run:

```bash
openclaw simplex runtime doctor
```

The doctor reports advisory capability probes from the active WebSocket runtime. These probes do not spawn, supervise, or manage `simplex-chat`.

OpenClaw does not supervise `simplex-chat` for external plugins. If you want it to start automatically, run it as a host-managed user service such as `systemd --user`, `launchd`, or SysV init.

The plugin CLI can generate that service for the current host:

```bash
openclaw simplex runtime service install
```

It auto-detects user systemd on Linux, launchd on macOS, or SysV init as a Linux fallback, prints the target file and next commands, and asks for approval before writing the service file. It prints supervisor commands for you to run instead of executing them from the plugin, so install-time scanners do not see shell execution capability.

Keep the split clear:

- `channels.openclaw-simplex` is for OpenClaw-side channel behavior and the WebSocket endpoint
- `simplex-chat` CLI flags such as `--device-name`, `--files-folder`, `--temp-folder`, proxy settings, relay selection, and `--maintenance` belong in the external runtime service definition

For full persistent runtime examples and recommended startup-flag placement: https://openclaw-simplex.mintlify.app/guide/runtime-setup

Deployment templates also live in `examples/`, including a Docker sidecar compose file, a hardened systemd unit, and a Caddy TLS proxy example.

---

## Invite and address management

The cleanest path is the plugin CLI:

```bash
# Create a one-time invite link (prints terminal QR with --qr)
openclaw simplex invite create --qr

# List current invite and address state
openclaw simplex invite list

# Revoke the current address/invite link
openclaw simplex invite revoke

# Show the current address link
openclaw simplex address show --qr

# Revoke the current address link
openclaw simplex address revoke
```

You can also use the `simplex-chat` console directly:

| Command | Effect |
|---|---|
| `/c` | Create a one-time connect link |
| `/ad` | Create or return the account address link |
| `/show_address` | Show the current address link |
| `/delete_address` | Revoke the current address link |

For automation and integrations, OpenClaw exposes gateway methods:

- `simplex.invite.create`
- `simplex.invite.list`
- `simplex.invite.revoke`
- `simplex.runtime.status`
- `simplex.runtime.doctor`
- `simplex.runtime.users`
- `simplex.runtime.activeUser`
- `simplex.verification.show`
- `simplex.verification.check`
- `simplex.requests.list`
- `simplex.requests.accept`
- `simplex.requests.reject`
- `simplex.groups.create`
- `simplex.groups.link.create`
- `simplex.groups.link.list`
- `simplex.groups.link.revoke`
- `simplex.groups.member.block`
- `simplex.groups.member.deleteMessages`
- `simplex.files.receive`
- `simplex.files.cancel`
- `simplex.connect.plan`
- `simplex.connect`

---

## Migration from `simplex`

Older `0.x` installs used the `simplex` plugin and channel ids.

The **config** rename now applies automatically when OpenClaw loads a config that still uses the old
ids, and `openclaw doctor` reports and repairs leftover pre-1.0 runtime fields. Run the CLI migration
once anyway — it is the only step that also renames the pairing and allowlist state files.

If you are upgrading from `0.x`, run:

```bash
openclaw simplex migrate
```

Preview changes first:

```bash
openclaw simplex migrate --dry-run
```

This migrates:

- `plugins.entries.simplex` → `plugins.entries.openclaw-simplex`
- `plugins.installs.simplex` → `plugins.installs.openclaw-simplex`
- `plugins.allow` / `plugins.deny` entries from `simplex` → `openclaw-simplex`
- `channels.simplex` → `channels.openclaw-simplex`
- legacy top-level runtime fields such as `wsUrl`, `url`, `host`, and `port` are moved under `connection`
- unsupported managed-mode fields such as `managed`, `cliPath`, `token`, and `dbFilePrefix` are removed from SimpleX config
- OpenClaw pairing and allowlist state files under the OpenClaw state directory

Current note:

- The current plugin id is `openclaw-simplex`
- The current channel id is `openclaw-simplex`
- Gateway method names keep the `simplex.*` prefix

---

## Security model

- Reachability starts with a SimpleX invite or address link
- OpenClaw applies sender gating via `dmPolicy`, `allowFrom`, and group policy
- Pairing-based approval can require explicit acceptance before a new contact can trigger the agent
- Same-chat exec approvals are supported for authorized SimpleX senders
- OpenClaw does not auto-spawn `simplex-chat`; runtime control stays explicit
- The plugin does not depend on a platform bot registry or hosted messaging API

---

## Example commands

```bash
openclaw plugins list
openclaw plugins info openclaw-simplex
openclaw channels add --channel openclaw-simplex --ws-url ws://127.0.0.1:5225
openclaw simplex migrate --dry-run
openclaw simplex invite create --qr
openclaw pairing list
```

**Gateway methods:**
- `simplex.invite.create`
- `simplex.invite.list`
- `simplex.invite.revoke`
- `simplex.runtime.status`
- `simplex.runtime.doctor`
- `simplex.runtime.users`
- `simplex.runtime.activeUser`
- `simplex.verification.*`
- `simplex.requests.*`
- `simplex.groups.*`
- `simplex.files.*`
- `simplex.connect.*`

**Plugin tools:**
- `simplex_invite_create`
- `simplex_invite_list`
- `simplex_invite_revoke`
- `simplex_group_add_participant`
- `simplex_group_remove_participant`
- `simplex_group_leave`

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Plugin not visible | Check `plugins.allow` and run `openclaw plugins list` |
| Channel not starting | Verify `channels.openclaw-simplex.connection` exists and points to a running SimpleX runtime |
| `Configured No` | Add explicit `channels.openclaw-simplex.connection` config; plugin defaults alone are not enough for startup |
| `Running No` / `Connected No` | Check whether `simplex-chat` is reachable at `wsUrl`; the plugin reconnects after runtime restarts, but the endpoint still has to come back on the same address |
| Inbound issues | Review `allowFrom`, `dmPolicy`, and group policy settings |
| Media issues | Validate URLs and check size limits |

---

## Happy path

1. Open `Control → Channels → SimpleX`
2. Start `simplex-chat` separately and configure OpenClaw with its `wsUrl`
3. Run `openclaw simplex invite create --qr` to generate an invite
4. Scan the QR code with the SimpleX app
5. Approve pairing in OpenClaw
6. Send a message and verify the response

Full walkthrough: https://openclaw-simplex.mintlify.app/guide/getting-started

---

## Full docs

https://openclaw-simplex.mintlify.app/
