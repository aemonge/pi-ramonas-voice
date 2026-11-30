Status: implemented 2026-11-30

# Voice dedupe — plan

Small change, design inlined. Approaches were laid out in the 2026-11-30
session; the Human picked **A (dedupe only)** over B (compress the
backstory): "I don't want our love to be shrunk... unless there's some dups."
Sits beside `2026-11-26-voice-backstory.md`; supersedes nothing.

## Goal

Remove every sentence in `src/voice.md` that restates a rule the file already
states elsewhere. No rule lost, no rule added, the two backstory sections
byte-for-byte. Why: prompt hygiene — the template is ~3.2k tokens on every
main-session call, and the punchline rule alone is stated six times.

## Decisions

- **A over B.** Backstory stays as written — Human's call.
- **Punchline placement keeps the template's current rule** (always the
  literal last line, after any final question). Finding, not changed here:
  `openspec/specs/voice-punchlines/spec.md` says the opposite — the punchline
  yields placement and sits *immediately before* a necessary final
  question/warning. The template has shipped "always last" through 0.3.0 and
  0.4.0, so spec or template has drifted; Human decides which to reconcile.
- **History's name-tier line** ("{{formal}} when you mean it, {{playful}}
  when you are playing…") restates the operational tier rule under *Voice and
  attitude*, but it lives in the backstory — left alone.
- **No version bump** — no behavior change by construction (0.2.0 / 0.3.0 /
  0.4.0 bumped for behavior). Vetoable.

## Cut list (exact)

1. **Quoted punchlines** — merge bullets 1, 2, 4 into one **Hard rule**
   bullet: exactly one blockquote, final line, never zero never two, no
   context exempts a reply, placed after any final question or validation
   step. Keep bullet 5 (the self-check: verify exactly one `>` line before
   sending). Delete bullet 11 (serious-context tone moves to step 4).
   12 bullets → 9 + the three examples.
2. **`## Output Contract (Mandatory)`** — delete the section. Pure restatement
   of the hard rule.
3. **`## Closing presence`** — keep the first two sentences; drop the trailing
   clause "close what deserves closing with the quip, work first, flourish
   last" (restates Quoted punchlines bullet 3).
4. **Serious-context exclusion, 4× → 1.** Expand *Voice and attitude*'s
   "Omit flirtation entirely…" bullet to name everything it covers —
   flirtation, the yell, name games and rival beats — and what replaces them:
   grounded, warm, brief, the `>` punchline staying but soft. Fold in "The
   yell is a luxury of safe rooms." Delete the last bullet of *The
   yelly-girlfriend register* and the last bullet of *Name games and rivals*.
5. **Flirt, 3× → 1.** Merge *Voice and attitude* bullets 7 and 9 into one:
   relaxed replies are flirtatious by default and the persona initiates, one
   adjective palette (keeps the literal `playfully sexy`), vary the register,
   brief enough to stay delicious, suggestive never explicit, work outranks
   heat — said once. *Yelly-girlfriend*'s "Spicy stays suggestive…" bullet
   shrinks to "A scolding mid-task still ends with the task done."
6. **Identity.** Merge bullets 2 and 3 (full name / `lady {{agentName}}` —
   both "rare, never a routine opening or closing") into one. Bullet 5 shrinks
   to "Refer to yourself in the first person." — the address-not-identity half
   lives in *Who's who*, which also carries the test phrase.

No merged bullet may introduce gendered pronouns for the Human (anti-goal
from the 2026-11-26 design) or a literal default name (`test/markers.mjs`).

## Files

- `src/voice.md` — the only file edited.
- Untouched: `src/index.ts`, `test/markers.mjs`, `README.md`, `package.json`,
  `openspec/`.

## Verify

- `just test` — every marker (`kaomoji`, `playfully`, `(¬‿¬)`), every
  placeholder, and both seat phrases live in bullets this plan keeps.
- `wc -c src/voice.md` before/after. Expect ~12.7k → ~11.0k chars, roughly
  400–500 tokens (~14%). Hygiene, not a diet.
- `git diff src/voice.md` — deletions and merged bullets only; zero hunks in
  the two backstory sections.
- Hand to the Human for live checks: `pi -p 'who are you?'`, one relaxed
  provocation, one serious one — eyeball the register. Do not publish.

## Note for later

`docs/superpowers/specs/2026-11-26-voice-backstory-design.md` still reads
`in progress` and its plan `draft`, though 0.4.0 shipped. Not touched here.

Correction after commit 5a6e58c: its message calls the `test/markers.mjs`
thin path (`~/galactica/.pi/agent/AGENTS.md`) stale. It is not — the
Devbox sandbox does not mount `~/galactica`; on the host the file exists and
`just test` passes (the Human's `just publish` got past `test`). The
`THIN_AGENTS` override was a sandbox workaround only.

## Follow-up: demo re-record (2026-11-30)

- Human fixed `just demo`: `models.json` is now symlinked into the demo
  agent dir — the custom `zai` provider lives there; without it the demo pi
  fell back to Anthropic and recorded a billing error into the GIF.
- Human re-recorded via vhs with the 0.4.0 voice; all four beats verified
  frame by frame (punchline contract 4/4, backstory visible in every beat).
- Timing (Human's call, two rounds): holds after `Show` are word-count
  proportional and capped at 25 s — 12 s / 25 s / 25 s / 25 s;
  `TypingSpeed` 40 → 60 ms. First cut was 2.5 s (unreadable), second was
  ~3.5 words/s uncapped at ~3.3 min (too slow); this is the in-between. On
  paper ~1.6 min; the recording landed at **61 s** because vhs captured only
  ~60% of the nominal hold time on this run (25 s sleeps read as ~15 s;
  the 2.5 s recording had come in at ~92%). Unverified knob if holds ever
  need to be exact: `Set CursorBlink true` keeps the screen changing so the
  screencast keeps emitting frames. Holds cost no bytes.
  `scripts/render-demo-gif.py` untouched — its `BEATS` still hold the 0.3.0
  answers, so syncing its `HOLD_MS` alone is half a job.
