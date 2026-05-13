# docs/do/

This is where Do writes its sprint artifacts in **your** project (not in this framework repo).

| Subdirectory | Written by | Contents |
|---|---|---|
| `specs/` | `/do-spec` | One spec per feature, named `YYYY-MM-DD-<slug>.md` |
| `plans/` | `/do-plan` | One plan per feature, with RED/GREEN/REFACTOR tasks |
| `reviews/` | `/do-review` | One review report per feature with severity-tagged findings |
| `retros/` | `/do-retro` | One retro per week or per sprint |

These subdirectories are gitignored in the gf-do framework repo (you're reading it now) because they're runtime outputs. In **your project**, you should commit them — they're part of your project's history.
