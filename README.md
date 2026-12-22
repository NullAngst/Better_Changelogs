# Better Changelogs

A standard for writing changelogs that people can read, for anyone who puts out software.

Every update gets a date, a short description and a list of what changed. If the update is also a release, it gets a version too. Any entry can be pasted straight into a GitHub release.

## Layout

```markdown
# Changelog

Format: [Better Changelogs](https://github.com/NullAngst/Better_Changelogs)

## 2027.11.05 - Dark theme

* Added a dark theme.

Why: The white background was hard to look at in a dark room.

## 2027.10.01 - v1.1.0 - UX overhaul, security patches

* BREAKING: Settings moved to ~/.config/app/config.toml. Move your old file there before updating.
* SECURITY: Fixed a bug that let anyone on the LAN log in without a password.
* Added a search box to the main window.
* Fixed a crash when the download folder is missing.

Why: The old settings window hid half the options, and the login bug could not wait.

## 2027.08.01 - Faster startup

* Changed startup to load plugins in the background.

Why: Startup took ten seconds with a lot of plugins.

## 2027.06.01 - v1.0.0 - First release

* Added everything. This is the first release.

Why: It works well enough for other people to use.
```

Here is how to read that:

* `2027.11.05` has no version and nothing above it does either, so it's in the repo but not in a release yet.
* `2027.08.01` had no build of its own. It shipped in `v1.1.0`, the next version above it.

A blank copy is in [TEMPLATE.md](TEMPLATE.md).

## Rules

### File

1. The file is named `CHANGELOG.md` and sits in the top folder of the project.
2. The newest entry goes first.
3. Every update gets its own entry, whether it is a release or not. Two updates on the same day are two entries.

### Header

4. A release is `## date - version - description`. An update that isn't a release is `## date - description`.
5. The parts are split by a hyphen with a space on each side. Don't use that inside the description, since three parts is how you know there's a version.
6. The date is `YYYY.MM.DD`, the day the update went into the repo.
7. The version matches the git tag exactly. If the tag is `v1.1.0`, write `v1.1.0`. Use whichever numbering scheme you like.
8. The description is a few plain words. Separate topics with commas.

### Versions

9. Not every update is a release. Only add a version when you're putting out a build or a tagged release.
10. An update without a version ships in the next version above it. If there's no version above it, it isn't released yet.
11. If you release without any new changes, add the version to the newest entry and leave its date alone.

### Changes

12. Write one flat list, one change per bullet, using `*`.
13. Start each bullet with a plain verb: Added, Changed, Fixed, Removed.
14. Four labels replace the plain start when they apply. They go at the top of the list, in this order:
    * `PULLED:` the release was taken down. Say why, and what to use instead.
    * `BREAKING:` something that used to work won't. Say what broke and what to do about it. Removing something people used counts.
    * `SECURITY:` a security hole was fixed.
    * `DEPRECATED:` something still works but will be removed. Say what replaces it.
15. Write for the person using the software. Don't paste in commit logs.
16. Internal work goes in only if it's big or someone would notice it.
17. End the entry with `Why:` and the reason for the update. One sentence is enough.

### Old entries

18. Fix mistakes in old entries, but never delete an entry.
19. If you pull a release, keep its entry. Add `[PULLED]` to the end of the header and a `PULLED:` bullet at the top of the list:

    ```markdown
    ## 2027.10.01 - v1.1.0 - UX overhaul, security patches [PULLED]

    * PULLED: Deletes saved settings on first launch. Use v1.2.0 instead.
    ```

### Links

20. Write links as full URLs inside the entry. Relative links and link lists at the bottom of the file break when you paste an entry somewhere else.

## GitHub releases

1. Set the tag to the version: `v1.1.0`
2. Set the title to the header without the date: `v1.1.0 - UX overhaul, security patches`
3. Paste in everything under that header as the notes.
4. If there are entries without a version below it, paste those in too, headers included. Stop at the previous version, since everything from there down has already shipped.

For `v1.1.0` in the layout above, the notes are:

```markdown
* BREAKING: Settings moved to ~/.config/app/config.toml. Move your old file there before updating.
* SECURITY: Fixed a bug that let anyone on the LAN log in without a password.
* Added a search box to the main window.
* Fixed a crash when the download folder is missing.

Why: The old settings window hid half the options, and the login bug could not wait.

## 2027.08.01 - Faster startup

* Changed startup to load plugins in the background.

Why: Startup took ten seconds with a lot of plugins.
```

## Using an AI assistant

An assistant can't know whether you're about to put out a build, so it has to ask. Paste this into its instructions:

```text
Every update you make adds an entry to CHANGELOG.md in the Better Changelogs
format: https://github.com/NullAngst/Better_Changelogs

Before you write the entry, ask me if this update is a build.

* If it is, give the entry the next version number, following the numbering
  already used in the file. If it isn't clear what the next number is, ask me.
* If it isn't, leave the version out.

Never guess, and never add a version I haven't confirmed.
```

## Credit

[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) by Olivier Lacan was the starting point. It's a good standard. This one keeps the update history by date, uses one flat list in place of a section per type of change, and gives the reason for every update.

## License

Better Changelogs by [NullAngst](https://github.com/NullAngst) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can copy, translate and change this standard, including commercially, as long as you give credit, link the license and say what you changed. The full text is in [LICENSE](LICENSE).

Your own changelogs are yours. You don't owe credit for writing one in this format, for starting from `TEMPLATE.md`, or for using the assistant instructions above. The `Format:` line is optional, but it helps readers look up the rules.
