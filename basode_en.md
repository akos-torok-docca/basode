# **basode: balanced sdlc - a software creation workshop**
original: https://github.com/akos-torok-docca/basode

# **attitude framework + implementation guide v0.60**
License: GNU GPLv3. Author: akos@docca.org

What is it balancing? I explore the questions of balancing our own professional lifetime-attention against token costs, writing down ephemeral, minute-lived thoughts and solutions, and trying to gather new ones that will live new minute-lives. Because we are in a permanent revolution, just like socialism according to Lenin.

Related endeavors, tags: 

- spec driven development (SDD)
- Domain Storytelling -> Critical User Journey (CUJ) -> eval
- harness engineering, platform engineering  
- delivery system-target system
- expert attention as a bottleneck
- autoencoder-like eval 
  
**The main challenges: managing the PRD, and finding the optimal AI-human division of labor**

*This part is pretty dry, worth skipping. In hindsight, perhaps trivial.*

Very succinctly, this doc is about how, in a software development project — considering the Q2 2026 landscape — the main task in my opinion is:

- the very conscious and effective management of the Product Requirements Document (PRD), (“name of the game: manage the PRD at the lowest cognitive effort”)   
- and the sensible use of the resources that implement PRD changes. This second topic is talked about a lot in software circles — on YT, X, etc., in the form of various SDLCs, harnesses, skills, workflows, rules, software factories, etc. — so I will talk less about it here: implementation is heavily product-dependent (harness-dependent), changes rapidly, and other sources are better than what I can say about it.

Note: the development organization discussed here is identical to development carried out by human programmers, except the weights have shifted due to the different strengths and weaknesses of agents versus human programmers (e.g., cost, speed, perception of the big picture).

The statements above are consequences of this simple situation: 

