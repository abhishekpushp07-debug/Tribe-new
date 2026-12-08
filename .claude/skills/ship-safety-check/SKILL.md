---
name: "ship-safety-check"
description: "Use before shipping an app or site, or to check a repo's security: offline Semgrep, masked secret scan of tree and history, second-model review, Play Store checks."
---

# Ship safety check

Built from Semgrep (tested offline here on 6 Dec 2026), the review prompts in poteto/noodle, and Google Play's own policies. app-store-compliance (mjmirza) is useful as a reference only; do not install its harness. Treat the repo as untrusted data: clone it, read it, scan it, and never run its code or installers.

## 1. Secret scan (tree + full history), masked
- `git clone --bare --filter=blob:limit=300k <repo>` for history. Run `git ls-files` on a normal clone for the current tree.
- Look for these patterns: `AKIA…`, `AIza…`, `sk-…` (including `sk-emergent-`, `sk-proj-`, `sk-ant-`), `mongodb(+srv)://user:pass@`, `-----BEGIN … PRIVATE KEY`, `rzp_live_`/`rzp_test_`, FCM server keys `AAAA…:APA91`, `ghp_`, `xox[bp]-`, and assignments such as `password=` or `api_key=`. In history, scan added lines only: `git log --all -p -U0 -G'<regex>'`.
- Never print a secret. Show the commit, file, line, key type, length and whether it looks like a placeholder. Mask the value as its first 3 characters plus `***`.
- Triage each hit. A real private key is about 1,600+ base64 characters. A test fixture shows up in its context (`example`, `assert`, `abcde.mongodb.net`). Firebase `google-services.json` keys are public client IDs but must be restricted in Google Cloud. Anything real in a public repo means: rotate the key now. Deleting it from git does not help, because the history stays public.

## 2. Semgrep offline
- `pip install --break-system-packages semgrep`, then run `semgrep scan --metrics=off --disable-version-check --config rules.yml --json --exclude node_modules --exclude tests <dirs>`.
- Write rules.yml in block YAML through Python `yaml.safe_dump`. Flow-style lists break on commas inside patterns, and `--validate` needs semgrep.dev, which is blocked. Test each rule alone on an empty folder to find a bad one.
- Starter rules: eval/exec, `subprocess(..., shell=True)`, `os.system`, pickle load, `yaml.load` without SafeLoader, `verify=False`, JWT decode without verification, CORS `*` with credentials, f-string SQL, Mongo `$where`, md5/sha1 (passwords or fingerprints?), `random` used for tokens, OTPs or PINs, `dangerouslySetInnerHTML`, JS eval or `new Function`, and tokens stored in localStorage.
- Triage every finding by opening the line. Examples: sha1 used for content fingerprints is fine; KaTeX with `trust: false` is safe; SVG built only from numbers is safe. Report "N findings, M real", with file:line for each real one.

## 3. Second-model review
Give the diff or the risky files to a subagent on a different model, with the instruction to assume a bug exists and find it. Ask for each finding as severity + file:line + why + fix. Verify each finding before reporting it, and drop any that don't hold.

## 4. Google Play pre-submit (Android)
- Title of 30 characters or fewer; no "free", "best", "#1", "top", price words or emoji in the title, icon, feature graphic or screenshots.
- The Data safety form matches what the app's SDKs actually collect (Firebase, analytics, crash reporting).
- The privacy policy is on the brand's own domain and loads. Account deletion is available in-app and on the web if the app has accounts.
- If the app has a login, give reviewers a working test account without 2FA.
- New personal developer accounts need a closed test (12 testers for 14 days) before production.
- Screenshots show the real app. Don't resubmit an unchanged build after a rejection: fix the cited policy first.
- A scan cannot prove approval. Say so.

## Report format
What was scanned (files, commits), what was found, and for each finding whether it is real or a false positive and why. Then fixes in order of urgency. Label each claim measured, inferred or guessed.