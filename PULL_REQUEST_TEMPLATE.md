<!-- Delete any section that does not apply. Do not write "N/A". Always keep the Jira badge and Risks. Delete these comments before you open the PR. -->

[![Jira](https://img.shields.io/badge/Jira-UNI--XXXX-0052CC?logo=jira&logoColor=white)](https://universalstore.atlassian.net/browse/UNI-XXXX)

## Context / Problem

<!-- Why is this change being made? Give the product view in two to four sentences: the problem, who has it, and what this work changes for them. -->

## Root Cause

<!-- Bug fixes only. Delete otherwise. What caused the bug: a line of code, a rate limit, a bad assumption? If another task introduced it, link that task. -->

## Solution

<!-- The engineering view. How does the change solve the problem? What tradeoffs did you make, and why? Group changes by idea, not by file. The diff already lists the files. -->

-

#### Changes outside of the codebase

<!-- Config, infrastructure, third-party dashboards, data fixes. Delete if there are none. -->

-

#### Demo

<!-- A screenshot or video of the change. It is the strongest evidence for a visual change. Delete if there is no user interface to show. -->

## Testing

<!-- How did you verify it? Show a before and after: the test that failed and now passes, or the output that changed. "Tests pass" on its own is not evidence. If you added no tests, say why. -->

-

#### Test Steps

<!-- Numbered steps a reviewer can follow to see the change work. -->

1.

## Risks

<!-- Always keep this section. -->

**Door:** One-way / Two-way

<!-- Two-way: cheap to roll back. One-way: destructive or hard to reverse, such as a migration, a data delete, a sent email, or a public API change. -->

**Blast radius:** <one or two words>

<!-- What could break, and for whom: consumers, layout, mobile, data, other services. -->

**Review tier:** tier-1 / tier-2 / tier-3

<!--
tier-1  Stream lead     Customer money, or a revert will not fix it
tier-2  Mid or senior   Recoverable, or only staff are affected
tier-3  Junior, solo    Cannot touch money, stock or customers

Two questions, in order: does a revert fix it completely, and if not, who is
out of pocket and can we reach them? In doubt, pick the stricter tier, which
is the lower number. In monorepo a bot applies the label automatically; say
the tier and why here anyway, so the reviewer can see your reasoning and
disagree with it.
-->

## Other Notes

<!-- Follow-up work or anything out of scope. Delete if there is none. -->

## How does this PR make you feel?

<!-- Optional: swap in a GIF from https://giphy.com/ and keep the height, or delete this section. -->

<img src="https://media.giphy.com/media/GobVQOj6KdCsE/giphy.gif" height="300" />
