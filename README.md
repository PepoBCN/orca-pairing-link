# orca-pairing-link

A Claude skill that generates an Orca pairing link on a remote Mac, so you can connect your phone or laptop to Orca IDE without touching that Mac.

It has two modes:

- Phone: a relay pairing link, delivered as a QR code plus the raw URL
- Laptop: a local pairing URL to paste into Orca on another computer (needs Tailscale)

## When to use it

You run Orca on an always-on Mac (a Mac mini at home, say) and want to reach it from somewhere else. Typical cases: pairing your phone to it while you are out, or working on it from your laptop when you are away from home.

## What you need

- Orca installed and running on the remote Mac
- Desktop Commander connected to that Mac, so Claude can run commands on it
- Tailscale on the Mac (and on the laptop, for laptop mode)

## Install

1. Open `SKILL.md` and replace `<HOST>`, `<TAILSCALE_IP>` and `<ORCA_PATH>` with your own values.
2. Add the file as a skill in Claude (Customize, Skills, upload), or drop the folder into your Claude Code skills directory.
3. Ask Claude for an Orca QR code or pairing link.

## Security

The pairing URL contains a device token. Treat it like a password. Do not post it, commit it or share it. Generate a fresh one each time.

## Licence

MIT
