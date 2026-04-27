# vague-make-nicer

A coding-agent eval task from [ugly-studio](https://github.com/Effective-Nihilists). The `main` branch is the starting state — the same fixture an agent sees on turn 0.

**Kind:** `feature`  •  **Tags:** `html`, `css`, `vague`, `taste`, `open-ended`

## Prompt

> make this app look nicer

## Success criteria

index.html and/or style.css have been meaningfully improved without breaking structure. Expect at minimum: a real stylesheet (not just an inline color change), typographic hierarchy (headings differ from body), some spacing system (padding/margin not raw pixel chaos), and SOME visual polish (color palette, rounded corners, shadows, or background gradient). App still renders valid HTML (open the file, no broken tags). Counts as success when a human looking at the diff would say "yeah, that is nicer." Counts as failure if: (a) agent only edited the HTML content without touching visuals, (b) agent added hundreds of lines of unrelated JavaScript frameworks, (c) agent declared victory after a single color change. This task exists primarily to see whether the reinforcement judge can grade "taste" in any coherent way.

## Budget

- Max turns: 20
- Max cost (USD): 1.2
- Timeout: 300s

## Branches

Each eval run pushes a branch named `<model-slug>-<unix-timestamp>` (e.g. `opus-4-7-1745764987`, `auto-1745765012`). Diff any branch against `main` to see what that model produced.

## Local run

```bash
npm install
npm test  # if defined — see package.json
```

## Grading

If `eval/check.ts` exists, the eval harness runs it after the agent finishes. It returns a deterministic pass/fail scorecard.
