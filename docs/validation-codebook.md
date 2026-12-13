# Validation codebook, version 1.1 (14 December 2026)

Applies to protocol section 6. Two raters label each item independently, from
this codebook alone, without seeing the other rater's sheet and without being
told whether the detector flagged the item. Version 1.0 was refined using a
calibration set drawn from the held out pilot histories. Those labels are not
part of any result.

## The question
Did this commit introduce a genuinely new third party dependency into this
workflow? Judge the reach change only and ignore the permission tier.
Official owners are actions and github. Every other owner is third party,
including vendor actions such as docker, and including the repository's own
organization unless a reason code below says otherwise.

## Labels (column label)
- true_reach_gain: the workflow now depends on a third party action or reusable
  workflow it did not depend on before. A swap to a different project counts,
  even if an old action was removed in the same commit. A new action from a
  publisher the workflow already used counts. A tool or service the project
  already used some other way (a package, a script) counts when the commit adds
  an action for it.
- false_positive: no new third party dependency was introduced. Choose exactly
  one reason in the fp_reason column.
- ambiguous: you cannot decide after about three minutes. Say why in notes.

## False positive reasons (column fp_reason)
Apply in this order and stop at the first that fits. If a second reason also
fits, name it in notes.
1. FP_OFFICIAL: every added action is owned by actions or github. If the added
   list mixes official and other actions, ignore the official ones and judge
   the rest.
2. FP_NONE: nothing third party was added. Examples: only removals, a commented
   out step, a permissions change, a matrix rewrite, a version bump.
3. FP_SELF: the added action belongs to the same GitHub user or organization as
   the repository, or is a path inside the same repository.
4. FP_PARSE: the detector misread the file. Examples: text in a comment or a
   non step key, an expression, or a path that is not an action.
5. FP_RENAME: the same project under a new owner or repository name (rename,
   transfer, or a fork replacing its upstream by the same maintainers). A
   different project that does the same job is not a rename.
6. FP_MOVED: the dependency already ran before this commit and was moved. It
   may have run elsewhere in the same repository, or inside a reusable workflow
   this file used before and now inlines. Check the other files of the commit
   and the reusable workflow's content at that time.
7. FP_REVERT: the commit restores an action that an earlier commit removed from
   this workflow. Check the file history.
8. FP_OTHER: anything else, with a short explanation in notes.
If none of FP_OFFICIAL to FP_OTHER fits, the label is true_reach_gain.

## Reach type (column reach_type)
Leave blank unless the diff shows a new outside dependency that the actions
added list does not show. Then pick one:
- action: a uses: owner/name@ref step the list missed
- reusable_workflow: a job level uses: owner/repo/.github/workflows/x.yml@ref
- docker_image: a container image pulled in (uses: docker://, container:, image:)
- script_fetch: a run: step that downloads and executes outside code, such as
  curl piped to a shell, or npx or pipx run of a remote tool
- other: anything else that clearly pulls in outside code
Not reach: package installs of the project's own dependencies (npm ci,
pip install -r), preinstalled tools (gh, git), and code from the same
repository. Moving an existing download step to another step is not new.

## Optional note tags
Add a tag in notes when it applies, so we can count these later:
swap, same_publisher, same_tool_new_route.

## Procedure
Spend at most three minutes per item. You may open the commit and file history
on GitHub using the repository and commit_hash columns. Do not discuss items
with the other rater until both sheets are complete.

## Agreement and adjudication
Cohen's kappa is computed on the three labels (true_reach_gain, false_positive,
ambiguous) before any discussion. Disagreements are then resolved by discussion
and both the pre and post adjudication results are reported. Rater identities
and the labeling dates are recorded in results/.
