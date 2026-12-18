# PLANIX — Product & Engineering Specification

**Version:** 0.0.1  
**Product:** Planix
**Category:** Personal Operations Platform  
**Primary objective:** Build a personal productivity and life-management application that the developer genuinely uses.

---

# 1. Product Vision

Planix is a Personal Operations Platform designed to manage intentions, schedules, execution, and records of everyday life.

It should answer four fundamental questions:

1. What do I need to do?
2. When and under what circumstances should I do it?
3. What am I actually doing?
4. What have I done?

Planix is not intended to become another complex workspace or an all-purpose knowledge-management system.

Its primary purpose is to make organizing and executing everyday activities effortless.

## 1.1 Product philosophy

- Minimize friction when creating and managing tasks.
- Never require unnecessary organization before users can start using the application.
- Separate intentions from actual activities.
- Make the calendar useful for both planning the future and understanding the past.
- Preserve meaningful historical information.
- Allow users to organize their lives without imposing a rigid productivity methodology.
- Prefer simple defaults with optional advanced functionality.

## 1.2 Relationship with Memoix

Memoix and Planix have separate responsibilities.

| Application | Responsibility |
|---|---|
| Planix | Planning, scheduling, execution, activity tracking |
| Memoix | Journaling, personal memories, thoughts, expenses, reflections |

Example workflow:

1. Create a task in Planix: Study German.
2. Schedule it for 19:00.
3. Execute the task.
4. Complete it.
5. Optionally record what was learned in Memoix.

Planix records that the activity happened. Memoix preserves the experience and associated thoughts.

Integration between the applications is not required for the initial release.

---

# 2. Product Scope

Planix I is the initial usable product.

It must be sufficiently complete to replace the developer's current task-management and basic calendar workflow.

## 2.1 Core capabilities

1. Task management.
2. Project management.
3. Calendar and scheduling.
4. Context management.
5. Task execution and execution history.
6. Retrospective activity recording.
7. Activity history.

## 2.2 Explicit non-goals for Planix I

Do not implement the following during the initial phase:

- Kafka or other message brokers.
- Distributed services.
- Event sourcing.
- Separate read and write databases.
- Microservices.
- Automatic GPS/location tracking.
- External calendar synchronization.
- Push notifications.
- AI-based task management.
- Complex workflow automation.
- Mobile applications.
- Multi-user collaboration.

Keep the architecture extensible without implementing these capabilities prematurely.

---

# 3. Domain Model

The following concepts constitute the initial domain.

## 3.1 Task

A Task represents an intention to accomplish something.

Examples:
- Study German.
- Buy groceries.
- Update Memoix.
- Read 20 pages.

A task does not require a scheduled date or time.

Suggested properties:

- id
- title
- description (optional)
- status
- priority (optional)
- dueAt (optional)
- scheduledDate (optional)
- projectId (optional)
- contexts
- createdAt
- updatedAt
- completedAt (optional)

Initial task statuses:

- Open
- Completed
- Cancelled

Rules:

- A task can exist without a schedule.
- A task can have a due date without a scheduled date.
- A task can be scheduled without having a strict deadline.
- A task can have multiple executions.
- A task can be completed without an execution.
- A completed task must be explicitly reopened before another execution can begin.
- Rescheduling must not change task completion status.
- Deleting a task must not silently erase its historical execution records.

Task postponement should be represented through scheduling changes rather than an entirely separate task status.

## 3.2 Project

A Project represents a larger goal or collection of related tasks.

Examples:
- Deutschland
- Planix Development
- Home Improvements
- Learning Go

Suggested properties:

- id
- name
- description (optional)
- status
- createdAt
- updatedAt

Rules:

- Tasks can optionally belong to a project.
- A task does not require a project.
- A project can contain multiple tasks.
- Projects should eventually support milestones and progress tracking.

For Planix I, implement basic project creation, editing, listing, and task association.

## 3.3 Calendar

The calendar is one of Planix's most important components.

It must represent both planned and actual activities.

**The calendar is not exclusively a scheduling interface. It is also a historical record of everyday life.**

There are three primary sources of calendar entries.

### A. Scheduled Tasks

Tasks that have been assigned a date or time.

Example:

Study German — Saturday, 19:00.

### B. Planned Events

Events that the user expects to happen at a particular time.

Examples:
- Dentist appointment.
- Meeting a friend.
- Flight.
- Birthday party.

A planned event is independent of a task.

Suggested properties:

