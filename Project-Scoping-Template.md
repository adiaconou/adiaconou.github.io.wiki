## Project Scoping Template

This template can be used as part of the OP planning process. It will allow teams to capture context about project scoping and enable transparency/reviewing of assumptions being made that may affect overall scope of the project, and ultimately help provide more accurate estimates at earlier stages of planning before LLDs are complete.

Guidelines:

* Document title should have format of [Scoping] <Project Title> where <Project Title> aligns with project titles as they are tracked for OP planning in [Asana](https://app.asana.com/0/1207668719608705/1207678367272757).
* One scoping document for each project that will provide details about how we reached our scoping estimates.
* Having a technical design is not a pre-requisite for this. However, in order to scope the project, some assumptions will have to be made about the design. This doc should capture what those assumptions are.

## Project Artifacts

Provide links to all existing project artifacts, including Asana pages, BRDs, etc.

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

## Unknowns

List any known unknowns or big areas of uncertainty that may impact the scope.