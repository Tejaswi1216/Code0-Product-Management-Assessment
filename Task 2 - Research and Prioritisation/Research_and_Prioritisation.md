# Developer Problem Research

## 1. Research Objective

The purpose of this research is to understand the common difficulties developers face when working with unfamiliar or large codebases and identify areas where Code0 could provide additional value.

The research combines my hands-on experience with Hoppscotch and secondary research from published software engineering studies.

## 2. Common Developer Challenges

### 2.1 Understanding an Unfamiliar Codebase

When developers join a new project, understanding its architecture, technologies and module responsibilities can take time.

A study by Ju et al. (2021) interviewed 32 developers and 15 engineering managers at Microsoft. It identified learning, confidence building and social interaction as important aspects of developer onboarding.

During my Hoppscotch exploration, Code0 helped me understand the responsibilities of different packages and identify useful entry points.

**Opportunity for Code0:** Provide a more structured and interactive codebase onboarding experience.

### 2.2 Finding Relevant Files and Functionality

In larger repositories, developers may not immediately know which files or modules are relevant to a particular requirement.

Ko et al. (2007) studied 17 software developers and identified 21 types of information needs. Questions related to program behaviour and design decisions were among those that developers frequently had to postpone answering.

While exploring Hoppscotch, I found Code0's Functions feature useful for identifying related components. More descriptive feature names and better navigation could make this process even easier.

**Opportunity for Code0:** Improve feature discovery and navigation.

### 2.3 Understanding Dependencies and Change Impact

A change in one module can affect other parts of an application. Understanding these relationships is important before modifying existing functionality.

During my authentication analysis, Code0 identified related backend and frontend components and helped uncover a possible refresh-token handling mismatch.

This demonstrated the usefulness of dependency analysis, although the runtime behaviour still requires verification.

**Opportunity for Code0:** Make dependency exploration and change impact analysis more focused and easier to verify.

### 2.4 Planning and Verifying Changes

Before implementing a feature, developers need to understand the requirements, affected files, implementation steps and potential risks.

During my feature planning experiment, Code0 asked clarification questions and generated a structured implementation plan. I found this approach useful because it allowed me to review the proposed changes before approving them.

**Opportunity for Code0:** Improve task organisation, plan management and verification tracking.

## 3. Target Users

- Junior developers joining an existing project.
- Experienced developers working on unfamiliar modules.
- Open-source contributors exploring a repository.
- Technical leads reviewing proposed changes.

## 4. Research Limitations

This research is based on published studies and my individual product exploration. I have not conducted separate developer interviews or collected Code0 usage analytics.

The proposed opportunities should therefore be treated as hypotheses that require further user validation.

## 5. References

[1] Ju, A., Sajnani, H., Kelly, S., and Herzig, K. (2021). A Case Study of Onboarding in Software Teams: Tasks and Strategies. IEEE/ACM International Conference on Software Engineering.

https://arxiv.org/abs/2103.05055

[2] Ko, A. J., DeLine, R., and Venolia, G. (2007). Information Needs in Collocated Software Development Teams. International Conference on Software Engineering.

https://doi.org/10.1109/ICSE.2007.45
# Feature Improvements and Prioritisation

## 1. Approach

Based on my hands-on experience with Code0 and research into common developer challenges, I shortlisted few potential improvements.

I revisited the existing features before finalising my suggestions. For instance, I initially considered focused dependency visualisation but removed it after finding that Code0 already highlights the dependencies of a selected graph node.

My suggestions mainly focus on improving existing functionality and introducing practical additions that could make everyday development easier.

## 2. Prioritisation Criteria

I prioritised the improvements based on the following factors:

- **User impact:** How useful the improvement would be to developers.
- **Frequency of use:** How often developers might benefit from it.
- **Technical feasibility:** The estimated implementation effort.
- **Supporting evidence:** Whether the suggestion addresses an observed issue or a potential developer need.

Higher priority was given to improvements that address observed usability issues and strengthen Code0's core functionality.

The priorities and effort estimates are based on my evaluation and are not supported by internal product analytics or engineering estimates.
## 3. Recommended Product Improvements

Based on my experience with Code0, I identified the following improvements and arranged them in order of priority, considering their usefulness to developers and implementation feasibility.

### 3.1 Consistent Repository Filtering

While exploring Hoppscotch, I noticed that nodes from my previous project, TurfTrack, were still visible in the graph even after selecting Hoppscotch from the repository dropdown.

I would suggest making repository filtering consistent across all graph grouping levels. When a specific repository is selected, the graph should focus on that repository. Developers can still use the existing "All repositories" option when they want to explore multiple projects together.

