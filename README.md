# MetaMask Token-Gated Three.js Game Shell

A lightweight, public `index.html` gate shell that uses MetaMask cryptographic signatures (Sign-In with Ethereum) and a Cloudflare Worker backend to verify on-chain NFT/token ownership before delivering and launching a protected single-file Three.js game.

## Architecture Overview

1. **Public Gate Shell (`index.html`)**: Hosted publicly on GitHub Pages. Contains zero game logic or 3D assets.
2. **Authentication & Verification (`worker.js`)**: A Cloudflare Worker that issues single-use nonces, verifies wallet signatures off-chain, checks `balanceOf` on your ERC-721 or ERC-20 smart contract, and logs session telemetry (wallet address, IP, timestamp).
3. **Private Payload (`game.html`)**: Stored privately inside a Cloudflare R2 bucket. Served only after on-chain verification succeeds, then injected into the browser via `document.write()`.

## Repository Structure

```text
.
├── index.html   # Public MetaMask authentication shell (commit to GitHub)
└── README.md    # Project setup and deployment guide
```

> **Security Note:** Never commit `game.html` or backend secrets (`JWT_SECRET`, private RPC keys) to this repository. Keep `game.html` strictly inside your private Cloudflare R2 bucket.

## Prerequisites

- **MetaMask Extension** installed in Chrome, Firefox, or Brave (with at least `1` unit of your license NFT/token for testing).
- **GitHub Account** with GitHub Pages enabled for this repository.
- **Cloudflare Account** with Workers, KV, and R2 enabled.
- **Smart Contract Address** (ERC-721 or ERC-20) deployed on an EVM-compatible network (e.g., Ethereum, Base, Polygon, Arbitrum).

## Setup & Deployment

### 1. Configure the Cloudflare Backend
1. Create a private **R2 Bucket** (e.g., `game-assets`) and upload your self-contained Three.js file renamed as `game.html`.
2. Create a **KV Namespace** (e.g., `AUTH_KV`) for storing single-use nonces and player launch logs.
3. Deploy the Cloudflare Worker (`worker.js`) with the following bindings and secrets:
   - **R2 Binding**: `GAME_ASSETS` -> your R2 bucket
   - **KV Binding**: `AUTH_KV` -> your KV namespace
   - **Environment Variables**: `RPC_URL`, `CONTRACT_ADDRESS`
4. Set `CORS_HEADERS["Access-Control-Allow-Origin"]` in `worker.js` to match your exact GitHub Pages origin.

### 2. Configure the Gate Shell (`index.html`)
1. Open `index.html` and update `WORKER_URL` to point to your deployed Cloudflare Worker subdomain.
2. Verify that the Ethers.js v6 `<script>` tag points to a valid CDN bundle so `ethers.BrowserProvider` loads in the browser.

### 3. Deploy to GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings > Pages**, select your deployment branch (e.g., `main` / `/root`), and save.
3. Open your live GitHub Pages URL over HTTPS (`file://` URLs are blocked by browser wallet extensions).

## Preparing Your Protected `game.html`

- **Use Absolute URLs**: Because `document.write()` keeps the browser address bar on your GitHub Pages domain, ensure all external libraries (such as Three.js modules or fonts) inside `game.html` use full `https://` URLs rather than relative `./` paths.
- **Player Telemetry**: Before serving `game.html`, the Worker injects `window.VERIFIED_PLAYER` into `<head>`, allowing your Three.js game loop to reference the authenticated wallet address for high scores, watermarking, or heartbeat pings.

## Local Testing

MetaMask does not inject `window.ethereum` into local `file://` paths. Serve the gate shell over a local HTTP server when testing:

```bash
npx serve .
```

Open the local `http://localhost` URL in a browser with MetaMask unlocked and connected to the matching blockchain network.
