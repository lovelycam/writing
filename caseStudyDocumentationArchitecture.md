# Case study: Rearchitecting API gateway documentation

I led the team that wrote the documentation for an API gateway on an enterprise integration platform. We turned a flat, hard-to-search set of topics into a nested architecture that brought the gateway and its policies together.

**My role:** I led the writing team, introduced and designed information architecture (IA), unified the gateway and policy documentation, and coordinated its phased publication.

**Team:** Three senior technical writers. I also collaborated with leadership, product management, engineering, and UX.

**Timeframe:** Two months

## The problem
The documentation was flat: many topics sat at the same level with no grouping, so readers had to scan or search through them to find what they needed. Tangled cross-links made related topics hard to connect, which made information difficult to discover. Hundreds of pages about policies also sat apart from the pages about the core gateway.

## Approach
I made two significant architectural changes:

1. **Organized topics by jobs to be done.** A nested structure grouped topics by the user's task, which showed how they related and helped readers narrow their search.
2. **Unified the gateway and policy documentation.** Readers could find information about both in one place.

## Phased rollout
I coordinated the publication of hundreds of interdependent pages in phases. The rollout spanned several products, not just the API gateway, so I worked with other teams of writers to agree on the order. Each page was published only after the pages it depended on were live, which minimized site downtime and prevented large numbers of broken links.

## IA principles applied
- **Task-based organization:** Topics are grouped by jobs to be done, so the structure matches how readers think about their work, not how the product is built. A reader who wants to secure an API looks under what they want to do, instead of needing to know which product component handles it. This reduces the product knowledge a reader needs before finding an answer.
- **Hierarchy and taxonomy:** A nested structure replaced a flat list of topics. Related topics sit under clearly labeled parent groups, which shows how the content relates and gives readers a map of the documentation. Consistent groups and labels also help writers decide where new content belongs.
- **Breadth versus depth:** The original hierarchy was very broad and shallow. A reader faced hundreds of topics at once and had to scan them all to find the right one. But in the balanced structure, each level offers only a few choices, and each choice narrows the search. Readers choose from a short list at each step instead of scanning a long one, so they find information faster and with less effort.
- **Findability and discoverability:** Readers can locate information by scanning groups instead of searching through hundreds of sibling topics. Clear group labels help readers find what they're looking for, and help them come across related content they didn't know to search for. Findability was the central problem the project set out to solve.
- **Content consolidation:** Policy documentation merged into the core gateway documentation, giving readers one place to look. Before, readers had to know that policies were documented separately and search both sets of pages. Consolidation also surfaced duplicate and, occasionally, conflicting content.
- **Co-location of related content:** Policy topics sit with the gateway topics they relate to. A reader working on a task finds the related procedures and reference together, without following cross-links between separate sections. This also reduced reliance on the tangled cross-links that made related topics hard to connect.
- **Dependency and release sequencing:** Phased publication released prerequisite content first. Each page went live only after the pages it depended on, which prevented broken links and minimized site downtime. Agreeing on the order across several products made this a cross-team effort.
- **Scalability:** The nested structure can absorb new policies without crowding the top level. New topics join the relevant group, so the top-level groups stay stable and the structure doesn't need reorganizing as the product grows. Readers keep the paths they already know.

### Task-based organization
Documentation can be organized around the product's components or around what readers are trying to do. The diagrams below show the same four topics organized both ways. They illustrate the shift I made.

**Before: grouped by product component.** Readers had to know which part of the product to look in. For example, a reader who wanted to secure an API had to know that authentication is a policy before looking under "Policies." Someone unfamiliar with that term might have searched under "Gateway" and found nothing.

```mermaid
flowchart TD
    R1[Documentation] --> C1[Gateway]
    R1 --> C2[Policies]
    R1 --> C3[Analytics]
    C1 --> A1[Install a gateway]
    C2 --> A2[Apply a policy]
    C2 --> A3[Configure authentication]
    C3 --> A4[View metrics]
```

**After: grouped by user task.** Readers can look under what they want to do. For example, a reader who wants to secure an API looks under "Secure" and finds "Configure authentication" and "Apply a policy" together, without needing to know that authentication is a policy.

```mermaid
flowchart TD
    R2[Documentation] --> T1[Deploy]
    R2 --> T2[Secure]
    R2 --> T3[Monitor]
    T1 --> B1[Install a gateway]
    T2 --> B2[Apply a policy]
    T2 --> B3[Configure authentication]
    T3 --> B4[View metrics]
```

### Scalability
New content joins the existing structure, and the top level stays the same. For example, when a new policy is released, writers add its topic to the "Secure" group next to related topics. The top-level groups don't change, so the structure doesn't need to be reorganized and readers keep the paths they already know.

```mermaid
flowchart TD
    R[Documentation] --> D[Deploy]
    R --> S[Secure]
    R --> M[Monitor]
    S --> S1[Existing topic]
    S --> S2[Existing topic]
    S --> NEW[New topic]
```

## Results
- **Improved discoverability:** The task-based, unified structure let readers locate information quickly, without needing to know which part of the product it belonged to.
- **Fewer support tickets:** Customers filed fewer support tickets because they could find answers in the documentation. Specific figures are confidential.
- **Sales enablement:** Clearer, better-organized documentation helped product management and sales present the product's capabilities, and sales increased. Specific figures are confidential.

## What I learned
The phased rollout was the hardest part. Hundreds of interdependent pages, spread across several products, had to be published in an order that every team could agree on.

I was surprised by what unifying the gateway and policy documentation revealed. When topics were organized by task, content that used to sit in separate places ended up side by side, and the overlap became visible. I found duplicate content and, occasionally, topics that contradicted each other. Restructuring was therefore also a content-quality exercise.

If I did this again, I would plan dependencies sooner. I would map which pages depend on others, across all of the products involved, at the start of the project, and agree on the publication order with each team before writing began. Earlier planning would have made the rollout smoother and made it easier to coordinate teams.
