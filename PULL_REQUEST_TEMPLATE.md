## Summary

<!-- What does this PR change, and why? -->

## Tests

<!-- Which tests did you add or run? Paste the command and the result. -->

## Data provenance

Fill in this section only if the PR adds or changes data produced from scans, images
or PDFs. Otherwise delete it. The rule is in
[SIPTIM/DataManual/PROVENANCE.md](https://github.com/SIPTIM/DataManual/blob/main/PROVENANCE.md).

- [ ] Every data-producing script is committed under `scripts/transcription/<campaign>/` and was run from there.
- [ ] `scripts/transcription/<campaign>/RUNLOG.md` is updated with the exact commands that were run.
- [ ] Per-cell provenance records are written beside the data (scan file and sha256, page, crop box, dpi, method, model id and date, re-reads with reasons).
- [ ] The agent transcript is archived in `provenance/agent-logs/` and indexed in `provenance/agent-logs/INDEX.md` (scanned for credentials first).
- [ ] A rebuild test is added and passes.
