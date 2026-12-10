# Bundle to V1

Bundle to V1 is a static browser tool that turns a list of steps, one per line, into a SHA-256 hashed JSON envelope with an `instructions` array, and checks whether that envelope fits the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/bundle-to-v1/. Everything runs in your browser: no server, no account, no analytics, no key custody.

The lines are free-text labels. Nothing is parsed into a Solana instruction, no accounts or signatures are counted, and no real bundle of transactions is read. The fit message depends only on the size of the JSON text, so it cannot say whether an actual multi-transaction bundle would collapse into one atomic transaction.

## What it does

1. You edit a text box. One instruction description per line, as free text. The default is:

   ```
   create artifact
   attach provenance
   create token mint
   mint fixed supply
   revoke mint authority
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`batch`), a `createdAt` timestamp, `contentHash` (`sha256:` plus the SHA-256 of your trimmed input text, via Web Crypto), plus `divisible: false` and `instructions`, an array with one entry per non-empty line of your input. Lines are free text: nothing is parsed, validated or turned into a Solana instruction.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `bundle-to-v1-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not read or merge real transactions, count accounts or signers, build instructions, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/bundle-to-v1
cd bundle-to-v1
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Bundle to V1?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that turns a list of lines into an `instructions` array inside a hashed JSON envelope and shows how the envelope sizes against Solana transaction v1.

### Does it tell me whether my bundle fits in one transaction?

Not for a real bundle. It measures the JSON that wraps your step labels, plus a fixed 320-byte allowance, so a handful of text lines always looks small. Real fit depends on serialized instruction data, account keys, signatures and the 64-account cap, none of which the tool reads.

### What does `divisible: false` mean in the output?

It is a constant written into every envelope. Nothing in the code reads or changes it, and no atomicity or ordering is enforced or checked.

### Is the output deterministic?

Only partly. The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. Each non-empty line becomes one entry of `instructions`; nothing is parsed.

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

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/bundle-to-v1&type=Date)](https://www.star-history.com/#nirholas/bundle-to-v1&Date)

<!-- three.ws:growth -->
## Support the project

If bundle-to-v1 saves you time, **[star it on GitHub](https://github.com/nirholas/bundle-to-v1)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=bundle-to-v1%3A%20Wrap%20a%20list%20of%20bundle%20steps%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20size%20check&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fbundle-to-v1) · [Share on Bluesky](https://bsky.app/intent/compose?text=bundle-to-v1%3A%20Wrap%20a%20list%20of%20bundle%20steps%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20size%20check%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fbundle-to-v1) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fbundle-to-v1) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fbundle-to-v1&t=bundle-to-v1%3A%20Wrap%20a%20list%20of%20bundle%20steps%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20size%20check) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fbundle-to-v1&title=bundle-to-v1%3A%20Wrap%20a%20list%20of%20bundle%20steps%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20size%20check)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/bundle-to-v1` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/bundle-to-v1/issues) or [start a discussion](https://github.com/nirholas/bundle-to-v1/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/bundle-to-v1)](https://github.com/nirholas/bundle-to-v1/graphs/contributors)

<!-- /three.ws:growth -->
