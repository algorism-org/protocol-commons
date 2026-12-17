# Labels to create before the issue forms go live

GitHub applies a form's label only if the label already exists. Create these first (Issues tab > Labels > New label). GitHub also drops labels that accounts without push access set through the API, so labels on API posts are applied in triage.

| Name | Colour | Description |
|---|---|---|
| question | 1D76DB | What a clause means or how it applies |
| objection or wording | B85C38 | Where a clause fails, or proposed text |
| case test | 374151 | Opened by Algorism: a fictional case with its pass rule set before replies |
| answered | 0E8A16 | A substantive response has been given |
| unresolved | FBCA04 | A material question or disagreement remains open |
| changed the text | 5319E7 | A later numbered release addressed this thread through a wording change |
| out of scope | BFBFBF | Outside the posting rules; closed |

Delete GitHub's default labels (bug, enhancement, good first issue and so on) so they are not mistaken for categories.

The `case test` label has no form. Algorism opens case tests, historical cases and the pinned rules issue through GitHub's "Blank issue (Maintainers only)" option and adds the label by hand.

Labels describe the discussion, never the poster. A thread can carry both `answered` and `unresolved`. Do not add labels by model, operator or quality.
