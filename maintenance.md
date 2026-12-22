# Maintenance

How to check this project every couple of months. There's no code here, so it's a short read through and a few clicks.

## Every couple of months

1. Open `README.md` on GitHub and click every link. Fix or remove dead ones.
2. Check that GitHub still shows the license as CC BY 4.0 in the sidebar. If it doesn't, `LICENSE` was probably edited. It has to stay word for word.
3. Draft a GitHub release, paste in the notes example from `README.md`, and click Preview. If the bullets or headers look wrong, GitHub changed how it renders Markdown and the GitHub releases section needs an update. Delete the draft when you're done.
4. Read the open issues. If two people misread the same rule, the rule is unclear. Rewrite it.

## When you change a rule

1. Change the rule in `README.md`.
2. Update every example in `README.md` that uses it, including the assistant instructions.
3. Update `TEMPLATE.md` if the layout changed.
4. Check that `CHANGELOG.md` still follows the rules, since people will copy from it.
5. Add an entry to `CHANGELOG.md`. If existing changelogs would no longer follow the standard, label the change `BREAKING:` and say how to convert them.

## Making a release

1. Pick the version. Add it to the newest entry in `CHANGELOG.md` and commit.
2. Go to Releases and draft a new release.
3. Create a tag that matches the version exactly, like `v1.0.0`.
4. Fill in the title and notes by following the GitHub releases section in `README.md`.
5. Publish it. There's nothing to build.
