---
name: orca-pairing-link
description: Generate an Orca pairing link on a remote Mac (for example a Mac mini) via Desktop Commander, for a phone (QR code) or a laptop (URL), to connect to Orca IDE. Use when asked for an Orca QR, pairing link or to use the remote machine from another device.
---

# Orca pairing link

Use this to connect a phone or another computer to Orca running on a remote Mac, without sitting at that Mac.

## Setup (once)

Replace these placeholders in the commands below, or keep them in your own copy of this file:

- `<HOST>`: the hostname of the Mac running Orca, for example `my-mac-mini.local`
- `<TAILSCALE_IP>`: that Mac's Tailscale IP address (starts with 100.)
- `<ORCA_PATH>`: path to the Orca CLI. On Apple Silicon with Homebrew this is usually `/opt/homebrew/bin/orca`

## Mode 1: phone (QR code)

1. Check the Mac is online. Call Desktop Commander's `list_devices` and find `<HOST>`. Load the Desktop Commander tools with ToolSearch first if they are deferred. Do not say the Mac is unreachable without doing this check.
2. Run this on that Mac with `start_process` and its device ID:

```bash
<ORCA_PATH> pair --mobile --address <TAILSCALE_IP> --relay --json
```

3. Read `result.pairingUrl` from the JSON. It starts with `orca://pair?code=`.
4. Build a QR code PNG from that exact URL in the workspace. The terminal QR in the `qr` field does not render usefully in chat. If `qrcode` is missing, `pip install qrcode[pil] --break-system-packages`. Use error correction level L, border 4, box size 10. The URL is long (QR version around 18), which is fine.
5. Send the PNG to the user. Also give the raw `pairingUrl` in a code block so it can be pasted if scanning fails.
6. Say that relay invites expire quickly, so scan straight away.

`--relay` makes the link work over Orca's relay, so the phone does not need Tailscale. Orca on the Mac must be signed in.

## Mode 2: laptop or another computer (URL)

Same steps 1 to 3, but run this with no `--mobile` and no `--relay`:

```bash
<ORCA_PATH> pair --address <TAILSCALE_IP> --json
```

- The result has `scope` set to `runtime` and a `pairingUrl` starting with `orca://pair?code=`. It also has a `webClientUrl`.
- No QR code is needed. Give the `pairingUrl` in a code block to paste into Orca on the laptop.
- This link is local only, so the laptop must be on the same Tailscale network to reach `<TAILSCALE_IP>`.

## Rules

- Use Desktop Commander on the Mac, not computer use. Screen capture on a headless Mac often fails.
- Only add `--rotate` if the user explicitly wants old unused links killed. It breaks any link already sent to someone else.
- The pairing URL carries a device token. Never save it to memory, never commit it and never reuse an old one. Generate a fresh link each time.
- If the command fails, report the error as it is and ask one question.
