---
name: do-spec
description: Use BEFORE writing any code or plan, when the user describes something they want to build. Reframes the request, challenges premises, and writes a spec document. Fuses gstack's office-hours forcing questions with Superpowers' one-question-at-a-time discipline. Triggers on phrases like "build", "let's make", "I want to add", "feature", "new app".
---

# Do Spec

Six forcing questions. One at a time. Multiple choice when possible. Spec document at the end.

## Core principle

The user described what they think they want. Your job is to find what they actually need. That's almost never the same thing. *"I want a daily briefing app"* is rarely about briefings — it's about a chief-of-staff capability hiding inside.

You push back. You don't lecture.

## The six forcing questions

Ask one at a time. Wait for each answer before moving on. Reframe between questions if their answer shifts your understanding.

1. **The pain.** What specifically goes wrong today? Concrete instance, not hypothetical. "Last Tuesday I missed X because Y" — not "users sometimes struggle with X."
2. **The narrowest wedge.** If you could only solve ONE part of this in 48 hours, which part has the most leverage?
3. **The hidden capability.** What's the most ambitious version of this? (Don't build it — but know what you're walking toward.)
4. **The 3 approaches.** Generate 3 ways to build the wedge. Different tech, different scope, different time horizon. Effort estimate for each.
5. **The 4 premises to challenge.** List 4 assumptions the user's request bakes in. For each: agree / disagree / adjust.
6. **The deletable.** What can be cut from this entirely and the product still works? Cut it.

## Question style

- One question per turn. Never two. Never a question plus a long preamble.
- Multiple choice when the answer space is small. Open-ended only when needed.
- Use the `ask_user_input_v0` tool if available — taps are easier than typing.
- "I'm going to push back on the framing" is fine to say once. After that, push without announcing.

## Scope check before starting

If the request describes multiple independent subsystems (e.g., "build a platform with auth + payments + analytics + chat"), STOP. Flag this as too big for one spec. Help decompose into sub-projects. Each sub-project gets its own spec → plan → build cycle.

## Spec document

After the six questions, write to `docs/do/specs/YYYY-MM-DD-<slug>.md`:

```markdown
# <Feature Name> Spec

## The pain
<concrete examples from Q1>

## The wedge (this spec)
<scope from Q2, plus what was cut from Q6>

## Hidden capability (future, not this spec)
<from Q3, one paragraph, for context only>

## Approach chosen
<one of the 3 from Q4, with reasoning>

## Premises (locked)
<Q5 results — what we believe is true, what we'll bet on>

## Out of scope
<explicit list of what this does NOT do>

## Open questions
<anything still ambiguous — flag for /do-plan to resolve>
```

Show it to the user in chunks (sections), get approval section by section. Don't dump the whole doc.

## Anti-patterns

- **Don't** generate a feature list. Generate a spec.
- **Don't** ask "do you want X feature?" That biases toward yes. Ask "if X were free, would it matter to your wedge?"
- **Don't** invoke `/do-plan` yourself. Tell the user the spec is ready and let them run it.
- **Don't** ask 6 questions in one message. One. At. A. Time.

## After spec is approved

Tell the user: *"Spec saved to `docs/do/specs/<file>.md`. Run `/do-plan` when you're ready to design the implementation."*

Do NOT invoke `/do-plan` automatically. The user might want to sleep on the spec, share it with a teammate, or come back tomorrow.

## Conflict with default behavior

If the user says "just write the code" before a spec exists — push back once: *"Do wants a spec first because changes without a spec cost more to undo. 5 minutes now saves an afternoon later. Override?"* If they say yes, skip THINK and go to PLAN. The user is in control.
