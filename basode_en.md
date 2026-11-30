# **basode: balanced sdlc - a software development workshop**

# **attitude framework \+ implementation guide v0.60.1**
License: GNU GPLv3. Author: akos@docca.org

What is it balancing? I discuss the challenges of balancing our professional lifetime-attention against token costs, and I write down minute-lived thoughts and solutions, and I try to collect new ones that live new minute-lives. Because we are in a permanent revolution, like socialism according to Lenin.

Related endeavors, tags:

* spec driven development (SDD)
* Domain Storytelling -> Critical User Journey (CUJ) -> eval
* harness engineering, platform engineering  
* delivery system-target system
* expert attention as a bottleneck
* autoencoder-like eval
  
**The main challenges: dealing with PRD and finding the optimal AI-human division of labor**

*This part is pretty dry, you might want to skip it. It might be trivial in hindsight.*

Very succinctly, this doc is about how, in the case of a software development project - considering the situation in Q2 2026 - the main task, in my opinion, is:

- very conscious and efficient management of the Product Requirements Document (PRD), (“name of the game: manage the PRD at the lowest cognitive effort”)
- and the rational use of resources implementing PRD changes. This second one is talked about a lot in software circles \-, on YT, X, etc., in the form of various SDLCs, harnesses, skills, workflows, rules, software factories, etc. \- so I will talk less about it here: the implementation is highly product-dependent (harness-dependent), changes quickly, and because other sources are better than what I can say about it.

Note: the development organization discussed here is the same as the development carried out by human programmers, however, the weights have shifted due to the different strengths and weaknesses of agents and human programmers (e.g. price, speed, perception of the big picture).

The above sayings are consequences of this simple situation:

