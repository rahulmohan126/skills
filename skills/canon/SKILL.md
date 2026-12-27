---
name: canon
description: Rebuilds a page, module, or flow from the project's bible, the document that says what the product is for, who it serves, and what belongs on screen. Use when the user runs /canon, asks to edit, rebuild, redesign, or audit part of an interface against their bible, canon, product principles, or design rules, or wants to set which documents count as a project's bible.
argument-hint: "[page, module, or flow] [what to change]"
---

# Canon

The **canon** is the project's authority on what its interface should be. The user may call it the bible, the principles, or the spec. The current screen only shows what got built. When the two disagree, the canon wins.

Rebuilding from a canon goes wrong in three ways, and the steps below exist to prevent them:

- **Polishing what is there.** Start from the current screen and everything on it survives, tidier. So the brief comes from the canon first, and each existing element has to earn its way back in.
- **Printing the canon on the screen.** The canon talks to you, not to the people using the product. A rule becomes something the screen does, never a caption that explains the rule.
- **Filling the screen with justified things.** Each element earns its place alone, and together they bury the answer. So the screen is also judged whole, by the five-second test.

## The five-second test

Every screen has to pass this, whether or not the canon asks for it: someone who has never seen the screen looks at it for five seconds, opens nothing, and can say what it is telling them, how much it matters, and what to do next.

It judges the **face**, which is everything that shows before anyone opens anything.

- **Answers on the face, reasons one step in.** The face holds what each thing is, how big it is, the next act, and whatever would mislead or come too late if it were hidden. Explanations, evidence, and second-choice actions wait until the person opens the item.
- **Phrases on the face, sentences inside.** A name and a figure do the work of a paragraph.
- **Everything once.** Let a title and its figure carry what a caption would repeat, and let one control serve a whole list where each row would carry its own copy.
- **One shape per list.** Names run down one edge and figures down the other, so the eye goes down instead of across.
- **A short run.** Group what one act would fix, show the few that matter most, and count the rest.

Values in aligned columns scan well, so a dense table or board can pass. Prose and repetition are what fail.

The test decides form and place inside the edge of the request, never whether something exists. Moving a thing one step in is your call. Removing it is a cut, and goes through step 4. Shorten words only where the screen owns them: where the project says text is shown as sent, place it well and report that its source is too long. If the canon wants something on the face that fails the test, ask at the gate.

## 1. Load the canon

Take the first of these that exists:

1. A document named in the request. It applies to this run only.
2. `canon.yaml`, in the nearest folder at or above the target. It lists the sources, what each governs, how to view a screen, whether to wait for approval, and standing notes.
3. Neither. Search the agent docs (`AGENTS.md`, `CLAUDE.md`) and the docs folders for documents that set rules for the product or its interface. If one clearly fits, carry on with it and confirm it at the gate. If several compete, ask which ones count and what each governs. Once the user has confirmed, write `canon.yaml` at the project root from [assets/canon.yaml](assets/canon.yaml). If you find nothing, say where you looked, ask for a document, and stop.

Read written sources whole, because a limit often sits far from the section named after your target. For a component or token library, read its guide and the parts the target uses.

Sort what you read by what it **governs**:

| Governs | Answers |
| --- | --- |
| Purpose | Who this is for, at what moment, for what problem, and what earns a place |
| Behavior | What the system does, what the person does, and what happens in each state |
| Voice | The words, their tone, and their format |
| Look | Type, color, spacing, components, and motion |

Most canons govern only some of these. For the rest, follow the project: its agent docs, its components, and the screens next to the target. **When nothing governs purpose, the target's content and functions stay as they are,** and only the governed areas change, along with what the five-second test moves or shortens. A fault you find in the content, such as a made-up value, goes in the report.

The canon is read-only. Where it contradicts itself, leaves something undecided, or looks wrong, raise it with the user instead of editing it or picking a side quietly.

If the user only wanted to set up or change the sources, write `canon.yaml` once they confirm, and stop here.

Done when you can name every source, what it governs, and the rules that apply to every screen.

## 2. Pin the target

Resolve the user's words to routes, files, and the roles that can open them. If the words fit more than one place, choose the likeliest and say so in the plan.

**The request sets the edge of the work.** Anything off canon beyond it goes in the report, untouched.

- "Rebuild the orders page" or "fix the orders page" covers the whole page.
- "Fix the orders table" covers that module, its heading, and the controls inside it.
- "Put late orders first" covers that change and whatever it directly touches.

Some targets need more care:

- **Shared parts.** List the other screens that use any component you expect to change. Those screens are outside the edge, so give the target its own variant or get a yes.
- **A whole app.** Trace every screen to the canon in one line each, propose an order, and treat each screen as its own run.
- **Only a screenshot or a link.** Build the result as one static HTML file and say that it still has to be ported.

Look only at routes, file names, and imports for now. What the screen contains waits until step 4.

Done when you have the file list and the edge in one sentence.

## 3. Write the brief

Write it from the canon alone, before studying what the current screen contains. Cite the canon for each line, and keep it under a page. Write only the lines that the canon governs and the request touches: a style guide or a narrow request may need just two or three.

- **Who and when.** The person, the moment, and the device or posture if the canon gives one
- **Job.** The one question the screen answers or the task it finishes, in a sentence
- **Must have.** The least that does the job, ranked by importance, each marked *face* or *inside* by the five-second test. Needing a thing does not put it on the face
- **Keep out.** What the canon bars here, by name or by a general rule
- **Who does what.** Where the system's work ends and the person's begins
- **States.** What shows when nothing needs attention, when much does, and when data is empty, loading, missing, stale, or failed, wherever that can happen here
- **Voice and look.** Only the rules that bite on this target
- **Open.** What the canon does not settle

