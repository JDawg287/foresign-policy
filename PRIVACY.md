# Foresign — Privacy Policy

_Last updated: 2026-06-15_

Foresign is a browser extension that analyzes the smart contract behind a signing
request and shows a plain-English risk summary **before** your wallet acts.

## Who is responsible

Foresign is published by its developer ("we"), who acts as the data controller for
the limited processing described here. Contact: **sjcool40@gmail.com**. Foresign has
**no hosted backend** — there is no server that receives or stores your data; all
processing happens in your browser, and request data goes directly to the
third-party services named below.

## What Foresign accesses

- **The signing request you are about to make.** When a website asks your wallet
  to send a transaction or sign a token-approval (permit), Foresign reads the
  **target contract address, the chain, and the transaction calldata** in order
  to analyze it.
- **Your settings**, stored locally in the browser (`chrome.storage`): your
  Etherscan API key, and (optionally) a JSON-RPC endpoint URL per chain.

Foresign **cannot** and **does not** access your private keys, seed phrase, or
wallet balances, and does not read your browsing history.

## What Foresign sends, and to whom

To analyze a contract, Foresign sends the **contract address and chain id** of the
pending request to:

- **Etherscan** (`api.etherscan.io`) and **Sourcify** (`sourcify.dev`) — to fetch
  the contract's verified source code / ABI and deployment time. The transaction
  **calldata is analyzed locally and is not sent** to these services.
- **Your chosen RPC provider** — **only if you configure an RPC URL** — Foresign
  sends the contract address to read its on-chain bytecode and `owner()`.

Foresign has **no AI/LLM component**: nothing is sent to any model, and the
extension has no hosted backend.

Foresign also **downloads** a public malicious-address list (ScamSniffer, via
`raw.githubusercontent.com`) and checks it **locally** — the address you are
analyzing is **not** sent anywhere as part of this check.

Your **API keys** are sent only to their respective services to authenticate
those requests. They are never sent anywhere else.

## What Foresign does NOT do

- No personal data collection. No analytics or tracking. No advertising.
- Your data is **not sold** and **not used for any purpose other than**
  providing the contract-analysis feature you requested.

## Data retention

Foresign stores only your settings, locally, until you change or remove them.
Removing the extension deletes its local storage. Third-party APIs (Etherscan,
Sourcify, and your chosen RPC provider) handle requests under their own privacy
policies.

## International data transfers

Because request data is sent directly from your browser to third-party services
(Etherscan, Sourcify, and any RPC endpoint you configure), it may be processed on
servers located outside your country, including outside the EU/EEA. Those
providers are independent controllers of the data they receive and handle it
under their own terms and privacy policies.

## Your rights

We hold no personal data on a server (there is no backend). Your settings live
only on your device and you can view, change, or erase them at any time in the
extension's settings or by uninstalling it. To the extent any applicable law
(e.g. GDPR or CCPA) grants you rights of access, correction, deletion, or
objection, you can exercise them by managing your local settings, or contact us
at the address below. We do **not** sell your data or use it for profiling or
advertising.

## Contact

For questions about this policy, or to exercise a data right, contact the
developer at **sjcool40@gmail.com** (or via the Chrome Web Store listing).
