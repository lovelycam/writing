# Case study: Verifying task documentation at scale

I built an AI agent skill that checks whether the steps in a task topic match what the product does. It compares each claim with source code, the live API, and the user interface, then reports discrepancies with the evidence for each. I used the skill to verify task topics at scale: 59 topics, with 63 confirmed errors found.

**My role:** As the sole content engineer on the project, I led it from design through execution:

- **Designed** the three-layer verification method and how findings are ranked by evidence.
- **Implemented** the skill, including its browser-based interface checks.
- **Ran** the verifications and produced the discrepancy reports.
- **Led adoption** by training writers and content engineers on other teams and product areas, and presenting the skill at org-wide expos and talks.

**Tools:** Claude Code, Playwright, REST APIs, Markdown, DITA, Amplitude, Google Analytics, Tableau

## The product
The task topic documentation guides customers through connecting external data sources, such as Google Docs, to a proprietary CRM system using a leading SaaS product.

## The problem
Task topics drift out of date as a product changes. A missing topic leaves a gap, but a wrong step sends a customer down a path that fails.

Before this project, a writer checked a task topic by working through every step in the user interface, which took an hour per topic. I built the skill because manual checking was slow and error-prone. The skill made it practical to check topics by the dozen.

## Constraints
No single source of truth could settle every claim:

- **Source code** shows what's declared, but not what a particular environment displays.
- **The API** shows what a live environment serves, but can list options that the interface hides.
- **The user interface** shows what customers see, but is slower to test and needs a suitable environment.

## Approach
The skill breaks each numbered task topic step into claims, such as a field label, a default value or the order of actions. It then checks each claim against every layer available. It also analyzes engineering's integration tests as further evidence of how the product behaves.

```mermaid
flowchart LR
    A[Task topic] --> B[Extract claims]
    B --> C[Source code]
    B --> D[Live API]
    B --> E[User interface]
    C --> F[Compare evidence]
    D --> F
    E --> F
    F --> G[Discrepancy report]
```

Four design decisions shaped it:

1. **Rank findings by evidence.** A finding confirmed by every available layer is ready to act on. A finding seen by only one layer, or disputed between layers, is a lead to investigate.
2. **Work with partial access.** Without a live test environment, the skill still checks claims against source code.
3. **Report, but never edit.** The skill suggests corrections and leaves the decision to the writer.
4. **Keep humans at the helm.** The skill records video of its UI checks, so a person can watch it to verify those findings and catch AI hallucinations.

## A problem worth solving
Checking that every documented option exists isn't enough. That test passes even when a menu offers more options than the topic lists. The skill compares the two sets in both directions, so it flags both obsolete options and undocumented ones.

## Limits
- It can't confirm runtime behavior, such as whether a connection succeeds with real credentials.
- Results reflect one environment's configuration, and other environments might differ.
- A contradiction is strong evidence, not proof, because source code and metadata can also be out of date.

## Results
| Measure | Result |
| --- | --- |
| Topics verified | 59 |
| Confirmed errors found | 63 |
| Time to verify one topic | 8 minutes, excluding UI testing |

Source code and API checks were usually enough.

Using Amplitude, Google Analytics, and Tableau, I measured the effect on customer feedback. After the topics were corrected, customers submitted fewer reports of documentation problems through the docs' feedback form. The topics also received more favorable "thumbs up" ratings from the docs' thumbs up or down feedback mechanism.

In one case, the skill found that a topic omitted some of the authentication methods in a dropdown list, leaving customers with incomplete and confusing instructions. This finding led to a corrected topic that helps customers set up the connection successfully.

## What I learned
UI testing was flaky and unpredictable, sometimes taking longer than a manual check. In those cases, it was better to skip the UI tests and rely on source code and the live API.