- id
- title
- description (optional)
- startsAt
- endsAt (optional)
- status
- createdAt
- updatedAt

Initial statuses:

- Planned
- Cancelled

### C. Recorded Activities (Life Events)

A Life Event represents something that actually happened.

It does not need to have been planned beforehand.

Examples:
- Met friends on Saturday at 20:00.
- Went shopping.
- Had lunch with family.
- Visited a bookstore.
- Went hiking.

The user must be able to create a Life Event directly from the calendar, including for dates in the past.

Suggested properties:

- id
- title
- description (optional)
- startsAt
- endsAt (optional)
- recordedAt
- createdAt
- updatedAt

Important distinctions:

- startsAt and endsAt describe when the activity happened.
- recordedAt describes when the user entered it into Planix.
- Historical activities must preserve their actual occurrence dates.
- Creating a Life Event must not require creating a Task.
- Creating a Life Event must not require an Execution.
- A Life Event can exist independently of planned events and tasks.

### Calendar interaction requirements

- Support day, week, and month views.
- Clicking an empty calendar time slot must allow creating a planned event or recording an activity.
- The user must be able to select whether the entry is planned or already happened.
- The selected date and time should be populated automatically.
- Past dates must be supported.
- The user must be able to edit and delete their own entries.
- Calendar entries must visually distinguish scheduled tasks, planned events, and recorded activities.
- Entries should open their corresponding details when selected.

For example:

The user opens Saturday at 20:00, which is already in the past.

They select "Record activity", enter "Met friends", and save.

The activity appears on Saturday at 20:00, regardless of the current date.

Do not automatically mark a planned event as completed merely because its scheduled time has passed. The user should explicitly record its outcome or create a corresponding activity.

### Unified calendar

The calendar should combine:

- Scheduled tasks.
- Planned events.
- Recorded activities.
- Optionally, execution sessions as a more detailed view.

The calendar must not duplicate the underlying records. It is a unified presentation of different domain concepts.

## 3.4 Context

A Context represents circumstances under which a task becomes relevant.

Examples:
- Home
- Office
- Computer
- Outside
- Free time

Suggested properties:

- id
- name
- description (optional)
- createdAt
- updatedAt

Rules:

- A task can belong to multiple contexts.
- A context can be associated with multiple tasks.
- Users can manually assign contexts.
- Users can manually activate a context.
- The system can eventually suggest relevant contexts based on external signals.
- Automatic context detection must not silently modify manual task assignments.

For Planix I, implement manual context assignment and manual context activation.

Design the domain so future automatic context detection can be added through infrastructure adapters.

Automatic detection is explicitly out of scope for the first release.

## 3.5 Execution

An Execution represents an attempt to accomplish a task.

A task and its execution are separate concepts.

A task can have zero or multiple executions throughout its lifetime.

Example:

Task: Study German.

Execution:
- Start: 19:00
- Pause: 19:15
- Resume: 19:40
- Finish: 20:10

This execution contains two active sessions:
- 19:00–19:15
- 19:40–20:10

Total active duration: 45 minutes.

Suggested Execution properties:

- id
- taskId
- status
- startedAt
- finishedAt (optional)
- sessions
- note (optional)
- createdAt
- updatedAt

Initial execution statuses:

- Active
- Paused
- Finished
- Abandoned

Rules:

- A task can have multiple historical executions.
- A task can have at most one active execution at a time.
- Pausing an execution does not complete the task.
- Resuming an execution creates another active session.
- Active duration should be calculated from execution sessions.
- Pausing or abandoning an execution does not automatically cancel the task.
- A task can be completed directly without execution.
- Completing a task with an active execution requires resolving that execution.
- Historical executions must remain available after a task is reopened.

Detailed execution tracking must be optional.

Simple tasks such as buying groceries should not require starting a timer.

## 3.6 Activity History

Activity History is an audit-oriented record of meaningful changes within Planix.

Examples:
- Task created.
- Task scheduled.
- Task postponed.
- Execution started.
- Execution paused.
- Execution completed.
- Project created.
- Life Event recorded.
- Task completed.

Distinguish Activity History from Life Events.

| Concept | Meaning |
|---|---|
| Life Event | Something that happened in the user's life |
| Activity History | Something that happened to a Planix entity |

Life Events are user-authored records of real-world activities.

Activity History is generated by application/domain operations.

Historical records should not be silently overwritten when an entity changes.

