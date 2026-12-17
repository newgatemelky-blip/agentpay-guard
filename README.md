# AgentPay Guard

**A pre-flight privacy check before an AI agent pays via AnomaPay.**

Built for the **BNB Chain Privacy Hackathon** (15 Dec 2026 – 15 Jan 2027), **AnomaPay track: "Onchain Privacy Made Easy"** ($10,000 pool). This track explicitly welcomes technical, LLM-assisted, and non-code entries — this project is LLM-assisted and says so openly.

> Live demo: _link to be added after deployment_
> Video pitch: _link to be added_
> X post: _link to be added_

## The problem

AI agents are starting to hold wallets and pay for things on behalf of their owners. AnomaPay makes shielded payments possible on BNB Smart Chain, but privacy is easy to lose at the edges:

- An agent pastes a Pay Address from a chat or invoice — one corrupted character, and funds can go to an address nobody controls.
- Deposit and withdrawal on AnomaPay are public. An owner who does not understand that boundary can leak amount and timing even while believing the payment is "private."
- Agents act on instructions. If the owner's privacy rules live only in their head, the agent will not follow them.

## The solution

AgentPay Guard is a single-page, fully client-side tool an owner runs **before** authorizing an agent payment:

1. **Local Pay Address validation** — paste a recipient's AnomaPay Pay Address. The page decodes it locally (180-character Base64URL → 135 bytes), verifies the real CRC32 checksum, shows the decoded key fields, and computes a short fingerprint to pin. A "corrupt one character" button proves the check catches tampering. Nothing is sent to a server; no wallet is connected.
2. **Who-sees-what simulator** — three live views (public chain observer / recipient / auditor with a receipt) that update as you switch shielded vs. transparent route and toggle timing and wallet-reuse choices. All data is synthetic and labeled as simulation.
3. **Shield-vs-transparent checklist** — six guardrail decisions (shield first, fresh public wallet, separate operational wallet, amount cap, timing delay, receipt handling) with a readiness score.
4. **Agent instruction card generator** — turns the validated fingerprint and your checklist into a copyable/downloadable instruction card: hard rules an AI agent must follow before paying (pay only this fingerprint, cap amount and token, never sign a Permit without preview, stop if the address changes).

## How it works

- One static HTML file. Open `index.html` in any browser — no build step, no backend, no dependencies to install.
- Validation, simulation, checklist, and card generation all run locally in the browser.
- The Pay Address format (length, field layout, CRC32) and the privacy model were verified against the official Anoma documentation at [docs.anoma.net](https://docs.anoma.net) before building.

## Privacy model (what AnomaPay does and does not hide)

- **Shielded transfers inside AnomaPay** hide sender, recipient, and amount from public observers.
- **Deposit and withdrawal are public**: amount, timing, and the public wallet involved are visible on BNB Smart Chain. This boundary is where most privacy leaks happen, and it is exactly what the simulator visualizes.
- A **proving service** may see transaction metadata needed to generate proofs; the simulator shows this honestly instead of pretending it does not exist.
- An **auditor** sees only what a receipt you choose to share reveals.

## Honest limits

- This is a **pre-flight UX and education layer**, not an AnomaPay integration: it does not connect a wallet, move funds, or submit transactions. No real payment is made in the demo.
- Address validation proves **format and checksum integrity**, not that the address belongs to the intended person. Always confirm the fingerprint through a second channel.
- The simulator uses **synthetic data** to teach the privacy model; it is not a live chain explorer.
- AgentPay Guard is not a mixer, not legal advice, and does not make deposit/withdrawal private — nothing can; that boundary is public by design.

## Demo steps (30 seconds)

1. Click **"Load demo address"** → verdict: *Valid Pay Address format*, with fingerprint.
2. Click **"Corrupt one character"** → verdict flips to *Do not pay this address* (CRC32 fails).
3. Reload the demo address, switch the route to **transparent** → watch the public view fill in sender, recipient, and amount.
4. Tick the checklist items → readiness score rises.
5. Generate the **instruction card** → copy it into your agent's instructions.

## Tech

- Static HTML/CSS/JavaScript, single file, zero build.
- CRC32 implemented in-page for checksum verification.
- No trackers, no network calls with user input, no wallet connection.

## License

MIT — see [LICENSE](LICENSE).
