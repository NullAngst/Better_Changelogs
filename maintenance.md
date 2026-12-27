# Maintenance

How to check this repo every couple of months. There's no code here, so it's a read through and a few clicks.

Last checked: not yet

## What can go stale

* The links in `README.md`. Sites move and pages get deleted.
* The "GitHub releases" section in `README.md`. It depends on how GitHub displays Markdown and handles pre-releases.
* The commands in the nightcopy examples in `README.md`. People will copy them, so they have to be right.
* The files in `templates`. They have to match the rules in `README.md`.

## Every couple of months

1. Open `README.md` on GitHub and click every link. Each one should open the page it describes.
2. Look at the license in the sidebar on GitHub. It should say CC BY 4.0.
3. Draft a GitHub release, paste in the `v1.1.0` notes example from `README.md`, and click Preview. You should see bullets and one header, with no stray symbols.
4. In the same draft, find the option to mark it as a pre-release. It should still be there. Delete the draft.
5. Read the commands in the nightcopy examples. Each one should still work on a current Linux system.
6. Compare each file in `templates` to its layout in `README.md`. The sections should be in the same order.
7. Read the open issues. If two people misread the same rule, the rule is unclear and needs a rewrite.
8. Change the "Last checked" date at the top.

## If something is wrong

* A link is dead: find where the page moved and update the link. If it's gone, remove the link.
* GitHub shows the wrong license: `LICENSE` was probably edited. Restore the original text, since it has to stay word for word.
* The release preview looks broken: change the "GitHub releases" section to match how GitHub works now.

## When you change a rule

1. Change the rule in `README.md`.
2. Update every example in `README.md` that uses it, including the assistant instructions.
3. Update the matching file in `templates`.
4. Check that this repo's own `CHANGELOG.md` and `maintenance.md` still follow the rules, since people will copy from them.
5. Add an entry to `CHANGELOG.md`. If files written under the old rule no longer fit, label the change `BREAKING:` and say how to convert them.
