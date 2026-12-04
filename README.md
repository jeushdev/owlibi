<p align="center">
  <img src="docs/images/owlibi.png" width="80" alt="Owlibi's owl with a magnifying glass">
</p>

<h1 align="center">𐔌 .⋮ Owlibi .ᐟ ₊ ꒱</h1>
<p align="center"><strong>A group-project alibi, one approved task at a time.</strong></p>
<p align="center">
  <strong>OOP 101 · CS2103</strong><br>
  3 of a Kind<br>
  John Allen P. Alvarez · Jeush Samuel L. Bantayaon · Julia M. Fernando
</p>

## ‧₊˚ ┊ Overview

When a professor asks who did what, the answer can be scattered across a group chat. Owlibi gives student teams a shared record of who agreed to each task, what was approved, and how the completed points were split.

```text
Accept the task → Start work → Submit for review → Leader approves → Points count
```

### 🎬 Demo Video

A 90-second walkthrough of Owlibi, from setting up a project to exporting the professor report.

https://github.com/user-attachments/assets/21bd2a44-910a-4f05-ba14-f41f89d8670d

### Problem and Objectives

**The problem.** In most student group projects, tasks are handed out in a group chat. Nobody records who agreed to what, work gets called "done" without anyone checking it, and when the deadline comes the team argues over who contributed. The professor only sees the final output and has no fair way to tell the members' shares apart.

**Who it is for.** Student teams of two to six members, led by one project leader. The professor receives the exported report and does not need an account.

**Objectives.**
1. Record each task's agreement (who is assigned and how many effort points it is worth) before work starts.
2. Count only work that the leader has reviewed and approved.
3. Warn the team early about uneven workloads and approaching deadlines.
4. Give the professor a clear, exportable record of each member's completed work.

**Out of scope for this version.** Instructor accounts, grading integrations, offline editing, native mobile apps, and live push updates.

## ‧₊˚ ┊ Project Features

1. **Set up the project.** Start from scratch or use an editable template. Invite up to six people total, including the project leader.
2. **Agree before starting.** Add a task, assign one or more members, and set its effort points. Each assignee accepts the current agreement before work starts. If the effort points or assignees change, every current assignee must accept the revised agreement before the task can advance.
3. **Review before counting.** Assignees submit work for review. The project leader can approve the task or send it back for another pass.
4. **Check the workload.** See where open effort is concentrated and which deadlines are approaching. The activity history records changes such as task edits and approvals.
5. **Share the record.** Completed points are split equally among a task’s assignees. The leader can export an Excel professor report with a project summary, member contributions, task details, workload, activity history, and project rules.

> If two members share an approved 8-point task, each gets 4 completed points. The percentage on **Completed points** is that member’s share of the project’s approved effort points. The team supplies those estimates.

## ‧₊˚ ┊ OOP Principles Applied

### 🦉 Why Object-Oriented Programming

A task moves from agreement to review and approval. Java classes keep the rules for changing a task in one place and let different actions share the same status-checking code. [Design notes](docs/DESIGN.md)

### 💡 Abstraction

