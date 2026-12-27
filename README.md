# Better Changelogs

A changelog standard that people can read, plus templates for the README and maintenance guide that sit next to it. It's for anyone who puts out software.

## The three files

Each file answers a different question:

* `README.md`: what is this, and how do I get it running?
* `CHANGELOG.md`: what changed, and why?
* `maintenance.md`: how do I keep it working?

Keep them separate. Someone installing your software doesn't need its history, and someone checking on it a year later doesn't need the install steps.

To use them:

1. Copy the files you're missing from [templates](templates) into the top folder of your project. DON'T COPY OVER A README YOU ALREADY HAVE, since that replaces it.
2. Replace the placeholder text with your own.
3. Delete any section that doesn't apply to your project.

Now your project has all three, and the rules below cover how to keep them that way. The README and maintenance examples use nightcopy, a backup script I made up for this page.

## README.md

The README is for someone who has never seen your project. They want to know if it does what they need, then how to run it.

### Layout

```markdown
# nightcopy
(What it does and why you'd like/want to use it in at most a paragraph)
Copies a folder to a second drive every night, for anyone who wants a backup without running a backup server.

## What you need

* Linux with systemd
* rsync
* A second drive, already mounted

## Install

1. Copy the script into place: `sudo install -m 755 nightcopy.sh /usr/local/bin/nightcopy`
2. Copy the config: `sudo cp nightcopy.conf /etc/nightcopy.conf`
3. Open the config: `sudo nano /etc/nightcopy.conf`, or whichever editor you prefer.
4. Set `SOURCE` to the folder you want copied, and `DEST` to a folder on the second drive. DO NOT SWAP THESE. Anything in `DEST` that isn't in `SOURCE` gets deleted.
5. Do a test run: `sudo nightcopy --dry-run`. It lists what it would copy and changes nothing.
6. Copy the timer into place: `sudo cp nightcopy.service nightcopy.timer /etc/systemd/system/`
7. Turn it on: `sudo systemctl enable --now nightcopy.timer`

Now nightcopy runs every night at 3 AM, and `DEST` stays a copy of `SOURCE`. To change the time, edit `nightcopy.timer`.

## More

* [CHANGELOG.md](CHANGELOG.md): what changed in each update
* [maintenance.md](maintenance.md): what to check every couple of months

## License

MIT. The full text is in [LICENSE](LICENSE).
```

### Rules

1. The first sentence says what the project does and who it's for.
2. List everything the reader needs before the first step.
3. Number the steps. One action each, with the command in the step.
4. If a step isn't obvious, say why in a few words.
5. Point out what differs between systems, like a network port that could be `eth1` or `enp0s3`.
6. Put a warning in the step it applies to. Save all caps for the one thing that loses data or breaks everything.
7. End the steps with what the reader has now, so they know it worked.
8. If the project has releases, add a "Making a release" section with the exact steps.
9. Link to `CHANGELOG.md` and `maintenance.md`. Don't repeat what's in them.
10. Leave out anything that doesn't help someone use the project, like badges and empty sections.

## CHANGELOG.md

Every update gets a date, a short description and a list of what changed. If the update is also a release, it gets a version too. Any entry can be pasted straight into a GitHub release.

### Layout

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
* `2027.08.01` had no build of its own. It shipped in `v1.1.0`, the next full release above it.

### Rules

#### File

1. The file is named `CHANGELOG.md` and sits in the top folder of the project.
2. The newest entry goes first.
3. Every update gets its own entry, whether it is a release or not. Two updates on the same day are two entries. The one exception is tweaks to a test release, covered below.

#### Header

4. A release is `## date - version - description`. An update that isn't a release is `## date - description`. A release can also end with a link to its page on GitHub, covered under Links.
5. The parts are split by a hyphen with a space on each side. Don't use that inside the description, since it would look like another part.
6. The date is `YYYY.MM.DD`, the day the update went into the repo.
7. The version matches the git tag exactly. If the tag is `v1.1.0`, write `v1.1.0`. Use whichever numbering scheme you like.
8. The description is a few plain words. Separate topics with commas.

#### Versions

9. Not every update is a release. Only add a version when you're putting out a build or a tagged release.
10. A full release includes every entry below it, down to the previous full release. That covers updates without a version and test releases. If there's no full release above an entry, it isn't released yet.
11. If you release without any new changes and the newest entry has no version, add the version to that entry and leave its date alone.

#### Test releases

