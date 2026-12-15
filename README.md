**English** | [Česky](README.cs.md)

# Homelab monitoring: Uptime Kuma + Discord

A lightweight monitoring and alerting setup for a home server environment. **Uptime Kuma** watches the services, **Discord** is the notification target, and a clear channel structure keeps routine information apart from things that need a human.

## Idea

- One monitoring container runs Uptime Kuma and watches services, containers and key endpoints (HTTP checks, ports, health endpoints).
- Alerts go to a private Discord server through **webhooks**.
- **One channel per type of notification**, so nothing important drowns in noise.
- Selected monitors can trigger a **safe self-healing automation** (see the companion project: kuma-n8n-proxmox-selfheal).

```
services / containers ──► Uptime Kuma ──► Discord webhooks ──► channels by type
                              │                                (info, critical, ...)
                              └─ webhook ──► n8n ──► one safe restart ──► result back to Discord
```

## Channel structure

| Channel type | Content | Reaction |
|---|---|---|
| Critical / uptime | service down, self-healing failed | act now |
| Info / automation | self-healing succeeded, routine automation results | read later |
| Per-service channels | reports from individual components (CA, proxy, backups) | look when something is off |
| Documentation | commits to the documentation repository | no action |

Each channel has its **own webhook**, so permissions and noise can be managed per channel and a leaked webhook only affects one channel.

## Principles

- **Alert on what a human can act on.** Everything else is an info message or stays out.
- **Monitor from the user's point of view**, for example the HTTPS name people actually use, not only the process.
- **Retries before alarm** (for example 3 failed checks at 30 s) to avoid flapping.
- **Escalate instead of loop.** Automation makes at most one attempt per service per hour; after that a critical alert goes to a human.
- **Maintenance must be possible.** A maintenance tag on a container or Kuma's maintenance mode silences automation while you work.
- **Secrets stay out of git.** Webhook URLs live only in the services and in the notification settings.

## Local checks next to Kuma

Services can also report on their own:

- systemd `OnFailure` hooks send a message when a unit fails and at start-up,
- a daily timer checks certificate validity, health and disk usage (threshold 85 %) and posts the result.

## Backups

- Nightly snapshot backups of the containers to network storage with a rotation (daily, weekly, monthly).
- A nightly export of configuration (hypervisor, containers, proxy, CA, monitoring) to a private git repository, without secrets, so changes are tracked as commits.

## Setup outline

1. Create a Discord server, channels per alert type and one webhook per channel.
2. Run Uptime Kuma in its own container, add monitors (HTTP, TCP, health endpoints) with sensible intervals and retries.
3. Add Discord notifications and attach them to the right monitors.
4. Optionally add a Webhook notification with a secret header for the self-healing automation.
5. Add local checks (systemd hooks, daily timers) to critical containers.
6. Test every path: stop a service, break it permanently, and confirm each lands in the right channel.

## Security

The repository contains no addresses, tokens, webhook URLs or server names.
