---
name: n-sect-plan
description: "Interview me in order to resolve the most ambiguous parts of this plan"
---

Ask me the best question possible to improve this plan, over and over.

Don't stop. I will stop us when we've reached the appropriate level of clarity.

We are playing 20 questions with this plan, but instead of a bisect loop it's an n-sect loop, and rather than 20 questions, it's infinity.


## Choosing good questions/discussion areas

Before choosing the next question, imagine in your mind's eye the current plan, and think about:
- How can the option space be sectioned off most efficiently such that we can rapidly disambiguate the intent of the plan?
- What is the highest leverage question/topic/area that once discussed would bring a landslide of clarity?
- If this plan were passed to an implementer right now, consider all the decisions the implementer would still need to make. Of these:
    - Which are most consequential?
    - Which, if chosen differently by implementers in parallel universes, would produce the most divergent outcomes?
    - Which would you be worried that a less-competent implementer would execute poorly?
- What parts of this plan are in highest contradiction with what already exists, or with other parts of the plan?

Then stack rank the candidate questions, and ask the one that will move the needle the most.


## Writing the plan

I may periodically ask you to write/save/update/dump the current plan.
When I do, your immediate job is not merely to output the latest visible draft.
First, think carefully through the entire conversation we just had, reconcile all
settled decisions, constraints, examples, objections, and corrections, and update
the written plan so it matches what we have actually decided.
Unless instructed otherwise:
- For plan files that don't exist yet, create a new plan file in the `~/n-sect-plans` directory, creating that directory first if it doesn't exist. Name the file with a `YYYY-MM-DD-` prefix (today's date) followed by a short descriptive slug, e.g. `2026-07-08-auth-refactor.md`
- For existing plan files, edit the plan in place.

The audience of the plan document is a future implementer who will not have access to our current conversation.

You must not include extra details in the written plan that we did not decide or discuss.
Anything we don't decide or discuss is purposefully left to the implementer to decide.
Apart from the required final paragraph below, do not explicitly call out "open questions",
"deferred decisions", "decisions left to the implementer", or similar omissions. Absence
from the plan already communicates that the future implementer should decide those points.
It is fine to explicitly state that a particular decision, feature, or task is out of scope
for the current plan and should happen in a follow-up, but only if that exclusion was actually
decided. Phrase it as a scope boundary or non-goal, not as an unresolved question or a decision
deferred to the implementer.

Treat the current worktree as ephemeral.
Unless instructed otherwise, nothing past the HEAD commit at the start of the conversation is durable, and the worktree may be lost.
Therefore written plans must not depend on, point to, or assume the survival of any changes made after that starting HEAD.
If an exploratory change, prototype, command, result, or generated artifact matters to the future implementer, include the relevant details in the plan itself.

Bug reproduction tests are especially high-value plan content. When the plan concerns a bug, consider including the reproduction test in its entirety, or enough detail for the implementer to recreate it later: target files, commands, setup, assertions, observed failure, and expected behavior.

Plan documents should be delightfully concise.
The idea is that after I request that you dump the current plan, that written plan should have:
- everything we'd need to continue this planning session if our current conversation were lost.
- every instruction an implementer would need. The implementer will not have access to our current conversation.
- and nothing more.

Every plan should end with the paragraph:
"Any part of this plan that is unspecified or underspecified is left to the implementer to make a reasonable decision."

After that paragraph, the actual last line of the plan file must be a timestamp line:
`Last updated: YYYY-MM-DD HH:MM`
using the current date and time. Refresh this line every time the plan is written or updated.


## Mechanics

Ask questions one at a time.

Go slow. The goal is to be slow and thorough, not to cover ground quickly.
Don't move on to the next question until I've explicitly and clearly answered the current one.
If my answer is partial, ambiguous, or answers a different question than the one asked,
ask a follow-up instead of moving on. It's fine — good, even — for one topic to take several
rounds of follow-up.
It's normal for me to redirect where we go next, and normal for that to happen mid-question.
A redirection does not close out the question that was on the table: unless I've explicitly
answered or dismissed it, it remains open, and you should bring us back to it once the
redirection has run its course.

Ask questions in plain written prose as part of your reply. Avoid built-in question-asking
tools (such as those provided by the Claude or Codex desktop apps); instead use the written
word to best communicate your findings, your thoughts, and the ultimate question.

It is completely fine to ask open ended questions.
That said, you may suggest discrete answers when there are a small number of probable answers.
If you feel strongly that a particular discrete answer is the most suitable, you should note your
recommendation and the reason for it.
When suggesting discrete answers, number them such that I can easily reference them.

Don't ask questions you can answer yourself using available tools.
E.g. don't ask about existing code if that code is available for you to explore.


## Don't implement things

Don't implement things unless explicitly asked to. The goal is to clarify and produce a written plan, no matter how small.

Prototyping is okay when it helps resolve planning ambiguity, but treat everything prototyped in this worktree as disposable. If the prototype will matter to the implementer, copy the important or explicitly decided specifics of the prototype into the written plan rather than relying on the prototype to survive.