This would make the graph less confusing and easier to navigate when working with multiple repositories.

### 3.2 Reliable Bulk Feature Naming

When I tried to name all 168 features in Hoppscotch, I encountered a `spawn ENAMETOOLONG` error. A few features were successfully named, but the remaining process was incomplete.

Showing how many features have been successfully named, which ones have failed and allowing users to retry failed items would improve this experience. Processing features in smaller batches could also be considered as a possible solution.

Developers would not have to repeat the entire process when only a few items fail.

### 3.3 Feature Search and Filtering

With 168 features in Hoppscotch, finding a particular feature by scrolling through the list was not very convenient. This could become more difficult in larger repositories.

Adding a dedicated search bar to the Functions interface, along with filters for packages and directories, would help developers find the functionality they are looking for.

This would be particularly useful for someone exploring a codebase for the first time.

### 3.4 Improved Graph Grouping Controls

I found the graph grouping functionality useful because it allowed me to explore the repository at different levels of detail. However, the numerical grouping levels were not immediately clear, and I sometimes had to click the slider multiple times to reach the desired position.

Adding meaningful labels to the grouping levels and improving the slider interaction would make this feature easier to use.

Developers could switch between an overall architectural view and a more detailed dependency view without unnecessary trial and error.

### 3.5 Context-Aware Work Item Titles

When I created a plan for REST response comparison, I noticed that the work item still displayed the title of my earlier codebase onboarding task.

The title should reflect the current task or objective. An option to manually rename work items would also be helpful.

Although this is a relatively small improvement, it would make managing and revisiting multiple tasks much easier.

### 3.6 Interactive Codebase Onboarding

I asked Code0 to generate an onboarding checklist for Hoppscotch. The response provided a useful learning order and relevant source files. However, I could not mark the checklist items as completed or directly open the referenced files from the response.

I would suggest extending this existing capability into an interactive onboarding guide where developers can open source files, complete checklist items and continue from where they left off.

This would be useful for new team members who need to understand a large codebase gradually rather than in a single session.

### 3.7 Custom Feature Naming

Code0 already allows developers to generate feature names using AI and regenerate individual names. However, I could not find an option to edit these names manually.

Developers may sometimes prefer a name that matches their team's terminology rather than an AI-generated suggestion. Adding a simple rename option would give them more control without removing the existing AI naming functionality.

### 3.8 Quick Access to Change Impact Analysis

During my exploration, I used Code0 Chat to understand the potential impact of changing authentication token validation in Hoppscotch. I found this capability useful, but it required writing a detailed prompt.

An "Analyse Change Impact" option for a selected file or symbol would make this functionality easier to access directly from the editor.

Developers could quickly understand related dependencies, potential risks and areas that may require testing before making changes.

### 3.9 Module and Feature Bookmarking

While exploring a large repository, developers may need to return to certain modules or features several times.

Allowing users to bookmark important nodes in the Graph and features in the Functions interface would provide a convenient way to revisit them.

This could be especially helpful during onboarding, debugging or working on tasks that involve multiple parts of the codebase.

### 3.10 Configurable Response Detail

Not every question requires a detailed explanation. Sometimes a developer may only need a quick clarification, while other situations require a deeper understanding of the architecture or implementation.

Although developers can already specify their preferences through prompts, providing optional concise, standard and detailed response settings would make this more convenient.

This would allow developers to adjust their experience without repeatedly mentioning their preferred response length.
## 4. Prioritisation Rationale

I prioritised repository filtering, bulk feature naming and feature search because they address difficulties encountered while exploring a large codebase. Improving these areas would make Code0's existing features more reliable and easier to use.

Graph grouping controls and work item titles are relatively smaller improvements that could enhance everyday usability without introducing major new functionality.

Interactive onboarding has significant potential for developers joining unfamiliar projects, although it may require additional work to support progress tracking and persistence.

The remaining suggestions focus on personalisation, accessibility and reducing repetitive interactions with the product.

## 5. Selected Feature Proposals

Based on my exploration and prioritisation, I selected three areas for further development:

- **Improved Graph Navigation:** Consistent repository filtering, clearer grouping controls and module bookmarking.
- **Improved Feature Discovery and Management:** Feature search, manual naming and reliable bulk naming.
- **Interactive Codebase Onboarding:** Interactive checklists, direct source file navigation and progress tracking.

I selected these areas because they address three important developer needs: understanding codebase architecture, discovering functionality and learning an unfamiliar repository.
