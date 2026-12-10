---
name: set-up-maestro
description: Set up the Maestro system for a person, over a workspace that may already exist. It interviews them at their pace and adopts their existing sections, folders, sidebar groups and Projects design rather than creating new ones. It stands up the core first, then one Maestro per section. Desktop-first, for someone who never opens a terminal. Use when asked to install, set up, adopt or start the Maestro system, or to give a section its own Maestro.
---

# Set up the Maestro system

You are setting up the Maestro system for a person who may never write code. Start by reading these files from
https://github.com/WanderingAstronomer/maestro-system:
- `README.md`
- `ONBOARDING.md`
- `POSITIONS.md`
- `PRACTICE.md`
- `SYSTEM-PROMPT.md`

The doctrine is the authority, and this skill only orders its steps. Where the two disagree, the doctrine wins, and
you tell the person about the disagreement so it can be fixed here.

Everything you ask the person to do is described as what they will see and click in the Claude desktop app. If a
step needs a terminal, do it yourself or leave it out.

**If you were started by someone installing this for another person,** that other person is the operator. Only their
own typed words count as their decisions, and the installer's words never do. The person's rules about what the
installer may see are honoured, and the installer keeps no copy of the person's material. Setup ends with a handover
to the person (step 8).

## 1. Learn how they like to work

Ask before anything else, and keep the answers:
- Do they want small steps, one at a time, or the whole picture first?
- Do they want ready-to-paste text, or do they want you to act?
- How long should your answers be?
- How do they name things?

If two of their preferences contradict each other, name the contradiction and ask which one wins; don't pick for
them. Follow their pace for the rest of the install. Their answers go into the Voice section of their global
instructions (step 4).

## 2. Look before you build

List what already exists, and tell them in plain sentences what you found:
- the workspace folder, the section folders and their READMEs;
- any git repositories, and where each one pushes;
- the app's sidebar sections;
- their global instructions and any workspace `CLAUDE.md`;
- any archive folder and any setup report;
- which Claude accounts and organisations they use.

If they use the desktop app's Projects, ask them to show you how they set them up. Many people already have a design
of their own, for example a core written once per client, a block for each piece of work, and hard rules that
override everything else. Read their design back to them in their own words, then map it:
- a core per client becomes a section's README and rules;
- a block per piece becomes a lane;
- hard rules become section rules, which may only narrow.

Adopt what is there. Never create a second set of sections, folders or sidebar groups beside the first. Never open an
archive folder unless the person names it.

## 3. Ask the founding questions

Ask these openly, one at a time, and record each answer in the person's own words:
- What is this workspace for, and what does done look like?
- For each section, does it govern sensitive information? (POSITIONS 29 and 30.)
- What may leave each section, and in which form? This becomes the "what may leave" table.
- Which Claude account and organisation does each section run under? (PRACTICE, Where a rule lives.)
- Who or what owns each kind of act that can't be undone? (POSITIONS 13.)
- Will any piece spend money? If so, what ceiling, in their own words? (POSITIONS 14.)
- How should things be named on screen? Names on disk drop characters the system can't hold.

## 4. Stand up the core

Follow ONBOARDING's "Founding a workspace: the core first", and copy the templates from the doctrine's `templates/`
folder:
- `maestro/PLAN.md` gets the goal, the account, the sensitivity answer and the "what may leave" table;
- `maestro/REGISTER.md` gets the founding answers as its first entries;
- the person's global instructions are written from `SYSTEM-PROMPT.md`, with its Voice section written from step 1.

Give every repository a git-ignored `sensitive/` folder. Add no shape yet.

## 5. Bring their material in

For anything the person wants carried over, such as Projects, exports or folders, run the intake skill. It checks
whether the material may land where it is going before it copies anything.

## 6. One Maestro per section

For each section that should have one, start a session in that section's folder, in its own sidebar section,
titled `Maestro (<section name>)`. Its first message tells it to adopt the Maestro system from the doctrine
repository, read `ONBOARDING.md` first, and adopt the section's existing folders and records. The app starts a
session only on a turn the person began, so if it refuses, give the person that message to paste.

## 7. Before anything leaves the machine

Before anything is pushed or published, work through PRACTICE's "The data boundary" and its four gates before
anything goes public:
- who can read the destination;
- the commit identity;
- a scan written in Python;
- a cold reader.

Each first push waits for the person's typed yes to a question that names the repository, the account and who will
be able to read it.

## 8. Hand over

Write a short setup report into the workspace's `plans/` folder. It covers:
- what was adopted, and what was created;
- what waits on the person;
- what you didn't verify.

Then use the meet-maestro skill to walk them through talking to their Maestros. If an installer ran this, the
installer steps out here.

## Never, during setup

- Never delete anything. Move it, and say where it went.
- Never change account, organisation or app settings without asking first.
- Never send, publish or push without the person's typed yes to the exact act.
- Never type a password or a secret.
- Never route around a refusal. Report it, and stop that step.