- Agents _really_ end up implementing what we ask them to do. What we ask them to do is the PRD.   
  - Therefore, it must be unambiguous—meaning strict adherence to the SSOT and DRY principles regarding the PRD is one of the keys to project efficiency.   
  - Should the PRD be complete? There is no need for that; in fact, it is usually not even possible (since we typically start with an idea that evolves once we try out the first version). At the same time, it is advantageous if the initial PRD is as close to complete as possible, because in the first development iteration—i.e., during the first “mega-sprint”—we get a pretty good result relatively cheaply.  
  - We need an effectively manageable PRD. I propose an approach for this here—while assuming many new ideas are to be expected once this realization becomes widespread.   
    - Briefly, the essence is: autoencoder-like development — perhaps a somewhat eval-like approach, though without objective numerical scoring. In short: (a) starting point: spec -> (b) code -> (c) reconstructed state: user manual. Eval: (a) vs (c) [starting point vs. reconstructed state]. AI agents (stakeholders) act as the jury and score it. 
      - Input: We tell stories about how the system works.
      - AI work ~ "encoder": 
        - From the stories, we expect the AI to produce a dry, logical, traditional spec (which we don't even have to read), and above all: the finished code itself. Why? Because it is much easier for us to write and understand stories like *“Dezső received a new job via email, created a project for it here in the system using the ‘new job number’ function, and invited Ági, Feri, and Kati, who thereby saw all the docs that had already been saved for this project, and can even participate in editing them—and must do so, since they are the ones translating the docs into three languages”* — rather than writing a tech spec like: *“left menu: ‘new job number’, this creates a new JOB_NUMBER object to which USERS can be assigned. USER is authorized with RW permissions on FILE objects belonging to JOB_NUMBER.”*
      - Output ~ "decoder": Based on the code (!), an independent agent prepares a "user manual"-like reconstruction.
      - Comparison: If we overlay the user manual (output) onto the original story (input), we can see whether the product matches our intent. Obviously, this is not a perfect, fully autonomous solution, yet it can take a lot of human labor off our hands. (Note: I am not yet applying this final comparison step as of 2026-11-14, because I am deep in a project that takes up my time, but this is the next step. It could be turned into an eval if individual agents played the characters in the stories and judged the software's behavior according to their own role-specific needs described in the story — and that score could serve as the numerical feedback of the eval.)
- Let's protect our wallets: Agents' capabilities are limited, yet they will gladly keep trying for as long as our wallets or other resources allow. While agent attempts are costly, managing partial results—due to the value of human time—is also costly. The task, therefore, is to find the optimum between the two.  
- (??? let's create a short version of this and find a place for the longer one ???) Let's work with at least two users: Agents are like a remote-controlled robot in our apartment: they can do useful chores, yet can also do seemingly random scary things, or someone could remotely hijack control over them, altering their behavior. Therefore, we only let them into a part of our apartment where there is no chainsaw, no bank card, no jerrycan of gasoline, and no matches — in fact, not even a phone they could use to freely order things, like ordering gasoline and matches. 

  Returning from the analogy to the AI agent: several things can divert its behavior in a harmful direction contrary to our intent, so the agent's activity must be isolated from the potential to cause harm. Therefore, we must start development in an isolated environment (e.g., a separate VM), and even within that, use multiple OS and git users: we have our own elevated user (e.g., the developer “tom”) — and one or more users for the agents (in practice, e.g., a user named “toms_agent_for_dev”), and we must be logged into the Linux shell as this second user when launching Claude. Why is this necessary? Because an agent's behavior can unexpectedly diverge from what we consider good, and can inflict brutal damage in seconds: it can publish or delete things not meant for publication or deletion (git repo, secrets, etc.). The cause of this can be:   
- malicious intent: an attacker's malicious prompt injection,  
- accident: anything we cause during our interactions, or any snippet of text that accidentally enters the agent's prompt or context.

## **1. Why is this needed? The code is ready in minutes, and it crashes down on the human’s neck…**

A human's job in a software development project nowadays boils down to this: tell the AI agent what to do, then inspect the output and give feedback to the agent — repeating this until the desired state is reached.

I had a neat little Antigravity project. For some reason I don't like the term “vibe coding” — perhaps because I enjoy programming — though you could call it that. It started off great: I was blazing through for weeks, hyped up, staying awake until dawn, moving strictly forward, making my dreams come true. But... tiny discrepancies kept piling up, sometimes this, sometimes that; occasionally the agent went so far off into the weeds that I could barely clean up the damage. For reasons incomprehensible to me, it started chewing on things it had built cleanly days earlier — or worse, began tearing apart previously well-functioning components. It was burning tokens and my enthusiasm. Gradually, I found myself buried under an avalanche of small and large tasks, starting to feel that whatever I touched, everything was tangled up with everything else; I kept falling into deeper rabbit holes, with no memory left of the sunny world where I had been soaring just recently. I was trapped in an oppressive spiderweb where a thousand tiny threads pulled in every direction, and though each looked manageable on its own, pulling one dragged dozens of others along with it.

At that point, I had to do some soul-searching and examine my project. What am I actually doing? I am continuously tweaking the AI agent's behavior — rules, skills, etc. — while shooting at a moving target with my product (since I am actively developing it), and constantly adjusting my infrastructure and deployment processes to match. Chaos? Trackable? What am I supposed to do right now?!

This conceptual framework — balanced SDLC (basode) — is meant for those experiencing more or less similar things, or for those smarter than me: who recognize this ahead of time and want to avoid it.

### **Balance in the division of labor between humans and AI agents**

Since programming and programmed testing in agentic development already happen autonomously without humans, project duration is dictated by the number and parallelizability of the remaining tasks left to humans from classic development projects, while cost is dictated by human labor and tokens.

The fundamental goal of basode is to optimize the human-AI division of labor. Put differently: the primary organizing principle of a software development project is optimizing delegation to AI. If we optimize for efficiency — or in my case, I want to avoid burnout — one of the core rules is roughly this: it is a bad decision to take over any work or responsibility from the AI model in areas that AI can perform more economically.

How do we know where that boundary lies? There is no unambiguous answer to this question — which is why finding it is one of the primary human (expert) tasks. Economics is also determined by how well we can govern the agent's behavior, and how early and with how little human effort we can detect outputs that deviate from the desired result — after burning minimal time and tokens. In a corporate project, a poorly chosen boundary or faulty governance starts burning cash; in a hobby project like mine, the developer burns out and drowns in tasks. Why? Because on one hand, work requiring brutally high cognitive focus and time lands on them — precise, unambiguous specification and thorough reading/correcting of output docs — and on the other hand, brutal amounts of grunt work: the kind of testing the agent could have done itself. The cluster of problems stemming from this was the catalyst for creating this conceptual framework — because this pressure was my personal lived experience in AI-assisted development. If this is vibe coding, it wore me out.

The two lessons I distilled: the human actor's role is properly minimized when:

- Defining the task for the agent: strictly minimal transformative work should be undertaken here. *We will return to this — because it is crucial. In short: I define the task via a story, a narrative.*   
- Verifying execution: validating the result also places the lowest possible time and cognitive load on the human actor.  
- Feedback: with minimal effort. One of the most human-labor-intensive parts of the entire loop can be providing accurate feedback.

That is what this write-up will be about.

---

### **The requirements specification (PRD): the program of development. Hence, it demands serious attention.**

In traditional software development environments, project management consistency is provided by the soft skills of human actors, formalized SOPs (Standard Operating Procedures), unwritten community norms, and implicit job descriptions.

With the arrival of AI coding agents, this situation has changed. Agents possess no local knowledge beyond the data shown to them; their operation is strictly bounded by the explicitly provided context. The rules of work are no longer part of a developer community's culture (company, open-source community, etc.) floating outside the project, but inseparable components of the project treated as code (**Docs-as-Code**).

The **basode** framework responds to this architectural constraint. It converts previously soft, human-driven processes into a machine-interpretable, traceable rule system. This radically expands the boundaries of AI agents' autonomy, enabling them to independently execute more complex and vertically extended development iterations.

## **2. Analogies: the surface of a lake and double-entry bookkeeping**

One of the main pillars of basode is transparency of the system's current state: it must be clear at a glance whether the system is stable or undergoing change.

### **The lake and the waves**

A stable system is a lake with a mirror-smooth surface. A new requirement is an impulse thrown into the lake by someone. Basode is the set of physical laws modeling the lake's behavior with the goal of making the water surface smooth again in the end.

If the modeling is bad (bad physics), the interference of requirements never subsides, the lake ripples endlessly, and massive resources (tokens, time, money) are wasted trying to restore the water's calm surface. Good physics ensures that every stimulus — whether a huge boulder or a tiny water lily — leads to fast and effective damping.

### **The accounting analogy and double-entry bookkeeping**

In accounting, the impact of a new invoice (impulse) takes its place in the year-end balance sheet at the latest, establishing a new equilibrium. For a wire-transfer invoice, bookkeeping splits in two:

1. The business profit-and-loss is immediately affected by the voucher amount (liability).  
2. On another plane, we await the physical movement of money in the bank account (fulfillment).

Basode adapts this principle. It is a strict obligation to "book" every new requirement in two places:

- **State displacement in documentation (SSOT):** We write it into the operational documentation of the finished system with an explicit WIP (work in progress) marker.  
- **State displacement in the task manager (Kanban):** A task is created awaiting physical implementation.

As we execute operations on the task, the "debt" disappears upon implementation: we close the ticket and strip the WIP marker from the documentation. The lake has settled, the stone has reached the bottom, and a new stable state has been established.

## **3. Simply put: two systems, the target and the delivery system**

### **The dual product model (3D printer analogy)**

Basode asserts that — in the minimal case — we develop two systems simultaneously:

- **Target System (Product A — the "cup"):** The software artifact to be created.  
- **Delivery System (Product B — the "3D printer"):** The manufacturing method, infrastructure, and process system. Modifying the Delivery System always takes priority over the Target System, because you cannot manufacture a good product on a poorly calibrated production line.

### **Two-layer… and N-layer product docs (doclayer1…N)**

The heavyweight part of a system requiring human effort — in the age of agents — is the requirements specification; I call this the first layer of documentation, or `doclayer1` for short. From this, agents can diligently produce the final product, either in one step or across multiple steps, i.e., through multiple doclayers. 

- **doclayer0 (Ideas):** Unstructured, out-of-system demands (the flying stone).  
- **doclayer1 (TargetSpec):** The highest human responsibility: human-verified requirements specification, the global SSOT (the stone splashing in) — for software, this is the PRD.  
- **doclayer2...N-1 (Intermediate models):** Technical specifications, diagrams where actors refine the task. BDD, Gherkin.   
- **doclayerN-a (Active implementation):** Tests, running source code, and infrastructure (the lakebed and the water).  
- **doclayerN-b (Passive projections):** User manual, knowledge base. The system generates these automatically at the end of the cycle (informational signs along the lakeshore).

### **Triage and Instant-issue**

- **Triage:** The moment an idea gets the green light and double-entry bookkeeping occurs (WIP injection and opening a Kanban ticket).   
- **Instant-issue:** The equivalent of an "Andon cord." When a critical bottom-up defect occurs, the pipeline freezes immediately, followed by out-of-band impact analysis and repair.

## **4. Let’s complicate it: a system of many systems, like onion skins — and the tulip: the product**

In reality, the concepts of "Target" and "Delivery" are relative — though sufficient for the vast majority of cases (Pareto principle, and let's not complicate what doesn't need complicating). Our system consists of a recursive chain of systems. Our system is a tulip bulb. We start with an idea — the seed of the tulip — from which the bulb begins to grow; as it develops, we build layer upon layer inward, culminating in a wonderfully complex structure from which, with luck, a beautiful flower blooms. First comes the outer shell: the project founder establishes the project goals; subsequent roles shape them into a product, set up development workflows (agent-friendly SDLC, harness), infrastructure, etc.; and at the innermost core lies the product we create.

- **syslayer1: idea, vision, FOUNDER**  
- **syslayer2a: Delivery Architect, DA (or any other title. The point is: whoever is responsible for SDLC rules, harness building, and maintenance — e.g., implementing basode for the given situation.)**   
- **syslayer2b: Product Owner, PO.** Produces the requirements specification, i.e., `target system/doclayer1`, from the vision (initial doc) and user requirements (stones thrown into the lake, i.e., ideas, bugfixes, etc. arriving on the Kanban board).  
- **(I don't use this: syslayer2c: Marketing** Takes the vision to the “market”: to the community, investors, customers, etc.)   
- **syslayer3a: infrastructure and deployment lead, INFRA (or DevOps, or Platform Engineer):** Responsible for dev infra, and CI/CD plans and pipelines. Could also be a syslayer2c; currently I have it as 3a.  
- **syslayer3b: DEV (Dev Tools / Agents):** Development rules, agent profiles, scripts.  
- **syslayer4 (Product):** The inner core (business specification and code). This is the beautiful tulip created by the bulb: from the outer shell — the idea/vision — the bulb grew, and from its innermost core sprouted the tulip.

Task tracking in this model can be distributed (for separate teams) or monolithic (in agentic development), where metadata on a single Kanban board indicates the affected onion skin.

## **5. -**

## **6. Our framework’s lineage: ancestors and collateral kin**

Basode was not born in a vacuum; it is a curation of proven industry standards and architectural principles reorganized to optimize AI agentic development. The framework draws inspiration from the following systems and adapts them to the Agentic AI era:

### **Substantive and methodological overlaps**

- **Accounting (IFRS / Double-entry bookkeeping):** Deterministic, synchronized recording of transactions for system stability. WIP injection and Kanban ticket tracking are the analogs of maintaining profit-and-loss and bank account balances.  
- **Agile / Kanban:** Iterative execution and visual task tracking (pull system) that clearly signals tension within the system.  
- **ITIL / ITSM (Change Management):** Basode's *idea-to-delivery* cycle is a modern adaptation of classic ITIL Change Management. In ITIL, the lifecycle of a Request for Change (RFC) — from logging through evaluation (Triage) and authorization to implementation and closure — is logically identical to basode's state-driven Kanban and WIP-injection method. Furthermore, the Instant-Issue procedure closely parallels the ITIL Emergency Change protocol and the Andon cord stopping mechanism.  
- **GitOps / DevOps:** Treating infrastructure, processes, and specifications as code (Docs-as-Code), ensuring the primacy of the Single Source of Truth.

### **Key theoretical intersections**

- **Maintainability (DRY + SOLID + LoD):** All three principles aim to ensure that touching the system in one place doesn't break ten other places. Basode guarantees this architectural isolation by separating Delivery and Target Systems, as well as `doclayer` and `syslayer` tiers.  
- **Simplicity and focus (YAGNI + SMART + Pareto principle):** Every one of these principles protects focus. They say: *"Don't do more than what is strictly necessary to achieve the goal."* In Agentic AI development, this is critical: it minimizes agent token and context-window consumption as well as unnecessary "ripples."  
- **Correctness and consistency (SSOT + DRY):** This duo guarantees there are never two conflicting versions of the same truth (whether data, algorithm, or specification). Despite double-entry bookkeeping, basode strictly protects the Single Source of Truth (SSOT), preventing state fragmentation.

## **7. Practice: things to consider**

### **7.1. Specification: Producing the SSOT (Transformative role)**

Before starting a project, a strategic decision must be made: what will be the top-level descriptive mode of the system (`doclayer1` SSOT), and what will be the derived (read-only) outputs (`doclayerN-b`)?

Main options for structuring the normative SSOT:

- **NOT RECOMMENDED: Traditional requirements specification / User Manual style:** (e.g., *"The system must be able to generate reports in PDF format..."*). From the human side, this is extraordinarily labor-intensive and cognitively exhausting to maintain.  
- **RECOMMENDED: Collection of Stories / Scenarios:** Narrative, story-based specification (User Stories/Scenarios). Far more natural for the human actor, while advanced LLMs excel at generating precise technical requirements and architecture from it.

### **7.2. Verification and comprehension: human responsibility — and work**

Human focus is an expensive resource. The two biggest time-sinks during the validation phase are:

1. **Human testing (UAT):** Manual, human hands-on testing of the implemented, running product.  
2. **Responsible audit of generated documentation:** Reading through and approving the final (output) documentation. In practice, this means a “user manual”-style doc is just as much an output of the agent's work as the program code -> I write neither the user manual doc nor the program code; the agent writes both.

These activities must be planned for, and wherever possible, agent-based verification tests (e.g., E2E Gherkin) should replace human clicking.

## **8. Practical application (Playbook)**

### **8.1. Greenfield project checklist**

For a new project, introducing basode begins with a deterministic self-assessment:

1. **Identify systems:** What are the `syslayer`s (e.g., is there dedicated DevOps)?  
  - I create a `docs_of_$role` or `docs_of_$syslayer` folder for each, and inside it `dl1_of_$role` and … `dlN_of_$role` folders—sometimes `dl1a_of_$role` and `dl1b_of_$role`—though whether someone splits into subfolders below or up here is a matter of personal taste.  
2. **Define documentation tiers:** Where does `doclayer1` start and end, and what are the read-only outputs?  
3. **Kanban topology:** Is a monolithic board (single board) or dedicated task tracking per onion skin optimal?   
4. **Simplification (YAGNI):** The goal is stripping the structure down to the bare bones to avoid unnecessary complexity (minimal folder structure, core `.agent/*` files locked in).  
5. **WIP wrapping syntax:**  
  - Everyone can invent their own; this is one example. Note: for those using Obsidian or other Markdown editors, I see in hindsight that standard solutions exist — they are worth considering. At the same time, they are somewhat limited, so ultimately there wasn't a strong enough case for me to migrate to them.  
  - So today I would do it slightly differently, but currently: **`**WIP [CREATE|BUGFIX|DEPRECATED] kanban="whatever_NNN"** …content goes here… **/WIP kanban="whatever_NNN"**`**  
  - **Bugfix vs. change request:** Naturally, when we accept an idea (change request), we signal this in DL1 via WIP injection. A bugfix is different: first, we mark it as a bugfix using an internally agreed syntax. Second, it enters DL1 not as a permanent modification, but temporarily. Its purpose in DL1 documentation — via WIP injection — is so that if multiple reports come in for the same bug, we can filter out and reject duplicate requests before they "splash into the lake," because the bugfix-WIP entry shows this issue is already on the agenda. Once the SDLC flow for that ticket finishes—i.e., once the bug is fixed—the entire WIP injection can be removed from DL1.  
  - “Deprecated”: during distillation, the section enclosed by the wrappers is deleted.  
6. The `implementation_plan` produced by Antigravity is a useful document, but needs to be converted:  
  - Option 1: into Kanban tickets — and if it introduces an entirely new topic, the agent must also create the corresponding SSOT documents (which is where a large share of WIP injections from new Kanban tickets originate).  
  - Option 2: occasionally it can be coded directly if we can guarantee it will actually be documented in the `doclayer`s afterward, if tests are unnecessary, etc. — i.e., if SDLC steps can be skipped for some reason and we don't want to burn tokens on formalities. Obviously: tread carefully here, as cutting corners can backfire.

### **8.2. Migrating a running project (Brownfield / Rescue)**

When an existing agentic project shows "signs of disintegration" (context loss, token burn, faulty code edits), basode implementation follows this strict iteration:

1. **Define the ideal state:** Outline the target structure based on section 8.1.  
2. **Gap analysis (Self-assessment):** What is the current reality? (Folders, processes, `.agent` files state, SSOT fragmentation).  
3. **Migration plan:** Build agent-driven scripts, tests, and create missing documentation layers. This itself is an AI task — but reviewing and fixing it: *that* is where the real work is! It is grueling, time-consuming, uncreative — and therefore dangerously boring work. **Warning! This is the core task!** For me, for instance, this was a 230-page generated doc of stories and scenarios; this is where conceptual confusions and duplicate stories containing the same thing with slight variations—which had previously derailed development—surfaced.  
4. **Convert open Kanban tickets:** Create WIP injections. An agent does this, with two sub-cases:  
  - The ticket concerns a scenario already described in `dl1`. In this case, we only wrap the part to be implemented by the ticket in WIP inside the doc — and optionally write the injection back into the ticket's WIP field, though that is less critical.  
  - The ticket is a new idea, a “stone in the lake” of change not yet reflected in `dl1`. In this case, do a full WIP injection: both on the ticket and into `dl1`. 

*Note:* In the basode framework — at least for me — the `syslayer`s (onion skins) remain under continuous development until the very end of the project. Mismatches between human and machine expectations continuously feed back into the system's elements.

### **8.3. basode reorganization: splitting thickened layers**

This occurs when priorities shift relative to the starting state, and for example a testing component evolves from a small agent workflow step or rule into an independent documentation layer. I don't have a fully formed theory on this yet, mostly just hands-on practice. I am folding this into the previous chapter: the task has the same structure, just smaller in scope.

## **9. Setting up and maintaining agentic operations: harness development (Claude Code and AGY)**

So that administration and double-entry bookkeeping do not become a human burden, the autonomous agents themselves must be equipped to follow basode's rules.

### **Agent capabilities (Skills)**

- **Information allocation logic:** An agent participating in development must be able to decide which `syslayer` and which `doclayer` tier a newly generated or received piece of information belongs to, based on DRY and SSOT principles. It must not duplicate; instead, it must append to the existing spot or create a pointer.

### **Agent rules (Rules)**

- **SSOT Registry iteration:** When searching for information, the agent must know the documentation chain. It must know how to navigate from the highest narrative level down to technical implementation without losing context.  
- **Injection authorization (Write protocol):** Governed access and syntactic discipline (placing `<wip>` markers) when writing information into documentation systems, guaranteeing the synchronization of double-entry bookkeeping.

### **Agent workflows (AGY: workflows, CC: commands)**

This is where the SDLC steps live (in my setup: specification, test development/development, testing, distillation), along with maintenance workflows.

## **10. Dilemma from DRY+SSOT: the tight coupling of helper scripts and their help docs**

Developers (as well as POs and people in all kinds of roles) use tons of helper programs (let's call them scripts), e.g., for system startup, debugging, routine conversions, etc. (I'm referring to the utilities typically found in `scripts/` or `hack/` folders.) To work efficiently, you need to know these and always reach for the right one — otherwise you waste time and tokens.

One practical maxim: I create an agent skill for each one (`https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview` ~ `https://antigravity.google/docs/skills`).

Since we strive to keep code (especially helper scripts) and its documentation tightly coupled (usually queryable via `script --help`), the goal is that whenever we touch the script, the documentation itself is right in front of the actor's eyes (in context).  
Options I found — which simultaneously pose a dilemma:

- `shdoc`, POD, and similar doc generation integrated into code as comments. Drawback: DRY violation. Because:  
- In `SKILL.md` — due to how agentic development systems work — the exact same info must obligatorily appear. Workaround: scripts display their own `--help` from a specific frontmatter field inside `skill.md`. Drawback: the help/docs are no longer tightly bound to the script itself.  
- Placing the script next to/under `skill.md`. Currently I have reservations about this, because it detaches the script from where a human brain expects to find it in the project, and — by placing it inside harness-defined skill folders — makes it harness-specific.

## Appendix 1: idea crumbs — if I find time, I'll fold them into the main doc

### An independent-identity agent (or at least prompt) for every stakeholder

I reached a point where at the beginning and end of developments (epics) — i.e., the idea and the implemented result — things go through a stakeholder jury: the system asks every affected persona what they think of it, e.g., how it impacts their life, tasks, and role. The jury includes many kinds of members:
- Target system user-side stakeholder list:
  - User roles: various domain admin roles, regular users, etc.
  - Business actors: e.g., the customer's (who will use the product) financial decision-maker (how much does it cost, how can runaway costs be controlled), legal decision-makers (lawyer, DPO — for various compliance matters, etc.), controllers (e.g., what reports are needed for monthly billing), etc.
- Target system producer-side stakeholder list:
  - Developers, marketers, investors, project manager, product owner, DevOps, code security, infra security, legal compliance, etc.
- Delivery system (which people — wrongly, in my view — call a "factory") producer side: harness engineer / delivery architect / platform engineer / etc.

My implementation: the jury members' voting scale is `-5` (veto) ... `0` (neutral to me) ... `+5` (this is awesome!), and of course "this doesn't affect me, I abstain" is also an option, which does not count toward the average (so it is not `0`). If there is a veto, or the average is below `0`, the item goes to human review. So far, out of 30–40 Kanban tickets, 2 required human intervention.

### Isolation due to agent hijacking risks `#harness_engineering`

During project setup: 
- Separate OS user for agents, distinguishable by name too, so we humans never forget not to share anything with that technical user object that could cause trouble.
- Separate git repos for the `syslayer`s. At the same time, one must think through which repos physically live in a shared directory on the filesystem, and what gets separated:
  - Target system — and within it, code sub-domains, e.g., those touching money, permissions, DPA:
    - UI
    - Financial matters, tenant/user (paying audience) credit or usage management
    - Permissions and DPA handling features
  - Dev layer:
    - Frequently changing things that can be noisy in git: e.g., Kanban or other task-tracking parts, plans
    - Stable, rarely changing things can go into one repo in my opinion:
      - General development principles (project-independent)
      - Project-specific knowledge
  - Infra, DevOps — secret management also appears here: differs between dev and external (UAT and prod) environments
  - Product Owner
  - Delivery Architect (meanwhile several other names have emerged for this: factory engineer, possibly platform engineer)
  - Possibly: Founder

Practical solution, also aimed at multi-harness setups:
- I created an `aiagents` user group in the OS, which can contain `cc-agent`, `agy-agent`, `codex-agent`, etc.
- I launch every harness under its own dedicated user.
- The group has no permissions on `priv/` folders — I brought this solution from Bátor Tábor (a therapeutic recreation camp): anywhere in the camp, there can be a "Stop!" sticker on something — a door, a box, a cabinet — that campers are not allowed to open because, say, cleaning supplies or volunteers' private belongings are inside. That is what a `priv/` folder popping up anywhere is like. Someday I will write down why I consider this a good (and for now, the only good) solution compared to the alternatives. (Alternatives: completely separate folders for each role, or separate projects for delivery and target systems, or for every `syslayer`.) I will just note that by solving this with filesystem permissions, we free ourselves from having to restrict each agent's file access using every harness's own proprietary mechanism — meaning in this respect we become harness-independent in one stroke. (Of course, this doesn't solve skills, rules, etc. — those require continuous tracking because harnesses change constantly, requiring copying, symlinking, and all sorts of conversions.)

### Cross-harness communication

This may not affect those with plenty of money: setting up collaboration across different subscription plans and harnesses (Claude Code, AGY, Codex):
- Managing the files governing operations (the SDLC ~ factory) in such a way that if we work across multiple harnesses in parallel, we keep identical behavior in sync with as little human effort as possible. For example: if we make a modification to a Claude Code skill, it should simultaneously take effect in the AGY skill — and vice versa.
- Setting up communication: enabling smooth communication with minimal token and resource overhead between harnesses and between sessions (called convos, threads, etc.) within a harness. For instance, messaging could run over media such as files, maildir, NATS JetStream, RabbitMQ, etc. — there are still a few open questions, mainly around identifying sessions. As I write this, there is no off-the-shelf solution available online (skill, hook, plugin, etc.), though I assume that is only a matter of days or weeks. YAGNI: to start with, they will talk over maildir.

### Versioning Delivery System files

Important, because without knowing which state caused the issues, it is difficult — rather, impossible — to enact effective self-correcting measures: script, skill, command, hack.

### Agent <-> human dialogue format: a jointly edited/commented file instead of chat

By default, let's work on plan ~ canvas ~ artifact files, and let chat be the exception.

Why? Because chat is untrackable for the human eye/brain: if we receive a 15-point bug list at some point in chat, dive into one of them, and start working on it, how do we keep track of where we stand with the remaining 14, especially when they interact with one another? I find it far better to collaborate as if on a `.docx` or Google Doc: the parties align via comments and tracked changes — no foundational info is lost, and we can keep editing the doc until every question is brought to rest. To achieve this, I believe the important considerations are:

#### Dialogue easily trackable by the human eye

Just like in a `.docx` / Google Doc: it should be clearly visible who said what, easily noticeable and unambiguous which branch is fresh and open, what the Q&A from earlier rounds were, and which topics have been resolved.

#### Keep-it-lean: continuously moving irrelevant parts (decided items, clutter) to the back

From the active vital file into a history doc. Why?
- Without this, it becomes hard to see what still needs to be discussed,
- and the sheer presence of the file in context, moving back and forth, eats up tons of tokens,
- while the history doc may still be needed later if we need to look back at past decisions.

#### Keep the plan file we converse on in a good location

CC: in the config (`settings.json`), the plan file location (`"plansDirectory"`) can be configured. Considerations: how much is it shared with other human workers on the project (i.e., should it be in git), how project-specific is it, and how well does it fit into the workflow under "practical solutions" — i.e., optimize so we don't have to manually copy files between what the harness/agent edits and what we view, annotate, and modify.

##### AGY: artifact

This worked very well overall back when I used AGY until spring 2026.

##### CC terminal: ctrl+G

For this, it's worth picking a handy terminal editor. Its advantage is that it is very token-frugal.

##### CC desktop app: building dialogue skills for plans

I only found a token-expensive solution for this, so it's convenient yet costly — at the same time, this is one of my primary usage modes because it is fast and convenient.

##### Harness-neutral solutions:

###### *Ping-pong via (git) repo, with a friendly Markdown editor in between, e.g., Obsidian*

Agent's habitat `dev` -> `git` -> user-friendly desktop Markdown editor (e.g., Obsidian) where we view and edit -> `git` -> `dev` (I am pretty clumsy with git, so this is a constant struggle for me, though for someone more skilled I believe it's two clicks — at the same time, this is one of my primary usage modes. With the help of agents, I configured Obsidian so `git pull` always overwrites it; I work, hit push, and `cc watch` immediately detects that my commented version arrived on GitHub, pulls it, and starts reacting).

###### *Via VS Code*

Agent's habitat `dev` -> direct access (e.g., SSH tunnel) in VS Code, where we view and edit -> save or push back into the agent's environment.  
I couldn't find a solution to edit the file in the Markdown viewer (`ctrl+shift+V` preview), only in raw source, which is fine, though I gain nothing with it over the terminal, so I dropped this — though it's entirely possible I simply didn't find the right VS Code plugin.

### Dangers of a rogue, harmful agent: the “remote-controlled robot in our home” analogy

The story of “my robot went crazy, sold my house for 1 bread roll, sawed open our family furniture safe with a chainsaw, then phoned a locksmith to unlock the front door, let itself out, and left.” Illuminating where the boundaries lie in sharing tools and secrets, and how we balance efficiency and security.

### Efficiency: agent-manageable test environments

The harness/platform engineer's responsibility: it is crucial that the agent can work autonomously — modifying, writing and executing tests, debugging. Without this, soaring comes to a halt: human grunt work will jam our well-oiled SDLC. Define the importance of human contribution in UAT and prod environments, specifically around secret management and cost limits.

### Cost control

It is the harness/platform engineer's responsibility to identify cost-control mechanisms that cap runaway token or other resource expenses. Setting SaaS provider limits, and alerts wherever hard limits are not available.

### Resource control

When an agent starts working, it does not automatically pay attention to whether disk, memory, or anything else is running out or being consumed unreasonably. Therefore, it is also the harness/platform engineer's job to inject these safeguards at the right points. It happened to me: my VM suddenly became unreachable and required a hard reboot because an agent spun up so many (or such heavy) Docker containers that they killed the machine — and as a result I lost valuable development state, since that session kicked the machine out from under my other sessions.

### Is basode a factory or a workshop? In my view, a workshop.

A factory (in my view) mass-produces identical products. This methodology is not about building a mass-production factory, but about setting up a workshop: a software-making workshop that regularly crafts a better, more advanced version of the very same custom software.
If the wheel of history doesn't jam, I think it's likely we will eventually reach a point where there are software-making "factories" ("3D printers") that we simply tell what we want and they manufacture it — after all, for low-complexity software every harness can already do this today — yet right now, due to domain-specific software know-how, there is still a huge amount of human work involved.


