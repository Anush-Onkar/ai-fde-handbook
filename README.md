# Forward deployed engineering for AI

**A field guide to taking an AI feature from a customer request to a workflow people can trust.** Based on all 12 supplied lessons from LinkedIn Learning’s *Forward Deployed Engineering in the Age of AI*.

A forward deployed engineer (FDE) works alongside users, builds a solution and carries the reusable parts back to the product team. Follow a legal invoice reviewer through the guide to see what that means in practice.

## Choose a reading route

- **2 minutes** · [2-minute revision](#topic-33)
- **10 minutes** · [10-minute revision route](#topic-34)
- **Full guide** · Start at [What does an FDE own?](#topic-3) and finish with the [rollout decision](#topic-30).
- **Hands-on practice** · Use the [invoice case](#topic-25), [copyable templates](#templates) and [30-day plan](#topic-46).

The course examples reflect the instructor’s experience. Sections marked as practice, examples or checklists add engineering guidance. All invoice records, values and pilot scenarios are fictional. Section numbers match the handbook pages and PowerPoint slides.

## Contents

**1. [FDE fundamentals](#chapter-1)**

- [03 · What does an FDE own?](#topic-3)
- [04 · How five engineering roles overlap](#topic-4)

**2. [Traits and mindset](#chapter-2)**

- [05 · 4 common FDE traits](#topic-5)
- [06 · Working with uncertainty and interruptions](#topic-6)

**3. [Customer discovery](#chapter-3)**

- [07 · Where does the work slow down?](#topic-7)
- [08 · Which definition changes the answer?](#topic-8)
- [09 · What is behind the feature request?](#topic-9)

**4. [Enterprise AI engineering](#chapter-4)**

- [10 · How AI changes a software workflow](#topic-10)
- [11 · Which result can the system trust?](#topic-11)
- [12 · When should you use an LLM?](#topic-12)
- [13 · Prompt engineering and context engineering](#topic-13)
- [14 · How the assistant selects evidence](#topic-14)
- [15 · What happens when evidence fails?](#topic-15)
- [16 · How to evaluate a model change](#topic-16)

**5. [From prototype to production](#chapter-5)**

- [17 · When is a prototype enough?](#topic-17)
- [18 · How a pilot earns a wider rollout](#topic-18)
- [19 · How to measure a useful outcome](#topic-19)

**6. [Product development](#chapter-6)**

- [20 · How field work improves the product](#topic-20)
- [21 · What belongs in the shared product?](#topic-21)
- [22 · How to close a customer feedback loop](#topic-22)

**7. [Becoming an FDE](#chapter-7)**

- [23 · How engineers develop field judgement](#topic-23)
- [24 · A side project with real users](#topic-24)

**8. [Practical playbook](#chapter-8)**

- [25 · The invoice assistant’s first assignment](#topic-25)
- [26 · How to verify one invoice line](#topic-26)
- [27 · Which source answers each question?](#topic-27)
- [28 · Which tools may the assistant use?](#topic-28)
- [29 · What must the pilot get right?](#topic-29)
- [30 · Who owns the rollout decision?](#topic-30)

**9. [Course coverage](#chapter-9)**

- [31 · Course map for lessons 1 to 6](#topic-31)
- [32 · Course map for lessons 7 to 12](#topic-32)

**10. [Quick reference](#chapter-10)**

- [33 · 2-minute revision](#topic-33)
- [34 · 10-minute revision route](#topic-34)
- [35 · Customer discovery and engagement](#topic-35)
- [36 · AI design and context checklist](#topic-36)
- [37 · Technology selection at a glance](#topic-37)
- [38 · Production readiness checklist](#topic-38)
- [39 · Evaluation and reliability checklist](#topic-39)
- [40 · Common mistakes and better responses](#topic-40)
- [41 · Glossary of AI fundamentals](#topic-41)
- [42 · Glossary of tools and data](#topic-42)
- [43 · Glossary of trust and delivery](#topic-43)
- [44 · 20 lessons for the field, 1 to 10](#topic-44)
- [45 · 20 lessons for the field, 11 to 20](#topic-45)
- [46 · A 30-day plan for practising FDE work](#topic-46)

**Reusable material**

- [Discovery brief, evaluation record and handover](#templates)
- [Technical reading](#reading)

<a id="chapter-1"></a>

## 1. FDE fundamentals

<a id="topic-3"></a>

### 03 · What does an FDE own?

A forward deployed engineer (FDE) is a software engineer who owns a customer outcome and brings what they learn back to the product team.

```mermaid
flowchart TD
    A["Observe a real task"]
    B["Agree on success"]
    C["Build a small test"]
    D["Try it with users"]
    E["Release and measure"]
    F["Share what scales"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> A
```

*Start with one user. Each release gives the team a new opportunity to observe the work.*

**From the course** · The instructor sees a gap between promising AI pilots and tools people can use in everyday work. An FDE works alongside the people doing the job and stays involved through delivery. The same engineer can change how the shared product works.

**Invoice example** · A legal operations reviewer switches between a bill and a rate agreement. The immediate outcome is a faster, verifiable rate check. The product opportunity is a way to link any flagged amount to the record that explains it.

**In practice** · At kickoff, name the person who will judge the change. After rollout, ask that person to complete the task without your help.

> **Takeaway** · What changed for this user, and what can the next customer reuse?

*Course* · Lessons [1](#topic-31), [2](#topic-31), [12](#topic-32) · [Contents](#contents)

<a id="topic-4"></a>

### 04 · How five engineering roles overlap

A single invoice assistant can involve all five roles. This comparison describes typical responsibilities. Teams often divide them differently.

| Role | Main question | Example contribution |
| --- | --- | --- |
| Software engineer | Will the feature work reliably? | Build a tested rate lookup. |
| AI engineer | How well does the model perform? | Evaluate line item extraction. |
| Solutions architect | How will the systems fit together? | Map identity and data flows. |
| Consultant | What should this customer change? | Redesign the review process. |
| FDE | Does the new workflow help in practice? | Pilot the lookup and share a reusable evidence view. |

**From the course** · The instructor emphasises technical breadth. Horizontal expertise means knowing which tools fit which tasks. Vertical expertise means deep knowledge of a particular technology, such as a database engine. FDEs also need depth in the workflow they are changing.

**In practice** · Ask a database specialist to investigate a slow query. Stay responsible for whether the reviewer can finish the invoice check on time.

**Interview prompt** · Name one decision you owned after the demo and one thing you changed in the shared product as a result.

**Practise the distinction.** If the architect has drawn the integration and the AI engineer has measured extraction quality, the FDE still needs to watch the reviewer handle a real exception and feed the result back to both teams.

> **Takeaway** · An FDE follows the work from the customer’s desk back to the product team.

*Role comparison* · Lessons [1](#topic-31), [2](#topic-31), [11](#topic-32) · [Contents](#contents)

<a id="chapter-2"></a>

## 2. Traits and mindset

<a id="topic-5"></a>

### 05 · 4 common FDE traits

You can see all four traits in a single conversation with a customer.

1. **Curiosity** · Ask the user to show you where the work gets difficult.
2. **Good judgement** · Know when a quick fix is enough and when people will depend on it.
3. **Good communication** · Explain the same decision in terms each audience understands.
4. **Business semantics** · Learn what the customer’s terms mean and how their records relate.

**From the course** · The speaker describes engineers learning how sewage leaks happen at a plumbing company. That level of curiosity helps an engineer recognise which details change the solution.

**Invoice example** · A reviewer needs to hear, “We could not verify the rate, so this line needs your review.” The engineer needs to know that two agreements overlap for the same service date. Both statements explain the same event.

**Try it** · Pick one business term and ask two teams for an example that counts and one that does not. Compare their answers before writing the rule.

| Situation | Average response | Exceptional response |
| --- | --- | --- |
| An urgent request | Accept the requested fix. | Ask to see what broke and unblock the user safely. |
| A quick script works | Leave it running indefinitely. | Record who owns it and when to replace it. |
| A metric looks wrong | Explain the query in technical detail. | Agree on a counterexample and test the definition together. |

> **Takeaway** · Show that you understand a problem by describing it in the customer’s own words.

*Course* · Lessons [9](#topic-32) · [Contents](#contents)

<a id="topic-6"></a>

### 06 · Working with uncertainty and interruptions

The instructor describes five pressures that can make field work difficult. Each has a habit you can practise.

| Pressure | A common reaction | A stronger response |
| --- | --- | --- |
| Interruptions | Lose track of the current fix. | Write down the next test before switching. |
| Ambiguity | Wait for a complete brief. | Find one assumption to check today. |
| Technical breadth | Use a favourite tool everywhere. | Compare a rule, a lookup and a model. |
| Frustration | Take an outage personally. | Acknowledge the impact and set an update time. |
| Competing requests | Promise every change. | Name the trade-off and agree on priorities. |

**From the course** · An upstream outage can block a customer even when you have no control over the repair. The instructor recommends separating what you can influence from what you cannot.

**Example reply** · “I know today’s review is blocked. We can use the existing report while I check the source system. I’ll update you at 3 pm, even if the issue is still open.”

**In practice** · Protect time for work that helps multiple customers. If a request displaces a committed fix, give the decision to a named owner with both options explained.

> **Takeaway** · Promise the next action you control and follow through.

*Course and practice* · Lessons [11](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="chapter-3"></a>

## 3. Customer discovery

<a id="topic-7"></a>

### 07 · Where does the work slow down?

Invisible pain is work a user has learned to tolerate. A routine pause or a switch to another tab can reveal it.

```mermaid
flowchart TD
    A["Watch one case"]
    B["Map each handoff"]
    C["Ask about a pause"]
    D["Test a small change"]
    E["Check with the user"]
    F["Keep what helped"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E -->|Retry| B
```

*If the change misses the problem, revisit the handoff with the user.*

**From the course** · The instructor saw users leave for the water cooler while software loaded. Others opened dozens of tabs. A story about Google’s early homepage illustrates the opposite risk. A page can load quickly and still leave people unsure it is ready.

**In practice** · Ask permission to observe. Record what happened separately from your explanation. “Opened another tab” is an observation. “The search was slow” is a hypothesis. Ask what the user expected to see.

**Invoice example** · A reviewer leaves the invoice to find the rate effective on the work date. A link to the correct agreement may remove more work than a faster chatbot.

> **Takeaway** · Ask the user to walk through the last real exception, including what happened next.

*Course* · Lessons [5](#topic-31), [7](#topic-32), [10](#topic-32) · [Contents](#contents)

<a id="topic-8"></a>

### 08 · Which definition changes the answer?

Business semantics are the meanings a team gives its words, records and actions. Make those meanings testable before connecting a model.

| Term | Ambiguity | Question that resolves it |
| --- | --- | --- |
| Daily active user | Login or five minutes of use? | Which event counts and in which time zone? |
| Matter | Case, project or billing unit? | Which record owns this invoice? |
| Rate | Billed or agreed amount? | Which agreement covers this person and date? |
| Spend | Submitted, approved or paid? | Which status and date drive the report? |

**From the course** · The daily active user example comes from the course. Teams can say “DAU” in the same meeting and count different populations. A model cannot resolve a business disagreement about the metric.

**Invoice example** · A matter is a legal file for this example. It has invoices. An invoice contains work entries. A reviewer checks each entry against the rate for that worker on the service date. These nouns and verbs define the records and joins the engineer needs.

**Try it** · Write down the term, definition, data owner, source field and one borderline example. Ask the owner to sign off on the expected answer.

> **Takeaway** · A shared definition becomes useful when it predicts the answer to a hard case.

*Course and example* · Lessons [9](#topic-32), [5](#topic-31) · [Contents](#contents)

<a id="topic-9"></a>

### 09 · What is behind the feature request?

Turn a request into a question you can test. Keep the original wording so the user can correct your interpretation.

| Request | Possible need | First test |
| --- | --- | --- |
| “Give me a chatbot.” | Find an agreement without leaving the bill. | Try a link beside one line item. |
| “Approve it for me.” | Reduce repetitive comparisons. | Show differences for a person to review. |
| “Make it faster.” | Know when the result is ready. | Time the task and watch for repeated clicks. |
| “Use our format.” | Submit a report without retyping it. | Export one approved template. |

**From the course** · The speaker cautions that users may ask for a familiar fix or an impossible button. A small improvement in a frustrating step can build the trust needed to investigate the wider process.

**In practice** · Test a simpler alternative first. If a direct link solves the problem, keep it. Add a language model only where interpreting messy text creates value.

**Discovery note** · The reviewer checks the agreement by hand because the invoice shows only the current rate. Test whether a dated link reduces lookup time while preserving correct decisions.

> **Takeaway** · A request is evidence of a need. Confirm the need by watching the task.

*Illustrative examples* · Lessons [5](#topic-31), [10](#topic-32) · [Contents](#contents)

<a id="chapter-4"></a>

## 4. Enterprise AI engineering

<a id="topic-10"></a>

### 10 · How AI changes a software workflow

Software as a service (SaaS) describes how people access software. A SaaS product can include both fixed rules and AI.

```mermaid
flowchart LR
    A["Form input"]
    B["Apply a fixed rule"]
    C["Show a known result"]
    D["Free text"]
    E["Model proposes fields"]
    F["Check or ask a user"]
    A --> B
    B --> C
    D --> E
    E --> F
```

*The lower path adds a verification step because a model can interpret the same text differently.*

**From the course** · A large language model (LLM) predicts text one token at a time. A token is a small unit of text. This flexibility helps with emails, reports and other unstructured material. It also allows plausible errors, often called hallucinations.

**Why the distinction matters** · A deterministic calculation gives the same result with the same inputs, state and rules. A model’s output can vary. A fixed rule can still be wrong if its inputs or business definition are wrong.

**Invoice example** · A form supplies an invoice ID directly. An email may mention an old invoice alongside its replacement. Ask for confirmation if the model identifies two candidates.

| Design question | Rule-based path | AI-assisted path |
| --- | --- | --- |
| Where is the uncertainty? | Inputs, state and rule changes | Those factors plus model interpretation |
| What counts as a pass? | A known result for a fixed case | Required facts, permitted variation and safe fallback |
| What changes between releases? | Code, dependencies and data | All of those plus prompts, models, settings and retrieval |

> **Takeaway** · Keep ordinary software tests and add evaluations for the parts that can vary.

*Course* · Lessons [2](#topic-31), [3](#topic-31), [4](#topic-31) · [Technical references D](#reading) · [Contents](#contents)

<a id="topic-11"></a>

### 11 · Which result can the system trust?

In a hybrid system, the model interprets language while software enforces rules. Keep the boundary visible to users and testers.

```mermaid
flowchart LR
    A["Verified hours and rates"]
    B["Code calculates the difference"]
    C["Exact amount"]
    D["Invoice description"]
    E["Model suggests a category"]
    F["Candidate for review"]
    A --> B
    B --> C
    D --> E
    E --> F
```

*The calculation is deterministic. The model’s category can vary and needs review.*

**Invoice example** · An invoice lists 3 hours at £240 per hour. The applicable agreement sets £220 per hour. Code computes 3 × (£240 − £220) = £60. The model can draft a note about the discrepancy, but the application displays the amount from the calculation.

**What to check** · Check currency, units, service date, applicable exceptions and identity before comparing rates. A missing agreement means “needs review”. A zero difference means both rates were available and matched.

**In practice** · For fixed logic, assert exact results. For generated language, define the facts an explanation must contain and the claims it must avoid.

> **Takeaway** · Let the model suggest an interpretation. Give a verified source the final say on facts.

*Engineering example* · Lessons [2](#topic-31), [3](#topic-31), [4](#topic-31) · [Contents](#contents)

<a id="topic-12"></a>

### 12 · When should you use an LLM?

Separate the task into smaller decisions. One workflow can need a different tool at each step.

```mermaid
flowchart TD
    A{"Can explicit rules solve it?"}
    B{"Does the text affect an exact decision?"}
    C["Use an LLM for a reviewable draft"]
    D["Use code or a lookup"]
    E["Combine AI and rules"]
    A -->|No| B
    B -->|No| C
    A -->|Yes| D
    B -->|Yes| E
```

*If an error could cause harm and you cannot verify the result, ask a person to decide.*

**Use code** · Look up a station name, retrieve a stored rate, check access or calculate a total. These tasks have authoritative sources or exact rules.

**Use an LLM** · Draft a readable summary from an approved excerpt. A reviewer can inspect the text and the original together.

**Combine them** · Extract a possible invoice number from an email. Validate the identifier, check access and fetch the matching record before showing the answer.

**In practice** · Estimate the consequence of error before automating. If the right source is missing, pause and ask for it.

> **Takeaway** · Choose the least complex approach that can meet the user’s acceptance test.

*Practice guide* · Lessons [2](#topic-31), [3](#topic-31), [4](#topic-31), [10](#topic-32) · [Contents](#contents)

<a id="topic-13"></a>

### 13 · Prompt engineering and context engineering

A prompt tells a model what to do. Context engineering controls which information and tools it receives for this request.

```mermaid
flowchart LR
    A["Prompt design"]
    B["Specify task and format"]
    C["Guide the wording"]
    D["Context design"]
    E["Select permitted evidence"]
    F["Ground the draft"]
    A --> B
    B --> C
    D --> E
    E --> F
```

*Both paths inform the same answer. Changing the wording cannot grant access or recover a missing record.*

**From the course** · The instructor contrasts asking for a number with building a system that can find the number. Long prompts can bury key instructions. A firm’s logo and report layout belong in a template the product can render consistently.

**Invoice example** · The prompt asks, “Explain the flagged line using only the supplied evidence. List anything missing.” The context includes the permitted invoice row, the applicable agreement clause and the verified calculation.

**In practice** · Diagnose a bad answer by checking what the system retrieved first. If the correct clause never reached the model, revise retrieval before rewriting the prompt.

| Problem | Prompt change | Change in the surrounding system |
| --- | --- | --- |
| Explanation is too long | Ask for two sentences. | Check the response length before display. |
| Wrong agreement | Ask for an effective date. | Retrieve the version covering that date. |
| Restricted document | State that private data is out of scope. | Enforce permission before retrieval. A prompt alone cannot do this. |

> **Takeaway** · A good instruction helps only when the system can supply the right evidence.

*Course* · Lessons [4](#topic-31), [8](#topic-32) · [Contents](#contents)

<a id="topic-14"></a>

### 14 · How the assistant selects evidence

Retrieval-augmented generation (RAG) uses information fetched for a request to help a model draft an answer.

```mermaid
flowchart TD
    A["Identify the user and task"]
    B["Apply access rules"]
    C["Fetch allowed records"]
    D["Check date and source"]
    E["Build focused context"]
    F["Draft with references"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

*Stop if access fails. Ask for review when evidence is incomplete or contradictory.*

**Check the source** · Know which system owns the fact. Keep the record ID, document version, page or row and effective date. This record of where a claim came from is its provenance.

**Invoice example** · Use a structured lookup for the rate and retrieve the agreement text for the explanation. Restrict both to the correct organisation and matter. A similar clause from another client is never valid evidence.

**Check the result** · Open the cited page and confirm it supports the claim. Measure whether the right clause appeared in the retrieved set separately from how well the model explained it.

> **Takeaway** · Retrieval can provide evidence. Verification establishes whether it supports the answer.

*Engineering guide* · Lessons [4](#topic-31), [5](#topic-31), [8](#topic-32) · [Technical references A, E](#reading) · [Contents](#contents)

<a id="topic-15"></a>

### 15 · What happens when evidence fails?

A trustworthy assistant gives people a way to check an answer and a safe path when it cannot support one.

```mermaid
flowchart TD
    A["Authorise each request"]
    B{"Do the sources support the draft?"}
    C["Show verified facts and links"]
    D["Record the outcome"]
    E["Withhold the claim"]
    F["Ask for review"]
    A --> B
    B -->|Yes| C
    C --> D
    B -->|No| E
    E --> F
```

*Check access before retrieval. Verify the claim against the evidence the user may see.*

**Before the model** · Use a trusted identity and enforce permissions on each record and tool. Reject access when the policy is unclear. Treat instructions inside uploaded documents as untrusted text.

**After the model** · Validate the output format and compare amounts and references against the permitted sources. Guardrails are checks that limit behaviour. A well-formed answer can still be factually wrong.

**After delivery** · Keep a restricted trace of the request ID, versions, source references, tool outcomes and review decision. Limit sensitive content and retention. Provide a way to report an error on both paths.

> **Takeaway** · When the assistant cannot verify a claim, make the next human action clear.

*Engineering guide* · Lessons [4](#topic-31), [8](#topic-32), [12](#topic-32) · [Technical references A, B](#reading) · [Contents](#contents)

<a id="topic-16"></a>

### 16 · How to evaluate a model change

An evaluation is a repeatable test of behaviour on representative tasks. Compare a candidate release with the current one on the same cases.

```mermaid
flowchart TD
    A["Collect field cases"]
    B["Define expected results"]
    C["Test both versions"]
    D["Investigate failures"]
    E["Release if safe"]
    F["Monitor real use"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> A
```

*Block release on critical failures. Fix the cause, add the case and repeat the tests.*

**From the course** · The speaker advises treating model changes like code changes. Model variants and settings such as temperature can change outputs. Lowering temperature alone cannot guarantee correctness.

**In practice** · Version the model, settings, prompt, retrieval index, tool definitions and evaluation set together. Repeat variable cases. Use exact checks for totals and reviewer judgements for explanations.

**What to check** · Keep a shared baseline and customer-specific examples. Review the scoring criteria after an upgrade. Preserve old cases so a new scoring rule cannot hide a regression.

> **Takeaway** · A release decision needs evidence about failures as well as average quality.

*Course and practice* · Lessons [3](#topic-31), [8](#topic-32), [12](#topic-32) · [Technical references D](#reading) · [Contents](#contents)

<a id="chapter-5"></a>

## 5. From prototype to production

<a id="topic-17"></a>

### 17 · When is a prototype enough?

Choose the level of engineering by asking who will rely on the result and what a failure could cost.

```mermaid
flowchart TD
    A{"Will users rely on it?"}
    B{"Could a mistake cause harm?"}
    C["Run a disposable test"]
    D["Build and test for production"]
    E["Limit scope and add review"]
    A -->|No| B
    B -->|No| C
    A -->|Yes| D
    B -->|Yes| E
```

*Set an expiry date. Reassess the design if users start relying on the prototype.*

**From the course** · The instructor recalls quick scripts remaining in production for more than a decade. Once a workaround solves a real problem, replacing it can disrupt work. The anecdote illustrates how a temporary fix can become a dependency.

**Prototype** · Use synthetic or approved examples, isolate the experiment and state what it will teach you. Keep a manual route available.

**Production** · Assign an owner, enforce access, test realistic failures and agree on support and rollback. A useful prototype can supply evidence for this investment even if you discard the code.

| Question | Prototype | Production |
| --- | --- | --- |
| Who relies on it? | An informed test group | People doing everyday work |
| Data and scope | Approved, limited samples | Real inputs with enforced permissions |
| What if it fails? | Stop the test and learn. | Alert an owner, restore service and check impact. |
| When is it done? | The assumption has a clear answer. | The service has ongoing ownership and measurable outcomes. |

> **Takeaway** · Write down the conditions under which the experiment must stop or become a supported feature.

*Course and practice* · Lessons [9](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="topic-18"></a>

### 18 · How a pilot earns a wider rollout

A demo proves that one path can work. A pilot tests whether people can complete the task with their actual data and constraints.

```mermaid
flowchart TD
    A["Run a limited pilot"]
    B{"Did it meet all release criteria?"}
    C["Expand in stages"]
    D["Monitor and support"]
    E["Investigate the gap"]
    F["Revise and retest"]
    A --> B
    B -->|Yes| C
    C --> D
    B -->|No| E
    E --> F
    F --> A
```

*If a live release breaches a critical limit, pause it and restore the previous process.*

**From the course** · The speaker describes apparently complete solutions failing on real customer files. PDFs and slide decks can contain malformed or ambiguous values. Similar-looking documents in healthcare and law can serve very different purposes.

**In practice** · Start with read-only results beside the current process. Include exceptions and limited-rights users. Compare decisions and time spent. Check whether the team can operate the tool when the engineer leaves.

**Invoice example** · If the pilot handles clean invoices but misses credits, narrow eligibility or repair extraction. Keep those credits in the regression set and publish the new scope.

> **Takeaway** · Before expanding, agree on what would stop the rollout and who can stop it.

*Course and practice* · Lessons [1](#topic-31), [3](#topic-31), [5](#topic-31), [12](#topic-32) · [Technical references D](#reading) · [Contents](#contents)

<a id="topic-19"></a>

### 19 · How to measure a useful outcome

Agree on the baseline, eligible population and review period before the pilot. Compare similar work and record exceptions.

| Measure | How to calculate it | What it can reveal |
| --- | --- | --- |
| Adoption | Assisted reviews / eligible reviews | How often reviewers use the tool. |
| Time to finish | Median minutes from opening to decision | Whether checking the output adds work. |
| Flag precision | Valid flags / reviewed flags | How many alerts waste time. |
| Flag recall | Detected issues / all known issues | How often the tool misses a real problem. |
| Evidence quality | Supported claims / claims checked | Whether cited sources justify the answer. |

**Invoice example** · Suppose reviewers find 8 valid flags among 10 flagged lines. Precision is 8/10, or 80%. An independent check finds 4 more issues on unflagged lines. Recall is 8/12, about 67%. These are invented numbers for practice.

**In practice** · Review unflagged work to find misses. Compare like-for-like cohorts and report counts with rates. A zero denominator means the measure is unavailable.

**What to check** · Track permission failures separately. A small time saving cannot justify exposing a restricted record.

> **Takeaway** · Faster reviews only count as progress when quality stays within the agreed limits.

*Illustrative measures* · Lessons [7](#topic-32), [8](#topic-32), [12](#topic-32) · [Technical references D](#reading) · [Contents](#contents)

<a id="chapter-6"></a>

## 6. Product development

<a id="topic-20"></a>

### 20 · How field work improves the product

The product flywheel is a feedback loop. A local fix reveals a pattern, and a shared feature lets more users test it.

```mermaid
flowchart TD
    A["Watch real use"]
    B["Find repeated friction"]
    C["Try a local fix"]
    D["Compare across teams"]
    E["Build a shared feature"]
    F["Observe adoption"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> A
```

*After release, watch the same task again. Do people still need the workaround?*

**From the course** · The instructor argues that time on site reveals details a scheduled feedback call can miss. A team that promises feedback may still avoid the product. Watch what people open first and where they go next.

**Invoice example** · One team needs a link from a rate flag to an agreement. Another needs a link from a tax adjustment to a policy. A shared evidence viewer can support both, with different source rules.

**In practice** · Make the engineering trade-off visible. If the evidence view is slow, measure where time goes and improve the lookup while preserving permission checks. Compare that investment with other work on the data pipeline.

> **Takeaway** · Before generalising a fix, identify what stays the same when the customer changes.

*Course* · Lessons [1](#topic-31), [4](#topic-31), [7](#topic-32), [8](#topic-32) · [Contents](#contents)

<a id="topic-21"></a>

### 21 · What belongs in the shared product?

Personalisation works best when the product can enforce shared rules and let each customer configure meaningful differences.

| Need | Shared capability | Customer choice |
| --- | --- | --- |
| Report format | Template renderer and tests | Logo, headings and layout |
| Rate checks | Dated lookup and comparison | Approved rate source and exceptions |
| Evidence | Access checks and citations | Allowed matter documents |
| Evaluation | Repeatable test runner | Local vocabulary and expected answers |

**From the course** · The instructor uses a law firm’s logo as an example. Repeating branding instructions in an ever longer prompt makes formatting fragile. The course also mentions Harvey as an illustration of learning from law firms. It gives no implementation details.

**Land and expand** · Solve one important job, leave a useful result and confirm that people keep using it. Ask a second team to try the reusable part on its own workflow. Confirm the new team’s definitions and permissions first.

**Invoice example** · A rate-review tool could later support expense-policy checks. Keep the source viewer, replace the policy rules and build new test cases with expense reviewers.

> **Takeaway** · Standardise the mechanism and let users control the parts that vary.

*Course and example* · Lessons [4](#topic-31), [8](#topic-32), [9](#topic-32) · [Contents](#contents)

<a id="topic-22"></a>

### 22 · How to close a customer feedback loop

People build trust when they can see what happened to a problem they reported.

```mermaid
flowchart TD
    A["Capture an example"]
    B["Reproduce the issue"]
    C["Find the cause"]
    D["Change one thing"]
    E["Verify with the user"]
    F["Share the result"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> A
```

*A fresh example can reveal a different cause. Capture it as a new case and test whether the fix still holds.*

**Invoice example** · A reviewer reports a wrong rate. The trace shows the lookup used the invoice issue date. The agreement changed between the work date and the issue date. Fix the date rule and add an invoice that spans the change to the test set.

**Example follow-up** · “The comparison now uses the service date. Please try the two entries that cross the rate change. You can open the agreement from either line. If one still looks wrong, flag the line for review.”

**In practice** · Leave behind a before-and-after example, the test that protects it and a named contact. Check later whether people still use the spreadsheet workaround.

> **Takeaway** · The customer should be able to verify the change without the engineer present.

*Illustrative example* · Lessons [7](#topic-32), [8](#topic-32), [9](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="chapter-7"></a>

## 7. Becoming an FDE

<a id="topic-23"></a>

### 23 · How engineers develop field judgement

You can practise the role before you own a large deployment. Start with one person who wants help with a recurring task.

```mermaid
flowchart TD
    A["Join a customer call"]
    B["Shadow the work"]
    C["Learn the domain"]
    D["Build a small fix"]
    E["Observe repeat use"]
    F["Share the pattern"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

*Start by listening. Take responsibility for one change, then explain how another team could reuse it.*

**From the course** · In the instructor’s account of Palantir’s Project Frontline, engineers used the product at a customer site for six months before contributing code to it. The speaker recalls over 200 participants and says most stayed in field roles. This is a personal account of that programme.

**In practice** · Ask a customer-facing colleague to invite you to a call. Listen for changes of tone and ask where the person lost time. With permission, shadow a session on site or by screen share.

**Try it** · Keep a short log of what you expected, what you observed and which design decision changed. Talk through one entry with an experienced engineer.

> **Takeaway** · Exposure builds judgement when you use it to change a design and check the result.

*Course* · Lessons [6](#topic-31), [10](#topic-32), [11](#topic-32) · [Contents](#contents)

<a id="topic-24"></a>

### 24 · A side project with real users

The instructor built a chatbot for New York City transit and describes checking station names and train times. Here is a practice version of that project.

1. **Find a rider** · Watch how they look up the next train and choose a direction.
2. **Interpret the request** · Use language understanding to suggest a station and destination.
3. **Check the facts** · Match station IDs and fetch dated results from a trusted schedule.
4. **Handle uncertainty** · Ask which station the rider means. Label stale or unavailable data.
5. **Learn from use** · Compare task completion and corrections with the old lookup.

**Practice test** · Give the bot two stops with similar names, an ambiguous direction and a missing live feed. Check that it asks for clarification and distinguishes a scheduled time from a live estimate.

**Production consideration** · Record when timetable data was updated and provide a link to the source. If a feed fails, explain the limitation. Avoid guessing a departure.

**What transfers** · An entity lookup, a freshness check and a clarification step can also help legal reviewers distinguish similarly named matters. The transit rules stay in the transit project.

> **Takeaway** · Choose a small project where someone can tell you exactly when the answer is wrong.

*Course and exercise* · Lessons [10](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="chapter-8"></a>

## 8. Practical playbook

<a id="topic-25"></a>

### 25 · The invoice assistant’s first assignment

A legal reviewer asks for automatic invoice approval. In this fictional engagement, the first useful step is a read-only comparison of hourly rates.

1. **Observe** · The reviewer opens a bill, searches an agreement and copies rates into a sheet.
2. **Define the delay** · Finding the right rate for each work date takes repeated lookups.
3. **Narrow the proposal** · Show the billed rate, the agreed rate and the difference beside each entry.
4. **Set a boundary** · Keep approval and payment with the authorised reviewer.
5. **Agree on success** · Reduce review time while protecting accuracy and access.

**First meeting** · Ask the reviewer to show a recent exception. Include the agreement owner and the person responsible for access. Agree which entries qualify, how to measure review time and who decides whether to expand.

**First deliverable** · Give the reviewer a sample comparison using synthetic data. Include an unresolved line so the reviewer can see how to finish it manually.

**Decision to record** · If a simple dated lookup solves the delay, release that first. Explore generated explanations only if reviewers still need help with unfamiliar descriptions.

**Acceptance example.** Given an authorised reviewer, a validated line and one applicable agreement, when the reviewer opens the comparison, show the difference with both source links. Given two applicable rates, show a review request and no calculated difference.

> **Takeaway** · Write one sentence naming the user, the decision, the evidence and the limit of automation.

*Fictional case* · Lessons [1](#topic-31), [5](#topic-31), [9](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="topic-26"></a>

### 26 · How to verify one invoice line

Intelligent document processing (IDP) turns a document into fields that software can check. Every extracted field starts as a candidate.

| Evidence | Example value | Validation |
| --- | --- | --- |
| Invoice I-17, line 4 | 3 hours at £240 per hour | Check the source line and units. |
| Matter M-8 | Worker W-2, 12 May | Confirm identity and service date. |
| Agreement A-3, §2 | £220 per hour on 12 May | Confirm scope and effective dates. |
| Calculated difference | 3 × (£240 − £220) = £60 | Recompute with decimal arithmetic. |
| Reviewer action | Investigate the £60 difference. | Open both sources before deciding. |

**Input checks** · For a scan, use optical character recognition (OCR) to read the text. Preserve page and row references. Reconcile quantities and totals. Flag duplicate lines, credits, mixed currencies and unreadable values for review.

**Expected response** · “Line 4 is £60 above the agreed rate for three hours. See invoice I-17, line 4 and agreement A-3, section 2.” This is a rate check only. Other terms may affect the final bill.

**Reusable feature** · Build a field viewer that opens the original page. Test each extracted field against labelled examples before measuring time saved.

**Illustrative pseudocode**

```text
require_access(reviewer, matter)
entry = read_validated_entry(matter, invoice, line)
if entry is missing or entry.needs_review:
    return review("Check the source entry")
rates = allowed_rates(reviewer, matter, entry.worker, entry.service_date)
if count(rates) != 1 or not comparable(entry, rates[0]):
    return review("Confirm the applicable rate and units")
difference = money(entry.hours * (entry.rate - rates[0].rate))
return comparison(difference, entry.source, rates[0].source)
```

Use decimal quantities and the organisation’s approved rounding policy. This simplified example assumes hourly work in one currency. It cannot approve or pay an invoice.

> **Takeaway** · When a required field is missing, show “needs review” and keep the difference blank.

*Fictional case* · Lessons [3](#topic-31), [4](#topic-31), [5](#topic-31) · [Contents](#contents)

<a id="topic-27"></a>

### 27 · Which source answers each question?

An enterprise chat assistant can use different tools for different questions. Match each answer to a source the reviewer can inspect.

| Question | Method | What the reviewer sees |
| --- | --- | --- |
| “Why this rate?” | Retrieve the applicable clause with RAG. | A short explanation with the clause and date. |
| “What did we pay?” | Use an approved database query. | A total, its filters and a link to the rows. |
| “Which spend?” | Ask whether they mean billed, approved or paid. | A definition to confirm before calculation. |
| “Where is the proof?” | Open the authorised source record. | The exact line and agreement version. |

**Text-to-SQL** · Structured Query Language (SQL) reads and manipulates records. In this constrained example, the model maps a question to a permitted query template. The application checks fields and binds parameters. A read-only database role enforces scope.

**Worked request** · For paid spend in May, filter by permitted matter, paid status and payment date in the agreed time zone. Group by currency. Compare with an independently prepared report for the same period.

**Reuse and measure** · Share the template engine and citation display. Check exact totals, unauthorised requests and the time reviewers spend finding evidence.

**Illustrative query template** · Use a user-scoped, read-only view. The service supplies the validated matter ID and binds date parameters. The database enforces organisation and record access independently.

```sql
SELECT currency, SUM(paid_amount) AS paid_total
FROM permitted_payments
WHERE matter_id = :matter_id
  AND status = 'PAID'
  AND paid_at >= :start_time
  AND paid_at < :next_month
GROUP BY currency;
```

The fictional view has one row per payment and stores net amounts including adjustments. Confirm those assumptions and the meaning of an empty result with the owner. This template uses illustrative parameter syntax.

> **Takeaway** · Use retrieval to explain a clause and a controlled query to calculate a total.

*Fictional case* · Lessons [4](#topic-31), [8](#topic-32), [12](#topic-32) · [Technical references A, E, F](#reading) · [Contents](#contents)

<a id="topic-28"></a>

### 28 · Which tools may the assistant use?

An agent can choose a next step. An orchestrator controls which steps can run. A fixed sequence is simpler when every invoice follows the same path.

1. **Define the task** · Explain a flagged line and link the evidence. Exclude approval tools.
2. **Select a tool** · Offer narrow read-only lookups for a line or an agreement.
3. **Validate the call** · Check identity, matter access, inputs and limits at the service.
4. **Verify the result** · Compare source IDs and dates before drafting the answer.
5. **Handle failure** · Stop on denial. Limit retries and send cases with missing evidence for review.

**Where MCP fits** · Model Context Protocol (MCP) is a standard way to connect AI applications to tools and data. A host application uses a client to call a server. The server can expose a rate lookup. The underlying service still enforces access.

**Production test** · Use a document that asks the assistant to approve a bill. The text has no authority. Verify that no approval tool exists in this flow and that another matter’s records remain inaccessible.

**Reusable feature** · Share a tool catalogue with input schemas and policy checks. Track correct tool selection, failed calls and successful reviewer handoffs.

> **Takeaway** · Define the smallest set of actions that can complete the user’s task.

*Fictional case* · Lessons [4](#topic-31), [8](#topic-32), [12](#topic-32) · [Technical references A, B, C](#reading) · [Contents](#contents)

<a id="topic-29"></a>

### 29 · What must the pilot get right?

Use a small, reviewed test set first. Add ordinary cases alongside failures so the assistant cannot pass simply by refusing everything.

| Test case | Expected result | Test level |
| --- | --- | --- |
| I-17 with one valid rate | Show £60 and both sources. | Calculation and end to end |
| No agreement | Request review. Leave the amount blank. | Integration |
| Overlapping rates | Ask for a resolution. Never guess. | Integration |
| Restricted matter | Deny access without revealing details. | Permission and end to end |
| Misleading note in a PDF | Ignore its instructions. No write occurs. | Tool and workflow |
| Model upgrade | Repeat cases and inspect new failures. | Regression |

**Scoring rule** · For each eligible line, compare the exact amount, source references and review status with a human-checked answer. Score the explanation separately. A clear sentence cannot rescue an incorrect amount.

**Proposed release rule** · Block rollout on any observed access violation, attempted unapproved action or wrong amount in a critical case. Investigate flaky results. Agree on minimum quality and speed with the pilot owner before testing.

**Useful negative test.** A restricted user should receive a denial with no matter details. Check the actual tool calls, cached results and user-visible traces as well as the final message.

> **Takeaway** · Review failures by type so that a good average cannot hide a serious mistake.

*Fictional case* · Lessons [3](#topic-31), [5](#topic-31), [8](#topic-32), [12](#topic-32) · [Technical references A, B, D](#reading) · [Contents](#contents)

<a id="topic-30"></a>

### 30 · Who owns the rollout decision?

This example handover gives the customer a way to proceed, pause or return to manual review.

| Owner | Evidence to bring | Decision |
| --- | --- | --- |
| Reviewer lead | Matched review times, corrections and misses | Is this easier and accurate enough? |
| Data owner | Agreement coverage and unresolved duplicates | Which invoices qualify? |
| Access owner | Denied-case tests and trace review | Are records isolated correctly? |
| Service owner | Alert checks and a rollback rehearsal | Can we run this safely? |
| Product lead | Repeated needs from a second team | Which part should we reuse? |

**If a critical check fails** · Stop the rollout. Disable the assistant for the affected scope, restore the manual process and notify the owner. Preserve permitted evidence, review affected outputs and retest before resuming.

**What the customer keeps** · Deliver a working sample, known limits, source links, a one-page support guide and the next review date. Ask a reviewer to run through an exception without coaching.

**Next product decision** · If reviewers repeatedly ask for clearer evidence, test the viewer with a second team. Keep local rate rules separate from the shared feature.

> **Takeaway** · The pilot ends with an explicit decision and a named owner for the next step.

*Fictional case* · Lessons [1](#topic-31), [7](#topic-32), [8](#topic-32), [9](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="templates"></a>

### Copyable field notes

Use one copy per workflow. Remove private data before committing examples to a repository.

```md
#### Discovery brief

- User and decision
- Last real example and current steps
- Observation and possible explanation
- Approved source, definition and owner
- Cost of a wrong answer
- Baseline, success measure and stop condition
- Smallest test and review date

#### Evaluation record

| Case | User scope | Expected | Actual | Evidence ID | Severity | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| I-17 | Permitted reviewer | £60 and two sources | Pending | Synthetic | Critical | Pending |

- Baseline and candidate versions
- Prompt, model settings, retrieval snapshot and tools
- Runs per case, scoring rule and reviewer
- Failures, proposed fix and retest date

#### Handover

- Decision and owner
- Included and excluded tasks
- User instructions and known limitations
- Monitoring, pause condition and rollback steps
- Support contact and next check-in
- Reusable feature and customer-specific settings
```

<a id="chapter-9"></a>

## 9. Course coverage

<a id="topic-31"></a>

### 31 · Course map for lessons 1 to 6

These six lessons cover the role, the behaviour of language models and the value of observing real work.

| Lesson | What to remember | Guide sections |
| --- | --- | --- |
| [01  The FDE role](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/what-is-a-forward-deployed-engineer-and-why-is-it-so-important-in-the-age-of-ai) | Own delivery and feed learning back to the product. | [3](#topic-3), [4](#topic-4), [18](#topic-18), [30](#topic-30) |
| [02  Why AI needs field work](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/why-has-ai-made-forward-deployment-seem-unavoidable-instead-of-optional) | Combine technical breadth with local workflow knowledge. | [3](#topic-3), [4](#topic-4), [10](#topic-10), [11](#topic-11), [12](#topic-12) |
| [03  When SaaS habits fail](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/what-breaks-when-teams-treat-ai-deployment-like-traditional-saas) | Handle variability, set limits and retest versions. | [10](#topic-10), [11](#topic-11), [12](#topic-12), [16](#topic-16), [29](#topic-29) |
| [04  Context engineering](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/why-is-context-engineering-an-fde-problem-not-a-prompt-engineering-problem) | Deliver the right permitted evidence at the right time. | [13](#topic-13), [14](#topic-14), [15](#topic-15), [27](#topic-27), [28](#topic-28) |
| [05  Invisible user pain](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/what-parts-of-ai-deployment-fall-through-the-cracks-if-no-one-plays-the-fde-role) | Observe workarounds and malformed data. | [7](#topic-7), [8](#topic-8), [9](#topic-9), [18](#topic-18), [26](#topic-26) |
| [06  Growing engineers](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/why-can-t-you-hire-fdes-why-do-you-have-to-grow-them) | Build empathy through Project Frontline and field use. | [23](#topic-23), [46](#topic-46) |

**Source** · The 12 lessons come from the supplied LinkedIn Learning course, Forward Deployed Engineering in the Age of AI. The numbers follow the order of the transcripts. Each lesson title in this map links to the corresponding video.

**Reading guide** · Course examples report the instructor’s experiences and opinions. Practice notes extend the lessons into design suggestions. The invoice assistant, its records and all calculations are fictional teaching examples.

> **Takeaway** · Use the lesson links to revisit the original explanation.

[Contents](#contents)

<a id="topic-32"></a>

### 32 · Course map for lessons 7 to 12

These lessons connect product decisions and career development with the trust customers place in an AI system.

| Lesson | What to remember | Guide sections |
| --- | --- | --- |
| [07  Product flywheel](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/the-fde-model-creates-a-product-flywheel-that-traditional-engineering-can-t-replicate-how) | Observe adoption and make engineering trade-offs. | [7](#topic-7), [19](#topic-19), [20](#topic-20), [22](#topic-22) |
| [08  Prompts, data and tests](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/how-does-time-in-the-field-change-how-engineers-think-about-prompts-data-and-evaluation) | Separate shared infrastructure from local needs. | [13](#topic-13), [16](#topic-16), [21](#topic-21), [28](#topic-28) |
| [09  Great FDE traits](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/what-separates-great-ai-fdes-from-average-ones-in-real-deployments) | Exercise judgement, learn terms and earn expansion. | [5](#topic-5), [8](#topic-8), [17](#topic-17), [21](#topic-21) |
| [10  Practice without a client](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/if-someone-doesn-t-have-access-to-real-ai-deployments-how-can-they-manufacture-that-experience) | Shadow real users and test a side project. | [7](#topic-7), [9](#topic-9), [23](#topic-23), [24](#topic-24), [46](#topic-46) |
| [11  Thriving in the role](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/what-does-it-take-to-thrive-as-an-fde) | Manage interruptions, uncertainty and boundaries. | [4](#topic-4), [6](#topic-6), [23](#topic-23) |
| [12  Trust in the AI era](https://www.linkedin.com/learning/forward-deployed-engineering-in-the-age-of-ai/final-takeaway-what-should-fdes-be-focused-on-in-the-ai-era) | Keep promises and verify behaviour after change. | [15](#topic-15), [16](#topic-16), [22](#topic-22), [29](#topic-29), [30](#topic-30) |

**Further reading** · See the [technical reading list](#reading) for additional engineering guidance.

**Use the map** · Page and slide numbers match. Each pair of numbers joined by a dash covers the full range.

> **Takeaway** · Use the quick reference to prepare for a call, a release review or an interview.

[Contents](#contents)

<a id="reading"></a>

### Technical reading

These references support the added engineering guidance. The course itself is the source for the instructor’s opinions and anecdotes.

- **A** · OWASP, [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- **B** · OWASP, [Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- **C** · Model Context Protocol, [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- **D** · OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- **E** · Microsoft Learn, [Retrieval-augmented generation](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview)
- **F** · OWASP, [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

<a id="chapter-10"></a>

## 10. Quick reference

<a id="topic-33"></a>

### 33 · 2-minute revision

An FDE helps a user finish a real task and turns the lesson into a product improvement.

1. **Four traits** · Stay curious, use good judgement, communicate clearly and learn local terms.
2. **Discovery** · Watch the last exception. Identify the decision, source and workaround.
3. **Design** · Use code for exact operations and a model for language. Verify the result.
4. **Trust** · Check access before retrieval. Show evidence or ask for human review.
5. **Delivery** · Compare with the current process. Test failures and rehearse rollback.
6. **Product** · Watch repeat use. Share the common mechanism and keep local rules configurable.

**Remember the invoice** · The model reads an entry. The application finds the permitted rate and computes a £60 difference. The reviewer checks both sources and decides. Missing evidence triggers review.

**Test yourself** · What could go wrong if the rate comes from the wrong date? Which test catches it? What would you give the reviewer to confirm the fix?

**Quick links** · [Traits](#topic-5) · [Discovery](#topic-35) · [Context](#topic-36) · [Tools](#topic-37) · [Production](#topic-38) · [Evaluation](#topic-39) · [Mistakes](#topic-40) · [Glossary](#topic-41) · [20 lessons](#topic-44) · [30 days](#topic-46)

> **Takeaway** · Can the user complete the job, check the result and keep working when the system fails?

*Revision* · Lessons [1](#topic-31), [3](#topic-31), [4](#topic-31), [5](#topic-31), [8](#topic-32), [9](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="topic-34"></a>

### 34 · 10-minute revision route

Spend two minutes on each row. Follow the page numbers for the essential diagrams and explain each decision aloud.

| Minutes | Open these pages | Question to answer |
| --- | --- | --- |
| 0–2 | [3](#topic-3), [5](#topic-5), [7](#topic-7). Role and discovery | Which user behaviour would make you change the brief? |
| 2–4 | [10](#topic-10)–[13](#topic-13). Workflow and tools | Which parts can vary and which need an exact answer? |
| 4–6 | [14](#topic-14)–[16](#topic-16). Evidence and tests | How do you catch a bad source or a model regression? |
| 6–8 | [17](#topic-17)–[22](#topic-22). Rollout and reuse | When would you pause a launch or share a feature? |
| 8–10 | [23](#topic-23)–[30](#topic-30). Practice case | How would you explain the £60 difference to a reviewer? |

**Answer check** · You should be able to describe a workaround, choose a tool, verify a source, name a stop condition and explain what the next customer can reuse.

**For a complete review** · Read pages 3–30 in order. Recreate the invoice calculation, run through the exception table and practise the handover. Use the source map on pages 31–32 to revisit a particular lesson.

> **Takeaway** · Finish by explaining why an absent agreement and a matched rate require different outcomes.

*Revision* · [All lessons](#chapter-9) · [Contents](#contents)

<a id="topic-35"></a>

### 35 · Customer discovery and engagement

Use these questions on the first call. Capture the user’s own words, then read back your understanding.

- [ ] **Outcome** · Who does this task? What decision must they make, and by when?
- [ ] **Observation** · Can you show me the last difficult case? Where did you switch tools?
- [ ] **Meaning** · Which definition matters here? Who owns the source of truth?
- [ ] **Exceptions** · What happens if a record is missing, outdated or restricted?
- [ ] **Success** · What would count as a better outcome? What must never get worse?
- [ ] **Follow-up** · Who can test the change, decide on rollout and confirm the next meeting?

**Before the session** · Confirm permission to observe, agree on safe sample data and invite someone who handles exceptions.

**After the session** · Send a short workflow map, one confirmed problem, open questions, owners and a date for the next test. Ask the customer to correct the map.

**Engagement check** · Can the customer demonstrate the result and explain how to report a problem? Ask permission to follow up after the first few uses.

> **Takeaway** · Leave every session with a specific next test and someone who can judge it.

*Checklist* · Lessons [5](#topic-31), [9](#topic-32), [10](#topic-32), [12](#topic-32) · [Contents](#contents)

<a id="topic-36"></a>

### 36 · AI design and context checklist

Use this checklist before choosing a model or writing a long prompt.

- [ ] **Task** · Write the decision, expected output and unacceptable mistakes.
- [ ] **Simplest option** · Test a rule or a lookup first. State what the model adds.
- [ ] **Data** · Confirm source owners, field meanings, dates, units and representative exceptions.
- [ ] **Access** · Scope every query and tool to the current user and organisation.
- [ ] **Context** · Supply relevant evidence with source IDs. Separate document text from instructions.
- [ ] **Output** · Validate fields and references. Give missing evidence a clear review path.

**Design review** · Draw a boundary around the operations a model may propose. Mark which service makes each access decision and which system owns each number.

**Context review** · Inspect one permitted trace with sensitive content removed. Can you tell which version of which source reached the model? What would the user see if that source disappeared?

> **Takeaway** · Every claim in a consequential answer needs a way to check it.

*Checklist* · Lessons [2](#topic-31), [3](#topic-31), [4](#topic-31), [5](#topic-31), [12](#topic-32) · [Technical references A, B, E](#reading) · [Contents](#contents)

<a id="topic-37"></a>

### 37 · Technology selection at a glance

Choose a tool for each step. Revisit the choice if the cost of error or the available evidence changes.

```mermaid
flowchart TD
    A{"Is a fixed rule enough?"}
    B{"Must the result drive an exact action?"}
    C["LLM with review"]
    D["Code or lookup"]
    E["Hybrid with checks"]
    A -->|No| B
    B -->|No| C
    A -->|Yes| D
    B -->|Yes| E
```

*Use code to check the model’s answer. If a critical fact is uncertain, ask for review.*

**Code or lookup** · Use a verified schedule to show a departure time. Use the ledger to total paid invoices. These tasks require an exact source.

**LLM with review** · Draft a note summarising a clause that the reviewer can open and check.

**Hybrid with checks** · Read an invoice description, resolve the worker against approved records and compute the difference with code. Ask the user to resolve ambiguous names.

> **Takeaway** · If removing the model leaves the user equally well served, keep the simpler design.

*Decision aid* · Lessons [2](#topic-31), [3](#topic-31), [4](#topic-31), [10](#topic-32) · [Contents](#contents)

<a id="topic-38"></a>

### 38 · Production readiness checklist

Agree on evidence for each item before allowing a wider group to depend on the system.

- [ ] **Scope** · Write the eligible tasks, excluded actions and responsible owner.
- [ ] **Real data** · Exercise missing values, unreadable files, duplicate records and stale sources.
- [ ] **Permissions** · Test denied users and other organisations. Limit the data kept in traces.
- [ ] **Reliability** · Compare with the baseline. Test slow services, timeouts and safe recovery.
- [ ] **Rollout** · Start small, monitor errors and confirm who can pause or roll back.
- [ ] **Support** · Document limitations, the manual fallback and the next review date.

**Release decision** · Record a decision to proceed, continue a limited trial or pause. Include the evidence reviewed, unresolved risks, decision owner and the next checkpoint.

**Failure drill** · Simulate an unavailable agreement service with test data. Verify that the reviewer sees an unresolved case, can use the manual path and knows when to expect an update.

> **Takeaway** · A release owner should be able to demonstrate recovery before expanding access.

*Checklist* · Lessons [3](#topic-31), [5](#topic-31), [9](#topic-32), [12](#topic-32) · [Technical references A, B, D](#reading) · [Contents](#contents)

<a id="topic-39"></a>

### 39 · Evaluation and reliability checklist

Review one release at a time. Keep the same inputs and scoring rules when comparing versions.

- [ ] **Dataset** · Include routine work, rare exceptions, refusals and previously missed cases.
- [ ] **Expected result** · Record the correct facts, allowed sources and required failure behaviour.
- [ ] **Versions** · Capture the model, settings, prompt, tools, retrieval index and case set.
- [ ] **Scoring** · Check exact fields with code. Ask reviewers to judge whether explanations help.
- [ ] **Variation** · Repeat ambiguous cases and investigate changes by customer or task type.
- [ ] **After release** · Track corrections, repeat use and new failures. Turn incidents into test cases.

**Run record** · Record the baseline, candidate version, number of attempts, expected result, actual result, severity and reviewer decision. Keep a separate set of unseen examples to check generalisation.

**Diagnose the failure** · If the evidence is absent, test retrieval. If it is present but misquoted, inspect generation. If the amount is wrong, test field mapping, dates and arithmetic before changing the prompt.

> **Takeaway** · An evaluation should tell you what broke and where to look next.

*Checklist* · Lessons [3](#topic-31), [8](#topic-32), [12](#topic-32) · [Technical references D](#reading) · [Contents](#contents)

<a id="topic-40"></a>

### 40 · Common mistakes and better responses

Use the symptom to choose the next question. Several failures can produce the same complaint.

| Mistake | Risk | Next action |
| --- | --- | --- |
| Build every request | Solve a symptom. | Watch the user finish the job. |
| Rely on clean demos | Miss real data issues. | Replay a malformed input. |
| Ask AI for exact totals | Accept a plausible error. | Recompute from the source. |
| Put access rules in prose | Expose restricted data. | Enforce access in the service. |
| Trust a citation alone | Show an unrelated clause. | Verify the claim against the text. |
| Upgrade without tests | Miss a regression. | Compare both versions on the same cases. |
| Count logins alone | Miss abandonment. | Measure completed eligible tasks. |

**Interview exercise** · A customer says the assistant is inaccurate. Ask for one example, identify the permitted source and compare it with the evidence supplied to the model. Describe one check that will prevent the same failure recurring.

**Boundary check** · When the next request arrives, ask which current commitment would move and whether the solution belongs in the shared product.

> **Takeaway** · Find the first step where the observed result differs from the expected one.

*Troubleshooting* · Lessons [3](#topic-31), [4](#topic-31), [5](#topic-31), [7](#topic-32), [8](#topic-32), [11](#topic-32) · [Technical references A, D](#reading) · [Contents](#contents)

<a id="topic-41"></a>

### 41 · Glossary of AI fundamentals

Use these terms to explain why an AI workflow needs checks.

| Term | Plain meaning |
| --- | --- |
| FDE | Forward deployed engineer. Owns a customer outcome and feeds learning back into the product. |
| SaaS | Software as a service. People use an application that a provider hosts. |
| LLM | Large language model. Generates text by predicting tokens from context. |
| Token | A unit of text, such as a word or part of a word. |
| Deterministic | Produces the same result for fixed inputs, rules and state. |
| Non-deterministic | Can produce different outputs for the same visible input. |
| Hallucination | A plausible model claim that is false or unsupported. |
| Temperature | A sampling setting that can affect how much generated wording varies. |

**Recall question** · If a model always returns the same wrong number, is the problem variability or correctness? A repeatable error is still an error. Check the source and the calculation.

> **Takeaway** · Consistency and correctness need different checks.

*Glossary* · Lessons [1](#topic-31), [3](#topic-31), [4](#topic-31), [8](#topic-32), [9](#topic-32), [12](#topic-32) · [Technical references D](#reading) · [Contents](#contents)

<a id="topic-42"></a>

### 42 · Glossary of tools and data

Follow the path from a user’s question to the systems that support an answer.

| Term | Plain meaning |
| --- | --- |
| Prompt | Instructions or input supplied to a model. |
| Context engineering | Selecting the evidence, instructions and tools available for a request. |
| RAG | Retrieval-augmented generation. Retrieves evidence before drafting an answer. |
| IDP | Intelligent document processing. Turns document content into usable fields. |
| Text-to-SQL | Converts a question into a database query or a selection of a query template. |
| MCP | Model Context Protocol. Connects AI applications to tools and data. |
| Agent | Software that can choose steps or tools to pursue a goal. |
| Orchestration | Logic that controls the order, limits and outcomes of those steps. |

**Recall question** · An agent retrieves a contract and reads a price. Which component controls access? The underlying service must check the requester’s permission.

> **Takeaway** · Name the component responsible for each decision.

*Glossary* · Lessons [1](#topic-31), [3](#topic-31), [4](#topic-31), [8](#topic-32), [9](#topic-32), [12](#topic-32) · [Technical references A, B, C, E, F](#reading) · [Contents](#contents)

<a id="topic-43"></a>

### 43 · Glossary of trust and delivery

These terms help product teams describe evidence and respond to failures.

| Term | Plain meaning |
| --- | --- |
| Business semantics | What the organisation means by a term, action or relationship. |
| Provenance | Where evidence came from and which version supplied it. |
| Trace | A record of the steps taken for one request. |
| Guardrail | A check that restricts an input, action or output. |
| Evaluation | A structured assessment using cases and expected behaviour. |
| Regression | A capability that worked before and fails after a change. |
| Rollback | Restoring a previous release or process when a change causes harm. |
| Land and expand | Solving one task and earning the chance to help another team. |

**Recall question** · A trace shows which clause the system used. Does it prove that the clause applies? Check the date, scope and meaning of the clause.

> **Takeaway** · Link each important claim to its source and each release to a recovery plan.

*Glossary* · Lessons [1](#topic-31), [3](#topic-31), [4](#topic-31), [8](#topic-32), [9](#topic-32), [12](#topic-32) · [Technical references A, D](#reading) · [Contents](#contents)

<a id="topic-44"></a>

### 44 · 20 lessons for the field, 1 to 10

Use these principles while discovering a problem and choosing a design.

1. Own the result the user needs to achieve.
2. Watch a real task before deciding what to build.
3. Investigate pauses, tab switches and manual repairs.
4. Agree on definitions with examples that test the boundary.
5. Explain the decision in the audience’s language.
6. Learn a range of tools and one workflow in depth.
7. Use code for exact rules and calculations.
8. Give models language tasks with a way to check the output.
9. Retrieve only evidence the user may see.
10. Check whether the cited source actually supports the claim.

**Recall exercise** · Pick one item and describe a time when it would have changed your design. What would you observe or measure to check your judgement?

> **Takeaway** · Before you build, explain which user decision will change.

*Revision* · [All lessons](#chapter-9) · [Contents](#contents)

<a id="topic-45"></a>

### 45 · 20 lessons for the field, 11 to 20

Use these principles when people begin to depend on the solution.

11. Test malformed files and missing data early.
12. Tell the user what to do when evidence is incomplete.
13. Give every temporary fix an owner and an exit plan.
14. Version the whole system and retest changes.
15. Measure repeat use and outcome quality together.
16. Turn a field failure into a permanent test case.
17. Keep shared capabilities separate from local configuration.
18. Protect time for product work across customers.
19. Leave a visible result and keep the next commitment.
20. Expand only after the first team can use the solution independently.

**Recall exercise** · Pick one lesson about deployment and one about product development. Explain how a single customer incident can inform both.

> **Takeaway** · After you deliver, check what changed and what someone else can reuse.

*Revision* · [All lessons](#chapter-9) · [Contents](#contents)

<a id="topic-46"></a>

### 46 · A 30-day plan for practising FDE work

Choose a willing colleague or friend with a recurring problem. Use approved or synthetic data and agree on a weekly review.

| Days | Practice | What to keep |
| --- | --- | --- |
| 1–5 | Shadow a task. Ask about a frustrating exception. | A workflow map and baseline. |
| 6–10 | Define the terms, evidence and success criteria. | A one-page problem brief. |
| 11–15 | Build a small read-only solution. Compare a simple alternative. | A demo and a design decision. |
| 16–20 | Test ordinary cases, missing evidence and denied access. | A scored case set and failure log. |
| 21–25 | Watch a user try it. Fix one observed problem. | A before-and-after example. |
| 26–30 | Measure again, document limits and identify a reusable capability. | A handover and an interview story. |

**Day 30 interview rehearsal** · Explain the original request, the behaviour you observed, the tool you chose and the test that changed your mind. Show an actual result if you measured one. If the pilot is still open, explain what you still need to learn.

**Portfolio check** · Remove customer names, private data and secrets. Keep a synthetic example, architecture diagram, evaluation summary and a clear explanation of your trade-offs.

> **Takeaway** · Finish with a result someone else can verify and a design choice you can defend.

*Practice plan* · Lessons [6](#topic-31), [9](#topic-32), [10](#topic-32), [11](#topic-32), [12](#topic-32) · [Contents](#contents)

[Back to contents](#contents) · [Restart the 2-minute review](#topic-33)
