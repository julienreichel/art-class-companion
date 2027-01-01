---
status: draft
updated: "2027-01-01"
---

# Experience: first screens

## Navigation

Two separate modes, chosen on the entry screen, then a class.

| Mode | For | Screens |
|---|---|---|
| **En classe** | Now: capture and quick notes, today only | Lesson, capture step 1, capture step 2 |
| **Après le cours** | Looking back, on the train or at home | Lessons by trimester, one past lesson, students, one student |

Nothing about past lessons or trimesters appears in class.

## The lesson as the unit of work

Intended flow, as described by the developer:

1. The teacher starts a lesson for a class.
2. Everything she does then belongs to that lesson and class.
3. She ends the lesson, then starts the next one.
4. Later, outside class, she moves freely between classes and lessons.

Gap in the mock-up: the back arrow on the lesson screen also leaves the lesson, without ending it.

## Capture

Entry: the teacher stands by a student's table with a finished work.

1. On the lesson screen she taps **Photographier une production**.
2. Step 1 of 2: she releases the shutter.
3. Step 2 of 2: she taps one first name, or several for a group, then **Enregistrer**.
4. She is back on the lesson screen, with a brief confirmation and the time naming took.

Failure branch: no time. With no name selected, the button reads **Enregistrer sans nom**. The work is counted as to be named, in class and afterwards, until she adds names.

Target: 15 seconds or less, 20 at most.

## After class

- **Cours:** past lessons by trimester. A lesson shows its note and works; names and notes can be added.
- **Élèves:** one student's works for a trimester, grouped by lesson, with a note for the trimester.

## States

| State | Behaviour |
|---|---|
| Nothing yet | "Aucune production pour l'instant." |
| No name selected | The button saves without a name; when adding names later it is disabled |
| Work without a name | Marked "Sans nom", counted on the lesson |
| Saved | Brief confirmation with the time taken |

Errors (camera refused, no network) are not designed yet. [ASSUMPTION: capture must work without a network]

## Not in the mock-up

Class and student list setup (in the first version, still to design), how a lesson gets its title, a real camera, saving data, reading text from photos.
