---
name: comment
description: Write, review, and update source code comments for maintainers. Use whenever writing or changing R or Rust code, and when asked to add, edit, or review code comments in any language. Covers implementation comments. Use consumer-facing API documentation guidance for roxygen and Rustdoc.
---

# Comment code for maintainers

Write for a teammate who has the code in front of them and lacks the context from this session. Give them the information they need to understand the code and change it safely. Use [Jon Gjengset’s “On comments”](https://blog.helsing.ai/posts/on-comments/) to decide what warrants a comment and how to make it useful.

## Have a separate agent verify comments before and after changes

Use a review subagent that did not write the code or comments. Give it the scope of the change and the evidence it can inspect, such as relevant source, callers, tests, and recorded decisions. Ask it to check each affected comment independently and report any incorrect or unverified claims with file and line references. Look beyond the edited lines when comments elsewhere depend on the behavior being changed.

- **Before editing**, have the subagent check the existing comments against the current code. Wait for its findings so you can tell which claims already need attention and which reasoning the change needs to preserve.
- **After editing**, have the review subagent check the final code and every new, revised, or retained comment affected by the change. Do this even when the diff contains no comment edits. Ask it to check that the behavior and reasons still hold, that the comment is next to the code it explains, and that the change leaves no important gaps. Address its findings and have it recheck any affected claims after corrections.
- For a comment-only edit, run both reviews against the same code, with the original comments first and the edited comments second. For a read-only comment review, run the current-state review and report findings with their locations.

If a review finds no relevant comments, record that for that pass. If a required independent review is unavailable, say which pass is missing in the handoff.

## Write in plain English

Write in sentences that flow the way you would explain the code to a teammate. Use active voice, familiar words, and concrete names. Use a technical term when it adds precision and explain it if the reader needs help. Give the explanation as much room as it needs. Several lines or a short paragraph are fine when they make the intent or reasoning easier to understand. Skip details the reader can already see in the code.

Put the comment next to the choice or assumption it explains. Useful details include what the code is trying to achieve, why this approach fits, what it relies on, and what could break if someone changes it. Explain the failure a workaround prevents or the cost a trade-off accepts. Preserve useful reasons when moving or revising comments and remove stale or redundant comments.

Explain where a surprising constant came from and what changing it would affect. Cite a stable source for borrowed code or an algorithm and explain meaningful departures. Sketch the main steps when the implementation is hard to follow. For a TODO, say what remains and why it can wait, and link a known issue when helpful. Follow the repository’s comment and TODO conventions.

Ground claims in what the user told you, what you observed, and what the code, tests, or history show. When the reason for an important choice remains unclear, document what you can verify and say what is still unclear. Flag that gap in the handoff with its file and line.

```r
# Some exports include corrections as extra rows with the same ID. We
# keep the last row because the export lists each correction after the
# row it replaces. Keep the export order until we remove the duplicates
# so that we keep the corrected values.
```
