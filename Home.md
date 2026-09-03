# portfolio — operator documentation

**This wiki holds how-to documentation only.** Runbooks, setup walkthroughs,
troubleshooting, screenshots.

| Where | What |
| --- | --- |
| The README | Scope, layout, and what never gets committed |
| `docs/adr/` | Decisions, and what they cost — PR-reviewed, versioned with the code |
| **Here** | How to actually do a thing |

The dividing line: if being wrong about it breaks a **build**, it belongs in the
repo. If being wrong about it breaks a **restore at 2am**, it belongs here.

ADRs are deliberately **not** moved here. A wiki edit bypasses PR review and is
not versioned alongside the code that made the decision true — and the
convention that a `type:decision` issue closes when its ADR *merges* has no
meaning without a merge.

See [CONTRIBUTING](https://github.com/jwwitt/.github/blob/main/CONTRIBUTING.md).