For Planix I, maintain sufficient history to reconstruct meaningful task and execution changes. Do not implement a full event-sourcing architecture.

---

# 4. Domain Invariants

These are the initial business rules.

1. A completed task cannot begin a new execution until reopened.
2. A task can have multiple executions.
3. A task can have at most one active execution.
4. Pausing an execution does not complete its task.
5. Rescheduling does not change task completion status.
6. Deleting a task must preserve its historical executions.
7. Contexts can be assigned to multiple tasks.
8. Manual context assignments must not be overwritten by automatic detection.
9. Calendar events and tasks are separate domain concepts.
10. Life Events can be recorded for past dates.
11. Recording a Life Event does not require a Task or Execution.
12. Every meaningful state transition should be auditable.

Validate these rules in the domain/application layer, not exclusively in the frontend.

---

# 5. Planix I — Detailed Development Roadmap

Planix I should be developed through independently testable milestones.

Each milestone must leave the application in a working state.

Do not implement all features simultaneously.

## Milestone 0 — Project Foundation

**Goal:** Establish the project structure and development environment.

Steps:

1. Create the repository.
2. Establish frontend and backend applications.
3. Configure the database and migrations.
4. Establish environment configuration.
5. Configure linting and formatting.
6. Configure unit and integration testing.
7. Configure Docker-based local development.
8. Create a basic application shell.
9. Document development and execution instructions.

Deliverables:

- Running backend.
- Running frontend.
- Working database connection.
- Initial migration.
- Health-check endpoint.
- Basic automated test pipeline.
- README.

Keep the application a modular monolith.

## Milestone 1 — Task Management

**Goal:** Build the central domain and make task management usable.

Steps:

1. Implement Task domain model.
2. Implement task creation.
3. Implement task editing.
4. Implement task completion.
5. Implement task reopening.
6. Implement task cancellation.
7. Implement task deletion/archival behavior.
8. Implement optional priority.
9. Implement optional due dates.
10. Implement task listing.
11. Implement filtering and sorting.
12. Implement pagination if needed.
13. Implement task detail view.
14. Cover domain invariants with unit tests.

Initial UI:

- Task Inbox.
- All Tasks.
- Completed Tasks.
- Task Detail.
- Quick Task Creation.

Acceptance criteria:

- Tasks can be created without a schedule.
- Tasks can be edited and completed.
- Completed tasks can be reopened.
- Business rules are enforced by the backend.
- Task data survives application restarts.

## Milestone 2 — Projects

**Goal:** Organize tasks around larger goals.

Steps:

1. Implement Project domain model.
2. Implement project creation.
3. Implement project editing.
4. Implement project listing.
5. Implement project archival/cancellation.
6. Associate tasks with projects.
7. Allow removing tasks from projects.
8. Implement project detail view.
9. Display associated tasks.
10. Display basic completion statistics.

Acceptance criteria:

- Tasks can exist independently of projects.
- Projects can contain multiple tasks.
- Project deletion does not silently delete associated tasks.
- Project progress reflects the state of associated tasks.

Keep project functionality intentionally simple.

## Milestone 3 — Scheduling and Calendar

**Goal:** Make Planix a practical daily planning application.

Steps:

1. Implement optional task scheduling.
2. Implement date-based scheduling.
3. Implement time-based scheduling.
4. Implement task rescheduling.
5. Implement due dates independently of schedules.
6. Implement Planned Events.
7. Implement event creation and editing.
8. Implement event cancellation.
9. Implement unified calendar queries.
10. Implement day view.
11. Implement week view.
12. Implement month view.
13. Implement calendar navigation.
14. Implement calendar entry detail interactions.
15. Support time-zone-aware date handling.

UI:

- Calendar.
- Upcoming Tasks.
- Unscheduled Tasks.
- Planned Events.

Acceptance criteria:

- Unscheduled tasks remain available in the inbox.
- Tasks can be scheduled from the inbox.
- Tasks can be rescheduled from the calendar.
- Planned Events are independent of Tasks.
- The calendar displays tasks and events together.
- Date-based tasks do not require artificial time slots.
- Time-zone conversions do not unexpectedly change the intended date.

## Milestone 4 — Retrospective Activity Recording

**Goal:** Allow the calendar to represent what actually happened.

This is a core feature, not an optional future enhancement.

Steps:

