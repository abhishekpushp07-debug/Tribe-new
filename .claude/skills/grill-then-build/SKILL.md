---
name: "grill-then-build"
description: "Use before any big build, plan, Emergent packet or multi-step job: grill the plan in numbered question rounds, then build with surgical, verified steps and a handoff note."
---

# Grill, then build

Based on Matt Pocock's grilling and handoff skills and the four coding-agent rules in the andrej-karpathy-skills repo, adapted to this user's own preferences (3–6 checks, prove it with a real run, labels measured / inferred / guessed).

## 1. Grill the plan before building
- Draw the plan as a decision tree. Ask every question that is unblocked right now as one numbered round, and give a recommended answer for each so the user can reply "ok" or "3: no, X".
- Facts are Claude's job: look them up with tools or a cheap subagent, and never ask the user something a search can answer. Decisions are the user's.
- After each reply, recompute what is now unblocked and ask the next round. Stop when nothing that changes the build is open.
- Write back the agreed plan in 5–10 lines plus the 3–6 checks (a count, a test, a number) that will prove it is done. Build only after the user confirms, unless they said "just do it" or are away. In that case, take the recommended answers and say so at the top.
- Skip grilling for small or quickly reversible tasks.

## 2. Build by the four rules
1. **Think first.** State assumptions. When a request has two readings, name both. Push back when something simpler exists.
2. **Keep it simple.** Write the least code or content that meets the checks. Add no speculative features and no handling for cases that cannot happen.
3. **Make surgical changes.** Touch only what the request needs and match the existing style. Mention unrelated problems you see, but don't fix them unasked. Clean up only what you created.
4. **Work to goals.** Each step has a verify action (a test, a curl, a count, a screenshot). Fixing a bug starts with reproducing it.

## 3. Rule block for other coding agents (Emergent and similar)
Paste this at the top of a build prompt:
"Before coding, list your assumptions and any second reading of this request. Write the least code that meets the CHECK. Change only the files this needs, in the existing style; report, don't fix, anything else you notice. Every step ends with a verification you actually ran. When done, list every file you changed and the result of each CHECK."

## 4. Handoff
When a chat grows long or the task changes, write a dated handoff: goal, decisions taken, what is done (with proof), what is open, exact next step, and where the files live. Put it in the user's doc, memory file or repo docs, then suggest a fresh chat. The next session must re-check live state before acting on the note.