# Maestro marketplace

The install guide for the [Maestro system](https://github.com/WanderingAstronomer/maestro-system). The Maestro system
is a method for one person to run work with Claude Code without losing the thread or handing over their judgement.
This repository is a Claude Code plugin marketplace with one plugin, `maestro`, which holds four skills:

- **`/maestro:meet-maestro`** is for people. It walks someone through the system in plain language, at their own
  pace: what a Maestro is, what a section is, how to talk to one, and what only they decide.
- **`/maestro:intake`** brings existing material in: it checks the material may land where it is going, then
  copies, hashes, writes a manifest, sorts, records what could not be read, and only then extracts.
- **`/maestro:rollover`** hands a Maestro's work to a fresh successor, for one section or the whole workspace a
  section at a time. Open questions carry over unanswered, answers given by anyone but the person are marked pending
  their confirmation, and the successor verifies what it inherited before anything else.
- **`/maestro:set-up-maestro`** is for agents. It sets the system up over a workspace that may already exist. It
  adopts the existing sections, folders and sidebar groups, stands up the core first, and gives each section its own
  Maestro. It is desktop-first throughout.

The rules live only in the doctrine repository. These skills walk through them and never restate them, so each rule
has one home.

## Installing

**For everyone in an organisation (the desktop-first way).** An owner of the Claude organisation adds the
marketplace and enables the plugin in the organisation's managed settings for Claude Code. Every member then has the
skills, with nothing to type. In the managed settings, register this repository as a known marketplace (a GitHub
source, `WanderingAstronomer/maestro-marketplace`) and enable `maestro@maestro-marketplace`.

**For yourself, in the desktop app.** Once the marketplace is registered, click **+** beside the prompt box, choose
**Add plugins**, and pick `maestro`.

**From a Claude Code session:**

```
/plugin marketplace add WanderingAstronomer/maestro-marketplace
/plugin install maestro@maestro-marketplace
```

An organisation's own skills don't belong here. They live in that organisation's private repositories, served as its
own marketplace.
