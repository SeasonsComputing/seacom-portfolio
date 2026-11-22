# Software Construction Process

Software construction at Seasons Computing combines human judgment, AI-assisted reasoning,
scoped execution, and independent verification. The process connects decisions to the software
that implements them, preserving the reasoning and evidence needed to carry work across
sessions, tools, and projects.

Four documents describe the process: the Three-Role Model, the Constitution, Construction
Conventions, and the Effort Methodology. Together they establish who participates, who decides,
how software is constructed, and how work reaches verified delivery.

## 1. The Four Parts

| Document                                                                          | Purpose                  | Read it to understand                                                                             |
| --------------------------------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------- |
| [Three-Role Model (3rm)](markdown.html?documentation/tvk-mod-3rm.md)              | Roles and collaboration  | How the Chief Architect, AI Architect, and AI Coding Engine work together.                        |
| [Software Architecture Constitution](markdown.html?documentation/CONSTITUTION.md) | Authority and boundaries | Who authorizes production, what must remain invariant, and how conflicts are resolved.            |
| [Software Construction Conventions](markdown.html?documentation/CONVENTIONS.md)   | Construction practice    | How code is organized, written, and checked within the established architecture.                  |
| [Effort Methodology](markdown.html?documentation/EFFORT.md)                       | Work and continuity      | How needs become briefs, decisions become scoped work, and delivered work is verified and closed. |

These documents have distinct responsibilities. The Three-Role Model explains the reasoning
behind the operating model. The Constitution establishes its binding authority. Conventions
provide the construction rules within that authority. Effort defines the records and lifecycle
that make work traceable.

## 2. Governance Above the Project

Seasons Computing governance sits above individual projects. Each project applies it to a
particular domain, architecture, product, and implementation.

```text
              Software Construction Process
  Three-Role Model · Constitution · Conventions · Effort
                         |
                         v
                  Individual project
  Domain · Architecture · Design language · Product intent
                         |
                         v
                 Project operations
  AGENTS.md · Work records · Code · Guards and checks
```

This diagram shows scope, rather than document precedence. The Constitution defines the
precedence rules: project domain, architecture, and design-language documents retain their
stated authority over construction conventions and agent instructions.

A project's `AGENTS.md` translates the governing process into instructions for agents working
in that repository: what context to read, how to establish scope, which checks to run, and how
to report results. It is maintained per project and remains subordinate to the governing
documents.

Project instructions connect governance to daily execution. The shared process supplies
continuity across projects; each project's documents supply the meaning and constraints of
its own system.

## 3. People, Reasoning, and Authority

The Three-Role Model separates three responsibilities:

- **Chief Architect:** owns human judgment, product intent, architectural decisions, and
  production authorization.
- **AI Architect:** assists with strategic reasoning, explores alternatives, and helps turn
  decisions into documented direction.
- **AI Coding Engine:** assists with tactical reasoning in the repository, executes approved
  changes, and reports evidence from files, diffs, tests, and guards.

The Chief Architect works with the AI Architect on foundational questions and with the AI
Coding Engine on implementation within established boundaries. Reasoning can be shared across
these roles. Decision authority remains with the Chief Architect.

The Constitution distinguishes exploration, foundation, feature, and repair work. Each mode
sets the appropriate reasoning posture and production boundaries. Scope authorization connects
discussion to execution.

## 4. From Need to Verified Delivery

The process carries a need through decisions, construction, and evidence of completion:

1. **Capture the need.** Record the incident, user need, discovery question, or design concern
   while its evidence is available. Effort distinguishes decided work from questions that
   still require a decision.
2. **Explore and decide.** Read the applicable governance and project context. Establish the
   operating mode, examine alternatives, and resolve the decisions that belong to the Chief
   Architect. Foundational decisions lead implementation through documentation.
3. **Authorize a scope.** Identify the intended outcome, affected assets, boundaries, and
   required checks. The Chief Architect authorizes production within that scope.
4. **Construct and check.** The AI Coding Engine follows the project's architecture and
   Construction Conventions, runs the required checks, and reports results. New decisions
   beyond the approved scope return to the Chief Architect.
5. **Review, verify, and close.** Shipped work receives review and independent verification.
   The effort record captures the outcome and disposition of remaining items before closure.

Briefs preserve the design and decision trail. Handoffs preserve the working state of unfinished
sessions. Guards and checks provide executable evidence. Together these let work continue
across session boundaries without depending on an agent's memory.

## 5. Earlier Models and Exploration

The current Three-Role Model and Constitution are linked above. Earlier versions remain
available as a record of the process's development:

- **Version 2.0:** [Three-Role Model](markdown.html?documentation/tvk-mod-3rm-v2-0.md)
  and [Constitution](markdown.html?documentation/CONSTITUTION-v2-0.md).
- **Version 1.0:** [Three-Role Model](markdown.html?documentation/tvk-mod-3rm-v1.md)
  and [Constitution](markdown.html?documentation/CONSTITUTION-v1.md).

The [Four-Role Model](markdown.html?documentation/tvk-mod-4rm.md) and
[Swarm Orchestration Model](markdown.html?documentation/tvk-mod-som.md) are exploratory.
They are not part of the current operating process. The Critic's audit role is realized in
the Three-Role Model through executable guards under Constitution §9.
