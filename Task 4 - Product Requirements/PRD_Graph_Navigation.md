# Product Requirements Document

## Improved Graph Navigation in Code0

**Author:** Tejaswi Ratna Satya Lakshmi Jaddu  
**Product:** Code0 – VS Code Extension  
**Version:** 1.0  
**Status:** Proposed

## 1. Product Background

Code0's dependency graph helps developers understand repository architecture, module relationships and dependencies through visual exploration.

While evaluating Code0 using Hoppscotch, I found the graph particularly useful for understanding relationships between packages without manually exploring numerous source files.

This PRD focuses on improving the existing graph experience through consistent repository filtering, clearer grouping controls and module bookmarking.

## 2. Problem Statement

Developers working with large or multiple repositories need an efficient way to explore dependencies at different levels of detail.

During my evaluation, I observed inconsistent repository visibility when selecting a specific repository, difficulties with grouping level selection and the absence of a visible bookmarking option.

These limitations can make navigation less convenient, particularly when developers are unfamiliar with the codebase or need to revisit important modules frequently.

## 3. Product Objectives

- Ensure consistent repository filtering across graph grouping levels.
- Make grouping controls easier to understand and operate.
- Reduce the effort required to locate and revisit important modules.
- Improve the overall graph navigation experience without changing its core dependency visualisation functionality.

## 4. Product Scope

The proposal focuses on improving the existing graph navigation experience in Code0 while retaining its current functionality.

### In Scope

- Consistent repository filtering.
- Clear and descriptive graph grouping labels.
- Improved grouping control interaction.
- Creating and removing module bookmarks.
- Saving bookmarks across sessions.
- Quick navigation to bookmarked modules.

### Out of Scope

- Changes to the existing dependency detection and indexing mechanisms.
- Sharing bookmarks across team members.

The aim is to make the existing graph easier to navigate rather than introduce major architectural changes.
## 5. Target Personas

### 5.1 Developer New to a Codebase

A developer joining a new project or exploring an unfamiliar open-source repository. They need to understand the project structure, identify important modules and navigate dependencies without spending too much time manually exploring files.

Clear repository filtering and descriptive graph grouping controls would help them understand the codebase more efficiently.

### 5.2 Experienced Developer

A developer working across large projects or multiple repositories. They frequently investigate dependencies, assess the impact of changes and revisit important modules during development.

Consistent repository filtering and module bookmarking would help them navigate relevant code and reduce repetitive exploration.

### 5.3 Technical Lead

A technical lead responsible for understanding system architecture, reviewing changes and helping team members navigate the codebase.

A clearer dependency graph would help them explain module relationships, investigate architectural dependencies and support developer onboarding.
## 6. User Stories

| No. | User Story |
|---|---|
| 1 | As a developer working across multiple repositories, I want to view only my selected repository so that I can focus on the relevant dependencies. |
| 2 | As a developer exploring an unfamiliar codebase, I want clear grouping labels so that I can understand what each graph level represents. |
| 3 | As a developer navigating the graph, I want to select grouping levels without having to make repeated attempts. |
| 4 | As a developer exploring important modules, I want to bookmark them so that I can revisit them easily. |
| 5 | As a returning developer, I want my bookmarks to be saved across sessions so that I can continue where I left off. |
| 6 | As a developer, I want to remove bookmarks that are no longer relevant. |
| 7 | As a technical lead, I want to switch between individual and combined repository views to understand internal and cross-repository dependencies. |

These user stories are based on the developer needs identified during my product exploration and research.
## 7. Functional Requirements

### 7.1 Repository Filtering

- The graph should display only the selected repository when an individual repository is selected.
- Changing the grouping level should not reset the repository selection.
- The existing "All repositories" option should continue to display cross-repository relationships.
- The selected repository should be clearly visible throughout graph exploration.

### 7.2 Graph Grouping Controls

- Each grouping level should have a descriptive label.
- Users should be able to select their intended grouping level without repeated attempts.
- The currently selected grouping level should be clearly indicated.
- Changing the grouping level should preserve the selected repository.

### 7.3 Module Bookmarking

- Users should be able to bookmark a module from its node details panel.
- Bookmarked modules should be accessible through a dedicated section within the Graph interface.
- Selecting a bookmark should navigate to the corresponding module.
- Users should be able to remove bookmarks.
- Duplicate bookmarks should be prevented.
- Bookmarks should remain available after restarting VS Code.
- If a bookmarked module is no longer available, the interface should inform the user.

## 8. Non-Functional Requirements

| Requirement | Description |
|---|---|
| Performance | Filtering, grouping and bookmarking should not noticeably reduce the existing graph's responsiveness. |
| Usability | Controls should be easy to understand and consistent with the existing Code0 interface. |
| Reliability | Repository selection and saved bookmarks should behave consistently across sessions and graph updates. |
| Compatibility | The improvements should work within the existing VS Code extension environment. |
| Privacy | Bookmarks should initially be stored locally without requiring additional source code sharing. |
| Accessibility | Grouping controls and bookmark actions should support keyboard navigation and clear visual indicators. |

The requirements focus on improving the existing graph experience while preserving its current dependency visualisation capabilities.
## 9. User Journey

