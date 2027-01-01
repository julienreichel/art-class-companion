---
status: draft
updated: "2027-01-01"
---

# Experience: first screens

## Capture

Entry: the teacher stands by a student's table with a finished work.

1. Home shows the current class; she taps **Photographier**.
2. She takes the picture.
3. She taps one first name, or several for a group.
4. She taps **Enregistrer**. The camera is ready for the next work and shows how long naming took.

Failure branch: no time. **Nommer plus tard** saves the photo without a name. Home and the lesson screen show it until it is named.

Target: 15 seconds or less, 20 at most.

## After the lesson

The lesson screen lists today's works, with a note on the lesson and on each work.

## Student page

Students, then a name: works and notes for one trimester, with a switch to compare with another, and a note on the student for that trimester.

## States

| State | Behaviour |
|---|---|
| Nothing yet | "Rien pour l'instant." |
| No name selected | Save is disabled |
| Work without a name | Marked "Sans nom", counted on Home |
| Saved | Brief confirmation with the time taken |

Errors (camera refused, no network) are not designed yet. [ASSUMPTION: capture must work without a network]

## Not in the mock-up

Class list setup, a real camera, saving data, reading text from photos.
