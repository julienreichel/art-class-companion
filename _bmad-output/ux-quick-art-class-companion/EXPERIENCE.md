---
status: draft
updated: "2027-01-01"
---

# Experience: first screens

## Navigation

Two separate modes, chosen on the entry screen, then a class.

| Mode | For | Screens |
|---|---|---|
| **En classe** | Now: capture and quick notes, today only | Start lesson, lesson works, lesson students, one student today, capture steps 1 and 2 |
| **Après le cours** | Looking back, on the train or at home | Class page (by lesson or by student), one past lesson, one student |

Nothing about past lessons or trimesters appears in class.

## The lesson as the unit of work

Intended flow, as described by the developer:

1. The teacher starts a lesson for a class.
2. Everything she does then belongs to that lesson and class.
3. She ends the lesson, then starts the next one.
4. Later, outside class, she moves freely between classes and lessons.

**Terminer le cours** is the only way out of a lesson. There is no back arrow on the lesson screens.

## Three screens during a lesson

| Screen | Shows | Reached by |
|---|---|---|
| **Productions** | Every work of the lesson | Bottom tab |
| **Élèves** | The class list | Bottom tab |
| One student | That student's works and notes, and a photo button | Tapping a name, on a work or in the list |

On the one-student screen neither tab is highlighted, so both read as somewhere to go.

## Looking at a picture

Tapping a picture on any work, in class or after, shows it full screen. A close button returns to the same place.

## Did I get everyone?

During a lesson, two tabs: **Productions** and **Élèves**, the second showing how many students have a picture (for example 5/28).

- The students tab is one list of the whole class in alphabetical order. Each name shows how many pictures it has, or a dash with a dashed border if none.
- Tapping any student, with or without pictures, opens the same page: their works and notes for this lesson, and a button to photograph.
- A capture started there has that name already selected; others can be added for a group.
- Works without a name are flagged, since they may belong to students listed as missing.

## Starting a lesson

A lesson exists only once the teacher starts it. Nothing is prepared in advance and the app holds no timetable.

1. **En classe**, then the class.
2. The date is today's. She may type a title, or add it later.
3. **Commencer le cours**. After **Terminer le cours**, the same class on the same day offers **Reprendre le cours**, so no duplicate is made.

[ASSUMPTION: a class has at most one lesson a day]

## Capture

Entry: the teacher stands by a student's table with a finished work.

1. On the lesson screen she taps **Photographier une production**.
2. Step 1 of 2: she releases the shutter.
3. Step 2 of 2: she taps one first name, or several for a group, and may type or dictate a note. Then **Enregistrer**.
4. She is back where she started (the lesson's works, or a student's page), with the new work and its note, a brief confirmation and the time taken.

Failure branch: no time. With no name selected, the button reads **Enregistrer sans nom**. The work is counted as to be named, in class and afterwards, until she adds names.

Target: 15 seconds or less, 20 at most.

## After class

One path, going down and back up with the arrow. No tabs at the bottom.

1. Pick a class.
2. The class page has one switch at the top: **Par cours** or **Par élève**. Both list, then open a detail page.
3. A lesson page shows its note and works; names and notes can be added.
4. A student page shows every trimester, newest first, each with its note and works grouped by lesson, so trimesters are compared by scrolling.

The switch is not on detail pages.

## Dictation

Every note (lesson, work, student) can be typed or dictated. She taps the small microphone beside the note, speaks, and taps it again; the words are added to the note as text she can correct. No audio is kept. The mock-up inserts a fixed sentence.

For architecture: where transcription runs (on the phone or an outside service), how well it does in French in a noisy classroom, and what happens to students' voices or names it picks up.

## States

| State | Behaviour |
|---|---|
| Nothing yet | "Aucune production pour l'instant." |
| No name selected | The button saves without a name; when adding names later it is disabled |
| Work without a name | Marked "Sans nom", counted on the lesson |
| Saved | Brief confirmation with the time taken |

Errors (camera refused, no network) are not designed yet. [ASSUMPTION: capture must work without a network]

## Not in the mock-up

Class and student list setup (in the first version, still to design), a real camera, saving data, reading text from photos.
