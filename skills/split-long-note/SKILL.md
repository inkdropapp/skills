---
name: split-long-note
description: Split an Inkdrop note that has grown too long into one overview note plus one note per phase or topic, moving the detail without losing any of it. Use when a note you are about to update or have just updated is longer than about 300 lines or 15,000 characters, when a plan note holds the full write-up of several finished phases, or when the user says a note is bloated or asks to split it.
---

# Split a Long Note

A work note grows every time a phase finishes: the plan, what was done, what was
verified, the follow-ups. After a few phases nobody can find the current state in
it. Split it into an **overview note** that says where things stand and **one note
per part** that holds the detail.

## When to split

Check the size whenever you add to a note. Split when any of these is true:

- The body is longer than about **300 lines or 15,000 characters**.
- It holds the full write-up of **three or more finished parts** (phases, steps,
  investigations), so the open part is buried under closed ones.
- The outline repeats the same shape per part: a plan section, then a status
  section, then a follow-up section, each listing every part again.
- The user says the note is too long, or asks to split it.

Don't split when:

- The note is long because of one thing, such as a single log, table or code
  listing. Splitting would only cut it in half.
- It is a note other notes are generated from, such as a template.
- The parts are not independent: each one only makes sense read after the others.

Split without asking when a rule above is met, and tell the user what you did.
Ask first only when it is unclear what the parts are.

## What goes where

| Stays in the overview                              | Moves to a part note                        |
| -------------------------------------------------- | ------------------------------------------- |
| The goal, the requirements, the example            | The plan for that part                      |
| The state before the work, if all parts share it   | What was done, with commits and file names  |
| Decisions, one or two lines each                   | The reasoning and options behind a decision |
| A checklist of the parts, each linking to its note | What was verified and what was not          |
| Where the work lives (branch, repo, pull request)  | Follow-ups that came out of that part       |
| Risks that span several parts                      | Risks of that part only                     |
| Deviations from the original plan                  | Data only that part uses                    |

- **Move, don't summarise.** The text in a part note is the text that was in the
  long note. Rewrite only what no longer makes sense out of place, such as "see
  above" or "this note".
- **The overview keeps one line per part**: a checkbox, the link, and the result
  in a few words (a commit, "not started", "waiting on review").
- **A follow-up goes to the part it came from**, not to a shared list.
- **Something two parts need** stays in the overview, or goes into the earlier
  part with a link from the later one. Don't copy it into both.

## Steps

1. **Read the note again right before you start**, even if you read it earlier in
   the session. Someone else may have edited it, and you need the current `_rev`.
2. **List the parts** and decide which sections belong to each. Every section of
   the long note must end up in the overview or in exactly one part.
3. **Create the part notes** with `create-note`, in the same notebook as the long
   note.
   - **Title**: the overview's topic, the part's label, then what it is, such as
     `Search rewrite 2: Move the index to SQLite`. The notes then sort
     together and read well in a list.
   - **First line**: a link back to the overview, such as
     `Phase 2 of [Rewrite the search](inkdrop://note/<id>).`
   - **Tags**: the overview's tags, narrowed when a part touches less. A part
     about one app gets only that app's tag.
   - **Status**: `completed` for a finished part, `active` for one that is planned
     or under way, `dropped` for one that was abandoned.
   - **Sections**: `Plan`, `Outcome`, `Verification`, `Follow-up`. Leave out the
     ones a part has nothing for. A part that has not started says so under
     `Outcome`.
4. **Fix the links between part notes.** A part's id exists only after it is
   created, so write a placeholder where one part links to a later one, then
   replace the placeholders with `patch-note`.
5. **Rewrite the overview once**, with `update-note` and the `_rev` from step 1.
   Keep its id, title, notebook and tags: every existing link to it stays valid.
6. **Report** the overview and the part notes as a list of `inkdrop://note/<id>`
   links with their status, and say what you reworded rather than moved.

If the update in step 5 is rejected because the note changed in the meantime,
read it again and merge the new content into the right note. Never overwrite it
with what you read earlier.

## After the split

- Write new detail in the part note it belongs to.
- In the overview, change only that part's line and its checkbox.
- When a new part appears, create its note and add a line to the overview.
- When a part finishes, set its note's status to `completed`.

## Example

A plan note for a search rewrite has five phases, three of them done, and has
grown past 400 lines. After the split:

- **Overview** (keeps its id): the requirements, the state before the work, the
  decisions in one or two lines each, the risks, and this checklist.

  ```markdown
  ## Phases

  - [x] [1: Measure the current search](inkdrop://note/aB3dE5fG). 420 ms for 10,000 notes.
  - [x] [2: Move the index to SQLite](inkdrop://note/hI7jK9lM). Committed as `3f2a91c`.
  - [x] [3: Query parser](inkdrop://note/nO1pQ3rS). Committed as `9d04e7b`.
  - [ ] [4: Highlight matches in the note list](inkdrop://note/tU5vW7xY). In review.
  - [ ] [5: Mobile](inkdrop://note/zA9bC1dE). Not started.
  ```

- **Five part notes**, three `completed` and two `active`. Each finished one
  holds its plan, what was done, what was checked in the app, and what was not.
- **Follow-ups** that sat in one list at the bottom moved to the phases they came
  from.
- **Phase 4's note** becomes the working document: its checklist, the open
  points to settle, and its own risks.
