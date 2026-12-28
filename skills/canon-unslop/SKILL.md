---
name: canon-unslop
description: Runs the canon skill and then the unslop skill on one page, module, or flow, so the screen is first rebuilt from the project's bible and then polished. Use when the user runs /canon-unslop, or asks for canon and unslop together. A request for only one of them goes to that skill.
argument-hint: "[page, module, or flow] [what is wrong with it]"
---

# Canon, then unslop

One target goes through two skills, in this order:

1. **canon** settles the **substance**: what is on the screen, what it says, what comes first, and what waits until something is opened.
2. **unslop** settles the **finish**: spacing, color, type, alignment, and detail.

Substance is always settled first, for the whole screen and later for every small fix.

Each skill runs by its own instructions. This one holds only what falls between them: the setup, what wins when they disagree, the handoff, and the checks that neither makes alone.

Before starting, confirm that both skills are available: `canon` and `unslop` (`unslop:unslop` when installed as a plugin). If one is missing, say which and stop, because a version of it from memory is not the skill. unslop is by Damir Sokolovsky ([heydamir/unslop](https://github.com/heydamir/unslop)) and installs with `claude plugin install unslop --marketplace heydamir/unslop`.

The run stops for the user three times: at canon's plan, at the handoff, and to ask whether the design is settled.

## What wins

When instructions pull apart, the higher one holds:

1. What the user has said in this run
2. The canon document, then the project's own rules, components, and design system
3. This skill's steps, where they add to or replace one of the two skills' own
4. The canon skill
5. The unslop skill

For unslop, that means:

- **canon's edge holds.** The app's shell, navigation, and other shared parts stay as they are, and what is wrong with them goes in the report.
- **What canon settled stays settled.** The elements, their order, what is on the face, and the layout the user approved are its starting point. Something too loud gets quieter. Taking it off the screen is a cut, and needs the yes that canon asks for.
- **New elements are offers.** A moment, a visual, or a signature detail that isn't already on the screen goes to the user as an extra, and is built on a yes.
- **The project's look comes first.** A brand, a design system, a small component library, or a set of matching screens all count as one. Fix inside its fonts, colors, and components, and use unslop's own values only for what it leaves open. When the project has no look at all, unslop sets it, from the brief's person, moment, and job.
- **Words** change only where the screen owns the text, and follow the canon's voice.
- **Seeing every state comes before unslop's limit of three renders.** One capture of the whole state list counts as one render.

## 1. Set up

- **The target's repo.** Resolve the request to a repo and a route or file first, since the target may live outside the folder the session started in. Go no further into it: canon writes its brief before it looks at the screen.
- **A place to work.** Use a branch of its own, in a worktree when the main checkout is in use or has uncommitted work. If that uncommitted work touches the target, ask which version to start from.
- **A preview beside the original.** Run the new version on a free port and leave the user's own running, so they can compare the two. `view` in `canon.yaml` or the project's agent docs say how to start it. Find out what data and server it uses. If the data is shared or live, every button is real: block writes in your scripts and tests, and tell the user before they click. If the server is shared, load pages one or two at a time. Two ports on one host share cookies, so signing in on the preview can sign the user out of the original.
- **A notes file,** in your scratch folder and outside the repo. It carries what the second skill and a summarized conversation would otherwise lose. Start it with the request in the user's words, the target, and the preview's address. Add decisions as they are made, and reread it at the start of each step.

Done when the preview opens on its own port and the notes file exists.

## 2. Canon

Invoke `canon` with the user's request as they put it, including the complaint and any document they named. Follow it from its first step through its check, with these changes. Its gate stays, with one line added: whether you may commit on the branch after each skill.

- **Write the state list when it studies the current screen.** The list names everything that will be judged from here on: the face with real data; one opened item of *each kind* the data has, and the longest one; empty, loading, and failed; and a role that can look but not act. Give each state one row at the main size. Then add the face and one opened item in the other theme, on the narrowest phone, and on a desktop. Capture each row now as the "before", and save the data it showed, so that later captures compare like with like and the empty and failed states can be faked from it.
- **Check every row, not only the face.** The five-second test stops at what shows unopened, so opened items get a test of their own: what to do comes first, with its evidence beside it and every action in one row after that; nothing repeats the line that was opened; and each value sits close to its label. An item that opens on a page of its own may be outside the edge, so settle that at the gate.
- **Hold the test suite.** Run the types and any quick guard now. Tests that assert on words and layout wait for step 5, when the design has stopped moving.
- **Put the report in the notes** instead of sending it. Record the brief, the approved sketch, the user's answers, what was cut, and the open questions there, and go on to step 3.

If canon finds that the screen already matches, note it and go on. If it stops because there is no document to work from, pass that on, and offer unslop alone.

Done when every row passes canon's check, or is listed as unseen with the reason, and the notes hold the brief.

## 3. The handoff

**Make a checkpoint,** so that the finish can be undone without losing the substance. Commit on the branch if the user has agreed to commits. Otherwise save a diff next to the notes, new files included, which a plain `git diff` leaves out.

Invoke `unslop` on the same target, within **What wins**. Do its audit over the whole state list and set its direction, without editing yet. Then stop, with one message that covers both skills in this order:

1. The preview's address, and what canon changed, with anything lost first
2. unslop's findings, each with its fix
3. The direction, in its five lines
4. Extras it would add, saying that a plain yes leaves them out
5. One question: whether to go ahead

This is the user's first look at the rebuilt screen, and it takes the place of unslop's own wait. If they come back with changes, take them through **Feedback** and refresh the audit where the screen moved.

If the user asked for the whole run without stops, send the message as an update and go on, leaving the extras out.

Done when the user has said yes to the direction.

## 4. Unslop

Run its passes, then check the final screen against both skills:

1. **Finish.** Every finding from the audit is fixed, in every row of the state list.
2. **Substance.** Set each row beside its checkpoint version. Every element, action, and state is still there, and each line of the brief still holds.
3. **Fresh eyes.** Run the five-second test again on the final face, with a new reader. Give the same reader an opened item, and ask what they would do and what slowed them down.

Send the preview's address and a few lines on what changed, and ask whether the design is settled.

Done when all three checks pass and the user has the preview.

## Feedback

Take every comment through the same order, on just the part it names: substance first, then finish. "Messy" or "hard to read" is often both, with pieces that repeat each other and spacing that hides how they group.

- **Substance:** does each piece earn its place here, and is it said once? Moving, merging, or putting a piece one step in is your call. Taking it off the screen is a cut and needs a yes, even when it only repeats something, and text the project shows as sent stays as sent.
- **Finish:** run only the unslop passes that the comment touches.

Look for the same fault in the other rows of the state list, and fix it there too. Add what the user decided to the notes. If it would hold for other screens, offer it for `canon.yaml`.

## 5. Finish the run

Once the user is happy with the design, or straight away in a run without stops:

- Update the tests that asserted on the old screen, then run the project's types, lint, tests, and design checks.
- Compare other screens that use a shared part you changed with their originals.
- Update docs that describe the old screen. The canon stays read-only, so where it describes the old screen, say so in the report.

Then send one report in canon's order, with unslop's direction and changes in a few lines of their own. Name anything that was not run or not seen, and say where the branch, the preview, and any uncommitted work are.
