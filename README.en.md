# mediation-flow (调解有解)

> An **agent skill for civil dispute mediation**. Verify authoritative legal sources before you speak, split by the user's role, and grade every piece of information by whether it can be treated as fact.

Built for common civil disputes — rental deposits, pet injuries, private loans, neighbor conflicts. Works with Claude Code, WorkBuddy, Cursor, Cherry Studio, Claude Desktop, and any client supporting Agent Skills + MCP.

> The skill's instructions are written in Chinese, since the target cases and legal sources are Chinese law. This English README covers install and configuration only.

---

## What it fixes

Three things LLMs default to doing wrong in legal work — and users can't tell at the time:

| Default behavior | Consequence |
|---|---|
| Citing article numbers without retrieval | Fabricated provisions. The user takes them into a negotiation and loses all credibility on the first question |
| Guessing who the user is while listening | Wrong register by the third sentence |
| Treating "he said X" as fact | Every later inference is built on sand |

The skill turns these into hard gates.

---

## Flow

```text
S00 source check → S01 role split → S0 intake → S1 classify → S2 facts
                                  → S3 consolidation → S4 burden of proof
                                  → S5 settlement math → S6 confirm → S7 deliverables
```

**Two paths, deliberately different:**

| | Path A · user is a mediator | Path B · user is a party |
|---|---|---|
| AI role | Neutral advisor | Advocate-mediator for this party |
| Output | **Bilateral ranges**, no single number | Three tiers + concession path |
| Making offers for someone | **Forbidden** | Allowed, with consideration |
| Deliverable | Mediation analysis memo | Settlement proposal / pre-litigation pack |

Path A's key output is the **overlap range**: for each disputed item, both sides' authorities and possible outcomes, plus the intersection. It tells a mediator where a deal is possible without telling them whom to press — neutrality in technical form.

---

## Install

The skill needs `<skills_dir>/mediation-flow/SKILL.md` — `SKILL.md` must sit at the root of that folder, not nested one level deeper.

```bash
# Claude Code
git clone --depth 1 https://github.com/<your-name>/mediation-flow.git ~/.claude/skills/mediation-flow

# WorkBuddy
git clone --depth 1 https://github.com/<your-name>/mediation-flow.git "$HOME/.workbuddy/skills/mediation-flow"
```

Claude Desktop: Settings → Capabilities → Skills → upload the repository ZIP as a whole.

No restart required. If the skill list doesn't refresh, fully quit and reopen the client.

---

## Connect two legal databases

The skill ships with **no data and no credentials**. Without them it still runs, but in degraded mode: no article numbers, ranges only, every conclusion tagged "unverified".

**PKULaw** (statutes + judicial cases) — token from https://mcp.pkulaw.com/console:

```json
{
  "mcpServers": {
    "pkulaw-law-item-keyword": {
      "url": "https://apim-gateway.pkulaw.com/mcp-fatiao",
      "headers": { "Authorization": "Bearer YOUR_ACCESS_TOKEN" }
    },
    "pkulaw-case-semantic-search": {
      "url": "https://apim-gateway.pkulaw.com/mcp-case-search-service",
      "headers": { "Authorization": "Bearer YOUR_ACCESS_TOKEN" }
    }
  }
}
```

**Tonghuashun Fazhi** (local case law) — key from https://open.kuaicha365.com/lawskills/:

```json
{
  "mcpServers": {
    "fazhi-law": {
      "url": "https://bizveris.kuaicha365.com/law_agent/mcp",
      "headers": { "open-authorization": "Bearer YOUR_MCP_KEY" }
    }
  }
}
```

> **Two things that will cost you an hour if missed:**
> PKULaw uses the `Authorization` header; Fazhi uses `open-authorization`. Mixing them up looks exactly like an invalid key.
> PKULaw URLs take **no `/mcp` suffix**.

Full setup, per-client differences, and tool-name adaptation → [`references/08-install.md`](references/08-install.md)

---

## Disclaimer

This project is process design and prompt engineering. It is **not legal advice** and does not replace a licensed lawyer. Cached statutes carry verification dates — law changes, re-verify before use.

## License

[MIT](LICENSE)