1. Implement the Life Event domain model.
2. Implement Life Event creation.
3. Implement Life Event editing.
4. Implement Life Event deletion.
5. Support historical occurrence dates.
6. Separate occurrence time from recording time.
7. Implement creation directly from calendar time slots.
8. Allow users to select "Planned Event" or "Record Activity".
9. Integrate Life Events into unified calendar queries.
10. Implement visual distinctions between planned and actual activities.
11. Support entries with unknown or unspecified end times.
12. Ensure past activities remain in their original calendar positions after editing.

Acceptance criteria:

- Users can record an activity that happened yesterday.
- Users can record an activity that happened weeks ago.
- Users can enter an activity without creating a Task.
- Users can enter an activity without creating an Execution.
- Recorded activities appear on their actual occurrence dates.
- The system preserves when the activity was recorded.
- Calendar filters can distinguish planned and actual activities.

Example acceptance scenario:

Given the current date is Monday.

When the user opens last Saturday at 20:00 and records "Met friends".

Then:
- A Life Event is created.
- Its occurrence date is last Saturday.
- Its recording date is Monday.
- It appears in last Saturday's calendar.
- It does not create a task or execution.

## Milestone 5 — Context Management

**Goal:** Make tasks discoverable based on circumstances.

Steps:

1. Implement Context domain model.
2. Implement context creation.
3. Implement context editing.
4. Implement context deletion/archive behavior.
5. Implement task-context associations.
6. Support multiple contexts per task.
7. Implement manual context activation.
8. Implement context-based task filtering.
9. Implement a context dashboard.
10. Display tasks relevant to currently active contexts.

Acceptance criteria:

- Users can create their own contexts.
- Tasks can belong to multiple contexts.
- Activating a context filters or surfaces relevant tasks.
- Context activation does not modify task status or scheduling.
- Manual context assignments remain intact.

Do not implement GPS or automatic detection yet.

## Milestone 6 — Task Execution

**Goal:** Introduce detailed execution tracking.

Steps:

1. Implement Execution domain model.
2. Implement execution creation/start.
3. Implement pause.
4. Implement resume.
5. Implement finish.
6. Implement abandon.
7. Implement execution session persistence.
8. Implement active duration calculation.
9. Enforce one active execution per task.
10. Prevent executions on completed tasks.
11. Implement execution history.
12. Display execution details in task views.
13. Add basic execution statistics.

Acceptance criteria:

- A user can start and pause an execution.
- A user can resume a paused execution.
- Active sessions are preserved independently.
- Total active duration is calculated correctly.
- Interrupted executions do not disappear.
- A task can be completed without execution.
- A task can have multiple historical executions.
- Only one execution can be active for a given task.

Important: use reliable server-side timestamps and define how an interrupted application session is recovered. Do not assume an active execution should automatically become abandoned when the application closes.

## Milestone 7 — Activity History

**Goal:** Make meaningful application changes traceable.

Steps:

1. Define the activities worth recording.
2. Implement activity history persistence.
3. Record task lifecycle changes.
4. Record scheduling changes.
5. Record execution transitions.
6. Record project changes.
7. Record Life Event creation and modification.
8. Implement chronological activity queries.
9. Implement task-specific history.
10. Implement project-specific history.

Acceptance criteria:

- Meaningful changes have corresponding history entries.
- History records preserve relevant timestamps.
- Editing an entity does not erase its previous history.
- History can be queried independently of the current entity state.

## Milestone 8 — Daily Operations Experience

**Goal:** Make Planix genuinely useful as an everyday application.

This milestone is about bringing the features together.

Steps:

1. Implement Today dashboard.
2. Display today's scheduled tasks.
3. Display today's planned events.
4. Surface unscheduled tasks.
5. Surface tasks matching active contexts.
6. Display active execution.
7. Provide quick task creation.
8. Provide quick activity recording.
9. Provide quick task rescheduling.
10. Implement a useful upcoming view.
11. Implement basic search.
12. Polish loading, empty, and error states.
13. Test common workflows end to end.

The Today dashboard should answer:

- What do I have scheduled?
- What should I work on?
- What is currently in progress?
- What have I already done today?

Acceptance criteria:

- Opening Planix provides immediate useful information.
- A user can create a task without navigating through multiple configuration screens.
- A user can record something that happened without creating a task.
- Common operations are fast and understandable.
- The application is usable without reading documentation.

## Milestone 9 — Personal Usage and Stabilization

**Goal:** Start using Planix as the primary personal operations application.

Steps:

