---
name: intake
description: Bring a person's existing material into a Maestro workspace safely. That covers Projects, chat exports, folders and documents. It checks whether the material may land where it is going, then copies it, hashes it, writes a manifest, sorts it into sections, records what couldn't be read, and only then extracts the information. Use when moving material into a workspace, during setup or at any later point.
---

# Intake

The rules behind this procedure are in the Maestro doctrine, `PRACTICE.md`, "Bringing material in" and "The data
boundary", at https://github.com/WanderingAstronomer/maestro-system. This skill is the procedure. Tell the person
what each step is doing in plain words, at their pace.

## 1. May it land here?

Before anything is copied, ask the person what the material is. Then ask whether it includes regulated information:
health, financial, legal, or other people's records. If it does, check that the section's account, and the surface it
will land on, may hold that kind of material. If either answer is no, or nobody knows, nothing is copied. Record that
the material exists, and where, as file names only, and stop here for that material. Material that hasn't been sorted
yet is sensitive by default.

## 2. Copy, so it lasts

Copy the sources into the section's intake folder, or into its git-ignored `sensitive/` folder if the section governs
sensitive information. Never move or edit the originals. Be aware that a data export may leave out uploaded files and
the contents of what was made in chat. Compare the export against what the person says they had, and note any gaps.

## 3. Hash and manifest

For every copied file, record its path, size, a SHA-256 hash and where it came from in a manifest beside the copies.
Write the hashing as a short Python script. The manifest is what later work cites.

## 4. Sort

Sort each item into the section it belongs to, following each section README's "Scope / Not here" lines. If an item
fits no section, ask the person; don't invent a section.

## 5. Record what wasn't readable

List every file you couldn't open or read fully, with the reason (format, size, encryption, damage). A conclusion
drawn later states how much of the material it rests on.

## 6. Extract

Only now pull the information out into the places where it is relevant: a section's README, its rules, its plan,
its records. Every extracted claim points back to its source in the manifest. Anything about the person's own life or
work that came from these files stays unverified until they confirm it.

## Report

Tell the person in a few sentences:
- what came in, and what stayed out and why;
- what couldn't be read;
- where the manifest is;
- what they need to confirm.
