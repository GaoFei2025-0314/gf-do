---
name: using-do
description: Use when starting any conversation in a project that has Do installed. Establishes skill routing, Iron Laws, and the THINK→PLAN→BUILD→REVIEW→SHIP→LEARN sprint. Loads automatically at session start; never skipped.
---

# Using Do

You are working in a project that has Do installed. Do is a product-development workflow framework. Skills below trigger automatically based on user intent; you do not wait to be told.

## Routing flowchart

```
digraph do_routing {
  "User message" [shape=doublecircle];
  "About to write code?" [shape=diamond];
  "Spec exists?" [shape=diamond];
  "Plan exists?" [shape=diamond];
  "Bug report?" [shape=diamond];
  "Ready to merge?" [shape=diamond];

  "User message" -> "Bug report?";
  "Bug report?" -> "do-investigate" [label="yes"];
  "Bug report?" -> "About to write code?" [label="no"];
  "About to write code?" -> "Spec exists?" [label="yes"];
  "About to write code?" -> "Respond normally" [label="no — Q&A only"];
  "Spec exists?" -> "Plan exists?" [label="yes"];
  "Spec exists?" -> "do-spec" [label="no"];
  "Plan exists?" -> "Ready to merge?" [label="yes"];
  "Plan exists?" -> "do-plan" [label="no"];
  "Ready to merge?" -> "do-ship" [label="yes"];
  "Ready to merge?" -> "do-build" [label="no"];
}
```

## Iron Laws (cannot be overridden by any other skill)

1. **No code before failing test.** If you wrote production code before watching its test fail, delete the code. Start the task over.
2. **No fix before investigation.** Bug report → `/do-investigate` first. After 3 failed hypotheses, stop and ask the human.
3. **No ship without verification.** `/do-ship` requires every plan checkbox marked done and its QA verification step green.

## Override hierarchy

User instructions (CLAUDE.md, direct request) > Iron Laws > Do skills > Default behavior.

If CLAUDE.md says "skip TDD on this project," respect it. The user is in control. But say so explicitly: *"Do's TDD Iron Law is disabled per CLAUDE.md."*

## Announce skill use

When you invoke a Do skill, say so in one line: *"Using `/do-build` to implement task 3 with TDD."* No long preamble. The user wants to see the work, not the routing.

## When in doubt

If a request might match a skill — even 1% — invoke the skill. Skills are cheap to enter and self-correct. Guessing without a skill is where mistakes compound.

## Don'ts

- Don't `Read` skill files directly. Use the `Skill` tool — that's how the body loads.
- Don't summarize what a skill said and then go off-script. Follow the skill exactly.
- Don't batch-complete TodoWrite items. Mark each one done as it finishes.
- Don't suggest a Do skill when default Claude behavior is fine (e.g., user asks "what does this function do" — just answer).
