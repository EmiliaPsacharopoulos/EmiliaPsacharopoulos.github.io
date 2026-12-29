---
layout: note
title: "From Writing Code to Architecting It"
date: 2026-12-28
tag: engineering-process
image: /assets/images/notes/role_shift.png
description: "How my team added directions for AI coding agents to our repository so that we can ship faster without adding risk."
---

AI coding agents can now build software very quickly. To keep up with their rapid output, software engineers across the industry are shifting from programming alongside a single AI agent to leading a team of AI programmers as code architects. In this article, I explain how my team and I have been making that shift so that we can work as efficiently as possible with agents.

<figure>
  <img src="/assets/images/notes/role_shift.png" alt="The software development process before and after the shift. A programmer with an AI agent plans briefly, guides implementation, and checks and fixes thousands of lines in self-review, then waits through a peer review that takes by far the longest. A code architect with a team of AI programmers spends time planning while agents implement, then reviews their own work at the system level before another engineer does the same. The second process takes much less time than the first.">
  <figcaption>The new process is much faster, and the engineer's time moves to planning and reviewing</figcaption>
</figure>

---

## Why working with agents used to be slow

Before we added specific directions for agents to our existing repository, working with them was slow in three places: communication, implementation, and PR review. I explain how we fixed all three [later in this article](#giving-agents-specific-directions).

### While communicating with an agent

Agent replies were often verbose, did not answer the question, and did not ask the right questions. Engineers also did not control certain decisions, and only found out what the agent had decided later, when they saw its output. Understanding an agent's work took a long time as well, because it meant reading thousands of lines of code changes.

### While implementing with an agent

My team makes major design decisions collectively at our desks and in meetings, and agents did not know what we discussed. Without that context, an agent built on wrong assumptions, and finding and fixing those assumptions took the vast majority of my days. I was stuck in the loop below, which was not an enjoyable way to work.

<figure>
  <img src="/assets/images/notes/review_cycle.png" alt="A stick figure in the middle of a loop: I asked the agent for code, waited, checked thousands of lines, fixed wrong assumptions, and explained how we preferred to design strong software">
  <figcaption>The cycle I kept repeating while implementing with an agent</figcaption>
</figure>

I went through this cycle for each part of every feature, giving the agent feedback on a git diff (the record of which lines changed) that could run to thousands of lines. Many of my corrections repeated things my team had already settled, such as the architecture we wanted to use for the codebase and how to make good database design decisions. Our written coding standards did not cover many details, such as which return types to use or whether to throw an error or log it, so I either typed those details into each fresh chat session while designing the code, or corrected the code when reviewing what I had implemented, which took a lot of time.

<figure>
  <img src="/assets/images/notes/repeated_prompts.png" alt="Three chat sessions, each starting with the same long message about the architecture. The second leaves out return types and the third leaves out the rule about orchestrators">
  <figcaption>Illustrative example only: the same long explanation in every chat, with something missing</figcaption>
</figure>

Each developer on my team also gave their agent different instructions, which made our code inconsistent. We then had to sort out those differences when we reviewed each other's pull requests (PRs, or proposed code changes).

### While reviewing each other's PRs

Reviews of PRs between engineers were really time consuming because our shared standards were incomplete and not thorough enough. Each reviewer had different expectations and looked for different things. Reviewers and implementers need to agree on at least a baseline. Without one, the patterns in our codebase could differ dramatically just by chance of who picked up a ticket and who reviewed the PR, and future agents would copy those patterns.

<figure>
  <img src="/assets/images/notes/review_conflicts.png" alt="One PR with three possible reviews, depending on which single reviewer claims it first: no comments, an architecture restructure, or a change to null handling">
  <figcaption>Illustrative example: one PR gets a different review depending on who claims it first</figcaption>
</figure>

---

## Two ways to ship faster

A software team can only ship faster if its engineers work as code architects who read less code and spend less time on low-level code functionality. A team can get there in one of two ways: simply stop reading code right away, or first improve how engineers work with agents and build guardrails that make reading less code safe.

<figure>
  <img src="/assets/images/notes/two_options.png" alt="Two routes to engineers reading less code. Option 1 goes straight there by not reading code, so code quality drops and we lose control. Option 2 builds guardrails first: we work better with our agents, agents follow our standards and checks catch bugs and security flaws.">
  <figcaption>Both options end with engineers reading less code</figcaption>
</figure>

I did not want our codebase to lose its high quality just because we needed to ship faster. If we had stopped reading code with nothing else in place, there would have been serious risks (described below). Over the course of several months, I started building the second option while simultaneously doing my job of designing and delivering features and reviewing my teammates' work.

---

## The risks of reading less code

I work on a team at a healthcare company, and we are in the middle of replacing our old system, which runs on no-code platforms (tools for building apps without writing code). The old system stores data in an extremely confusing way that is highly delicate to work with when reading or writing data.

We have to move that data into a new system with a new data model (the way a system organizes its data). If our code loses records, copies details incorrectly, or mixes up which patient a record belongs to, a therapy session might get scheduled at the incorrect time or location, the record of a session we provided might not save, or a diagnosis could end up on the wrong patient's file.

Left unattended without proper guidance, an AI agent could also produce code that illegally violates HIPAA or introduces a critical security flaw. Merging such code without reviewing it would be a serious risk, because the problem would go unnoticed and our users' data could be exposed.

Code quality is subjective, but when the existing code does not match how our team prefers to design software, every new feature takes longer to add because the implementer and the reviewer have more decisions to make for the same body of work. For example, if our coding standards are weak about code reuse, we end up with duplicate functionality for the same things, and every additional feature raises the question of whether to refactor (restructure) the duplicates now, a decision the implementer and the reviewer both have to reach and agree on. Refactoring can be extremely time consuming, even with agents.

<figure>
  <img src="/assets/images/notes/refactor_choice.png" alt="Two ways to build feature C when features A and B already exist and C needs similar logic. Only adding leaves features A and B as they are, with three copies of similar logic to maintain. Refactoring first moves the logic into one shared piece that all three features use">
  <figcaption>Illustrative example: the choice we face with each new feature</figcaption>
</figure>

---

## Giving agents specific directions

To fix this, I am building a system of guardrails into the repo's context in a way that is highly efficient and easy for AI agents to digest, which the team gives feedback on each area of the coding standards in reviews. The work falls into three areas: collaboration, correctness, and safety.

<figure>
  <img src="/assets/images/notes/overview.png" alt="One feature moves from design (collaboration: agents surface decisions and diagrams show the design) to build (correctness: skills, rules, documentation, and an auto-reviewer) to merge (safety: security skills and QA testing app)">
  <figcaption>The three areas of the work, from idea to customers</figcaption>
</figure>

### The repo's context behind all three

Agents like Claude can already read the files in the repository, but they become far more powerful once we give them specific directions about how our team builds software. We write those directions into the repo's context in three forms:

- **Skills:** procedures with ordered steps for a task
- **Rules:** standards the agent always follows
- **Documentation:** background such as design docs and explanations of how the old no-code platforms work

With all three in the repository, every engineer's agent follows things like our architecture, database design decisions, and security requirements on every task, and nobody has to retype or remember them for each task. Every agent works to the same standards, so there is no inconsistency between engineers.

The repo's context also keeps improving, because when we find a gap or settle an unclear rule in a PR, we update the rule in the same change. I also set up my personal Claude skills to automatically record the decisions I make with agents while implementing or reviewing, with the goal of improving the system over time for better results, and I group those decisions by topic into PRs.

<figure>
  <img src="/assets/images/notes/customization_loop.png" alt="I explain context and correct agents in chats, my computer records the updates, I group them by topic into a pull request that strengthens skills, rules, or documentation, another engineer reviews it, and once it merges every engineer's agent reads them on its next task">
  <figcaption>How a correction in one chat reaches every engineer's agent</figcaption>
</figure>

Each update also means one less decision for a developer, because the agent knows the answer and applies it. I release at least five PRs every week, each targeting one specific area: a batch of standards updates, or a new set of skills aimed at fixing a weakness I noticed in reviews or implementation. I decided to put a lot of my time into this work because it makes every engineer's agent better and the entire team more efficient and safer.

### Collaboration

Releasing features fast depends on good communication between engineers and agents. I fixed the long and unhelpful replies by writing down the interaction style our agents must use with us, including instructions like these:

- Start with the result or recommendation, then explain it. Use full sentences and define any jargon, even if the reply gets a little longer.
- Include only what answers the question, without padding or a restatement of what we asked.
- Point out weak spots in a plan instead of going along with it, and when asked for an opinion, give the best argument against it too.

To put engineers back in control of the decisions agents make, I changed our Claude agents to list the major engineering and product decisions before they implement a feature, presenting at least two reasonable options per decision as a starting point, and again afterward. The first list lets us change a decision we disagree with before the agent builds on it, and the second shows us what the agent decided while implementing.

To help us understand code faster, I made a diagramming skill that picks from ten diagram styles I identified as useful for visualizing engineering architectures and product behaviors. I tell agents to use it whenever a diagram or table would explain something faster than paragraphs, as in this example of a payment handled by Stripe, a payment service.

<figure>
  <img src="/assets/images/notes/scenario_mapping.png" alt="A diagram showing three payment results from Stripe, what our API returns for each, and what the user sees">
  <figcaption>Illustrative example only: what a user might see for each result of a payment</figcaption>
</figure>

We can use these diagrams to design a feature before an agent spends a lot of time and money burning tokens coding a bad design. I also set up our PR descriptions to include diagrams, tables, and screenshots or recordings automatically, so the diagramming skill saves me hours in review as well as in design.

### Correctness

Software engineering is incredibly subjective, and engineers can approach any given problem in thousands of ways. Our coding standards dramatically cut down the number of solutions an agent can choose from, so the agent is far more likely to write correct code: code that fits our architecture and follows good software engineering practices. We keep the standards in our skills, rules, and documentation, which also point agents to existing code they can reuse.

Reviewing takes far less time than it used to, and shared standards cut down that time in two ways. An auto-reviewer checks each PR against the standards before a person looks, and every human reviewer now works from the same expectations.

### Safety

Before we merge a change, we check whether the change is secure and whether the feature does what it should. For security, I made a set of safety skills to comply with HIPAA, restrict data access as tightly as possible, and implement role-based access control (RBAC, where a person's role decides what they can see and do) on every service that reads or writes data. They draw on free resources from OWASP (the Open Worldwide Application Security Project). Another set of skills uses common hacking tactics against our development environment on the given PR and blocks it from merging if a new entry point exposes a critical flaw.

We usually check that a feature does what it should with unit tests and end-to-end tests in Playwright (a tool that drives a browser). Their weakness is that we pick the scenarios we expect to see and write stand-in responses (stubs) ourselves, so the tests do not cover the whole feature.

I made a QA (quality assurance) testing app for this. After a developer pushes a PR, the QA app comes up with scenarios, then creates the data for each one in the engineer's development database, runs it locally on that branch of our app, and analyzes the output. Depending on the feature, that output might be the requests sent, performance, or the data written to the database.

<figure>
  <img src="/assets/images/notes/stubs_vs_qa.png" alt="Two processes. Tests with stubs: 1, pick an expected scenario; 2, stub responses; 3, run the test. The QA testing app: 1, come up with scenarios; 2, for each scenario: a, create the data in the engineer's development database; b, run it on the local app; c, analyze output such as requests sent, performance, and data written; 3, agents fix any error found, before the merge">
  <figcaption>The steps in a test with stubs, compared with the steps in the QA testing app</figcaption>
</figure>

The QA app checks that a feature works at all, and it saves both the author and the reviewer from clicking through every scenario by hand. If our app fails to start or display, or fails to update data correctly, agents automatically change the code to debug the problem, and we will not merge a change if we find that it does not work.

<figure>
  <img src="/assets/images/notes/safety_checks.png" alt="An agent builds with safety skills and opens a pull request. Security skills try hacking tactics and block the merge on a critical flaw, and the QA testing app comes up with scenarios, runs each one locally, and analyzes the output, before the merge decision. Anything to fix goes back to the agent">
  <figcaption>What a change goes through before we merge it</figcaption>
</figure>

Together, these checks cover each step from writing code to the decision to merge. The safety skills guide the agent while it builds, and the other two checks run on the PR. The security skills block the merge on a critical flaw, and the QA results show the author and the reviewer whether the feature does what it should.

---

## Results for our team

Over the last two or three months, the time we need to produce and review work has dropped significantly, and our output has increased dramatically. A single PR of several thousand lines used to take us one to three days to implement and review, and now we finish one in only a handful of hours.

The rules, skills, and documentation increased the trust we can place in code that AI produces, so we don't need to read code changes line by line in detail anymore. I highly recommend the same process to other engineering teams.
