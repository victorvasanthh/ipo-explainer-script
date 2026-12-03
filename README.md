# IPO Explainer Script

An AI skill that turns **messy notes on an Indian IPO** into a **YouTube explainer script**. It checks every number, flags it when sources disagree, and doesn't give buy, sell or skip advice.

Works with Claude Code, Codex and ChatGPT (any tool that reads the open `SKILL.md` format).

## Why it exists

IPO notes come from five websites at once, and those sites disagree. Ask an AI to "write a script" from them and you usually get a confident number picked at random, a hook built on grey-market hype, and a verdict at the end ("looks like a good one to apply for"). This skill makes the tool:

- **Build a fact sheet first.** Every number is traced to a source, and the maths is checked (lot × price band, issue size).
- **Flag conflicts** instead of choosing one silently. The script says "between ₹516 and ₹562 crore, depending on the source", and the item goes on a *check before recording* list.
- **Check the dates** against today, so it doesn't call an IPO "upcoming" after it has listed.
- **Keep every material risk.** Safety incidents, legal proceedings and customer concentration are never dropped, and legal matters keep the wording from the notes.
- **Keep GMP and hearsay in their place.** GMP never goes in the title or hook, and "a friend said" never goes in the script.
- **Leave the decision to the viewer.** The script ends with questions viewers answer for themselves, plus a SEBI disclaimer.
- **Write in the viewer's language.** English or Hinglish, in a voice that sounds like someone talking.

## Example: one real input, one real output

**Input** ([full file](examples/monomark-input.md)): my raw notes on the Monomark Engineering IPO (Dec 2026), copied from six websites:

```text
price band 60-65, lot 225 shares, min invest 14,625 (dsij)
univest app shows min investment 13,500 ??
money use: working capital 120 cr (mstock one section) / 111 cr (same article other place??)
FY26 rev 561.90 pat 25.90
ipoplatform says FY26 rev 515.84 pat 24.72 and FY25 rev 457.03 -- different!!
GMP all over the place: ipowatch 21 (was 23 on 24 nov, 0 on 22 nov), ipogyani 20, ipocentral says no GMP quoted
```

**Output** ([full script, fact sheet and check list](examples/monomark-output.md)), excerpts:

> **[1:05] The issue** … At ₹65 that's ₹14,625 for one lot. You might see ₹13,500 in some apps; that's the same lot at the lower price of ₹60.

> **[3:00] The numbers** … For FY26, sources disagree. One shows revenue of about ₹562 crore and profit of about ₹26 crore. Another shows about ₹516 crore and about ₹25 crore. Either way, growth continued, but check the RHP for the exact figure.

> **[6:20] Grey market premium** You'll see GMP figures online, but they're unofficial and change every day. For Monomark, they run from no quote at all on some sites to about ₹20–23 on others.

> **Check before recording**
> - FY25 and FY26 revenue and FY26 profit: two sources disagree. Confirm in the RHP.
> - Working capital use: ₹111 crore or ₹120 crore? Confirm in the RHP.

The hook leads with the business ("Nine out of every ten rupees this company earns comes from just ten customers"), not with GMP.

## Install

The skill is one folder: [`skills/ipo-explainer-script/`](skills/ipo-explainer-script/SKILL.md).

```bash
git clone https://github.com/victorvasanthh/ipo-explainer-script.git
```

**Claude Code**
```bash
mkdir -p ~/.claude/skills && cp -r ipo-explainer-script/skills/ipo-explainer-script ~/.claude/skills/
```
Restart Claude Code if this is your first skill. Then run it with `/ipo-explainer-script` or just ask for an IPO script.

**Codex**
```bash
mkdir -p ~/.agents/skills && cp -r ipo-explainer-script/skills/ipo-explainer-script ~/.agents/skills/
```
Restart Codex, then run it with `$ipo-explainer-script`.

**ChatGPT (desktop app)**: open **Skills**, add a new skill, and paste in the contents of `SKILL.md`. Run it with `@ipo-explainer-script`.

## Use

Paste your notes, as messy as they are, and ask for a script:

```text
/ipo-explainer-script
<paste notes from the RHP, news sites, broker pages, etc.>
```

Want Hinglish? Just say so ("Hinglish script, my audience is Hindi-speaking").

You get: a date check, 3 titles and a thumbnail line, a timestamped script with `[ON SCREEN]` cues, a fact sheet with sources, and a **check before recording** list.

## How it was tested

I ran each draft on three IPOs it hadn't seen, chosen because each is hard in a different way: conflicting sources, an issue that had already listed, a Hinglish request with a "friend's GMP". After each run I fixed the instruction behind each slip. Draft 1 had 15 slips across three runs, including GMP in the hook, verdicts at the end, conflicts settled silently, the ugliest risks dropped and a Hinglish request ignored. Draft 2 caused three new, subtler slips. Draft 3 is published.

Full details: [`tests/TEST-LOG.md`](tests/TEST-LOG.md). The raw outputs are in [`tests/outputs/`](tests/outputs/).

## Repo layout

```text
skills/ipo-explainer-script/SKILL.md   ← the skill
examples/monomark-input.md             ← real messy input
examples/monomark-output.md            ← what the skill made from it
tests/inputs/                          ← two more test cases
tests/outputs/                         ← every test run, draft 1 to draft 3
tests/TEST-LOG.md                      ← slips found and how each was fixed
```

## Limits

- The skill is only as good as your notes. It won't look anything up, by design, so nothing gets made up.
- Built for Indian mainboard IPOs (lakh, crore, SEBI, BSE/NSE). SME IPOs work, but some sections may be thin.
- It's a writing aid, not research or advice. Always check the final numbers in the RHP.

## Contributing

Found a case where it slips? Open an issue with your input notes and the line that went wrong. Or send a pull request that changes `SKILL.md` and adds your case to `tests/`.

## Licence

MIT. See [LICENSE](LICENSE).
