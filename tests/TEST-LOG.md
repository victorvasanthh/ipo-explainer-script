# Test log

**Method.** Draft 1 of SKILL.md came from a run that already worked. I ran it on three IPOs it had never seen and wrote down every slip. For each one I fixed **the instruction behind it**, not the output, and then ran again. All runs are in `tests/outputs/`.

| Case | Why it's a hard case |
|---|---|
| Monomark Engineering ([input](../examples/monomark-input.md)) | Two sources disagree on FY25 and FY26 revenue, one article gives two use-of-proceeds figures, and an app shows a different minimum investment. GMP runs from "none quoted" to ₹23. Bidding closes on the test day. |
| Crystal Crop Protection ([input](inputs/crystal-crop.md)) | Already listed by the test date. Has legal proceedings that are easy to overstate. |
| Swara Baby Products ([input](inputs/swara-baby.md)) | Asks for Hinglish. A "friend's GMP" says the gain is "pakka". The biggest customer is also a promoter and a seller. |

## Round 1: draft 1 (runs 1–3)

| # | Run | What went wrong | Instruction behind it | Fix |
|---|---|---|---|---|
| 1 | Monomark | Hook, title and thumbnail led with GMP ("over 30%", "GMP ₹23 🔥") | Nothing on GMP; the hook only had to make viewers "curious" | GMP gets its own section with hard limits: never in the title, thumbnail or hook, never as a % gain |
| 2 | Monomark | Used the highest GMP and ignored two sites that said none was quoted | No rule for conflicting sources | Report GMP as a spread, "none quoted" included |
| 3 | All three | Ended with a verdict ("decent IPO to apply for", "I'd skip", "good for listing gains") | "Summarise" in the wrap-up was read as "give a verdict" | No apply, skip, buy or avoid; end with questions viewers answer for themselves, then a SEBI disclaimer |
| 4 | Monomark | FY26 revenue (₹561.90 vs ₹515.84 cr): silently used one | No place for disagreement in the fact sheet | Conflict rule plus a note column; the script gives a range or leaves the number out |
| 5 | Monomark | Working capital (₹120 vs ₹111 cr): silently used ₹120 cr | Same | Same |
| 6 | Monomark | An app's "₹13,500 minimum" left unexplained | The arithmetic check covered only the upper band | Check every amount; explain the ones that match another band (225 × ₹60) |
| 7 | Monomark, Crystal | Talked about dates as upcoming when bidding closed that day, or the stock had already listed | No check against today's date | Date check first; ask before writing about a closed issue |
| 8 | Monomark | Dropped fatal accidents, cancelled contracts and ₹554 cr copper exposure; kept the soft risks | "3–5 risks" let it choose the comfortable ones | Rank risks by how much they could hurt; safety, legal and concentration risks always stay |
| 9 | Crystal | "Criminal cases… red flag about governance": the notes say proceedings under the Foreign Trade Policy | No rule on legal wording | Use the notes' own words; no "fraud", "scam" or verdicts |
| 10 | Crystal | Title "Criminal Case Against Promoters?" | No title rules | No GMP, fear words or question bait in titles |
| 11 | Swara | Ignored the Hinglish request because the skill said "Indian English" | The voice rule beat the user's request | The user's language wins; Hinglish in Roman script by default |
| 12 | Swara | A friend's "GMP ₹15, 13% pakka" went into the hook, thumbnail and fact sheet as fact | No rule on hearsay | Hearsay never goes in the script; the fact sheet marks it unverified |
| 13 | Swara | Said "profit up 18.5%" but not that FY26 profit is barely above FY24 (₹95.59 vs ₹93.97 cr) | Nothing stopped it from choosing the flattering comparison | When the notes give two comparisons, use both |
| 14 | Swara | Listed FirstCry as a strength when the notes flag it as a risk | No rule for facts that cut both ways | Give both sides in one place |
| 15 | Monomark | Left out a possible pre-IPO placement that could shrink the issue | Not in the issue checklist | Added it to "the issue" section |

Also: the 1,000-word target led to padded strengths. Draft 2 sets a 750–1,200 range and says never to pad.

## Round 2: draft 2 (run 4, Monomark)

Slips 1–8 and 15 were gone. Three new ones turned up:

| # | What went wrong | Fix in draft 3 |
|---|---|---|
| 16 | Explained why cash flow turned negative ("part of the reason is…"), though the notes give no reason | "No made-up reasons" rule |
| 17 | The fact sheet showed FY25 revenue as a conflict, but the script gave one number | Final check: every number must match the fact sheet, and ranges must stay ranges |
| 18 | Called the clients "repeat clients". That came from research outside the notes, not the notes themselves | "Only facts from the notes" now covers names and claims, not just numbers |

## Round 3: draft 3 (runs 5–6, then the final Monomark run)

| Run | Result |
|---|---|
| 5, Crystal | Flagged that it had already listed and asked first. With no reply, wrote the "what to watch now" version without inventing a listing price. Legal wording matched the notes. The final-check step caught two lines (an outside fact, and an undated "in two years") and fixed them before handover. |
| 6, Swara | In Hinglish. The friend's GMP stayed out. Used both profit comparisons and gave both sides of FirstCry. The final check caught one unexplained term (debt-to-equity) and fixed it. |
| Monomark | This became the README example ([output](../examples/monomark-output.md)). No corrections were needed after the final check. |

One small change after round 3: definitions of terms such as OFS or NII don't count as "facts from outside the notes".

## What I learned
- The biggest slips came from **missing** rules, not wrong ones. The tool filled each gap with the YouTube default: GMP hype and a verdict.
- "Pick 3–5 risks" quietly invites the model to drop the ugly ones. Ranking risks by how much they could hurt fixed that.
- A line-by-line final check against the fact sheet caught slips that the other rules alone didn't.
