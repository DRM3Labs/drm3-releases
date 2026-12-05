# Pistachio CLI

Rust-native P2P inference client for the Morpheus network. Wallet-as-identity, NFT-gated stake capacity, on-chain session attestation. One binary, all platforms.

**Latest:** `pistachio-v0.32.0`

## Install

### macOS

```bash
brew tap drm3labs/drm3 && brew install --cask pistachio-desktop
```

Installs the desktop app + CLI. For the headless CLI only (no desktop app): `brew install drm3labs/drm3/pistachio`. The cask and formula can coexist.

### Linux / WSL2

```bash
curl -fsSL https://raw.githubusercontent.com/drm3labs/drm3-releases/main/products/pistachio/install.sh | sh
```

### Windows

Install [WSL2](https://learn.microsoft.com/windows/wsl/install), then run the Linux command inside Ubuntu.

## Get started

```bash
pistachio config set private-key
pistachio serve
```

Open `http://localhost:19377`. Full walkthrough: [GUIDE.md](./GUIDE.md).

## Host a gateway

Deploy Pistachio as a hosted inference gateway using Docker. No source code needed.

```bash
docker pull drm3/pistachio:latest
```

Deploy on Fly.io, Google Cloud Run, AWS, DigitalOcean, Railway - any platform that runs containers. ~$5-8/month.

Full instructions: [GATEWAY.md](./GATEWAY.md) · Docker Hub: [drm3/pistachio](https://hub.docker.com/r/drm3/pistachio)

## Update / uninstall

```bash
brew upgrade --cask pistachio-desktop  # update
brew uninstall --cask pistachio-desktop  # remove (wallet config preserved)
```

## Verification

Every release binary ships with a SHA256 checksum file beside it. The install script and the Homebrew formula both check the binary against its published SHA256 before installing it, and stop on a missing or mismatched checksum. A signed receipt file is published beside each asset as well; no shipped tool reads it today. See [SIGNING.md](../../SIGNING.md) for exactly what is checked.

## Capacity & passes

Pistachio needs a DRM3 Pass in its wallet to stake. The free **Starter** pass gives 20 MOR of stake capacity. DRM3 no longer offers passes (since 2026-12-05). A wallet that holds one keeps it. Pistachio claims the free Starter pass itself with `pistachio claim-pass` (or its setup screen); you pay only Base gas.

Contract: [`0x3a29929e97DF8a2EB515e6a35da5f019c91ECA43`](https://basescan.org/address/0x3a29929e97DF8a2EB515e6a35da5f019c91ECA43) on Base.

## License

Proprietary. DRM3 Labs Corp.
