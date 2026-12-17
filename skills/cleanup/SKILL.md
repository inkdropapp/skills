---
name: cleanup
description: Clean up an Inkdrop note in place - keep its sections, cut redundant wording, and drop the history of temporary changes so the note states only what is true now.
argument-hint: [note-link]
disable-model-invocation: true
---

# Clean Up a Note

A note that was edited over many sessions says the same thing several times and
still describes states that no longer exist. Rewrite it in place so it reads as if
it were written once, today. Keep the sections and every fact that still matters.

## What stays

- **Every heading**: its text, level and order. Links and the outline depend on
  them. If nothing is left to say under a heading, keep it and write one line,
  such as "None."
- **The user's own input**, such as the request at the top of a note made from a
  template, often above a `* * *` divider. Leave it word for word.
- **Facts**: numbers, dates, names, versions, commits, file paths, commands, error
  messages.
- **Decisions and their reasons**, including a rejected option when the reason
  would stop someone from trying it again.
- **Open items**: unchecked tasks, unanswered questions, known problems, and
  anything marked as not verified.
- **Code blocks, quotes, math, diagrams, images and links**, unchanged. Remove one
  only when it is an exact duplicate or belongs to a passage you drop as history.
- **The language and tone** of the note.

## What goes

### History of temporary changes

Keep the final state and drop the path to it:

- Approaches that were tried and reverted, and values that were later replaced.
- Edit markers: "Update:", "EDIT", "now", "no longer", "previously", "as discussed
  above", and struck-through text that has a replacement.
- Progress reports that a later one replaces, such as "tests still failing" above
  "all tests pass".
- Temporary workarounds, debug steps and to-dos that are done and left no trace in
  the result.

When two passages disagree, the later one is usually right, but check the note for
evidence. If it doesn't settle the matter, keep both and ask the user.

Keep the history when it is the point of the note: a journal, a log, a changelog,
meeting minutes, an incident timeline, or the investigation steps in a bug report.
There, cut only the wording.

### Redundancy

- **The same fact in several places.** Keep it in the section it belongs to. A
  summary section may repeat it in one line.
- **Sentences that restate** the heading, the previous sentence, or the code block
  next to them.
- **Introductions and conclusions** that add no fact.

### Wording

Apply these to the sentences that need it. Leave a sentence that is already clear.

- Cut filler: "in order to" becomes "to", and "it is important to note that" goes.
- Cut trailing "-ing" phrases that add no fact, such as "ensuring reliability".
- Use the plain word: "use", not "utilize" or "leverage"; "is", not "serves as".
- State the point instead of "not just X, but Y".
- Cut chatbot phrases, praise, vague attributions and decorative emojis.
- Use one hedge at most. Never remove the only one: "may fail" is not "fails".
- One idea per sentence. Split a sentence the reader has to reread.
- Use one name per thing, and repeat it.
- Don't put a bold label on a line that only restates the label.

Follow the `note-taking` skill for structure within a section.

## Steps

1. **Read the note** with `read-note`, even if you read it earlier in the session.
   You need the current body and `_rev`. If the user gave no link and the
   conversation doesn't make the note clear, ask which one.
2. **Find what to cut.** For each passage, decide whether it is current, history or
   a repeat. When you can't tell whether something still matters, keep it.
3. **Save.** Use `patch-note` for a few local edits, or `update-note` with the new
   body when most of the note changes. Pass the `_rev` from step 1. Change only the
   body: the title, notebook, tags and status stay as they are.
4. **Compare** the saved note with the version from step 1: same headings in the
   same order, no open item lost, no fact lost except the ones you meant to drop.
   Restore anything that is missing.
5. **Report** the `inkdrop://note/<id>` link, the size before and after, and a short
   list of the facts and history you dropped, so the user can ask for any of it
   back. List anything you kept because you were unsure.

If the save is rejected because the note changed in the meantime, read it again and
redo the cleanup on the new version. Never overwrite it with what you read earlier.

If the note is still longer than about 300 lines afterwards, suggest the
`split-long-note` skill. Don't split it as part of the cleanup.

## Example

Before:

```markdown
## Cache

In order to improve performance, we added a cache for the search results. Initially
the TTL was 60 seconds, but this caused stale results.

**Update:** Changed the TTL to 10 seconds. Tests are failing.

**Update 2:** Tests are fixed now. The TTL is now 10 seconds, ensuring fresh results.

- [ ] Check the memory use on mobile
```

After:

```markdown
## Cache

Search results are cached for 10 seconds. A TTL of 60 seconds gave stale results.

- [ ] Check the memory use on mobile
```

The 60-second value stays because it explains the current one. The failing tests
leave no trace in the result, so they go.