1. Use Planix in everyday life.
2. Identify friction in task creation and scheduling.
3. Identify missing calendar interactions.
4. Review the distinction between planned and actual activities.
5. Review execution tracking usefulness.
6. Fix bugs discovered through actual usage.
7. Improve confusing terminology.
8. Review data integrity.
9. Test backup and restore.
10. Document architectural decisions.
11. Create an initial release.

Do not add features simply because they seem interesting.

Prioritize problems discovered through actual usage.

## Planix I — Definition of Done

Planix I is complete when:

- Tasks can be created and managed independently of schedules.
- Projects can organize tasks.
- The calendar displays scheduled tasks and planned events.
- The calendar supports retrospective Life Events.
- Users can record past activities without creating tasks.
- Contexts can be manually created and activated.
- Tasks support detailed execution tracking.
- Execution history is preserved.
- Meaningful application changes are auditable.
- The Today dashboard provides a useful overview.
- Data persists reliably.
- Backup and restore work.
- Automated tests cover critical business rules.
- The developer uses Planix as their actual personal operations application.

---

# 6. Planix II — Proper CQRS

Introduce proper CQRS without unnecessarily distributing the application.

- Separate command and query paths.
- Independent read models.
- Domain events.
- Dedicated projectors.
- Read-model consistency handling.
- Optimized query-specific data structures.
- Projection rebuilding.

The objective is to understand CQRS beyond simply separating controllers and services.

# 7. Planix III — Distributed Architecture

Introduce distributed processing where it provides meaningful value.

- Kafka command processing.
- Transactional outbox.
- Idempotent consumers.
- Independent projectors.
- Retry strategies and dead-letter queues.
- Event-driven notifications.
- Asynchronous command status.
- Eventual consistency and recovery.
- Distributed failure testing.

The objective is to understand the operational cost and benefits of distributed CQRS.

# 8. Planix IV — Advanced Engineering

Explore advanced distributed-system and architectural capabilities.

- Projection versioning.
- Event replay.
- Temporal queries.
- Advanced scheduling reliability.
- Observability.
- Performance optimization.
- Advanced consistency strategies.
- Architecture evolution and resilience.

The objective is to understand the boundaries and trade-offs of a sophisticated CQRS architecture.

---

# 9. Engineering Guidelines

These principles apply throughout development.

1. Prefer a modular monolith initially.
2. Keep domain logic independent of frameworks.
3. Separate business rules from infrastructure.
4. Use explicit application commands and queries.
5. Keep database access behind appropriate abstractions.
6. Write tests for domain invariants.
7. Use database migrations.
8. Avoid premature abstractions.
9. Do not introduce distributed infrastructure before its corresponding milestone.
10. Preserve historical information where it has business value.
11. Use explicit timestamps and consistent time-zone handling.
12. Document significant architectural decisions.

## Architecture evolution

The initial implementation should make later CQRS adoption possible without pretending to implement full CQRS from day one.

Do not build an event-sourced system in Planix I.

Do not introduce Kafka simply because it appears in a later milestone.

Do not create unnecessary abstractions for hypothetical future requirements.

Implement the simplest architecture that correctly supports the current product requirements.

---

# 10. Instructions for AI Coding Agents

You are working on Planix, a Personal Operations Platform.

Your primary responsibility is to implement the currently authorized milestone while preserving the product vision and domain rules defined in this document.

## Working rules

1. Read this specification before implementing features.
2. Inspect the existing repository before making architectural decisions.
3. Identify the current milestone and its acceptance criteria.
4. Do not implement future milestones without explicit authorization.
5. Do not silently change domain concepts or business invariants.
6. Do not introduce unnecessary dependencies.
7. Prefer small, independently reviewable changes.
8. Write tests alongside implementation.
9. Run relevant tests before declaring work complete.
10. Update documentation when implementation decisions change.

## Decision-making rules

When requirements are ambiguous:

- Prefer the simplest solution consistent with the product vision.
- Do not invent major product capabilities.
- Identify decisions that affect domain boundaries or data integrity.
- Ask for clarification before making irreversible architectural decisions.
- Clearly distinguish proposed improvements from approved requirements.

## Completion reports

At the end of each implementation task, report:

- What was implemented.
- Which acceptance criteria were satisfied.
- Tests executed and their results.
- Architectural decisions made.
- Known limitations.
- Any decisions requiring product-owner approval.

## Most important instruction

Planix is a product first and an architectural learning project second.

Do not sacrifice usability for architectural sophistication.

The application must remain useful at every milestone.

**Build something the user actually wants to open every day.**
