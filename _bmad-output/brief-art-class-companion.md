---
title: "Art Class Companion"
template: brief
label: "Product Brief"
version: 1.4.0
status: final
created: "2027-01-01"
updated: "2027-01-01"
mode: freeform
sources:
  - conversation with the developer, 2027-01-01 (second-hand account of the teacher's practice)
  - sample photos of student work and a classroom, viewed in that conversation and not stored here
  - ../README.md
---

# Art Class Companion

## Executive summary

Art Class Companion is a phone app for an art teacher in a French collège who has many classes of 20 to 30 students and cannot remember who made what. In class, she photographs a work and links it to a student or group in seconds. Later, she adds notes. At the end of a trimester, each student has one page showing what they made and how they progressed.

The bar is speed: recording competes with teaching in a one-hour lesson. The first version serves one teacher, in French and English, with students' privacy treated as a design constraint. Other art teachers come later.

## Problem

A lesson lasts one hour: the teacher explains the exercise, students make it, she looks at and discusses the work, and the room is cleaned. Today she photographs the work on her phone, then tries at home to remember who made what. Often a first name and class are written on the work, by her or the student, which helps but still leaves the sorting to do by hand.

At the end of each trimester (roughly 8 to 10 lessons) she gives each student a grade and sometimes a comment, and needs to see what each one did.

## Solution

A phone app with two moments:

1. **In class, in seconds:** photograph a work and link it to a student or a group. Optional intermediate photos while students work.
2. **Later (train, home):** add or complete notes on a lesson, a work or a student.

At grading time, each student has one page: their works in date order with her notes, comparable from one trimester to the next.

Photos are mainly of the artwork. Classroom atmosphere shots are occasional and secondary.

## What makes it different

| Alternative | How names are attached | Limit |
|---|---|---|
| Phone gallery (today) | Memory, or a name written on the work | Sorting and searching by hand |
| A colleague's method | A printed QR code per student, holding only the name, placed in the photo | Names are read back picture by picture |

The QR method is simple and cheap. The app has to beat it, on capture speed and above all on finding everything again per student.

## Who it serves

- **First user:** one art teacher. She connects what students make to art forms and artists, to show them that what they did is art, and to open discussion on themes such as inclusion and imagination. Team dynamics interest her strongly, and many exercises experiment with them.
- **Later:** other art teachers, each with their own classes.
- **Students** are the subjects of the data. They are minors.

Example lesson: students design a crisp packet for an invented flavour, such as a taste of colours or of paint.

Example group lesson: four students make one drawing with no other instruction, and the teacher should be able to see afterwards that four people contributed.

## Success criteria

- Photographing a work and linking it to its authors takes 15 seconds or less, 20 at most.
- At the end of a trimester she can see all of a student's works and notes without relying on memory.
- She can compare a student's work with the previous trimester.

## Scope

**In the first version**

- Classes and student lists.
- Fast capture, linked to one student or a group.
- Notes on a lesson, work or student, during or after class.
- A page per student, by trimester.
- French and English.

**Outside the first version**

- Computing or recording grades.
- Anything shown or sent to students or parents.
- Team dynamics analysis and research support. Group membership is still recorded.
- Several teachers, though the design should not block them.
- Any student access to the app. Students are believed not to be allowed phones in class.

**Being considered**

- Photographing students' paper forms, such as self-evaluations, and attaching them to the student.
- Reading text from photos (OCR): the name written on a work, and the content of forms. Matching a name against the class list, rather than reading it freely, should make this more reliable. Reading on the phone would avoid sending names to an outside service. Handwriting accuracy is untested.

**Privacy**

- Names written on works make the photos themselves identifying. Keeping identifying data out of the cloud, a possible direction, would therefore mean masking names in photos or keeping photos on the phone.

## Vision

A tool that works for many art teachers, each with many classes and students.

## Assumptions

- Storing names and photos on the phone or in a cloud service is acceptable for now. Not yet checked with the school.
- A good lesson ends with no work left without an author.

## Open questions

| Question | Who answers | Revisit |
|---|---|---|
| What do the school and French data protection law (RGPD) require before minors' names and work are stored? Names linked to work are personal data even without faces. | Developer and teacher | Before any real student data is entered |
| How well can names and forms be read from photos, and can it be done on the phone? | Architecture | When capture is designed |
| Does she use the "I can…" self-evaluation sheets (seen in a sample photo) for grading, and does she keep them? | Teacher | First feedback on a mock-up |
| Do classroom shots show recognisable students? If so, image rights and parental consent apply. | Teacher | Before any real student data is entered |
| Would app data be used in research? That is a separate purpose, needing its own authorisation or anonymisation. | Teacher | Before any such use |
