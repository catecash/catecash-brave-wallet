# Codex quick start: Brave browser wallet

## Start with Codex

Open this repository as the Codex workspace and ask Codex to read `AGENTS.md` (if present), `README.md`, and this guide. Tell it your operating system, target network, and whether you want a local preview or a hosted instance. Let it inspect the current branch, available tools, and configuration before it changes anything. Ask it to report the commands it ran and the observed result.

## Credentials

Give Codex **paths and variable names**, never secret values in a prompt. Put API keys, RPC cookies, OAuth credentials, wallet material, and SSH keys in ignored local files or restricted host secret storage. If a service needs a secret, mount a read-only file from outside the Docker build context. Keep server-side secrets out of Git, image layers, build arguments, and container environment variables. Client API keys embedded in browser or mobile builds can be extracted by users; use only keys intended for public clients. Public payout and receiving addresses are configuration, not private keys. Have Codex check tracked and staged files for secrets before any commit or push.

## Install and verify

Node.js 22+; `npm ci`, `npm run build`, `npm test`. Load `dist/` at `brave://extensions` with Developer mode enabled. `npm run build:engine` additionally needs Rust 1.99, a WASM target and the sibling Catecash Zebra vendor crates.

## Configuration for this repository

No API key is needed to build. The local gateway, if used, reads a Zebra RPC cookie by file path. Keep wallet passwords, backups, WIFs, and Ironwood seeds in the browser and private storage.

## Launch and monitor

The wallet is a browser extension, not a server instance. For local devnet, configure a synced Zebra RPC on loopback and use `CATE_GATEWAY_NETWORK=devnet CATE_RPC_URL=http://127.0.0.1:34342/ CATE_RPC_COOKIE_FILE=/path/to/.cookie npm run gateway`. Verify the gateway status and chain/genesis before loading the extension.

## Prompt to give Codex

> Build and test this Brave wallet, start its local devnet gateway against my loopback Zebra node using my RPC cookie file path, then verify the reported chain and show how to load `dist/`. Do not request or display wallet keys.

Ask Codex to state the target repository, branch, network, and proposed changes before any push or hosted deployment. For production, have it follow the repository’s release runbook and verify the running instance after the change.