12. A test release adds `-rc` and a number to the end of the version, so the first test release for `v1.1.0` is `v1.1.0-rc1`. With the version first, tools can tell that `v1.1.0` is newer.
13. As long as a change belongs to that test release, add it as a bullet under that heading. Every change goes in, including a fix for something the test release itself broke. Don't start a new entry for each tweak.
14. If you add a bullet after the test release went out, end it with the date, so testers can see what's new. The date in the heading stays the same.
15. When it's ready, add a new entry on top for the full release, with the release date. Only list what isn't already in an entry below it. If nothing changed since the test release, write `* No changes since v1.1.0-rc1.`
16. Never turn the test release's heading into the full release. It stays as a record of what was tested and when.
17. If you put out another test build under a new tag, like `v1.1.0-rc2`, it gets a new entry on top too, with only what's new in it.
18. If you give up on a test release, leave its entry where it is. If you take any of its changes back out, say so in the next entry.

Here's a test release that became a full release:

```markdown
## 2027.10.02 - v1.1.0 - UX overhaul, security patches

* Fixed the missing font.
* Fixed the missing buttons.

Why: These were the last problems found in testing.

## 2027.09.20 - v1.1.0-rc1 - UX overhaul, security patches

* Fixed the blank settings page.
* Fixed the blank menu option.
* Fixed the wrong artwork showing up. - 2027.09.24

Why: Half the settings could not be reached.

## 2027.06.01 - v1.0.0 - First release
```

Everything above `v1.0.0` is in `v1.1.0`. That's all five fixes, and none of them had to be written twice.

#### Changes

19. Write one flat list, one change per bullet, using `*`.
20. Start each bullet with a plain verb: Added, Changed, Fixed, Removed.
21. Four labels replace the plain start when they apply. They go at the top of the list, in this order:
    * `PULLED:` the release was taken down. Say why, and what to use instead.
    * `BREAKING:` something that used to work won't. Say what broke and what to do about it. Removing something people used counts.
    * `SECURITY:` a security hole was fixed.
    * `DEPRECATED:` something still works but will be removed. Say what replaces it.
22. Write for the person using the software. Don't paste in commit logs.
23. Internal work goes in only if it's big or someone would notice it.
24. End the entry with `Why:` and the reason for the update. One sentence is enough.

#### Old entries

25. Fix mistakes in old entries, but never delete an entry.
26. If you pull a release, keep its entry. Add `[PULLED]` after the description and a `PULLED:` bullet at the top of the list:

    ```markdown
    ## 2027.10.01 - v1.1.0 - UX overhaul, security patches [PULLED]

    * PULLED: Deletes saved settings on first launch. Use v1.2.0 instead.
    ```

#### Links

27. Write links as full URLs inside the entry. Relative links and link lists at the bottom of the file break when you paste an entry somewhere else.
28. If a release is on GitHub, you can end its header with a link to it. This is optional, and it works for test releases too. If the release gets deleted from GitHub, remove the link and keep the entry:

    ```markdown
    ## 2027.10.02 - v1.1.0 - UX overhaul, security patches - Release [here](https://github.com/USER/PROJECT/releases/tag/v1.1.0)
    ```

    Put in your own `USER` and `PROJECT`. The last part of the address is the tag, so it has to match the version in the header.

### GitHub releases

1. Set the tag to the version: `v1.1.0`
2. Set the title to the header without the date or the link: `v1.1.0 - UX overhaul, security patches`
3. Paste in everything under that header as the notes.
4. Paste in every entry below it too, headers included, down to the previous full release. Stop there, since everything from that point down has already shipped.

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

For a test release like `v1.1.0-rc1`, do the same thing with these differences:

1. Mark it as a pre-release, so GitHub doesn't show it as the latest version.
2. If you replace the files with a newer build, paste the updated entry into the notes too. The dates on the bullets show testers what's new.
3. When it's ready, publish `v1.1.0` as a new release with its own tag, and leave the test release as it is.

## maintenance.md

Software breaks even when nobody touches it. A dependency drops an option, a link dies, a drive fills up. `maintenance.md` is the list of things to check every couple of months so you find those before your users do.

It's also for your own memory. Imagine opening the project a year from now with no idea how it works. You shouldn't have to read the code to find out if it's healthy.

Each kind of information has one place:

* Something you do once, like installing: `README.md`
* Something you do again and again, like checking and updating: `maintenance.md`
* Something you already did: `CHANGELOG.md`

