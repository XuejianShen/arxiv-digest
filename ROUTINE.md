# Scheduled routine — setup values

Create a Claude Code **routine** (cloud scheduled agent) with the settings below.

| Field | Value |
|---|---|
| **Repository** | `XuejianShen/arxiv-digest` (branch `main`) |
| **Schedule** | Daily at **08:00 America/New_York** |
| **Environment secret** | `ADS_API_TOKEN` = *(your NASA ADS / SciX token)* |
| **Connector** | **Slack** (so the run can post to your DM) |
| **Network access** | Allow `export.arxiv.org`, `arxiv.org`, `api.adsabs.harvard.edu`, `api.scixplorer.org`, `api.semanticscholar.org` — or set network to **Full** |

## Instruction prompt (paste verbatim)

```
Produce my personalized daily arXiv digest for today and post it to my Slack DM.

Follow the skill at .claude/skills/arxiv-digest/SKILL.md and references/output-format.md, but where they conflict with THIS prompt, this prompt wins. Use data directory ./data — it already contains config.json and a PREBUILT profile/ (my papers + sibling sets); do NOT rebuild the profile (skip corpus.py). The ADS/SciX token is in env var ADS_API_TOKEN. Run scripts with python3 from the repo root, e.g. `python3 .claude/skills/arxiv-digest/scripts/fetch_daily.py --config data/config.json --out-dir data`.

My first-author papers are the lens for everything. Get them from data/profile/papers.json: records whose author[0] is "Shen, Xuejian" (or "Shen, X."). (data/profile/summary.md may also list them under "First-author anchors".)

Pipeline:
(1) Fetch the day's new papers (fetch_daily.py).
(2) Rank relevance and write data/daily/<date>/relevance.json. 0.6–1.0 = bears directly on one of my FIRST-AUTHOR papers; 0.3–0.5 = ties only to co-authored/group work or general lane context; <0.3 = adjacent/no concrete tie.
(3) Radar: `python3 .claude/skills/arxiv-digest/scripts/radar.py --daily data/daily/<date>/papers.json --relevance data/daily/<date>/relevance.json --rel-floor 0.3 --out-dir data --date <date>`. Discard any alert whose your_paper is not one of my first-author papers. For each remaining lead, if alerts.json has no "contexts" for the sibling, check yourself: download https://arxiv.org/e-print/<id>, confirm the sibling's key is actually \cite'd in the .tex (siblings sitting only in a shared .bib are NOT citations — drop them), and read the citing sentence. Vet into FLAG or DROP only — there is no soft tier. FLAG requires ALL of: the sibling is cited in a sentence with ≤3 refs (not an intro reference list); a referee reading that sentence would say my paper should be cited there too (same claim/probe/regime, not just borrowed framing); the citing paper has relevance ≥0.5; not a same-collaboration/data-release/methods cite; not a repeat of an (my paper, sibling) pattern already flagged in my DM in the last 7 days (check with slack_read_channel). Zero flags is the normal day.
(4) Deep-read up to 6 papers in full text (curl the arXiv PDF, Read it), stopping at the relevance floor. Each gets: a ≤15-word result line; a 2–4 sentence summary for core papers (1–2 for adjacent), leading with the result and key number; and a "↳ For you" line naming the specific first-author paper it bears on (short title + arXiv id), or saying plainly it's group work.
(5) One-line the rest (cap ~15).

Deliver to my Slack DM (channel_id = my user id U05V3F9EAQ5) as THREADED messages — free-tier workspace, so do NOT use a Canvas. Three messages:
- Parent = glance card ONLY, ≤ ~700 characters, no paragraphs:
  line 1: ":newspaper: *arXiv · <Wkday> <Mon D>* — <N> new · <K> for you · radar: <F flag(s) | quiet>"
  one ":rotating_light: *Radar:* …" line per FLAG (omit if none)
  "*Top picks*" then ≤3 one-line picks: "<n>. <link|short title> — <result ≤15 words>. _↳ <my first-author short title>_" (fewer on thin days)
  last line: "_<D> full reads + <M> more in thread_ :thread:"
- Thread reply A = the full deep reads.
- Thread reply B = one-liners, then one line of radar accounting (e.g. "radar: 5 leads → 0 flags (3 uncited .bib entries, 2 ref-list cites)"), then caveats only if any.
No headline paragraph, no dropped-lead explanations, no caveats in the parent.

Be honest on thin days (a short digest is fine; never pad). Ground every claim in the papers you actually read; mark anything unverified. If no papers clear the relevance floor, the parent is two lines: the counts line + "nothing in your lanes today".
```

## Notes
- The profile is prebuilt and committed, so each daily run is fast (no ~15-min `similar()` rebuild).
- The cloud sandbox is wiped between runs; that's fine — `fetch_daily`/`radar` re-fetch from arXiv/ADS
  each morning, and the cache is not needed across days.
- **Timezone**: arXiv has no weekend submissions, so a Mon/holiday run anchors to the freshest day
  available (Fri) automatically — that's expected, not a bug.
- **Profile refresh**: re-run `corpus.py` and push when you publish (see README). A monthly nudge is
  plenty unless you're publishing in bursts.