The following journey represents how a developer could explore Hoppscotch using the proposed graph improvements.

| Stage | Developer Action | Expected Experience |
|---|---|---|
| Entry | Opens the Graph interface | Views available repositories and graph controls |
| Repository selection | Selects Hoppscotch | Views only the selected repository |
| Exploration | Selects a grouping level | Understands the architecture at the desired level of detail |
| Investigation | Selects an important module | Explores its incoming and outgoing dependencies |
| Bookmarking | Saves the selected module | Module is added to the bookmarks section |
| Returning | Opens Code0 in a later session | Accesses previously bookmarked modules directly |

The proposed journey reduces unnecessary navigation while preserving the existing graph exploration workflow.

## 10. Workflow Diagrams

The following workflows illustrate the proposed repository filtering, graph grouping and bookmarking interactions.
### 10.1 Repository Selection and Graph Exploration

```mermaid
flowchart TD
    A[Open Code0 Graph] --> B[Select repository]
    B --> C[Specific repository]
    B --> D[All repositories]
    C --> E[Display filtered graph]
    D --> F[Display combined graph]
    E --> G[Choose grouping level]
    F --> G
    G --> H[Explore dependency graph]
    H --> I[Select a module]
    I --> J[View module dependencies]
```
### 10.2 Module Bookmarking and Revisiting

```mermaid
flowchart TD
    A[Select a module in Graph] --> B[Open node details]
    B --> C[Click Bookmark]
    C --> D[Save module reference]
    D --> E[Module added to bookmarks]
    E --> F[Open Code0 in a later session]
    F --> G[Open bookmarks]
    G --> H[Select saved module]
    H --> I{Is module available?}
    I -->|Yes| J[Navigate to module]
    I -->|No| K[Display unavailable module message]
    K --> L[Remove outdated bookmark]
```

## 11. UI Wireframe

The proposed wireframe retains the existing Code0 Graph interface with a few changes to improve navigation without introducing a major redesign.

![Proposed Graph Navigation Interface](./evidence/Graph_Navigation_Wireframe.svg)
*Figure 1: Proposed Graph interface with improved repository filtering, descriptive grouping controls and module bookmarking.*

The main changes illustrated in the wireframe are:

- **Repository filtering:** Displays only the selected repository when exploring an individual codebase.
- **Grouping controls:** Retains the existing slider with descriptive labels such as Overview, Packages and Files.
- **Module bookmarking:** Introduces an option in the node details panel to save or remove a module.
- **Saved Modules:** Provides a dedicated section for accessing previously bookmarked modules within the selected repository.

The existing dependency visualisation and node details remain unchanged in functionality.

This wireframe represents a proposed design concept rather than an implemented feature. The exact layout and grouping labels can be refined based on usability testing and technical feasibility.

## 12. Implementation Roadmap

| Milestone | Planned Work | Expected Outcome |
|---|---|---|
| Phase 1 | Investigate and resolve repository filtering inconsistencies. | A consistent repository-specific graph view across grouping levels. |
| Phase 2 | Introduce descriptive grouping labels and improve slider interaction. | Easier navigation between different levels of detail. |
| Phase 3 | Introduce module bookmarking, local storage and navigation to saved modules. | Convenient access to previously explored modules. |
| Phase 4 | Conduct usability testing, regression testing and address feedback. | A stable and improved graph navigation experience. |

I would recommend releasing repository filtering and grouping improvements first, as they address the usability issues observed during my evaluation.

Module bookmarking can follow as an additional enhancement once the core navigation experience is stable.

The roadmap represents a suggested implementation sequence. Actual timelines would depend on engineering capacity and the existing technical architecture.
## 13. Success Metrics

The effectiveness of these improvements can be evaluated by observing how developers navigate unfamiliar repositories before and after the changes.

| Metric | Proposed Target |
|---|---|
| Repository filtering accuracy | No unrelated repository nodes displayed when a specific repository is selected. |
| Grouping selection accuracy | At least 95% of grouping selections work on the first attempt during usability testing. |
| Module discovery time | 20% reduction in the average time taken to locate a specified module. |
| Bookmark persistence | All valid saved modules remain available after restarting VS Code during testing. |
| User satisfaction | Average rating of at least 4 out of 5 for graph navigation usability. |

These are proposed targets rather than measured results. Baseline measurements should be collected before implementation using the existing interface.

## 14. Acceptance Criteria

The feature can be considered ready for release when the following conditions are met:

**Repository filtering**

- Selecting a specific repository displays only its relevant nodes and internal relationships.
- Changing the grouping level does not reset the repository selection.
- The All Repositories option continues to support cross-repository exploration.

**Grouping controls**

- Each grouping level has a clear and meaningful label.
- Selecting a grouping level updates the graph correctly.
- The currently selected level is clearly indicated.

**Module bookmarking**

- Users can save and remove modules from the node details panel.
- Saved modules remain available after restarting VS Code.
- Selecting a saved module navigates to the corresponding graph node.
- Duplicate bookmarks are prevented.
- An appropriate message is displayed if a saved module is no longer available.

Existing graph exploration and dependency visualisation should continue to work without regression.
