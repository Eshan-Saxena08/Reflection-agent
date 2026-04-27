# Design Rationale — End-of-Day Reflection Tree

## Why these questions

The hardest constraint in this assignment is the **no free text** rule. Every question's options must genuinely capture the spectrum without leading. This forced three design decisions that shaped every question:

**1. Anchor in behavior, not attitude.**  
"Do you have a growth mindset?" is not a useful question — everyone says yes. "When something went wrong today, what was your first move?" surfaces behavior, and behavior is harder to self-flatter. Each option in the tree describes an action or a felt experience, not an abstract self-assessment. Rotter's original Internal-External scale works the same way: it asks what people do, not who they think they are.

**2. Make both poles dignified.**  
The assignment explicitly warns against moralizing. If the "victim" options sound like admissions of failure, employees will avoid them. I tested each option set with this question: *Would a reasonable, intelligent person genuinely choose this, or does it only exist to signal weakness?* Options like "I felt stuck waiting for things to shift" or "I waited for clarity to come on its own" are real, recognizable human responses — not traps. The reflection nodes respond in kind: A1_R_STRONG_EXT doesn't shame the employee; it invites curiosity about where agency was hiding.

**3. Use the progression structurally.**  
Axis 1 (Locus) → Axis 2 (Orientation) → Axis 3 (Radius) follows Dweck's insight that growth mindset is a prerequisite for seeing contribution clearly, which is in turn a prerequisite for expanding concern to others. The bridges aren't just transitions — they reframe what the next axis is *for*. "How you responded to today is one lens. Now let's look at what you gave" — the contrast does psychological work before the first question even appears.

## How I designed the branching

The tree has two routing mechanisms: **path-based routing** (the opening question determines which domain-specific follow-up you get) and **signal accumulation** (answers across multiple nodes aggregate into a dominant pole that determines the summary).

This creates a key property: **the summary is not determined by any single answer.** An employee who picks an external answer early but then demonstrates agency later will see that complexity reflected. No single answer "scores" you; the pattern is what matters.

The main trade-off I made: **depth over breadth.** Each axis has only 2-3 question nodes per path, but they escalate in specificity. The opening question is observational ("what was today like?"), the second is behavioral ("what did you do?"), and the third is evaluative ("what did that reveal?"). This mirrors how a good coaching conversation actually unfolds — you don't start with the hard question.

The trade-off I rejected: a fully symmetrical tree where every answer spawns exactly two branches. This produces mechanical, survey-like conversations. Real branching is messier — some answers need follow-up, others don't. The tree is deliberately asymmetric.

## Psychological sources

- **Rotter (1966)**: The locus of control scale informed the specific options in A1_Q_AGENCY2_INT and A1_Q_AGENCY2_EXT. The key insight from Rotter: internal locus isn't about believing you cause everything; it's about believing your responses matter. That's why A1_R_SOFT_EXT says "even 'I'll wait this out' is a choice" — the frame is always about the response, not the situation.

- **Dweck (2006)**: The Axis 1 weather metaphor came from Dweck's observation that people with fixed mindsets interpret events as evidence of fixed traits, while those with growth mindsets see events as information to act on. "A storm I had to navigate" implies agency; "Fog — unclear and draining" implies passivity. The same day, two frames.

- **Campbell et al. (2004)**: The entitlement questions in Axis 2 are deliberately granular — "I compared myself to others and felt the gap" is a specific entitlement mechanism (social comparison) distinct from "I genuinely outperformed and it went unrecognized" (which might be legitimate frustration). The reflection A2_R_SOFT_ENTITLE distinguishes between the two explicitly: "wanting recognition for real effort is legitimate — it's not the same as entitlement."

- **Organ (1988)**: Organizational citizenship behavior provided the specific taxonomy for the contribution questions: helping outside your lane, improving things not officially yours, teaching. These are Organ's "altruism," "conscientiousness," and "courtesy" OCB dimensions, translated into first-person behavioral choices.

- **Maslow (1969) and Batson (2011)**: The Axis 3 options are deliberately ordered from narrow to wide radius of concern — self, team, specific colleague, customer/mission. Batson distinguishes empathy (feeling *with*) from perspective-taking (imagining *from*). The tree uses the latter: "someone who had it harder than I did today" requires cognitive perspective-taking, not just emotional resonance.

## What I'd improve with more time

**Interpolation density.** The current tree uses interpolated answers sparsely. A richer version would reference Axis 1 dominant answers in Axis 2 questions — "Earlier you said you felt stuck waiting for things to shift. When you think about your interactions today, does that pattern show up there too?" This makes the conversation feel continuous rather than three separate modules.

**Time sensitivity.** The opening question ("weather report") is timezone-agnostic, but the tone of the session should adapt to what time the employee is logging in. 6pm on a Friday after a tough week should get a slightly different register than 9pm on a Tuesday. This is implementable with a single date-check in the tree's start node — no LLM required.

**Node type: pause.** Some reflections warrant sitting with for longer. A `pause` node type — showing a breathing exercise or a simple 10-second timer before continuing — would give the experience more texture at the moments that matter most. The tree already identifies those moments (the strong-external reflection, the strong-entitlement reflection); the infrastructure just needs the node type.

**Longitudinal state.** A single session captures a snapshot. The real signal is the trend across weeks. With session history stored client-side (no server, no personal data), the summary node could say "last week you leaned external; this week, you've been more balanced." This requires no architecture change — just a localStorage write at the end of each session and a read at the start.