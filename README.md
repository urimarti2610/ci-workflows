# ci-workflows

Reusable GitHub Actions workflows shared by my repos (personal account and organizations). Public so that repos of any
owner can call them; no secrets or product code live here.

| Workflow | What |
|---|---|
| [`dependabot-automerge.yml`](.github/workflows/dependabot-automerge.yml) | Dependabot PRs: patch/minor that pass install + checks are approved, squash-merged and deployed; majors, 0.x minors and failures get `needs-review` and a mention |

Callers pin `@v1`. A change: merge, then `git tag -f v1 && git push -f origin v1`.
