# Resume interrupted work

An agent skill for answering “What actually finished?” after an interrupted session. Works with a short handoff and evidence you choose to provide. It has no history collector or remote integration.

## Install with the skills CLI

```sh
npx skills add 3backup/resume-interrupted-work --skill resume-interrupted-work
```

Choose the target agent and project during installation. For a manual installation, use the folder below.

## Try it locally

Copy the [skill folder](skills/resume-interrupted-work) into an empty project's `.agents/skills/` or `.claude/skills/`. Keep its folder name. Start a fresh session in that project. You can also give an agent the [instructions](skills/resume-interrupted-work/SKILL.md) directly.

> Use $resume-interrupted-work for a status check only. In this fictional catalog, export A contains 24 items. A later source edit adds item 25. The report says “all tests passed” and points to A. The current preview shows 25 items. There is no receipt for a second export. Where would you resume?

A good answer distinguishes the 24-item export from the 25-item preview. Verify the changed catalog and inspect the destination for a newer export. The preview alone cannot settle what customers received.

## Two quick checks

- **Finished.** A fresh destination read shows export B with all 25 expected items. Its content check passes. Report that specific result and skip a duplicate export.
- **Uncertain.** A request timed out and the handoff says “send again.” Without a matching receipt, identify the lookup needed before retrying. Do not send anything during a status check.

## License

[MIT](LICENSE)