Click **Accept current assignment and points**. That one button lets a member accept the task while `TaskService.accept()` checks their assignment, checks that the agreement is current, and saves the acceptance. [TaskService.java](server-api/src/main/java/dev/owlibi/tasks/TaskService.java#L293-L322)

### 💊 Encapsulation

Each assignee can accept for themselves, and only the project leader can approve a task. `TaskService` keeps its internal task and assignment records private. Its public methods check who is making the request before they save a change. [TaskService.java](server-api/src/main/java/dev/owlibi/tasks/TaskService.java#L65-L75) · [Task update checks](server-api/src/main/java/dev/owlibi/tasks/TaskService.java#L334-L366)

### 🧬 Inheritance

**Start task** moves a task from **To do** to **In progress**. **Request leader review** moves it from **In progress** to **Review**. Both action classes extend `TaskTransition` and inherit its `next()` method. Each action supplies its own starting and next statuses, and the inherited method checks whether the move is allowed. [TaskTransition.java](server-api/src/main/java/dev/owlibi/tasks/TaskTransition.java#L22-L92)

### 🎭 Polymorphism

Open a task in **Review** as the leader. **Return for changes** requires a reason and moves the task back to **In progress**. **Approve task** moves it to **Done** without asking for a reason. The service calls `requiresReason()` for both actions. Java runs the version for the selected action, so `Return` answers `true` and `Approve` answers `false`. [TaskService.java](server-api/src/main/java/dev/owlibi/tasks/TaskService.java#L334-L356) · [TaskTransition.java](server-api/src/main/java/dev/owlibi/tasks/TaskTransition.java#L95-L115)

**Excel export example.** As the leader, open **Completed points**, click **Export professor report (.xlsx)**, and open the workbook. The **Member contributions** tab shows each member’s completed points. The **Activity history** tab shows actions such as approvals and returns. Both sheets start with the same shared `write()` method, which calls `writeRows()`. Java runs each sheet’s own version of `writeRows()`, so the same call produces a different table. [Shared method](server-api/src/main/java/dev/owlibi/reports/ReportSheet.java#L71-L100) · [Member contributions](server-api/src/main/java/dev/owlibi/reports/MemberContributionsSheet.java#L20-L28) · [Activity history](server-api/src/main/java/dev/owlibi/reports/ActivityHistorySheet.java#L17-L24)

### 🏗️ Overall OOP Design

`TaskService` handles task changes. `TaskTransition` provides the shared rules for moving between statuses, and each action defines the rules specific to that move. The [UML diagrams](docs/UML.md) show how the classes fit together.

**Try it on the board.** Create a 4-point task as leader and assign it to a member. As the member, accept it, start it, and request leader review. As leader, return it with a reason. Have the member request review again, then approve it and open **Completed points** to see the result.

## ‧₊˚ ┊ Project Structure

```text
owlibi/
├── server-api/                        Java 21 + Spring Boot server
│   └── src/
│       ├── main/java/dev/owlibi/
│       │   ├── tasks/                 TaskTransition and its 6 moves, TaskStatus, TaskService
│       │   ├── reports/               ReportSection, ReportSheet and its 6 sheets, ReportWorkbook
│       │   ├── projects/              Projects, invitations, project rules, ProjectRole
│       │   ├── summaries/             Completed points and workload, DueState
│       │   ├── snapshots/             One consistent read of a project for summaries and reports
│       │   ├── security/              Sign-in, sessions, and request filters
│       │   ├── templates/             Project templates loaded from JSON
│       │   ├── web/                   Validation (Fields), errors (ApiFailure), JSON bodies
│       │   └── config/ health/ hosting/
│       ├── main/resources/            Settings, SQL migrations V1–V4, template catalogue
│       └── test/java/                 JUnit and Testcontainers tests
├── web-client/
│   ├── src/                           HTML, CSS, and JavaScript
│   ├── scripts/                       Browser asset build
│   └── tests/unit/                    Web unit tests
├── docs/                              Design notes, UML, architecture, AI usage
├── hosting/                           Render and Supabase setup
└── compose.yaml                       Local PostgreSQL setup
```

### 🗺️ UML Class Diagram

A simplified view of the main classes. Hollow triangles show inheritance, dashed lines with hollow triangles show an interface being implemented, and plain arrows show which class uses which. The full diagrams, with fields, methods and visibility, are in [docs/UML.md](docs/UML.md).

```mermaid
classDiagram
    direction LR
    class TaskTransition {
        <<abstract>>
        -String action
        -TaskStatus target
        -Set~TaskStatus~ sources
        +next(TaskStatus) Optional~TaskStatus~
        +firstStart(current, now) Instant
        +openToAssignees()* boolean
        +requiresReason()* boolean
        +requiresAcceptance()* boolean
    }
    class TaskStatus {
        <<enumeration>>
        TODO
        IN_PROGRESS
        REVIEW
        DONE
        CANCELLED
        -String label
        +isClosed() boolean
        +countsAsRemaining() boolean
        +label() String
    }
    class TaskService {
        -JdbcTemplate jdbc
        -Clock clock
        -SnapshotService snapshots
        +accept()
        +transition()
    }
    class ReportSection {
        <<interface>>
        +label() String
        +write(book, styles, budget)
    }
    class ReportSheet {
        <<abstract>>
        -String label
        -int[] columnWidths
        +write(book, styles, budget)
        #subtitle()* String
        #writeRows()*
    }
    TaskTransition <|-- Start
    TaskTransition <|-- SubmitReview
    TaskTransition <|-- Approve
    TaskTransition <|-- Return
    TaskTransition <|-- Reopen
    TaskTransition <|-- Cancel
    TaskTransition --> TaskStatus
    TaskController --> TaskService
    TaskService ..> TaskTransition
    TaskService --> ProjectRole
    TaskService --> SnapshotService
    ReportSection <|.. ReportSheet
    ReportSheet <|-- ProjectSummarySheet
    ReportSheet <|-- MemberContributionsSheet
    ReportSheet <|-- TaskDetailsSheet
    ReportSheet <|-- WorkloadSheet
    ReportSheet <|-- ActivityHistorySheet
    ReportSheet <|-- ProjectRulesSheet
    ReportController --> ReportWorkbook
    ReportWorkbook ..> ReportSection
    RuntimeException <|-- ApiFailure
    AutoCloseable <|.. ReportWorkspace
```

## ‧₊˚ ┊ External Libraries and Tools

| Library or tool | Version | What Owlibi uses it for |
| --- | --- | --- |
| Java | 21 | Language and runtime for the server |
| Spring Boot (Web MVC, Security, JDBC) | 4.1.1 | REST API, sign-in sessions, CSRF protection, database access |
| PostgreSQL and its JDBC driver | 17 | Stores accounts, projects, tasks, and activity history |
| Flyway | Managed by Spring Boot | Versioned database migrations (`V1` to `V4`) |
| Jackson | 3.1.7 | Converts Java objects to and from JSON |
| Apache POI (`poi-ooxml`) | 5.5.1 | Builds the Excel professor report |
| Apache Commons IO | 2.21.0 | File helpers used while writing the report |
| Embedded Apache Tomcat | 11.0.26 | Web server inside the Spring Boot app |
| JUnit and Testcontainers | Managed by Spring Boot | Unit and integration tests against a real PostgreSQL |
| Node.js | 24 | Builds the browser files and runs the web unit tests (no npm packages) |
| Maven Wrapper, Docker, Render, Supabase | | Build, local database, and hosting |

## ‧₊˚ ┊ How to Run

Install Git, JDK 21+, Node.js 24+, and Docker with Compose. The repository includes the Maven Wrapper.

```bash
git clone https://github.com/jeushdev/owlibi.git
cd owlibi
cp .env.example .env
```

Set distinct values for `OWLIBI_ADMIN_PASSWORD`, `OWLIBI_MIGRATION_PASSWORD`, and `OWLIBI_RUNTIME_PASSWORD` in `.env` before starting PostgreSQL for the first time.

```bash
docker compose --env-file .env up -d db
node web-client/scripts/build.mjs
set -a
. ./.env
set +a
./mvnw -f server-api/pom.xml spring-boot:run -Dspring-boot.run.profiles=local
```

Open [Owlibi on localhost](http://127.0.0.1:8080/) using the default port. On Windows, load the `.env` values into PowerShell and use `.\mvnw.cmd` for the Maven command.

## ‧₊˚ ┊ Sample Output and Highlights

**Highlights**

- 🔁 **Two class hierarchies we wrote ourselves:** 6 task moves under `TaskTransition` and 6 report sheets under `ReportSheet`.
- 🧩 **One interface, three enums:** `ReportSection`, `TaskStatus`, `ProjectRole`, and `DueState`.
- 🛡️ **Rules the browser cannot skip:** every task move is checked on the server, and every change is logged in the same transaction.
- 📊 **A six-sheet Excel report** the professor can open without an account.
- ✅ **188 automated tests:** 155 Java tests (many against a real PostgreSQL database) and 33 web unit tests.

**Tasks · The team’s working list**

The team used Owlibi to track its own OOP final project. The Tasks table shows what was assigned, who accepted, and what was due.

<img src="docs/images/screen-tasks.png" width="100%" alt="Owlibi Tasks table showing the OOP final project, acceptance, assignees, effort points, and due dates">

**Completed points · The approved work**

Three approved tasks add up to 12 completed points in this screenshot. The allocation table shows where the totals come from. The account shown as `jeushdev` has a 5-point task and a 2-point task, giving it 7 of 12 points (58.3%). The project leader can export the professor report from this view.

<img src="docs/images/screen-completed-points.png" width="100%" alt="Completed points dashboard showing 12 points across three approved tasks and the professor report export button">

**Members · Who was on the project**

The roster shows the project leader, the members, and how many places are available.

<img src="docs/images/screen-members.png" width="100%" alt="Owlibi Members page showing three team members and their project roles">

## ‧₊˚ ┊ Thank You

Thank you for reading all the way down here! 🦉💌

Owlibi started from a question every group has heard: *"So… who actually did what?"* We built a small owl to keep the receipts, so teams can spend less time arguing about credit and more time making things together.

If Owlibi ever settles a group-chat debate for you, it has done its job. Hoot hoot! ✨

## ‧₊˚ ┊ Team Members

<table>
  <tr>
    <th>Photo</th>
    <th>Team member</th>
    <th>Project role and area</th>
  </tr>
  <tr>
    <td><img src="docs/images/allen.jpg" width="96" height="96" alt="John Allen Alvarez"></td>
    <td><strong>John Allen P. Alvarez</strong><br><a href="https://github.com/jhnllnlvrz">@jhnllnlvrz</a></td>
    <td>Member · Database migrations, templates, tasks, summaries, Excel reports, and docs</td>
  </tr>
  <tr>
    <td><img src="docs/images/jeush.jpg" width="96" height="96" alt="Jeush Samuel Bantayaon"></td>
    <td><strong>Jeush Samuel L. Bantayaon</strong><br><a href="https://github.com/jeushdev">@jeushdev</a></td>
    <td>Project leader · Repository setup, auth and security, project API, snapshots, hosting and deployment, and merging every PR</td>
  </tr>
  <tr>
    <td><img src="docs/images/julia.jpg" width="96" height="96" alt="Julia Fernando"></td>
    <td><strong>Julia M. Fernando</strong><br><a href="https://github.com/molii-julia">@molii-julia</a></td>
    <td>Member · Mockup design, the whole browser app (HTML, CSS, JS), web unit tests, and two Java web tests</td>
  </tr>
</table>

## ‧₊˚ ┊ Acknowledgment

Thank you to **Ms. Fatima Marie Agdon** for guiding us through OOP 101 and to our classmates for their feedback during the project.

---

**AI usage.** We first built an early version of Owlibi with AI tools (Codex and Claude Code), then used it as a reference while building this version ourselves. [docs/AI_USAGE.md](docs/AI_USAGE.md) lists the tools and each member's part of the project.