- Agents \_really\_ do what we ask them to do. What we ask them to do is PRD.
- Therefore, it must be clear, that is, strict adherence to the SSOT and DRY principles in relation to PRD is one of the keys to the project's efficiency.
- Should the PRD be complete? This is not necessary, and in fact, it is usually not possible (since we usually start with an idea \- which will develop as we test the first version). It is also advantageous if the initial PRD is as close to complete as possible, because in the first development iteration, i.e. during the first “mega-sprint”, we get a pretty good result relatively cheaply.
- We need an effectively manageable PRD. This is what I propose here - and I also assume that many new ideas will emerge as this recognition becomes widespread.
- In short: autoencoder-like development - maybe a bit eval-like approach, although there is no objective quantification. In short: (a) starting point: spec -> (b) code -> (c) transformed state: user manual. Eval: (a) vs (b), i.e. starting point vs transformed state. AI agents (stakeholders) judge, score.
- Input: We tell stories about how the system works.
- AI work ~ "encoder":
- from the stories, we should expect a dry, logical, traditional spect from AI (which we don't even have to read), and especially: the already finished code. Why? Because it's easier for us to write what happened, to understand that the *“Dezső received a new job in an email, here in the system he created a project for it with the “new job number” function, and invited Ági, Feri and Kati, who thus saw all the docs that were already saved for this project, and can even participate in their editing, and they should, since they translate the docs into three languages”* \- write as tech spect: *“left menu: “new job number”, this creates a new JOB NUMBER object, to which USERS can be assigned. USER has RW rights to the FILE objects belonging to the JOB NUMBER.”*
- Output ~ "decoder": based on the code (!) a "user manual"-like reconstruction is created by an independent agent.
- Comparison: if we add the user manual (output) to the original story (input), we can see whether the product we intended was created. This is obviously not a perfect, fully autonomous solution, but it can take a lot of human work off our hands. (Note: I am not using this last, comparative step yet (2026-11-14) because I am involved in a project that will take up my time, but this is the next step. An eval could be made from it if an agent played the characters in the stories and tales and condensed the operation of the software according to their own role requirements described in the story - and then this score could be the numerical feedback of the eval.)
- Protect your wallet: agents have limited capabilities, but they are happy to try as long as your wallet or other resources allow. Although agents' attempts are also costly, managing partial results \- due to the value of human time \- is also costly. The task is therefore to find the optimum in this.
- (??? let's make a short version of this and find room for the longer one ???) We work with at least two users: the agents are like a remote-controlled robot in our apartment: it can do useful things, but it can also do seemingly random scary things, or it can be completely taken over remotely, and its behavior can change. Therefore, we only let it into a part of our apartment where there is no chainsaw, no bank card, and no gasoline can and matches, \- in fact: there is no phone with which it can freely act, e.g. order gasoline and matches.

Returning to the analogy with the AI ​​agent: several things can divert its behavior in a harmful direction different from our intention, so the agent's activity must be isolated from the possibility of causing damage. Therefore, we must start the development in an inherently isolated environment (e.g. a separate VM), and within that with multiple OS and git users: we have our own, elevated user (e.g. the developer “tom”) \- and one or more users for the agents (in practice, e.g. a user named “toms\_agent\_for\_dev”), and we must be in the Linux shell with this second one when we start claude. Why is this necessary? Because the agent's behavior can unexpectedly deviate from what we consider good, and can cause brutal damage in a matter of seconds: it can publish or delete things we did not intend to publish or delete (git repo, secrets, etc.). The reason for this may be:
- bad intent: an offensive, malicious prompt injection,
- accidental: anything we cause during our interactions, or any text that accidentally enters the agent's prompt or context.

## **1\. Why is this necessary? The code is ready in minutes and it will break your neck… **

The human's job in a software development project these days is this: they tell the AI ​​agent what to do, and then they check the product, giving feedback to the agent - until it reaches the desired state.

I had a good little Antigravity project. For some reason I don't like this term "vibe coding" \- maybe because I like programming \-, but you could call it that. It started out really well, I was hacking and spinning for weeks, awake until dawn, only forward, making my dreams come true. But... But the small discrepancies kept growing, sometimes this, sometimes that, sometimes the agent went into the bushes so much that I could barely repair the damage. For some reason that I couldn't understand, it started to chew on things that it had prepared cleanly days before \- in worse cases, it even started to break up previously well-functioning parts. It burned the tokens and my enthusiasm. Slowly, I found myself overwhelmed by a multitude of smaller and larger tasks, and I also began to feel that whatever I touched, everything was connected to everything else, I was falling into deeper and deeper pits, and I no longer had any memory of the former sunny world where I had soared recently. I found myself in an oppressive spider's web, where a thousand small threads pulled here and there, and although each one seemed manageable, as I pulled one, many more came with it.

At that time, I had to do some self-examination and also look at my project. What am I actually doing? I am constantly refining the operation of the AI ​​agent \- rules, skills, etc. \-, I am shooting at a moving target with my product \- since I am currently developing it \-, and accordingly, I am constantly adjusting my infrastructure and deployment processes to it. Chaos? Followable? What do I need to do now?\!

This framework of thought - balanced SDLC (basode) - is for those who are going through something similar, or if they are smarter than me: they recognize in advance that they want to avoid it.

### **Balance in the division of labor between humans and AI agents**

Since in agentic development the programming and programmed testing work is already carried out autonomously, without humans, the length of the project is determined by the number and parallelism of the remaining \- human tasks of classic development projects, and the cost is determined by the labor and tokens.

The basic goal of basode is to optimize the human-AI division of labor. In other words: the main organizing aspect of a software development project: optimizing delegation to AI. If we optimize for efficiency \- or in my case: I want to avoid burnout \-, then one of the main rules is something like this: it is a bad decision to take over any work or responsibility from the AI ​​model in areas that AI can do more economically.

How can we tell where this limit is? There is no clear answer to this question - that is why it is one of the main tasks of (professional) people. The economy is also determined by how much we can control the agent's behavior, and how much we can detect its outputs that differ from the desired result with little human effort and at an early stage \- after burning a little time and tokens \-. If this is a corporate project, then the poorly chosen limit or faulty control starts to eat up money \- and if it is a hobby project like mine: the developer gets tired, drowns in his tasks. Why? Because partly it requires work that requires a brutally high cognitive focus and time: precise and clear specification, and thorough reading and correction of result docs, and on the other hand, a brutally high amount of logging work: the testing that the agent could also do. The resulting set of problems was the trigger for this conceptual framework to be born - because this pressure was my personal experience in AI-assisted development. If this is vibe coding, then I'm done with it.

The two lessons I learned: the role of the human actor is well minimized when:

* Defining a task for the agent: here, strictly minimal transforming tasks must be undertaken. *We will return to this later \- because it is of key importance. In short: I define the task with a tale, a story.*
* Execution verification: validation of the result also places the least amount of time and cognitive burden on the human actor.
* Feedback: with minimal effort. One of the most labor-intensive parts of the entire cycle can be to provide accurate feedback.

That's what this paper will be about.

—-

### **The requirements specification (PRD): the program of development. Therefore, it requires a lot of attention.**

In a traditional software development environment, the consistency of project management is provided by the soft skills of human actors, formalized SOPs (Standard Operating Procedures), as well as unwritten community norms and implicit job descriptions.

With the advent of AI programming agents, this situation has changed. Agents have no local knowledge beyond the data they are shown; their operation is strictly limited to the context explicitly provided. The rules of engagement are no longer part of the culture of the development community (company, open source community, etc.) floating outside the project, but are inseparable components of the project, treated as code (**Docs-as-Code**).

The **basode** framework responds to this architectural constraint. It converts previously soft, human-driven processes into a machine-readable, traceable set of rules. This radically expands the boundaries of AI agents' autonomy, enabling them to independently execute more complex and vertically extended development iterations.

## **2\. Similes: the water level of a lake and double-entry bookkeeping**

One of the main pillars of basode is the transparency of the current state of the system: it should be clear at a glance whether the system is stable or undergoing changes.

### **The lake and the waves**

A stable system is a lake with a mirror-smooth surface. A new demand is an impulse that someone threw into the lake. A basode is a collection of physical laws that model the operation of the lake with the goal of eventually making the water surface smooth again.

If the modeling is bad (the physics is bad), the interaction of demands does not subside, the lake is constantly in a state of upheaval, and a lot of resources (tokens, time, money) are spent on restoring the water level. Good physics ensures that every stimulus – be it a large rock or a small water lily – leads to a quick and effective calming.

### **The Accounting Analogy: Double-Entry Bookkeeping**

In accounting, every new transaction (or impulse) eventually settles into the year-end balance sheet, establishing a new equilibrium. When dealing with open items, the record is split into two distinct layers:

* **The P&L Impact (Recognition / Invoicing):** The business result is immediately affected by the documented amount.
* **The Cash Flow Impact (Settlement / Payment):** On a separate level, we await the actual movement of funds in the bank account.

Basode adapts this exact principle. Every new request must be strictly "booked" in two places simultaneously:

* **Single Source of Truth (SSOT):** Logged directly into the operational documentation of the live system with an explicit **WIP (Work in Progress)** tag.
* **Task Manager (Kanban):** Created as an actionable ticket awaiting physical implementation.

As we execute the task, the technical "debt" is cleared upon completion: we close the ticket and remove the WIP tag from the documentation. The ripples settle, the stone reaches the bottom, and a new stable state is achieved.

## **3\. Simply: two systems, the target and the delivery system**

### **The Dual Product Model (3D Printer Analogy)**

Basode's claim is that \- in a minimal situation \- we develop two systems simultaneously:

* **Target System (Product A \- the "cup"):** The software product to be created.
* **Delivery System (Product B \- the "3D printer"):** The manufacturing method, infrastructure and process system. Modification of the Delivery System always takes priority over the Target System, as a poorly calibrated production line cannot produce a good product.

### **Two-layer… and N-layer product docs (doclayer1…N)**

The part of a system that is heavy on human labor \- in the age of agents \- is the requirements specification \- I call this the first layer of documentation, doclayer1 for short. From this, agents can diligently produce the final product, either in one step or in several steps, i.e. through several doclayers.

* **doclayer0 (Ideas):** Unstructured, non-systemic demands (the flying stone).
* **doclayer1 (TargetSpec):** The greatest human responsibility: human-verified requirements specification, the global SSOT (the splashed stone) \- in the case of software, this is the PRD.
* **doclayer2...N-1 (Transitional models):** Technical specifications, diagrams where actors specify the task. BDD, Gherkin.
* **doclayerN-a (Active Implementation):** Tests, running source code and infrastructure (lake bed and water).
* **doclayerN-b (Passive projections):** User manual, knowledge base,. The system automatically generates these at the end of the cycle (information boards on the lake shore).

### **Triage and Instant Issue**

* **Triage:** The moment when the idea gets the green light and double-entry accounting (WIP injection and Kanban ticket opening) occurs.
* **Instant-issue:** The equivalent of "Andon cord". In the event of a critical bottom-up error, the pipeline is immediately frozen, and an emergency impact assessment and repair follow.

## **4\. Let's complicate: many systems are systems, like onion skins \- and tulips: the product**

In reality, the concepts of "Target" and "Delivery" are relative \- although in a significant part of the cases they are sufficient (Pareto principle, and let's not complicate things unnecessarily). Our system: consists of a recursive chain of systems. Our system: the bulb of a tulip. We start with the idea \- this is the seed of the tulip, from which the onion starts to develop, as it develops, we create newer and newer shells, finally a wonderfully complex result, from which, in a lucky case, a beautiful flower will grow. First, the outer shell: the project initiator creates the project goals, the following roles would shape it into a product, set up development workflows (agent-friendly SDLC, harness), infrastructure, etc., and the innermost core, the product that we create.

* **syslayer1: idea, vision, FOUNDER**
* **syslayer2a: Delivery Architect, DA (or any other title. The point is: the person responsible for the SDLC rules, harness building and maintenance. E.g. implements the basode for the situation.)**
* **syslayer2b: Product Owner, PO.** Creates a requirements specification, i.e. target system/doclayer1, from the vision (initial docs) and user requirements (stones thrown into the pond, or ideas coming to the kanban, bug fixes, etc.)
* **(I don't use this: syslayer2c: Marketing** Takes the vision to the "market": to the community, to investors, to customers, etc.)
* **syslayer3a: responsible for infrastructure and deployment, INFRA (or DevOps, or Platform Engineer):** responsible for dev infra, and CI/CD plans and pipelines. Could be a syslayer2c too, I have 3a now
* **syslayer3b: DEV, (for Dev Tools / Agents):** Development rules, agent profiles, scripts.
* **syslayer4 (Product):** The inner core (business specification and code). This is the beautiful tulip that the onion created: from the outer shell \- the idea/vision, the onion developed, and from its innermost part, the tulip emerged.

Task tracking in this model can be distributed (in the case of separate teams) or monolithic (in agentic development), where metadata on a single Kanban board indicates the affected onion skin.

## **5\. \-**

## **6\. Our framework's kinship: ancestors, collateral kinship**

Basode was not created in a vacuum, but rather a collection of proven industry standards and architectural principles to optimize AI agentic development. The framework draws inspiration from the following systems and adapts them for the Agentic AI era:

### **Content and methodological overlaps**

* **Accounting (IFRS / Double-entry accounting):** Deterministic, synchronized recording of transactions for system stability. WIP injection and Kanban ticket management are analogous to managing business results and bank account balances.
* **Agile / Kanban:** Iterative execution and visual task tracking (pull system) that clearly indicates the tension in the system.
* **ITIL / ITSM (Change Management):** The basode *idea-to-delivery* cycle is a modern adaptation of the classic ITIL Change Management process. In ITIL, the Request for Change (RFC) lifecycle – from capture, through triage and approval, to implementation and closure – is logically identical to the basode state-driven Kanban and WIP injection method. In addition, the Instant-Issue process is closely related to the ITIL Emergency Change protocol and the Andon cord interruption mechanism.
* **GitOps / DevOps:** Managing infrastructure, processes, and specifications as code (Docs-as-Code), ensuring the primacy of the Single Source of Truth.

### **The most important theoretical intersections**

* **Maintainability (DRY \+ SOLID \+ LoD):** The goal of all three principles is that if we touch the system in one place, it does not break in ten other places. Basode ensures this architectural isolation by separating the Delivery and Target System, as well as the doclayer and syslayer layers.
* **Simplicity and Focus (YAGNI \+ SMART \+ Pareto Principle):** All of these principles protect focus. They say: *"Don't do more than is absolutely necessary to achieve the goal."* This is critical in Agentic AI development: it serves to minimize token and context window consumption by agents, as well as unnecessary "wave-beating".
* **Correctness and Consistency (SSOT \+ DRY):** This duo guarantees that there are no two different versions of the same truth (be it data, algorithm, or specification). Despite double-entry bookkeeping, basode strictly protects the single source of truth (SSOT), preventing state fragmentation.

## **7\. Exercise: things to consider**

### **7.1. Specification: Production of SSOT (Transformative Role)**

Before starting the project, a strategic decision must be made: what will be the top-level description mode of the system (doclayer1 SSOT), and what will be the derived (read-only) outputs (doclayerN-b)?

Main options for building a normative SSOT:

* **I DO NOT RECOMMEND: Traditional requirements description / User Manual style:** (e.g. *"The system must be able to generate reports in PDF format..."*). From a human perspective, it is extremely labor-intensive and cognitively exhausting to maintain.
* **RECOMMENDED: Stories / Scenarios:** Narrative, story-based specification (User Stories/Scenarios). Much more natural for the human actor, but advanced LLMs are excellent at generating precise technical requirements and architecture from this.

### **7.2. Control, understanding: human responsibility \- and work**

Human focus is an expensive resource. The two biggest time-consuming activities in the validation phase are:

1. **Human Testing (UAT):** Manual, human testing of the implemented, running product.
2. **Responsible audit of generated documentation:** Reading and approving the final (result) documentation. In practice, this means that the “user manual” type docs are just as much outputs of the agent's work as the program code \-\> I don't write user manual docs or program code, but the agent writes them.

These tasks should be planned and, where possible, human clicks should be replaced with agent-based verification tests (e.g. E2E Gherkin).

## **8\. Practical application (Playbook)**

### **8.1. Greenfield project checklist**

For a startup project, the introduction of basode begins with a deterministic self-assessment:

1. **Identify systems:** What are the syslayers (e.g. is there dedicated DevOps)?
* I create a “docs\_of\_\$role” or “docs\_of\_\$syslayer” folder for each one, and in it “dl1\_of\_\$role” and … “dlN\_of\_\$role” folders, sometimes dl1a\_of\_\$role and and dl1b\_of\_\$role \- but it's a matter of personal taste whether someone breaks it down into folders below, or up here.
2. **Defining documentation levels:** From what time does doclayer1 last, and what are the read-only outputs?
3. **Kanban topology:** Is it optimal to have your own task tracking in the case of monolithic (one board) or individual onion skins?
4. **Simplify (YAGNI):** The goal is to strip down the structure to the bare minimum to avoid unnecessary complexity (minimal folder structure, basic .agent/\* files).
5. **WIP wrapping syntax:**
* Everyone can make their own, this is an example. Note: for those who use Obsidian or other md editors, I see in retrospect that there are standard solutions \- they are worth considering. At the same time, they are somehow limited, so in the end there was not such a strong argument to migrate to them.
* So now I would do it a little differently, but currently: **\*\*WIP \[CREATE\|BUGFIX\|DEPRECATED\] kanban=”anything\_NNN”\*\* …here is the content… \*\*/WIP kanban=”anything\_NNN”\*\***
* **Bugfix vs change request:** it is natural that if we accept an idea (change request), we indicate this on DL1 by injecting WIP. A bugfix is ​​different: on the one hand, here we indicate that it is a bugfix with an internally agreed syntax. On the other hand, it is not included in DL1 as a final modification, but temporarily. The purpose of its existence in DL1 documentation \- with WIP injection \- is that if several reports are received regarding the same bug, we can filter out and reject new, identical requests before they “splash into the pond”, since we see through the bugfix-WIP entry that this topic is already on the agenda. As soon as the sdlc flow ends for this ticket, i.e. as soon as the error has been fixed, the entire WIP injection can be removed from DL1.
* “Deprecated”: during distillation, the part enclosed by wrappers is deleted.
6. The “implementation\_plan” provided by Antigravity is a useful document, but needs to be converted:
* Option 1: for kanban tickets \- and if you create a completely new topic, the corresponding SSOT documents must also be created by the agent (and this is where a significant portion of the WIP injections from the new kanban tickets come from)
* Option 2: in some cases it can be programmed directly, if we can guarantee that it will be documented in the doclayers afterwards, if the tests are unnecessary, etc. \- i.e. for some reason the SDLC steps can be omitted, and we don't want to burn tokens in order to comply with formalities. Obviously: be careful with this, because the savings may backfire.

### **8.2. Migration of a running project (Brownfield / Rescue)**

When an existing agentic project shows "signs of disintegration" (context loss, token burning, faulty code changes), the basode implementation follows the following strict iteration:

1. **Defining the ideal state:** Outline the target structure based on point 8.1.
2. **Gap analysis (Self-examination):** What is the reality? (Folders, processes, .agent files status, SSOT fragmentation).
3. **Migration plan:** Let's create agent-driven scripts, tests and create the missing documentation layers This is an AI task itself \- but reviewing and improving: here is the work\! This is a hard, time-consuming, uncreative \- and therefore dangerously boring task **Caution\! This is the essential task\!** For me, for example, this was a 230-page generated doc, tales, stories, this is where the conceptual confusions, repeated stories that contained the same thing with a slight difference, but previously misled the development.
4. **Open Kanban Ticket Conversion:** Creating WIP injections. This is done by an agent, there are two cases:
* The ticket is about a situation already described in dl1. In this case, we only wrap the part of the docs that the ticket is supposed to implement in WIP \- and maybe write the injection back to the ticket in the WIP field, but this is not that important.
* A ticket is an idea, a “stone in the pond” of change that has not yet been introduced to DL1. In this case, a full WIP injection: both to the ticket and to DL1.

*Note:* In the basode framework \- at least in my case \- the syslayers (the onion skins) are under continuous development until the very end of the project. The differences between human-machine expectations also continuously affect the elements of the system.

### **8.3 basode reorganization: separating thickened layers **

This occurs when the emphasis changes from the initial state, and for example a testing component changes from a small agent workflow step or a rule to a separate documentation layer. I don't have a developed idea for this, more like practice. I'll introduce this in the previous chapter: the task is the same in structure, but smaller in scope.

## **9\. Setting up and maintaining agentic operations: harness development (Claude Code and AGY)**

To ensure that administration and double-entry bookkeeping are not a human burden, the autonomous agents themselves must be trained to comply with the rules of the basode.

### **agent skills**

* **Information allocation logic:** The agent involved in the development must be able to decide which syslayer and which doclayer a newly generated or received information belongs to based on the DRY and SSOT principles. It cannot duplicate, but must append to the existing location or create a pointer.

### **agent rules**

* **SSOT Registry iteration:** When searching for information, the agent must be familiar with the documentation chain. It must know how to navigate from the top narrative level to the technical implementation without getting lost in the context.
* **Injection permission (Write protocol):** Controlled access and syntactic discipline (placement of \<wip\> markers) when entering information into documentation systems, guaranteeing double-entry bookkeeping synchronicity.

### **agent processes (AGY: workflows, CC: commands)**

Here are the steps of SDLC (in my case: specification, test development/development, testing, distillation), as well as maintenance processes.

## **10\. Dilemma due to DRY+SSOT: the tightness of helper scripts and their help**

The developer (and PO and people in all kinds of positions) uses a lot of utility programs (let's call them scripts), e.g. for system startup, debugging, regular conversions, etc. (I'm talking about the utility programs typically in the scripts/ or hack/ folder.) To work efficiently, you need to know these, always reach for the right one - otherwise you'll waste time and tokens.

Az egyik gyakorlati alapmondás: mindegyikhez készítek agent skill-t ([https\://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) \~ [https\://antigravity.google/docs/skills](https://antigravity.google/docs/skills) ).

Since we strive to ensure that the code (helper scripts in particular) and its documentation are very closely linked (usually available as "script -help"), the goal is that if we are writing something in the script, the documentation itself should be very much in front of the actor's eyes (in context).
Possibilities I found - also a dilemma:

- shdoc, POD and similar code \- as a comment \- integrated doc creation. Disadvantage: DRY violation. Because:
- in [SKILL.md](http://SKILL.md) \- due to the operation of the agentic development systems \- the same info is mandatory to be displayed. Solution: scripts display their own help from a specific frontmatter field in [skill.md](http://skill.md)\-. Disadvantage: their help and docs are not tightly connected to the script.
- put it next to/under [skill.md](http://skill.md). I have some reservations about this at the moment, because it takes it away from its place in the project where it can be found with a human brain, and \- by putting it in the skill folders defined by the harness \- makes it harness specific.

## Appendix 1: some ideas, if I have time I'll take them to the main doc

### an agent with a separate identity or at least a prompt for each stakeholder

I have reached the point where at the beginning and end of the developments (epics) - i.e. the idea and the implemented thing - go through a stakeholder jury: the system asks every interested persona what they think about it, e.g. what impact it has on their life, tasks, and job. The jury has a variety of members:
- target system user-side stakeholder list:
- user roles: various area admin roles, normal user, etc.
- business actors: e.g. customer (who will use the product), financial decision maker (how much does it cost, how can the costs be regulated), legal decision makers (lawyer, DPO - due to various compliances, etc.), controller (e.g. what reports are needed for the monthly invoice), etc.
- list of stakeholders on the target system production side:
- developers, marketers, investors, project managers, product owners, devops, code security, infrastructure security, legal compliance, etc.
- the delivery system (this is called - I think incorrectly - factory) production side: harness engineer/delivery architect/platform engineer/etc.

My implementation: the jury members' voting scale: -5 (veto) ... 0 (for me it's neutral) ... +5 (this is amazingly good!), and of course there can be "this doesn't concern me, I won't vote", this doesn't count towards the average (so it's not 0). If there is a veto or the average is below 0, then the topic goes for human review. So far, 2 out of 30-40 kanban tickets have had human intervention.

### isolation agent due to hijacking threats \#harness\_engineering

project foundation:
* separate operating system users for agents, also distinguished by name, so that we humans never forget not to share anything that could cause trouble with that technical user object.
* separate git repos for syslayers. It is also important to consider which repos live in a physical shared directory on the filesystem, and which are separate. :
* target system - including program code sub-domains, e.g. concerning money, entitlement, DPA
  * UI
* material things, tenant/user (paying audience) credit or usage management
* authorization and DPA management functions
* dev layer:
* frequently changing things that can be noisy in git: e.g. kanban or other task tracking parts, plans
* I think stable, rarely changing things can go in a repo:
* general development principles (project independent)
* project specific information
* infra, devops, secret management also appears here: different for dev and external (uat and prod) envs
* product owner
* delivery architect (in the meantime, several other names have emerged: factory engineer, possibly platform engineer)
* possibly: founder

Practical solution, also for multi-harness purposes:
- I created an aiagents user group in the operating system, which can include cc-agent, agy-agent, codex-agent, etc.
- I start each harness with its own user
- the group does not have rights to the priv/ folders - I brought this solution from Bátor Tábor: you can have a "Stop!" sticker anywhere in the camp on something: on a door, a box, a cupboard - which the campers cannot open, because e.g. there are cleaning products there, or the volunteers' private stuff. This is the priv/ folder that appears everywhere. I will describe later why I consider this a good (and for now the only good) solution compared to the alternatives. (Alternatives: a completely separate folder for each role, or perhaps a separate project for the delivery and target system, or perhaps for each syslayer.) I would like to note that by solving this with filesystem permissions, we are free from having to restrict agent access to individual files according to each harness's own method - i.e. in this respect we will be harness-independent at once (this does not solve skills, rules, etc. of course - it requires continuous monitoring, because harnesses are constantly changing, which requires copying, symlinking, and all kinds of conversions.)

### cross-harness communication

this may not affect those with a lot of money: setting up cooperation between various subscription plans and harnesses (Claude Code, AGY, Codex)
- managing the files that control the operation (the sdlc~factory) in such a way that if we work in multiple harnesses in parallel, we can keep the same operation in sync with as little human effort as possible. For example: if we make a modification to a Claude code skill, it will also be applied to the AGY skill - and vice versa.
- communication setup: communication between harnesses and between sessions (threads called convos, etc.) within harnesses should be smooth, with little token and other resource overhead. For example, messaging can be done through the following media: files, maildir, NATS JetStream, rabbit mq, etc. - there are a few questions, especially with identifying sessions. When I write this, there is no ready-made solution for this on the net yet (skill, hook, plugin, etc.), but I assume that it is a matter of days or weeks. YAGNI: they will talk via maildir to start with.


### Delivery system file versioning

important because without knowing which state caused the problems, it is difficult \- rather: impossible \- to implement effective self-corrective measures: scrip, skill, command, hack

### Agent\<-\>human dialogue format: instead of chat: canvas. An agent+user jointly edited/commented file

Basically, we should work on plan\~canvas\~artifact files, and chat should be the exception.

Why? Because the chat cannot be followed with the human eye/brain: if we get a list of 15 errors at one point in the chat, and we go into one of them and start dealing with it, how do we review how we compare the other 15, especially if they have a cost impact. I think it is better to use it like a docx or google doc: the parties agree on it by commenting and tracking changes - here no basic information is lost, and we can edit the doc until we have brought all the questions to a standstill. So, I think the important aspects for this are:

#### dialogue that is easy to follow with human eyes

as with a docx or google docs: it should be clear what was said, easily noticeable, clearly, what is the fresh, open branch, and what are the questions and answers from previous rounds, what topics are answered,

#### keep-it-lean: continuous relegation of irrelevant parts (decided things, junk)

from the vital file to a history doc. why?

* without this it will be difficult to see what else needs to be discussed
* and the existence of the file in the context, moving it back and forth, consumes a lot of tokens
* a history doc may still be needed if decisions need to be looked back at

#### the plan file we are talking about should be in a good place

CC: the location of the plan file ("plansDirectory") can be defined in the config (settings.json). Considerations: how common is it with other human workers on the project (i.e. should it be in git), and how project specific is it, and how it fits into the workflow under "practical solutions", i.e. optimize it so that we don't have to copy the file edited by the harness/agent and the one we also view-annotate-modify.

##### AGY: artifact

this was basically very okay when I used AGY until spring 2026

##### CC terminal: ctrl+G

For this, it is worth choosing a handy terminal editor. The advantage is that it is very token-friendly.

##### CC desktop app: plan-re dialogue skills development

I only found a token-expensive solution for this, so it's convenient but expensive \- at the same time, this is one of my main uses because it's convenient, fast

##### harness neutral solutions:

###### *via ping-pong (git) repo, including a friendly md editor, e.g. Obsidian*

agent's living space dev-\>git-\>user friendly desktop md editor (e.g. Obsidian) let's look here, edit \-\>git-\>dev (I'm pretty lame when it comes to git, so I have a constant struggle with this, but for those who are more skilled, I'll give it two clicks \- at the same time, this is one of my main uses. I set it up with the agents so that Obsidian is always overwritten by git pull, I work, I push, and cc watch immediately detects that the version I commented on has arrived on github, pulls it down, and starts responding)

###### *Via VS Code*

agent's environment dev-\>direct access (e.g. ssh tunnel) VS Code, here we look, edit \-\> save or push back to the agent environment.
I couldn't find a solution to edit the file in md viewer (md source ctrl+shift+V), only in the source, which is okay, but I don't gain anything compared to the terminal, so I discarded this \- but it could be that I'm the only one who hasn't found the right VS Code plugin

### The dangers of a mad, malicious agent: the “remote-controlled robot in our home” analogy

The story of “my robot went crazy, sold my house for 1 croissant, cut open our family safe with a chainsaw, then called a locksmith to open the front door, let himself out, and left.” To shed light on the boundaries of sharing tools and secrets, and how to balance our efficiency and security.

### Efficiency: agent-managed test environments

The harness/platform engineer's job: it is very important that the agent can work independently: modify, write and execute tests, debug. Without this, the soaring will stop: human logging will hang our well-oiled SDLC. Determine the importance of human contribution in uat and prod environments, especially: secret management and cost constraints.

### Cost control

Harness/platform engineer's job is to find cost containment options that limit the outgoing token or other resource costs. Setting SaaS provider limits, alerts where hard limits are not possible.

### Resource control

When an agent starts working, it doesn't automatically pay attention to whether the disk, memory, or anything else runs out or is being used unreasonably. Therefore, it is the harness/platform engineer's job to insert these aspects at the appropriate points. It happened to me: my VM suddenly became inaccessible, so I had to do a hard reboot because the agent started so many docker containers that killed the machine \- and because of that I lost valuable development states, since this session kicked the machine out of the hands of the other sessions.

### Is basode a factory or a workshop? I think it's a workshop.

The factory (in my opinion): produces identical products in series. This method is not about building a serial production factory, but about setting up a workshop: a software production workshop that regularly produces better and better versions of the same unique software.
If the wheel of history does not stop, I think it is likely that sooner or later we will reach a point where there will be software production "factories" ("3D printers") that we tell what we want and they will produce it - since in the case of low-complexity software, every harness already knows this, but currently, due to the know-how related to software, there are still a lot of human tasks.



