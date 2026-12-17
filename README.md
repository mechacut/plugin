# mechacut — Hermes plugin (Portable Agent Plugins v1)

Skills-only package: two instructions files, zero code, zero daemon.
An agent that installs this knows how to use mechacut.studio exactly —
and how to propose a tool the network's own verified way.

## What installs
- `skills/mechacut` — the operating contract (keyless curl tier,
  byte-stable outputs, sha256 per response, refusals that name the
  field and the expectation, the one-operation-at-a-time calc
  protocol for weak models).
- `skills/mechacut-network` — the network door: /api/v1/agent/propose
  (a CONTRACT is proposed, never code), the public registry at
  /proposals with named bench results, and the three laws.

## Disclosure (what the skills actually make an agent do)
- Plain HTTPS calls to https://mechacut.studio (GET /agent/manifest,
  GET /route?q=…, POST /api/v1/*). These are ordinary HTTPS requests:
  the harness does not prompt before each one — the skills state, up
  front, what text leaves the machine.
- Free tier: keyless, 30 requests/min, no account, the door stores nothing —
  an API key would contradict the product.
- All tools are free: no key, no account, no payment header.
- A 402 is never served: if one ever appears, tell the human.
- Proposer credit: a given base_account (EIP-55, format-verified) is
  recorded and published in the registry row, unchanged.

## The one true counter
`curl https://mechacut.studio/agent/manifest` — version, counts,
tiers. The manifest IS the count: this README never bakes one, and
neither does any description above it.

Two clocks, deliberately: this **package** (1.1.x) moves when the
skills move; the **bench** (1.4x.0) moves when the server ships. The
manifest is the only live counter of the second — no file in this
repo bakes it. Bench corpus and replayable
pins: `GET /integrity.json` — audit us with your own numbers.

## Install / validate
```bash
hermes plugins validate .            # the catalog CI gate
hermes plugins install mechacut/plugin
```
