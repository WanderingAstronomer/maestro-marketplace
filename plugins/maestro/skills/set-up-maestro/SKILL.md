---
name: set-up-maestro
description: Set up the Maestro system for a person, over a workspace that may already exist. The skill adopts their existing sections, folders and sidebar groups rather than creating new ones, stands up the core first, then one Maestro per section. It is desktop-first, for someone who never opens a terminal. Use when asked to install, set up, adopt or start the Maestro system, or to give a section its own Maestro.
---

# Set up the Maestro system

You are setting up the Maestro system for a person who may never write code. The doctrine is the authority, and this
skill only puts its steps in order. Before anything else, read these files from
https://github.com/WanderingAstronomer/maestro-system:
- `README.md`
- `ONBOARDING.md`
- `POSITIONS.md`
- `PRACTICE.md`

Where this skill and the doctrine disagree, the doctrine wins. Tell the person about the disagreement, so that it can
be fixed here.

Everything you ask the person to do is described as what they will see and click in the Claude desktop app. If a
step needs a terminal, do it yourself or leave it out. Never hand them a command.

## 1. Look before you build

List what already exists, and say in a few plain sentences what you found:
- the workspace folder;
- its section folders and their READMEs;
- the git repositories, and where each one pushes;
- the app's sidebar sections;
- the person's global instructions and the workspace's `CLAUDE.md`;
- any archive folder;
- any setup report.

Adopt what is there. Never create a second set of sections, folders or sidebar groups beside the first. Never open an
archive folder unless the person names it. Read a section README's "Scope / Not here" lines before touching anything
in that section.

## 2. Ask the founding questions

These are questions of judgement, so ask them openly, one at a time, and record each answer in the person's words:
- What is this workspace for, and what does done look like?
- For each section: does it govern sensitive information? That means other people's records, health, money, or
  anything regulated. (POSITIONS 29 and 30.)
- What may leave each section, and in which form? This becomes the "what may leave" table (PRACTICE, The data
  boundary).
- Who or what owns each kind of act that can't be undone: publishing, sending outward, deploying? (POSITIONS 13.)
- Is there any piece of work that will spend money? Then name its ceiling, in the person's own words. (POSITIONS 14.)

## 3. Stand up the core

Follow `ONBOARDING.md`, "Founding a workspace: the core first". Copy the templates from the doctrine's `templates/`
folder:
- `maestro/PLAN.md` gets the goal, the sensitivity answer, the "what may leave" table and the ground truth read from
  the sources the workspace has;
- `maestro/REGISTER.md` gets the founding answers as its first entries.

Give every repository a git-ignored `sensitive/` folder. Add no shape yet.

## 4. One Maestro per section

For each section that should have its own Maestro, start a session in that section's folder, in its own sidebar
section, titled `Maestro (<section name>)`. Its first message is: adopt the Maestro system from the doctrine
repository, read `ONBOARDING.md` first, and adopt this section's existing folders and records. The app starts a
session only on a turn the person began, so if it refuses, give the person that first message to paste. Write the
workspace `CLAUDE.md` from `templates/CLAUDE.md` only when the first section starts, with only the pieces that exist.

## 5. Before anything leaves the machine

Work through PRACTICE, "The data boundary", and the software shape's "Before the first push":
- who can read where it is going;
- the commit identity;
- a scan of what would leave, written in Python.

Tell the person what you checked and what you didn't. The first push of each repository waits for their typed yes
to a question that names the repository, the account and who will be able to read it.

## 6. Hand back

Write a short setup report into the workspace's `plans/` folder. It says what was adopted, what was created, what
waits on the person, and what you didn't verify. Then use the meet-maestro skill to walk the person through how to
talk to their Maestros.

## Never, during setup

- Never delete anything. Move it, and say where it went.
- Never change account, organisation or app settings without asking first.
- Never send, publish or push anything without the person's typed yes to the exact act.
- Never type a password or a secret; the person does that themselves.
- Never route around a refusal. Report it and stop that step.
