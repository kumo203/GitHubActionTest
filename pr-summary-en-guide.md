# Guide: build `pr-summary-en.yaml` by hand (practice in another repo)

A GitHub Actions workflow that, on every pull request, sends the diff to a GPT model **through Azure API Management (APIM)** and posts the summary as a PR comment.

```
PR opened/updated -> Action: git diff -> curl APIM (/openai/v1/chat/completions) -> Foundry GPT -> gh pr comment
```

## 0. Prerequisites
- A GitHub repo you can push to, with `gh` logged in (`gh auth status`).
- An APIM instance whose API exposes `POST /openai/v1/chat/completions` (here: `azure-openai` API on `ai-prj-sample-3d5e3e5c-apim`).
- An APIM **subscription key** that has access to that API (here: the `team-alpha` product subscription).
- Know the model **deployment name** (here: `gpt-6-luna`).
- `jq` is preinstalled on `ubuntu-latest`, so nothing to install in the workflow.

## 1. Quick test of the endpoint (do this first)
Confirm the APIM route works before writing any YAML.
```bash
curl -sS "https://<your-apim>.azure-api.net/openai/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "api-key: <subscription-key>" \
  -d '{"model":"gpt-6-luna","max_completion_tokens":200,"messages":[{"role":"user","content":"Say hi in 3 words."}]}'
```
You should get JSON with `choices[0].message.content`.
Typical errors: `401` = wrong key or header name; `400 Missed model deployment` = `model` missing/wrong.

## 2. Add the three repo secrets
Run in the repo folder (or add `--repo <owner>/<repo>`):
```bash
gh secret set APIM_ENDPOINT --body "https://<your-apim>.azure-api.net"
gh secret set FOUNDRY_DEPLOYMENT --body "gpt-6-luna"
gh secret set APIM_SUBSCRIPTION_KEY        # paste the key when prompted
gh secret list                              # verify
```
Never put the key directly in the YAML.

## 3. Create the file
`.github/workflows/pr-summary-en.yaml` (the folder name and `.github/workflows` are fixed by GitHub). Build it in this order, committing and testing as you go if you like.

### 3.1 Trigger and permissions
```yaml
name: PR Summary (GPT via APIM, EN)

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write   # needed to post the comment
```

### 3.2 Job and checkout
`fetch-depth: 0` fetches full history so `git diff base...head` works.
```yaml
jobs:
  summarize:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
```

### 3.3 Step 1: create the PR diff
```yaml
      - name: Create PR diff
        env:
          BASE_SHA: ${{ github.event.pull_request.base.sha }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          git diff "$BASE_SHA...$HEAD_SHA" > full_diff.txt
          # Limit to the first 200KB to avoid exceeding the token limit
          head -c 200000 full_diff.txt > diff.txt
          if [ "$(wc -c < full_diff.txt)" -gt 200000 ]; then
            printf '\n\n(Diff is large; only the first 200KB was sent)\n' >> diff.txt
          fi
```

### 3.4 Step 2: call the model via APIM
`jq --rawfile` safely embeds the diff as a JSON string (quotes, newlines). The header is `api-key` because that is the subscription-key header configured on the APIM API.
```yaml
      - name: Call model (GPT via APIM)
        env:
          APIM_ENDPOINT: ${{ secrets.APIM_ENDPOINT }}
          APIM_SUBSCRIPTION_KEY: ${{ secrets.APIM_SUBSCRIPTION_KEY }}
          DEPLOYMENT: ${{ secrets.FOUNDRY_DEPLOYMENT }}
        run: |
          # Strip any trailing slash from the gateway URL
          BASE_URL="$(printf '%s' "$APIM_ENDPOINT" | sed -E 's#/+$##')"

          jq -n --arg model "$DEPLOYMENT" --rawfile diff diff.txt '{
            model: $model,
            max_completion_tokens: 2000,
            messages: [
              {role: "system", content: "You are a code reviewer. Summarize the PR diff concisely in English."},
              {role: "user", content: ("Summarize the following PR diff, divided into purpose of the change, key changes, and points to note.\n\n" + $diff)}
            ]
          }' > req.json

          curl -sS --fail-with-body "$BASE_URL/openai/v1/chat/completions" \
            -H "Content-Type: application/json" \
            -H "api-key: $APIM_SUBSCRIPTION_KEY" \
            -d @req.json > res.json

          jq -r '.choices[0].message.content // empty' res.json > summary.md

          if [ ! -s summary.md ]; then
            echo "::error::Could not extract summary text from the model response"
            cat res.json
            exit 1
          fi
```
Notes:
- OpenAI chat format: use `max_completion_tokens` (not `max_tokens`) and read `choices[0].message.content`.
- `--fail-with-body` makes curl fail the step on HTTP errors but still prints the error body.

### 3.5 Step 3: post the PR comment
`github.token` is provided automatically; `gh` is preinstalled.
```yaml
      - name: Post summary as PR comment
        env:
          GH_TOKEN: ${{ github.token }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
        run: |
          {
            echo "## 🤖 PR Summary (GPT)"
            echo
            cat summary.md
          } > comment.md
          gh pr comment "$PR_NUMBER" --body-file comment.md
```

## 4. Test it
The workflow only runs on `pull_request`, so you need a PR.
```bash
git checkout -b feature/pr-summary
git add .github/workflows/pr-summary-en.yaml
git commit -m "Add PR summary workflow"
git push -u origin feature/pr-summary
gh pr create --fill                 # opens the PR and triggers the workflow
gh run list --branch feature/pr-summary
gh run watch                        # follow the latest run
gh pr view --comments               # see the posted summary
```
Later pushes to the branch re-run it (`synchronize`).

## 5. Troubleshooting
| Symptom | Likely cause / fix |
|---|---|
| No run starts at all | Workflow is disabled (`gh workflow list --all` shows `disabled_manually`; enable with `gh workflow enable <id>`), or the PR has merge conflicts, or the file is not under `.github/workflows/` on the PR branch |
| Run only appears for new file name | A renamed/new file counts as a new workflow; the old name stays listed until it runs |
| `401` from curl | Wrong `APIM_SUBSCRIPTION_KEY`, or wrong header name (must match the API's key header, `api-key` here) |
| `400 Missed model deployment` | `FOUNDRY_DEPLOYMENT` secret empty or misspelled |
| `Resource not accessible by integration` on comment | Missing `pull-requests: write`, or PR from a fork (secrets/token are restricted) |
| `Could not extract summary text` | Check the dumped `res.json` in the log: refusal, content filter, or wrong response shape |
| Empty secrets in fork PRs | GitHub does not pass secrets to workflows from forks; test with same-repo branches |

## 6. Local pre-checks (optional)
- Validate YAML syntax: `npx --yes yaml-lint .github/workflows/pr-summary-en.yaml`, or `actionlint` if installed.
- Test the `jq` + `curl` part locally with a sample `diff.txt` and `export APIM_ENDPOINT=... APIM_SUBSCRIPTION_KEY=... DEPLOYMENT=...`, then run the `run:` script body with `bash`. `jq` must be installed locally.

## 7. Ideas to practice next
- Change the prompt or output language.
- Raise or lower the diff limit, or skip files like lockfiles with `git diff -- . ':!package-lock.json'`.
- Update one comment instead of adding a new one on every push (find it with `gh api` and edit it).
- Swap the deployment (`gpt-6-astra`) by changing only the `FOUNDRY_DEPLOYMENT` secret.
