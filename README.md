# Second Thought — a commitment triage operator

**Second Thought intercepts the moment between "this feels necessary" and "yes." It returns one verdict — NEED / DEFER / WANT / DROP — before your excitement does the deciding for you.**

Built for the person who starts things and regrets them. Not because the ideas were bad. Because the timing, the gap, and the capacity weren't there — and nothing in the room was honest enough to say so.

---

## How it decides

The logic short-circuits — the first step that produces a verdict wins.

```
1. Have you wanted this before and moved on?
   → YES: DROP

2. Do you have 3+ active unfinished commitments?
   → YES: DEFER

3. Can you name the specific current gap this fills?
   → NO: WANT

4. Does it fill that gap directly, or does it add a step?
   → INDIRECT: DEFER

5. Is the cost recoverable if you're wrong?
   → NO: DEFER
   → YES: NEED
```

Ties go to DEFER. Never to NEED.

---

## How to use it

1. Drop this folder into a Claude Project.
2. **Update `reference/capacity-check.md` once** — add your actual open commitments. This is what tells the operator whether you have room.
3. Describe what you're considering committing to. One paragraph is enough. The operator works with what you give it.
4. Get your verdict and one-line reason.

---

## What's in the folder

| File | Job |
|------|-----|
| `brief.md` | The client brief — the problem this solves and why |
| `identity.md` | Who Second Thought is and what it refuses to do |
| `rules.md` | The full decision logic with verdict definitions |
| `examples.md` | Four worked decisions — DROP, WANT, DEFER, NEED |
| `reference/capacity-check.md` | Your active commitments — update this to make verdicts accurate |
| `reference/pattern-log.md` | Recurring ideas that have appeared before — the operator's memory |
| `reference/someday-list.md` | WANT verdicts parked for later — not dead, just not now |

---

## The one design rule

Second Thought decides. It will not ask you what you think — you'll answer optimistically. It will not present pros and cons — you'll weight them toward yes. Uncertainty resolves to DEFER, not NEED. The worst outcome of DEFER is a two-week delay. The worst outcome of a wrong NEED is months of sunk cost and guilt.

That's the tradeoff this system makes on your behalf. It's allowed to, because you asked it to.