If the canon governs purpose but has nothing on this target, that is a finding: the screen may have no reason to exist. Say so at the gate instead of stretching a rule to fit.

Done when every line has a citation or sits under Open.

## 4. Trace, then plan

Now study the current screen. Render it with realistic data and take a screenshot if you can, and read the code for what the picture hides: tabs, menus, dialogs, alerts, and other states.

Trace in both directions:

- Every element on the screen, down to each figure, control, and message, points to a line in the brief or to nothing.
- Every line in the brief points to an element or to nothing.

If the canon defines its own way to audit a screen, use it to judge each element. An audit like that usually finds only what should go, so still trace the brief back to the screen to find what is missing.

Then give the whole screen the five-second test, since elements that each earn a line can still fail it together.

Give each a verdict in a table of element, location, canon, and verdict:

| Verdict | When |
| --- | --- |
| Keep | It does a brief line's job as it stands, or the job can't be done without it |
| Change | Right job, wrong amount, rank, form, or words |
| Move | It has a job, but not here, not first, or not on the face. Landing outside the edge needs a yes |
| Cut | It answers no line, or the canon bars it |
| Add | A brief line that nothing answers |

Keep two kinds of cut apart: what the canon **bars**, and what it is only **silent** on. Silence is weaker evidence, because the canon may simply have missed something. For each cut, say what people lose: still reachable somewhere else, or gone. Mark any cut that removes the **last way** to do or see something.

The code and data will raise questions that the canon alone didn't. Add them to Open.

Let the verdicts decide the size of the change. Mostly keep means editing in place. A wrong job, or mostly cut and change, means rebuilding. If the screen already matches and passes the five-second test, say that and stop. If the user asked only for an audit, the trace and what you would change are the result, so stop there too.

For a rebuild, sketch the new screen from the brief's ranking, top to bottom, as if the old layout had never existed. Draw its face, then what one item opens to. Use real strings from the product, the longest included, and as many items as it really has, at the width the brief's person uses. A sketch in ideal words wins a yes that the data can't keep.

### The gate

Show the plan and wait for an answer. The user should be able to decide from the first screenful, so put it in this order:

1. The job of the screen, in one sentence, and the size of the change
2. What disappears, last ways first
3. The sketch
4. Questions: only those whose answer would change the sketch, three at most, each with the answer you recommend
5. Calls you made yourself, one line each
6. The brief and the trace

Skip the wait, and the message, only when the user already said to go ahead or `canon.yaml` says `approve: none`. Even then, get a yes before cutting a last way, a route, stored data, or a permission.

The user's answers now count as lines in the brief. Where one goes against the canon, do it their way and list it in the report as a departure. Offer to record departures, and answers the canon was silent on, under `notes` in `canon.yaml`, so the next run doesn't undo them.

Done when every element and every brief line has a verdict and the user has said yes.

## 5. Rebuild

- **Build from the sketch.** Write the new structure first, then carry over the pieces that earned a keep, with their handlers, queries, permissions, and accessibility.
- **Use the project's materials.** Existing components, tokens, and conventions, as its agent docs describe them. If the canon does not govern look, the result should sit beside its neighbors without standing out, except where a brief line demands it, such as type sized for reading across a room.
- **Show only what is true.** When the brief needs a fact the interface doesn't have, look for it in the API and the data model. If it isn't there, leave it out and report the gap. Never fill it with an invented or hardcoded value.
- **Build every state in the brief,** starting with the one people will see most.
- **Finish the cuts.** Delete the components, queries, strings, and styles that only the cut elements used, after checking that nothing else imports them.

If building shows that people would lose something the approved plan didn't list, go back to the user with it before you finish.

Done when the sketch and every state exist in code and nothing in the target is left unused.

## 6. Check

Judge the rendered screen, not the code, at the size the brief's person uses. If the canon names no person or device, check a desktop and a phone width.

1. **Brief to screen.** Take each line in turn and point to where you saw it hold, in every state.
2. **Screen to brief.** Take each element in turn and name its line. Whatever has none goes, including anything you added along the way, unless a line can't hold without it.
3. **Five-second test.** Give a fresh subagent a screenshot of the face and the section above, and nothing about the work, because you already know what every line means. Ask what the screen is telling them, how much it matters, what they would do first, what slowed them down, and whether it passes. For a small edit, or with no subagent, do it yourself: for every sentence and every repeated control on the face, name why it can't wait until something is opened. Being shorter than the old screen is not a pass.
4. **Project checks.** Run its types, lint, and tests. Update tests that asserted on something cut, and name them in the report. Any other failure is a bug in the rebuild.

Fix and repeat until all four pass. If you could not render the screen or reach a state, say which lines are unverified.

If the canon doesn't govern look, the project has no design system, and the result still looks generic, suggest the `unslop` skill as a follow-up when it is installed.

## 7. Report

Keep it short, in this order:

- What the screen is for now, in one sentence, if the canon governs purpose
- What was cut, moved, changed, and added, with any lost ability first
- Gaps: facts or actions the canon calls for that the product can't supply yet
- Departures from the canon that the user chose
- Off canon, outside the edge: what you noticed and left alone
- Questions for the canon: contradictions, silences, and undecided points this work ran into
