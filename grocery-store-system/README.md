# Grocery Store System: Analysis and Design

Systems analysis and design of a smarter grocery store (IT352, 2024). This is a plan and a set of diagrams, not built software.

## Problems and proposed solutions

| Problem | Proposed solution |
|---|---|
| Products are badly organised | Categorise items automatically with computer vision |
| Manual restocking is slow | Watch stock levels, put high-demand items first and alert staff |
| Long checkout lines | Scan and pay in a mobile app, plus express lanes for small orders |

## What the team did

- Planned the work with the five SDLC phases, a Gantt chart and a workload matrix
- Studied operational feasibility with the PIECES framework, along with technical feasibility and schedule
- Determined requirements through interviews, document review and observation
- Drew the data model and data flow

## Diagrams

**Context diagram:** who exchanges data with the system

![Context diagram](images/context-diagram.png)

**Level-0 data flow diagram:** the four main processes

![Level-0 data flow diagram](images/dfd-level-0.png)

**Entity-relationship diagram**

![Entity-relationship diagram](images/erd.png)

## What I would improve

- Add relationship cardinalities to the ERD, and connect Inventory to Product.
- Put numbers on the goals, such as a target checkout time.
- Try automatic categorisation on a few products before planning the whole store around it.

## Team

Roaa Alhammad, Layla Aldahami and Wafaa Alluhidan. Supervised by Dr. Afaf Selmi.
