# Project Plan: TodoCLI

## App
TodoCLI is a to-do list that runs in the terminal. The user types commands
to manage a list of tasks.

## Problem and Users
Students have many assignments and deadlines and often forget some of them.
TodoCLI is for students who use a laptop and want a quick way to write down,
change, and remove their tasks without opening a heavy app.

## Scope
Main features (details and IDs are written in `02_requirements.md`):

1. Add a task
2. Edit a task
3. Delete a task
4. Show the list of tasks

Out of scope: user accounts, reminders/notifications, GUI or web version.

## SDLC Method
**Waterfall.** The app is small and the four features are clear from the
start, so we can finish each step once, in order:
Plan → Requirements → Use Case → Design → Code → Test.
Each step uses the result of the step before it. If a later step shows that an
earlier document is wrong, we update that document in the same change.

## Tools
| Need          | Tool                     |
|---------------|--------------------------|
| Language      | Python 3.10+             |
| Diagram       | draw.io                  |
| Documents     | Markdown on GitHub       |
| Version control | Git + GitHub           |

## Members and Tasks
Work is split evenly. Both members review each other's work, and both must be
able to explain the whole project.

| Member | NRP | GitHub | Tasks |
|--------|-----|--------|-------|
| Nicholaus Ardian Nugraha | 5025251147 | `niko051207` | Plan, requirements, design (commands), code (add, show list), test Garda's features, slides |
| Garda Putra Brahmantya   | 5025251133 | `FriedSandal` | Use case diagram and descriptions, design (data format), code (edit, delete), test Nicholaus's features, README |

## Schedule
| Day   | Date          | Step                 | Output                                   |
|-------|---------------|----------------------|------------------------------------------|
| 1–2   | 8–9 Dec 2026  | Plan                 | `01_plan.md`, repository structure       |
| 3–4   | 10–11 Dec     | Requirements, Use Case | `02_requirements.md`, `03_use_case/`   |
| 5–6   | 12–13 Dec     | Design               | `04_design.md`                           |
| 7–11  | 14–18 Dec     | Code                 | `src/todo.py`, `README.md`               |
| 11–13 | 18–20 Dec     | Test and fix         | `05_testing.md`                          |
| 14    | 21 Dec        | Submit               | Final check, `slides.pdf`                |

## How We Work on GitHub
- **Milestones:** one per step above, with the due date from the schedule.
- **Issues:** one issue per document or feature, assigned to one member.
- **Branches and pull requests:** each issue is done on its own branch
  (for example `docs/requirements`, `feat/add-task`, `fix/empty-title`),
  then opened as a pull request. The other member reviews before merging.
  The pull request closes its issue (`Closes #<n>`).
- **Commits:** small, frequent, with clear messages (for example
  `Add requirements R1-R4`). Each member commits from their own account.
  Old commits are never rewritten.
- **Bugs found in testing** are opened as issues with the `bug` label and
  fixed through a pull request.
