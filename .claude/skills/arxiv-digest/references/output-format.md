# Digest layout & Slack delivery

## The digest structure

Three Slack messages: a **glance card** (parent) and two threaded replies. The card is the only part
read every morning, so it carries decisions, not prose.

### 1 · Parent: the glance card (≤ ~700 characters, no paragraphs)

```
:newspaper: *arXiv · <Wkday> <Mon D>* — <N> new · <K> for you · radar: <F flag(s) | quiet>
:rotating_light: *Radar:* <First Author> (<link|id>) cites <Sibling author+yr> for <the claim, ≤10 words>, not your *<short title>*.   ← one line per FLAG; omit the line on quiet days
*Top picks*
1. <<link>|<Short title, ≤8 words>> — <result, ≤15 words>. _↳ <your first-author short title>_
2. …
3. …
_<D> full reads + <M> more in thread_ :thread:
```

Rules for the card:
- At most `top_picks_in_parent` (default 3) picks, **fewer on thin days** (never pad).
- Each pick is one line: shortened title, the result (not the setup), and which of the user's
  papers it bears on (first-author short title; `↳ group work` if only co-author).
- No headline paragraph, no "themes of the day", no dropped-radar accounting, no caveats.
  Those all go in the thread.
- Nothing cleared the floor → the card is two lines: counts + "nothing in your lanes today".

### 2 · Thread reply A: deep reads

```
*1. <Title>* — <First Author> et al. <<link>|<arxiv id>>
<2–4 sentences: result + key number + evidence + main caveat.  Adjacent papers: 1–2 sentences.>
_↳ For you:_ <one sentence naming the specific first-author paper (short title, arXiv id) and the concrete tie — supports / challenges / testable with>.

*2. …*
```

Mark abstract-only reads inline (`_(abstract + intro only)_`).

### 3 · Thread reply B: everything else

```
*Also relevant* (abstract-level)
• <Author> (<<link>|<id>>): <one sentence>.            ← group by sub-theme only if > 6
_radar: <L> leads → <F> flags (<why the rest dropped, ≤1 line>)_
_notes: <caveats only if any: skipped refs, abstract-only reads, no token, thin day>_
```

Use the user's own short titles for their papers so they recognize them instantly
(e.g. *Lumina AGN demographics*, *THESAN-ZOOM SFE*, *Cosmic Rush Hour*, *EDE + early galaxies*,
*UV variability at z≥9*, *THESAN-HR alt-DM*, *THESAN sizes*, *dissipative DM on FIRE*,
*minihalo disruption*). Links are `https://arxiv.org/abs/<id>`.

## Slack mechanics

The Slack tools are deferred — load them first:
`ToolSearch "select:slack_send_message,slack_search_users,slack_create_canvas"`.

**Resolve the self-DM target** (config `slack_target: "self-dm"`): find the user's Slack id via
`slack_search_users` (try their email `xuejian@mit.edu`, else name), then send to that id — Slack
opens the direct message with themselves. If `slack_target` is a channel name (e.g. `#arxiv`),
send there instead. Cache the resolved user id back into config (`slack_user_id`) so later runs skip
the lookup.

**Canvas availability.** Canvas needs a PAID Slack workspace. If config `slack_use_canvas` is `false`
(or unset on a free workspace — `slack_create_canvas` returns `not_supported_free_team`), skip the
Canvas attempt and deliver as threaded messages directly.

**Length.** Slack messages cap around 4000–5000 characters; a full digest with 10 deep reads will
exceed that. Two good options:
- **Canvas (paid workspaces only):** `slack_create_canvas` titled `arXiv digest · <date>` with
  thread replies A+B in markdown, and the glance card as the DM linking to it.
- **Threaded messages (default):** glance card as the parent, then reply A, then reply B in its
  thread (`thread_ts` = the parent's ts). If reply A exceeds ~4000 chars, split it in two.

Pick based on what's available; if canvas creation fails, fall back to threaded messages. Use Slack
*mrkdwn* (`*bold*`, `_italic_`, `<url|text>`) — not full Markdown — in messages.

**Idempotency for the scheduled run.** Before posting, you may check the target for an existing
"arXiv · <Wkday> <Mon D>" card to avoid double-posting if the cron fires twice. If found, update/skip
rather than duplicate.
```
