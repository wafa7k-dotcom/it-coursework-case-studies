# Structured App: Software Engineering Analysis

A study of *Structured*, a daily planner app, for a software engineering course. The team used the app as users do, then worked backwards to its requirements and design.

This is an independent student analysis. The architecture and diagrams are the team's own model, not the app's real internal design.

## Requirements

The team wrote 16 functional and 7 non-functional requirements. Examples:

| Type | Requirement |
|---|---|
| Functional | Add, edit, delete and complete tasks |
| Functional | Show the day as a visual timeline |
| Functional | Repeat tasks and send reminders |
| Performance | Load the timeline within 2 seconds |
| Reliability | Retry sync automatically when the connection returns |

## Design

**Layered architecture**

![Four-layer architecture](images/layered-architecture.png)

**Use cases**

![Use case diagram](images/use-case.png)

**Completing a task**

![Sequence diagram for completing a task](images/sequence-complete-task.png)

**Adding a task**

![Activity diagram for adding a task](images/activity-add-task.png)

**Classes**

![Class diagram](images/class-diagram.png)

## What I would improve

- Give each requirement a number and link it to the diagram that covers it.
- Write a test for each requirement. "Load within 2 seconds" is easy to test; "run smoothly" is not.
- Split `TaskManager`, which handles saving, syncing and notifications at once.

## Team

Layla Aldahami, Nada Lafi Alharbi, Reem Salem Alharbi, Lama Abdullah Alolait, Leen Abdulkareem Almutairi, Wafaa Alluhidan, Najd Aljaloud and Shahad Fhahad. Supervised by Dr. Samiyah Alanazi.
