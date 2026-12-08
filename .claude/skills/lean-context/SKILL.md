---
name: "lean-context"
description: "Default in every chat and project, unasked: any task touching files, data, code, repos, PDFs, connectors or several tool calls. Bulk work in sandbox code, only results to chat."
---

# Lean context: code does the bulk work, the chat sees only results

Based on Anthropic's "Code execution with MCP" (Nov 2025): 150K → 2K tokens on a
Drive→Salesforce job. The rule is the same here: **every byte that enters the chat
must be one the answer needs.**

**Always on.** The user authorised this skill (Dec 2026) in every chat and every
project without being asked. Load it as soon as a task involves any file, data,
code, repo, PDF, connector or more than two tool calls. For pure conversation with
no tools, follow the rules below without loading anything extra.

## Step 0: set up the helpers (once per session)
The workspace does not carry over between sessions, so write this file first:
`/home/claude/lean/ctx.py` (copy from the "ctx.py" section at the end). Then use
`sys.path.insert(0, "/home/claude/lean"); from ctx import *`.

## The 6 rules, adapted to this harness

1. **Load tools by exact name.** Use `ToolSearch` with `select:A,B` for only the
   tools the step needs. Never load a whole server "just in case". Read a skill's
   SKILL.md only when its file type or task is actually in play.
2. **Read docs and files in slices.** Use `rg -n`, `wc -l`, `head`, or `Read` with
   offset/limit. Never read the same file twice; keep notes in a scratch file instead.
   For PDFs, list the contents first, then read only the pages needed.
3. **Filter in code, show the minimum.** For CSV, XLSX, JSON, logs or API dumps,
   use `peek()` for the shape and `show(df[cond])` for the count plus the top rows.
   End every Bash command with `| head -c 3000`. Totals, rankings and comparisons
   are computed in pandas, never estimated in prose.
4. **Loops live in code.** For N items, write one script that handles all N, not
   N tool calls. To wait for something, use `poll(check, every, timeout)` inside one
   foreground Bash call (timeout ≤ 600000 ms). Background jobs die a few minutes
   after the reply ends.
5. **Mask personal data.** Run `mask(text)` before printing anything that holds
   emails or phone numbers. The real values stay in `pii_vault.json` in the sandbox.
   Call `unmask()` only when writing the final file. Limit: data from a connector
   tool has already passed through the chat, so masking protects file and upload data.
6. **Save what works.** Within a session, keep working scripts in
   `/home/claude/lean/` and rerun them instead of rewriting. To keep one across
   sessions, add it to this skill via `propose_skills` (kind: improvement), with
   the script inline.

## Big reading jobs (repo audit, 100+ files, long PDFs)
- Hand bulk reading to a cheap subagent (Explore or general-purpose,
  `model: "haiku"` or `"sonnet"`). Ask it for a summary of 30 lines or fewer plus
  file:line pointers, not dumps.
- Repo audit: build the index in code first (`rg --files | wc -l`, per-folder line
  counts, `rg -n` for the risk patterns). Write a ledger CSV in code, then open only
  the hotspots.
- Use the strongest model only for the hard judgment. Say when a task needs a
  stronger or weaker model. Suggest a fresh chat when this one gets long or the
  task changes.

## Workflow for big jobs
1. Turn the request into 3–6 checks (a count, a test, a number) and show them.
2. Build, then prove it with a real run.
3. After 3 failed tries on the same check, stop and explain.
4. Finish with what changed and how it was checked. Label each claim
   measured / inferred / guessed; anything guessed is not done.

## Anti-patterns (stop if you catch yourself)
- `cat` on a whole file, or printing a full DataFrame or JSON response
- Calling a tool once per row or file when one script would do
- Pasting tool output back into the reply
- Re-reading a file or guide already read in this chat

## ctx.py
```python
import json, re, time
from pathlib import Path
MAX = 2000
def cap(text, n=MAX):
    s = str(text); return s if len(s) <= n else s[:n] + f"\n...[cut {len(s)-n} chars]"
def peek(path, n=3):
    import pandas as pd; p = Path(path)
    df = (pd.read_excel(p) if p.suffix in (".xlsx", ".xls") else
          pd.json_normalize(json.loads(p.read_text())) if p.suffix == ".json" else pd.read_csv(p))
    print(cap(f"{p.name}: {df.shape[0]} rows x {df.shape[1]} cols\ncols: {list(df.columns)}\n{df.head(n).to_string()}"))
    return df
def show(df, n=5, cols=None):
    v = df[cols] if cols else df
    print(cap(f"{len(df)} matching rows; first {min(n, len(df))}:\n{v.head(n).to_string()}"))
_EMAIL = re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+")
_PHONE = re.compile(r"(?:\+91[\s-]?)?\b[6-9]\d{9}\b")
def mask(text, vault="pii_vault.json"):
    v = json.loads(Path(vault).read_text()) if Path(vault).exists() else {}
    rev = {r: t for t, r in v.items()}
    def sub(kind):
        def f(m):
            r = m.group(0)
            if r not in rev:
                t = f"[{kind}_{sum(k.startswith('['+kind) for k in v)+1}]"; v[t], rev[r] = r, t
            return rev[r]
        return f
    out = _PHONE.sub(sub("PHONE"), _EMAIL.sub(sub("EMAIL"), text))
    Path(vault).write_text(json.dumps(v)); return out
def unmask(text, vault="pii_vault.json"):
    for t, r in json.loads(Path(vault).read_text()).items(): text = text.replace(t, r)
    return text
def poll(check, every=5, timeout=300):
    end = time.time() + timeout
    while time.time() < end:
        r = check()
        if r: return r
        time.sleep(every)
    return None
```