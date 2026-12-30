---
title: Bug in GNU Stow 2/3
date: 2024-03-09
lastmod: 2024-03-09
description: "Identify and troubleshoot bugs in GNU Stow: Part 2"
tags:
  - stow
  - free-software
draft: false
---

# Bug in GNU Stow (continuation)

This is a continuation of the log entry [Bug in GNU Stow 1/3](240308a-bug-on-gnu-stow.md).

## Getting some more history info

I compared the [diff on GitHub](https://github.com/aspiers/stow/compare/v2.2.2...v2.3.1) of the latest version (v2.3.1) and the previous major version, without the `--dotfiles` param (v2.2.2).

Then I checked a [thread](https://lists.gnu.org/archive/html/stow-devel/2011-11/msg00003.html) and some files, for my personal knowledge of the history and vision of this project:

- [AUTHORS](https://raw.githubusercontent.com/aspiers/stow/master/AUTHORS),
- [NEWS](https://raw.githubusercontent.com/aspiers/stow/master/NEWS),
- [README.md](https://raw.githubusercontent.com/aspiers/stow/master/README.md),
- [THANKS](https://raw.githubusercontent.com/aspiers/stow/master/THANKS) and
- [TODO](https://raw.githubusercontent.com/aspiers/stow/master/TODO)

## Retrieve code to play with

I [previously](/log/240308a-bug-on-gnu-stow/#check-source-code) cloned the original repo from [Savannah, GNU's forge](https://savannah.gnu.org/projects/stow). In addition, I forked the GitHub repo, aggregated everything in the same local git project and checked [INSTALL.md](https://raw.githubusercontent.com/aspiers/stow/master/INSTALL.md)

```
$ cd ~/Devel/GNU/stow
$ git remote add aspiers git@github.com:aspiers/stow.git
$ git remote add rmonin git@github.com:rmonin/stow.git
$ git remote -v                                         
aspiers git@github.com:aspiers/stow.git (fetch)
aspiers git@github.com:aspiers/stow.git (push)
origin  https://git.savannah.gnu.org/git/stow.git/ (fetch)
origin  https://git.savannah.gnu.org/git/stow.git/ (push)
rmonin  git@github.com:rmonin/stow.git (fetch)
rmonin  git@github.com:rmonin/stow.git (push)
```
