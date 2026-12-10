# README links review: December 10, 2026

This is the maintainer's `readme-links` review. The previous review was August 27, 2026; the area was past due on November 27 and was moved to December 17 [without a review](2026-12-10-deadline.md). This review renews it: last reviewed December 10, 2026, normal 92-day cadence, next due March 12, 2027.

## Scope

All 67 `README.md` files in the repository, at the head of the deadline change (`c8c50ed1`). They contain 169 Markdown links to `http` or `https` targets, 132 of them distinct. Relative links between repository files are covered separately by `tools/check_local_links.py`, which the maintenance check already runs.

## Checks and results

| Check | Result |
|---|---|
| 71 Colab notebook links into this repository: the notebook path exists | 71 found. 68 point to `main` and exist at the reviewed head. 3 are pinned to commit `b13a6d84` (on `main`) and exist at that commit. [Paths](2026-12-10-readme-links/colab-paths.tsv). |
| 61 other external URLs (60 targets plus the Colab badge image): one `GET`, redirects followed, 30-second limit | 52 returned 200. 9 returned 404. [Results](2026-12-10-readme-links/external-links-before.tsv). |
| The 9 replacement links | All 9 returned 200. [Results](2026-12-10-readme-links/replacement-links.tsv). |

The requests ran on December 10, 2026, between 07:09 and 07:11 UTC, from one build host, with a generic client name.

## Finding and fix

The 9 failures were the "Source" line of nine course READMEs. Each linked to the course's folder in the site's source repository, which is private, so every reader got a 404. Each line now keeps the source path as plain text and links to the published course page on profrod.ai, which returned 200:

`agentic-coding-with-cursor`, `claude-code-for-business`, `langgraph-agent-orchestration`, `nebius-token-factory-in-production`, `nvidia-nim-in-production`, `tools-memory-and-multi-agent-systems`, `two-architectures`, `voice-agents-not-chatbots`, `why-agents-fail`.

No tool reads these lines; the catalog validator checks its own source index, not README text.

## Limits

A 200 response shows that the page loads, not that its content still matches the README's description. Colab links were checked by path, not by opening Colab. Links outside README files were not reviewed here.
