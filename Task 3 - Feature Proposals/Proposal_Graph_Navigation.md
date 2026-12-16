# Feature Proposal 1: Improved Graph Navigation

## 1. Overview

The dependency graph is one of the features I found most useful while exploring Code0. It helped me understand how different packages in Hoppscotch were connected without having to manually navigate through several source files.

This proposal focuses on improving the existing graph navigation experience, particularly when working with large or multiple repositories.

## 2. Problem Statement

During my exploration, I identified three areas where graph navigation could be improved:

- Nodes from TurfTrack remained visible even after selecting Hoppscotch from the repository dropdown.
- The grouping levels were not immediately clear, and selecting the intended slider position sometimes required multiple attempts.
- There was no dedicated bookmarking option that I could find for revisiting important modules.

Although the existing graph provides useful dependency information, addressing these areas would make it easier for developers to explore and navigate complex codebases.

## 3. Target Users

- **New developers:** Understanding the architecture of an unfamiliar project.
- **Experienced developers:** Exploring dependencies before making changes.
- **Developers working across repositories:** Switching between individual projects and cross-repository relationships.
- **Technical leads:** Reviewing module interactions and explaining system architecture to team members.
## 4. Proposed Solution

### 4.1 Repository-Specific Graph View

Improve the existing repository dropdown so that the graph consistently reflects the selected repository, regardless of the grouping level.

When developers want to understand relationships between multiple repositories, they can switch to the existing "All repositories" option. The selected repository should remain unchanged when adjusting other graph controls.

### 4.2 Clearer Grouping Controls

Retain the existing grouping functionality but introduce descriptive labels that explain what each level represents.

The slider interaction should also be improved so that developers can select their preferred grouping level accurately. A short tooltip explaining each level could help first-time users understand the available options.

### 4.3 Module Bookmarking

Introduce a bookmark option in the existing node details panel. Developers should be able to save important modules and access them through a dedicated bookmarks section within the Graph interface.

Bookmarks should be associated with their respective repositories and remain available across sessions. Users should also be able to remove bookmarks when they are no longer needed.

## 5. User Workflow

Consider a developer exploring Hoppscotch for the first time.

1. The developer opens the Graph interface and selects Hoppscotch from the repository dropdown.
2. The graph displays the selected repository without unrelated project nodes.
3. The developer selects a suitable grouping level to understand the overall architecture.
4. They select the `hoppscotch-common` package and explore its incoming and outgoing dependencies.
5. They bookmark the package for further investigation.
6. They switch to a more detailed grouping level to explore individual components.
7. During a later session, they access the bookmarked package directly instead of locating it again.

The workflow builds on Code0's existing graph functionality while making repository exploration more focused and convenient.

## 6. Expected Outcomes

- Easier navigation across large and multiple repositories.
- Less confusion when switching between graph grouping levels.
- Reduced time spent locating previously explored modules.
- A more intuitive graph experience for first-time users.

These improvements would strengthen an existing feature without requiring developers to learn an entirely new workflow.
## 7. Technical Considerations

### Repository Filtering

The existing graph filtering logic should be reviewed to ensure that the selected repository is respected when changing grouping levels. Particular attention should be given to cross-repository relationships and grouped nodes.

### Grouping Controls

This improvement would mainly involve changes to the existing user interface. The descriptive labels should accurately represent the underlying grouping logic without affecting how dependencies are calculated.

### Module Bookmarking

Bookmarks could initially be stored locally using VS Code's extension storage. Each bookmark should contain a repository identifier and a stable reference to the selected module.

The implementation should also handle situations where a bookmarked module is renamed, moved or removed.

## 8. Dependencies

The proposed improvements would depend on:

- Existing graph visualisation and repository filtering functionality.
- Graph grouping and node identification logic.
- VS Code extension storage for bookmark persistence.
- Existing node details and navigation components.

The exact implementation would depend on Code0's internal architecture.

## 9. Suggested Implementation Order

**Phase 1 – Repository filtering**

Resolve inconsistent repository visibility across grouping levels.

**Phase 2 – Grouping controls**

Introduce descriptive labels and improve slider interaction.

**Phase 3 – Module bookmarking**

Add bookmark creation, removal, persistence and navigation.

I would prioritise repository filtering because it directly affects the developer's ability to focus on a selected codebase. Bookmarking can be introduced later as an additional convenience.

## 10. Measuring Success

The effectiveness of these improvements could be evaluated through:

- Time taken to locate a specific module.
- Number of attempts required to select a grouping level.
- Consistency of repository filtering across grouping levels.
- Time taken to revisit previously explored modules.
- Developer feedback on graph navigation.

These measurements could be collected through usability testing before and after implementation.