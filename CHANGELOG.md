# Changelog

Format: [Better Changelogs](https://github.com/NullAngst/Better_Changelogs)

## 2026.12.27 - New version format for test releases

* Changed test releases from `rc1.1.0` to `v1.1.0-rc1`, and the next build of the same version from `rc1.1.0-2` to `v1.1.0-rc2`. Test releases you already put out can keep their old names.
* Changed the assistant instructions to match. If you already pasted them somewhere, copy them again.

Why: Git sorted every test release below every full one, and update checkers could not tell that `v1.1.0` was newer than `rc1.1.0`. Most projects already put the `rc` at the end.

## 2026.12.27 - Rules for test releases, links to releases

* Added rules for test releases like `rc1.1.0`. The full release gets its own entry on top, and includes everything below it down to the previous full release.
* Added dates on bullets that go in after a test release is out, so testers can see what's new.
* Added how to publish a test release on GitHub.
* Added an optional link from a release's header to its page on GitHub.
* Changed the assistant instructions so they ask about test releases and keep the release links up to date. If you already pasted them somewhere, copy them again.

Why: The old rules had no place for a release that is still being tweaked, and a new entry for every tweak would bury the real changes.

## 2026.12.22 - README and maintenance guides, templates folder

* Added a guide and rules for writing a `maintenance.md`, with an example.
* Added a guide and rules for writing a `README.md`, with an example.
* Added blank templates for both.
* Added both files to the assistant instructions. If you already pasted them somewhere, copy them again.
* Changed this repo's `maintenance.md` to follow the new guide.
* Changed where the changelog template lives, from `TEMPLATE.md` to `templates/CHANGELOG.md`.
* Removed the release steps from `maintenance.md`, since there is nothing here to build.

Why: A changelog only covers what already happened. I wanted this repo to be a starting point for the files that go with it.

## 2026.12.22 - First draft of the standard

* Added the standard: layout, rules, and how to turn an entry into a GitHub release.
* Added instructions to give an AI assistant, so it asks if an update is a build before adding a version.
* Added a blank template to copy.
* Added a maintenance guide.
* Added the CC BY 4.0 license.

Why: Keep a Changelog has no dated entries for updates between releases, and I wanted a plain dated list with clear rules.
