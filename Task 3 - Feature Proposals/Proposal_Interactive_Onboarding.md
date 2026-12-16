# Feature Proposal 3: Interactive Codebase Onboarding

## 1. Overview

One of the challenges developers face when joining a new project is understanding where to begin and which parts of the codebase to explore first.

During my evaluation, Code0 helped me understand Hoppscotch's architecture, package responsibilities and recommended learning order. This proposal builds on that existing capability by introducing a more interactive and structured onboarding experience.

## 2. Problem Statement

I asked Code0 to generate an onboarding checklist for Hoppscotch. It provided a useful sequence of learning activities along with relevant source file references.

However, I noticed that:

- The checklist items could not be marked as completed.
- The referenced source files could not be opened directly from the response.
- There was no visible progress tracking within the generated checklist.

While the response was useful as a reference, an interactive guide would make it easier to follow the suggested learning path over multiple sessions.

## 3. Target Users

- **New team members:** Understanding an unfamiliar project after joining a development team.
- **Junior developers and interns:** Learning project architecture and development workflows.
- **Open-source contributors:** Identifying relevant modules before contributing to a project.
- **Experienced developers:** Getting familiar with a new service or repository within a larger system.
## 4. Proposed Solution

### 4.1 Interactive Onboarding Checklist

Extend Code0's existing onboarding responses into an interactive checklist based on the repository structure, important modules and recommended learning order.

Developers should be able to mark individual activities as completed as they explore the codebase.

### 4.2 Direct Source File Navigation

Make the source file references within the onboarding guide clickable so that developers can open the corresponding files directly in the VS Code editor.

This would reduce the need to manually search for files while following the guide.

### 4.3 Progress Tracking

Display onboarding progress based on the number of completed activities.

The checklist and its progress should be saved for each repository, allowing developers to continue from where they left off, even after closing VS Code.

## 5. User Workflow

Consider a developer joining the Hoppscotch project.

1. The developer asks Code0 to create an onboarding guide for the repository.
2. Code0 generates a structured checklist covering the project architecture, important packages and development workflows.
3. The developer starts by exploring the recommended README and configuration files.
4. They open the referenced source files directly from the checklist.
5. After understanding each section, they mark the corresponding activity as completed.
6. Code0 updates the onboarding progress.
7. The developer closes VS Code and resumes the remaining activities during a later session.

## 6. Expected Outcomes

- A clearer starting point for developers exploring unfamiliar repositories.
- Less time spent manually locating recommended source files.
- Better continuity when learning a codebase across multiple sessions.
- A more practical onboarding experience that developers can follow at their own pace.

Rather than replacing Code0's existing onboarding responses, this proposal makes them more actionable and easier to follow.
## 7. Technical Considerations

### Checklist Generation

The existing AI-generated onboarding response could be extended into a structured format containing learning activities, descriptions and relevant source file paths.

### Source File Navigation

The implementation could use VS Code's existing editor APIs to open referenced files directly from the checklist. File paths should be validated before opening them, as AI-generated references may occasionally be incorrect or outdated.

### Progress Tracking

Onboarding progress could initially be stored locally using VS Code's extension storage. Each checklist should be associated with its respective repository to avoid mixing progress across different projects.

The implementation should also consider situations where referenced files are moved, renamed or deleted.

## 8. Dependencies

- Existing AI-assisted codebase analysis.
- Repository structure and source file information.
- VS Code editor and extension storage APIs.
- A user interface for displaying interactive checklists.

The exact implementation would depend on Code0's existing architecture.

## 9. Suggested Implementation Order

**Phase 1 – Interactive checklist**

Convert onboarding responses into structured activities with selectable checkboxes.

**Phase 2 – Source file navigation**

Introduce clickable source references with file path validation.

**Phase 3 – Progress persistence**

Save repository-specific checklists and completion progress across sessions.

This approach would allow the core onboarding experience to be introduced first, followed by additional functionality.

## 10. Measuring Success

The effectiveness of interactive onboarding could be evaluated through:

- Time taken to locate recommended source files.
- Percentage of onboarding activities completed.
- Percentage of developers returning to an unfinished checklist.
- Developer feedback on the usefulness of the onboarding guide.

These measurements could help determine whether the feature makes learning an unfamiliar codebase easier and more structured.