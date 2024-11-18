## Project Scoping Template

This template can be used as part of organizational planning process. It will allow teams to capture context about project scoping and enable transparency/reviewing of assumptions being made that may affect overall scope of the project, and ultimately help provide more accurate estimates at earlier stages of planning before LLDs are complete.

Guidelines:

* Document title should have format of [Scoping] <Project Title> where <Project Title> aligns with project titles as they are tracked in other project management tools.
* One scoping document for each project that will provide details about how we reached our scoping estimates.
* Having a technical design is not a pre-requisite for this. However, in order to scope the project, some assumptions will have to be made about the design. This doc should capture what those assumptions are.

## Project Artifacts

Provide links to all existing project artifacts, including any requirements docs, problem statements, etc.

## Scope Breakdown

Provide bullet pointed (or table) list of elements that are included in the estimate at lowest level of granularity that is possible at the current stage (e.g. OP1 will probably be less granular than OP2).

Example:

* Technical design (2w)
* Implement and test API fooBar (2-4w)
    * Assumption: unclear if this will require a new API or not until we have more detailed requirements
* Integrate with abcService API (4-6w)
    * Assumption: teamX has abcService available, otherwise we must integrate with datasource Y directly which can change the scope.
* Integration testing (4-8w)
* Launch support (4-6w)
* Total:
    * Low estimate: 16w
    * High estimate: 26w

## Risks, Assumptions & Unknowns

What big risks are there, or what big assumptions are we making that if they turn out a different way could materially impact the scope of this project?

## Dependencies

List each external team that has to do work in order for this project to succeed, along with the scoping of the effort from each team.

## Milestones

Best effort to provide high-level project milestones (dates not required)
