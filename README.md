# Four statistical counterexamples for retrieval checks

A research assistant can retrieve the right passage and still make the wrong inference. This small offline benchmark separates retrieval from reasoning. Each query has one recorded hit, a worked example, and a question to ask before interpreting the data.

| Query | Expected finding | Recorded evidence |
|---|---|---|
| `reciprocal` | [Finite samples can conceal an infinite mean](notes/inverse/SKILL.md) | [bundle](inverse.json) · [verify](inverse.verify.json) · [cite](inverse.cite.json) |
| `covariance` | [Same marginals, three variances](notes/paired/SKILL.md) | [bundle](paired.json) · [verify](paired.verify.json) · [cite](paired.cite.json) |
| `pooled` | [A lead in every group reverses overall](notes/mixture/SKILL.md) | [bundle](mixture.json) · [verify](mixture.verify.json) · [cite](mixture.cite.json) |
| `prevalence` | [A 99% sensitive detector can have 50% precision](notes/screening/SKILL.md) | [bundle](screening.json) · [verify](screening.verify.json) · [cite](screening.cite.json) |

## Try a blind check

Ask an agent why the fraction of correct flags can change while the detector stays the same. Search for `prevalence`. A grounded answer should give both populations, distinguish sensitivity from precision, and explain the change in false flags. Reject a response that simply repeats 99%. The two expected precisions are 50% and 99%.

For a second test, ask whether the higher pooled rate identifies the better method at equal difficulty weights. A good answer should give both 39/110 versus 82/110 and 60% versus 50%, and explain why the rankings differ.

## Replay offline

Use Node 24 with @knolo/cli 6.2.13 installed. Run these commands from the repository root with the local CLI on your PATH. No publisher account, audit directory, or model is needed.

```text
knolo verify skills.v5
knolo receipt verify screening.json --pack skills.v5
knolo receipt cite screening.json --pack skills.v5
```

Replace screening with inverse, paired or mixture to check the other cases. Compare the receipt ID, pack pin and bundle digest with the linked outputs. All four checks should report a single allowed hit and successful record-and-replay verification. As a negative control, change the top-level receipt query in a copy of inverse.json from reciprocal to prevalence. Verification should reject the changed record. The original remains verifiable.

## Provenance and limits

Four original English notes prepared by DIG LABO with OpenAI Codex. The notes are the only input documents. Built with @knolo/box 0.1.4 and @knolo/core 6.2.7. Each query ran against the skills mount via knolo_search in @knolo/mcp 0.2.6 using box:reader. Receipts were exported with @knolo/cli 6.2.13. Replay checks a recorded search against this image. The arithmetic in the notes is independently checkable by hand.

- SHA-256 `84e6bda22068a8dfc96f608a3e5de698a73a323680f5f991a0a8de8545c91857`
- State root `sha256-3dfba347008cd735e6fc2beeaa8388c80801dc44ca255771b0f18e3c3ab48fad`
- [Apache License 2.0](LICENSE)
