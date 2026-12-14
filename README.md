# Rowdy Creators Setup Guide

A static guide that takes new Rowdy Creators members from a fresh laptop to a working VS Code setup, then through their first GitHub pull request. It is published at https://simonteague6.github.io/rc-setup-guide/.

## What it covers

`index.html` is the setup guide. On macOS it installs Xcode Command Line Tools and VS Code. On Windows it installs WSL/Ubuntu, Git, VS Code, and the WSL extension, then connects VS Code to Ubuntu. Both paths share the same VS Code walkthrough, clone the practice repo at [simonteague6/rc-first-pr-practice](https://github.com/simonteague6/rc-first-pr-practice), and link to Git resources.

`first-pr.html` is a checklist for setting up a GitHub account and SSH key, branching, adding `names/<github-username>.txt`, committing, pushing, opening a PR, and handling review feedback. The page saves progress in browser `localStorage`.

## Viewing the guide

Visit https://simonteague6.github.io/rc-setup-guide/, or open `index.html` and `first-pr.html` in a browser.

## Editing

There is no build step. `index.html` and `first-pr.html` are the source of truth, and GitHub Pages deploys the root of `main`.

- Keep installation links current.
- Test both the macOS and Windows paths after changes.
- Update `CONTEXT.md` and `PRD.md` if the structure or flow changes. Background decisions live in `docs/adr/`.

## Repo contents

| Path | Purpose |
| --- | --- |
| `index.html` | Main setup guide |
| `first-pr.html` | First pull request guide |
| `assets/` | Windows screenshots used by the guide |
| `CONTEXT.md` | How the site flow and deployment work |
| `PRD.md` | Goals and requirements |
| `docs/` | Research notes and architecture decision records |
