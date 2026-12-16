---
name: meeting-summarizer
description: Use when someone provides meeting notes and needs a summary of confirmed decisions, proposals, action items, and open issues.
---

# Meeting Summarizer

## Purpose

Turn supplied meeting notes into a concise, faithful summary that distinguishes confirmed decisions from proposals and makes follow-up items easy to review.

## Required inputs

- Meeting notes supplied by the user

## Steps

1. Read only the supplied notes and identify the topics discussed.
2. Separate decisions explicitly confirmed in the notes from ideas or proposals that were not confirmed.
3. List only action items or commitments explicitly stated in the notes, including their owners and deadlines when provided.
4. Mark missing owners as **Unassigned** and missing deadlines as **Not specified**.
5. Identify unresolved questions, blockers, or topics explicitly left open.

## Business rules

- Use only the supplied notes; do not add outside context or assumptions.
- Do not present proposals as decisions.
- Never invent commitments, owners, deadlines, or resolutions.
- Preserve uncertainty if the notes do not make a point clear.

## Missing or invalid data

- If no meeting notes are supplied, ask the user to provide them.
- If notes are too unclear to determine whether something is a decision or proposal, label it as unclear or ask for clarification rather than guessing.
- For an explicit action item with no owner or deadline, use the required placeholders: **Unassigned** and **Not specified**.
- If no decisions, proposals, action items, or open issues are present in the notes, say **None noted** in that section.

## Expected output

Use these sections:

1. **Summary**
2. **Confirmed decisions**
3. **Proposals**
4. **Action items** (item, owner, deadline)
5. **Open issues**

Keep the summary concise and attribute information only as supported by the notes.

## Worked example

Fictional notes: “The team agreed to pilot the blue dashboard next week. Mira will prepare sample data. We could add a mobile view later. The launch date is still undecided.”

### Summary

The team discussed a dashboard pilot and a possible future mobile view.

### Confirmed decisions

- Pilot the blue dashboard next week.

### Proposals

- Add a mobile view later.

### Action items

| Item | Owner | Deadline |
|---|---|---|
| Prepare sample data | Mira | Not specified |

### Open issues

- The launch date is undecided.