This repo's own [maintenance.md](maintenance.md) is a working example for a project with no code. Here's one for a project that has some:

### Layout

```markdown
# Maintenance

How to check nightcopy every couple of months.

Last checked: 2027.10.01

## What can go stale

* The rsync options in `nightcopy.sh`. If rsync drops one, every copy fails.
* The drive path in `/etc/nightcopy.conf`. It changes if you replace the drive.
* Free space on the backup drive.

## Every couple of months

1. Check the last run: `systemctl status nightcopy.service`. You want to see `status=0/SUCCESS`.
2. Check that the timer is on: `systemctl list-timers nightcopy.timer`. There should be a date under NEXT.
3. Open a few recent files from the backup drive. They should open and match the originals.
4. Check free space: `df -h /mnt/backup`. If it's over 90% full, get a bigger drive or copy less.
5. Update rsync with your package manager.
6. Do a test run with the new rsync: `sudo nightcopy --dry-run`. It should finish with no errors.
7. Change the "Last checked" date at the top.

## If something is wrong

* The last run failed: read the log with `journalctl -u nightcopy.service`. The error is near the bottom.
* The drive isn't mounted: `findmnt /mnt/backup` prints nothing. Mount it, then run `sudo systemctl start nightcopy.service`.
* rsync says "unknown option": look the option up in `man rsync` and replace it in `nightcopy.sh`.

## When you change something

1. Do a test run: `sudo nightcopy --dry-run`
2. Add an entry to `CHANGELOG.md`.
```

### Rules

1. The file is named `maintenance.md` and sits in the top folder of the project.
2. Write it for someone who has forgotten how the project works.
3. Put a "Last checked" date near the top, as `YYYY.MM.DD`. Change it every time you go through the list, even if nothing needed fixing. If nobody has done the checks yet, write "not yet".
4. List what can go stale, where it lives, and what breaks when it does.
5. Number the checks. One action each, with the command.
6. Every check says what a good result looks like. Without that, nobody can tell if it passed.
7. Every problem you list comes with a fix.
8. Keep the list short enough that you'll really do it. If you skip the same check every time, cut it or automate it.
9. Never put passwords, keys or private addresses in it.
10. If a check leads to a change, add an entry to `CHANGELOG.md`. A check that changes nothing only gets the new date.

## Using an AI assistant

An assistant can't know whether you're about to put out a build, so it has to ask. Paste this into its instructions:

```text
Every project has a README.md, a CHANGELOG.md and a maintenance.md. Follow the
rules for all three here: https://github.com/NullAngst/Better_Changelogs

Every update you make goes in CHANGELOG.md. Before you write anything there, ask
me if this update is a full release, a test release, or not a build.

* Full release: add a new entry on top with the next version number, following
  the numbering already used in the file. Only list what isn't already in an
  entry below it. Never turn a test release's heading into the full release.
  The full release after v1.1.0-rc1 is v1.1.0.
* Test release: same as above, with -rc and a number at the end, like
  v1.1.0-rc1. The next test build of the same version is v1.1.0-rc2. If I'm
  still on the same test release, add bullets to its entry instead of starting
  a new one.
* Not a build: add an entry without a version. If there's an open test release,
  ask me if this update is part of it. If it is, add to that entry instead.

Log every change to a test release as a bullet under its heading. End bullets
added after it went out with the date, like this: "* Fixed the menu. - 2027.09.24"

If the project is on GitHub, end the heading of every full and test release with
a link to it: " - Release [here](https://github.com/USER/PROJECT/releases/tag/TAG)"
If a release was deleted from GitHub, remove its link and keep the entry.

If it isn't clear what the next number is, ask me.
Never guess, and never add a version I haven't confirmed.

If the update changes how the project is installed or used, update README.md.
If it changes what can go stale or how to check it, update maintenance.md.
Don't change the "Last checked" date unless the checks were really done.
```

## Credit

[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) by Olivier Lacan was the starting point for the changelog format. It's a good standard. This one keeps the update history by date, uses one flat list in place of a section per type of change, and gives the reason for every update.

## License

Better Changelogs by [NullAngst](https://github.com/NullAngst) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can copy, translate and change this standard, including commercially, as long as you give credit, link the license and say what you changed. The full text is in [LICENSE](LICENSE).

The files in your own project are yours. You don't owe credit for following these rules, for starting from anything in `templates`, or for using the assistant instructions above. The `Format:` line in the changelog is optional, but it helps readers look up the rules.
