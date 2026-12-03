---
layout: note
title: "Git:  Unit 2 - What is Version Control?"
description: "What is version control?"
tags: [git, github, cert]
date: 2026-12-03
---

# Git Certification Notes:
## What is a Version Control System (VCS)?
A VCS is a program that tracks changes to a collection of files. It does two main things:
- **Time Travel**: Allows you to easily recall earlier versions of individual files or the entire project.
- **Collaboration**: Allows multiple team members to work on the same files at the same time without overwriting each other's work.

Note: Version control is a part of Software Configuration Management (SCM), but VCS can be used for anything, including books and online tutorials.

## Centralized vs. Distributed
This is a crucial distinction:
- **Centralized (e.g., SVN, Perforce)**: History is stored on a single central server.
    - The Problem: If the server goes down, you lose access to the project history. It is a single point of failure.
- **Distributed (Git)**: The complete history of the project is stored locally on your computer, as well as on a remote server.
    - The Benefit: You can work offline, commit locally, and sync when you get internet. If the remote server dies, your local copy is a perfect backup.

*Git is a distributed, free, open-source VCS created by Linus Torvalds (the creator of Linux).*

## Git Terminology (The Glossary)
This section is the cheat sheet. Also we do not have to memorize these, we just have to be aware.
- **Working Tree**: The actual files and folders you are currently working on.
- **Repository (Repo)**: The hidden .git folder that stores all the history, metadata, and time travel data.
- **Bare Repository**: A repo that isn't part of a working tree (usually used for servers/backups). Ends in .git.
- **Hash**: A unique digital fingerprint (usually SHA-1 or SHA-256) generated from the file's contents. If the file changes, the hash changes. If the timestamp changes but the hash doesn't, Git knows the file contents haven't changed.
- **Object**: The internal data structure of Git (Blob = file, Tree = directory, Commit = a version of the tree, Tag = metadata).
- **Commit**: The act of saving your changes to the repository. It's like taking a snapshot.
- **Branch**: A separate timeline of commits. It lets you experiment without breaking the main project.
    - main (or master): The default branch.
    - HEAD: A pointer that tells you which branch you are currently working on.
- **Remote**: A link to a repository hosted elsewhere (like GitHub).
- **origin**: The default name Git gives to the remote repo you cloned from.
- **Commands**: git is the main command; push or pull are subcommands. - or -- are options (e.g., --hard).

## Git vs. GitHub 
**N.B** -> This is a classic interview question. It is very important that we know the difference.
- **Git**: The underlying technology (the DVCS running on your computer).
    ![git picture](/assets/img/git-picture.png){: .writeup-image}

- **GitHub**: A cloud platform that hosts Git repositories and makes collaboration easier.
    ![github picture](/assets/img/github-picture.png){: .writeup-image} 
    - **GitHub Features**: Issues, Pull Requests, Actions (CI/CD), Codespaces, Copilot, Forks, Projects.

## The Command Line vs. GUI
- **GUI (Graphical User Interface)**: Tools like GitHub Desktop or VS Code are easy to look at, but they don't support all of Git's features.
- **Command Line**: It works the same on all operating systems and gives you 100% access to Git.
- **Rule of thumb**: GUIs are fine for simple commits, but if you get a weird error, you often have to drop into the command line to fix it.