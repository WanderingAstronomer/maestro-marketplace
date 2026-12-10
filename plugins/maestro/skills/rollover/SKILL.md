---
name: rollover
description: Hand a Maestro's work to a fresh successor. Run it in a Maestro's own session, either for that Maestro's section alone, or for the whole workspace one section at a time. Every working session writes a handoff, the Maestro writes its own, the old sessions are archived, and a new Maestro starts whose first act is to verify what it inherited. Desktop-first; nothing to fill in. Use when the person says roll over, hand over, start fresh, or a Maestro has run for days, been compacted more than a couple of times, or caught itself contradicting its register.
---

# Rollover

The rules behind a rollover are in the Maestro doctrine at https://github.com/WanderingAstronomer/maestro-system:
- POSITIONS item 23;
- ONBOARDING's "Handing off";
- `templates/HANDOFF.md`, which is the form every handoff below takes.

Read those three first. This skill is the procedure, and it needs nothing filled in. You take every name, folder and
number from the workspace itself as you go.

**Whose word this is.** The person starts a rollover by asking for it in the Maestro's own session, by typing or by
running this skill. That is their word for the whole piece: collecting handoffs, archiving this Maestro's sessions,
and starting the successor. It is not a word for anything else. A rollover never sends anything outward, publishes,
deletes, spends or deploys.

## 0. Which rollover, and is now a good moment?

Read the clock, then read `maestro/PLAN.md`. Its head names this Maestro and the section or workspace it keeps. Then
decide which rollover this is:
- **One section.** This Maestro keeps one section, and the person asked to roll that section over. This is the
  default.
- **The whole workspace.** The person asked for the whole workspace, and the workspace has several section Maestros.
  Do steps 1 to 5 for this Maestro's own section first. Then tell the person, in a short ordered list, which section
  Maestro to open next and what to type there ("roll this section over"). The app lets a session start other
  sessions only on a turn the person began, so each section's rollover runs in that section's own Maestro, on the
  person's word there. Where a top-level Maestro sits over the section Maestros, it rolls over last, after every
  section reports its successor running.

Tell the person in two or three lines what you checked:
- whether anything that can't be undone is in flight (a send, a publish, a push, a deploy, a payment);
- which of this Maestro's sessions are working, and on what;
- the state of the work, read from the sources this section has (its files, its accounts, and git if it has any).

If an irreversible act is in flight, stop and say so; the rollover waits until it is done. A session in the middle of
a piece finishes it or saves it first. If the moment is fine, go on without asking again.

## 1. Every working session writes its own handoff

List the sessions this Maestro started, from the app's own session list, not from a roster. Send each one that has
done work since the last rollover this message, once:

> Rollover. Stop at the next clean point: save what is finished, stop your runs, and remove anything throwaway you
> made. Then write your handoff to `maestro/rollover/` + today's date + `/` + your exact session title + `.md`, in the
> form of the Maestro doctrine's `templates/HANDOFF.md`. Put dated items first, earliest date first. Then end your
> turn. Invented data only. No secrets, account identifiers, or anyone's details beyond the person's rulings, which
> you cite by register number.

Wait for the files. Never poll: the app tells you when the sessions you started go idle. Check that every asked
session wrote one, and check two or three of each handoff's claims against the sources yourself. Ask again, once, for
anything missing, and name in your handover any session that never wrote one.

## 2. Write this Maestro's own handover

Write `maestro/HANDOVER-` + today's date + `.md` in the form of `templates/HANDOFF.md`, "The Maestro's handover".
Order its contents like this:

1. **Dated items first,** earliest date first: every deadline, appointment, renewal or promise with a date.
2. **Open questions, unanswered.** Every question waiting on the person, as it was asked, with its date and register
   number. Don't answer them, don't soften them, and don't drop any. The successor asks them again.
3. **Answers pending the person's confirmation.** Every founding answer or ruling in the register that was given by
   someone other than the person themselves: an installer, another session, a relayed message. List each one by
   register number, marked "pending the person's confirmation". The successor treats it as a restriction, not as a
   settled answer, until the person confirms it in their own words.
4. **Everything else the template asks for:** the ground truth with the time it was read, the order of work, the
   register's last entry number, the sensitivity declaration and where the "what may leave" table is, each money
   ceiling with its running count, how the person likes to be spoken to and what only they may do, every session's
   handoff by path, the Maestro's own calls the person hasn't seen yet, and what is switched off and must stay off.

Bring the plan up to the minute. Add a register entry recording the rollover: who asked, when, and which sessions
wrote handoffs. Where the section has git, commit the register, the plan, the handover and the handoffs, staging
those files by name. Pushing is not part of a rollover.

## 3. Archive this Maestro's sessions

Archive every session this Maestro started, once its handoff exists and nothing of its is running. Archiving deletes
nothing: the sessions move out of the sidebar and can be brought back. Never touch a session another Maestro
started, or one in another section or workspace. Leave every file, folder, branch and working copy where it is,
because the handoffs name them. Add the list of archived sessions to the rollover's register entry.

## 4. Start the successor

Rename this session by adding ", retired " and today's date to its title. Then start one fresh session in the same
folder and the same sidebar section, titled exactly as this one was before the rename. It runs on the most capable
model, at the effort the person last set for this Maestro. If the app won't start it on this turn, write its first
message to `maestro/rollover/` + today's date + `/NEW-MAESTRO-BRIEF.md`. Then tell the person to start a new session
in this folder and paste that file as its first message. The first message is:

> You are the new Maestro of the folder this session was started in, succeeding the Maestro that retired today.
> Before anything else, verify what you inherited. Read, in this order:
> 1. this folder's `CLAUDE.md`;
> 2. the Maestro doctrine's `ONBOARDING.md`, `POSITIONS.md` and `PRACTICE.md`, at
>    https://github.com/WanderingAstronomer/maestro-system;
> 3. the newest `maestro/HANDOVER-*.md`;
> 4. `maestro/PLAN.md`;
> 5. the register, from the handover's last entry number back to the start of anything the handover cites;
> 6. every file in the newest `maestro/rollover/` folder.
>
> Everything you inherit is unverified until you have checked it against the sources this folder has: its files, its
> accounts, and git if it has any. Write a short verification note into the plan: what you checked, what held, what
> didn't, and what you couldn't check. Every answer marked "pending the person's confirmation" stays a restriction,
> not a settled answer, until the person confirms it in their own words. Put your session id at the head of the plan.
> Then tell the person three things, briefly:
> - the dated items, earliest first;
> - the open questions, asked again exactly as they stand;
> - the answers waiting for their confirmation.
>
> Start no other session until the person has seen those and said go. From then on your own work is housekeeping: the
> register, the plan, cleanup. You build and solve nothing.

## 5. Hand over and step back

Tell the person in one line where the successor is: its title and its sidebar section. Then end your turn. Stay
unarchived until the successor confirms it has read the handover. After that, the person archives this retired
session, or tells the successor to.

## What a rollover never does

- It never sends, publishes, pushes, deploys, pays, or deletes anything of anyone's.
- It never carries a secret, an account identifier, or anyone's details into a handoff, a brief or a message.
- It never settles an open question or confirms a pending answer on the person's behalf.
- It never restarts paused work. A pause ends only on the person's word.
- It never touches another section's or another workspace's sessions.
- It never polls, never sets a timer, and never changes the app's permission or safety settings.
