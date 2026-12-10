# Winternitz Lab

Winternitz Lab (the `winternitz-lab` repository) is a static browser tool that turns `key=value` lines (proof size, public input size, signature count, account count and similar notes) into a SHA-256 hashed JSON envelope with a `schemeStudy` object, and sizes the envelope against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/winternitz-lab/. Everything runs in your browser: no server, no account, no analytics, no key custody.

It does no Winternitz cryptography and does not model a Winternitz signature. There is no hash chain, parameter choice (such as the Winternitz parameter w), key generation, signing or verification, and the numbers you type (such as `signatures=4`) are copied as strings and never added up or multiplied: the byte meter measures the JSON text itself, not a modelled one-time-signature payload. The word Winternitz appears in the code only in the product name and tagline. The envelope carries the fixed warning `Sizing model; no proof verification is performed.`

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   proofBytes=2048
   publicInputsBytes=320
   signatures=4
   accounts=12
   instructionBytes=180
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`crypto`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `schemeStudy` object (every value is a string: nothing is validated or summed), and `warning: "Sizing model; no proof verification is performed."`, a fixed string.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `winternitz-lab-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not generate Winternitz or any other keys, sign or verify, model signature sizes from a Winternitz parameter, add up the sizes you enter, or build, simulate or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/winternitz-lab
cd winternitz-lab
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Winternitz Lab?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that copies `key=value` notes about a payload into a hashed JSON envelope and shows how the envelope's own size compares with Solana transaction v1.

### Does it size Winternitz one-time signatures?

No. The code contains no Winternitz scheme: no parameter w, no chain length, no per-signature byte formula. A line such as `signatures=4` is just a string in the output. The tool therefore cannot say how many bytes a real Winternitz or WOTS+ signature takes or whether it would fit in a transaction.

### Does the meter count the proofBytes and other sizes I enter?

No. The meter measures the byte length of the generated JSON plus a fixed 320-byte allowance. Changing `proofBytes` from 2048 to 200000 changes the JSON by a few characters, not by that many bytes.

### Is any of this post-quantum cryptography?

No. The only cryptographic operation in the code is a SHA-256 digest of your input text through Web Crypto, used as the `contentHash`. The tool generates no keys and signs nothing. If you are looking for Winternitz one-time signatures themselves, they are specified in XMSS (RFC 8391) and LMS (RFC 8554), which this repository does not implement.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `None` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/winternitz-lab&type=Date)](https://www.star-history.com/#nirholas/winternitz-lab&Date)

<!-- three.ws:growth -->
## Support the project

If winternitz-lab saves you time, **[star it on GitHub](https://github.com/nirholas/winternitz-lab)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=winternitz-lab%3A%20Record%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwinternitz-lab) · [Share on Bluesky](https://bsky.app/intent/compose?text=winternitz-lab%3A%20Record%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fwinternitz-lab) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwinternitz-lab) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwinternitz-lab&t=winternitz-lab%3A%20Record%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fwinternitz-lab&title=winternitz-lab%3A%20Record%20payload%20notes%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/winternitz-lab` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/winternitz-lab/issues) or [start a discussion](https://github.com/nirholas/winternitz-lab/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/winternitz-lab)](https://github.com/nirholas/winternitz-lab/graphs/contributors)

<!-- /three.ws:growth -->
