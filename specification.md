# The Formal Factory: a specification of the AI software factory

Version 0.0.1, 2026-12-30. For discussion. Copyright 2026 Mészáros Gábor. Licensed under the Apache License 2.0.

## 1. What this is for

Many people have written down what an AI software factory is. The definitions differ, and it is hard to argue for one or against it.

This specification gives a small set of defined words and builds the factory from them. Because its words are defined, you can disagree with this text precisely: name the sentence, and show the case that breaks it. A sentence can also be written as a formula, and a solver can be asked whether it follows. § 10 says how far we are with that.

It says what a factory is made of and what must hold in it. It does not say which tools, models or agents to use. It is meant as a shared layer in which any software factory can be expressed. To compare a factory with it, its structure is enough; its run history is not needed. The structure shows what a factory has and what it lacks. How well it does with what it has, only its own Records can show, and those stay with it.

## 2. The definition

> An AI software factory is a repeatable\*, gated\* software development system in which one or more AI agents translate intent into a validated, traceable change.

- \*repeatable: for the same Intent, the factory goes through the same steps against the same bar. The States, the Gates and the bar are deterministic. What an agent makes is not, and may differ inside the bar.
- \*gated: the intent has to pass through Gates (§ 5). A Gate lets work pass, sends it on to somebody, or stops it.

The steps are the factory's own, at least those of § 7, with their ways back. A plan that an agent writes is something it makes, so two plans for one Intent may differ. The bar stays the same for as long as nobody changes the factory or what was accepted for the work.

In this text, "factory" and "software factory" always mean an AI software factory. There are two kinds of statement:

- **Invariant:** true of every software factory. Break one, and it is not a software factory.
- **Normative:** true of the factory you would want. Break one, and it is still a factory, but it leaks.

## 3. Four premises

- A factory repeats the process, not the product. Everything in it is a procedure.
- You can only manage what you measure. That is why a factory needs controls.
- Any Actor can be wrong. That includes the person who asks for the work.
- Any Actor's attention is finite.

## 4. The nine primitives

Everything else is built from these.

| primitive | meaning |
|---|---|
| **Actor** | anything that Acts can be attributed to: a person, an agent or a program |
| **Act** | what an Actor does, even when nothing changes: read, decide, assert, refuse |
| **Artifact** | anything an Act reads, changes or leaves behind; it can exist with no Act |
| **Intent** | what an Actor wants; met or unmet, never true or false; separate from any text that states it; it can be gated |
| **Context** | the Artifacts present to one Actor at one Act; it steers that Act without deciding it, and it is the only way an Intent reaches the Actor |
| **State** | where one thing stands: an Act is before, in or after acting; an Artifact has its own states, such as proposed or completed; an Intent is met or unmet |
| **Scope** | what an Actor may reach at one Act |
| **Event** | the moment an Act's State changes: it started, it finished or it failed |
| **Cost** | a quantity of tokens, attention, time or money that an Act spends; every Actor has only so much of each |

Two kinds of Artifact are worth telling apart:

- **Artifacts written to steer:** skills, rules, agent definitions, loaded files. They change, and improving a factory often means changing these.
- **Records:** the entries that the control Record (§ 5) leaves. They say what happened, and in the factory you want they never change (§ 8).

Every Act that has to answer to the Intent needs an Artifact stating it in its Context. That includes the check inside a Gate: a check that never sees the stated Intent cannot tell whether it was met.

An Act within its Actor's grant reads, changes or leaves only Artifacts in that Actor's Scope at that Act.

One input can bring many Intents, and they pile up in the maker's Context. Nothing limits them but what fits in it.

A few more words are used throughout:

| word | meaning |
|---|---|
| **grant** | what an Actor has been allowed to do and to reach; its Scope is what it may reach at one given Act |
| **maker** | the Actor that made the thing in question; for the change itself, that is an AI agent |
| **bar** | the conditions that the Gates check against |
| **accepted set** | what was agreed for a piece of work, from the moment it was accepted |
| **leak** | a place where a factory breaks a normative sentence or spends more than it needs |

## 5. The six controls

A control is one link between two Acts. It is built from primitives only, with no other control inside it. It can act on any piece, and it needs every other control to be efficient. A named chain of links is a Subroutine (§ 6).

| control | what the link does | its standard form |
|---|---|---|
| **Gate** | decides whether the next Act may happen | the Standard Gate, below |
| **Load** | puts an Artifact into the Context of the next Act | that Context then holds an Artifact stating the Intent |
| **Record** | leaves an entry about an Act | the entry of a change: that Act happened, was about an Intent, and changed or left something (a stop has its own entry, § 7) |
| **Dispatch** | opens another run | the Actor there acts within its grant |
| **Merge** | joins what two or more runs left | the result is in the Context of the next Act |
| **Trigger** | starts an Act | none of its own |

An **Eval** is an Act that checks one input against another. Every Gate has one inside. An Eval can also stand alone, and then it decides nothing.

The **Standard Gate** is a bounded Eval that authorizes one of three outcomes. So it is an Eval together with what follows from its verdict, the way on. Its Eval takes one input to check and one to check against, the conditions. The Gate expects the conditions and does not define them. Bounded means that it has exactly these three outcomes:

- **Pass:** the conditions for the next Act are met.
- **Escalate:** they are not, but the conditions for the escalation Act are. Sending work back to its maker is one kind of escalation. Asking somebody above is another.
- **Stop:** neither are met, and the Gate takes no Act on its own.

![A Gate: an Eval checks the work against the conditions. Pass, the next step may start. Escalate, back to the maker or to someone above. Stop, the work ends here and it is on record.](images/2-gate.png)

The Eval and the way on stay together because neither is enough alone. A way on without an Eval is a rubber stamp. An Eval without a way on decides nothing.

A person, an agent or a program can do the Eval. When an agent does it, the verdict is something an agent made, and it may differ from run to run. The way on may not: the same verdict in the same State always leads to the same place. In that sense a Gate is deterministic.

## 6. How a factory is put together

- **Subroutine:** a named, repeatable component of controls and primitives. It holds no other Subroutine and no Routine.
- **Routine:** a named, repeatable composite of Subroutines, controls and primitives. A factory can have many, and they branch and lead to one another.
- **Process:** all the Routines and Subroutines of the factory, connected by controls and primitives. It starts where an Intent is stated. A step can start once what it needs is there, so steps can stand side by side.
- **Run:** one path through the Process, from a first State to a last. Every Gate on it has three ways on: pass, escalate or stop.

## 7. The smallest factory (invariant)

> The invariant factory is the smallest AI software factory: nothing can be removed from it without breaking the definition of an AI software factory.

Its inside is everything its Actors can reach, all their Scopes together. Whoever gives the Intent stands outside, and so does the runtime that everything runs on.

It has five steps.

![The smallest factory: state the Intent, gather, make, validate, record. An AI agent makes. A pass and a stop are both recorded, an escalate goes back to gather.](images/1-smallest-factory.png)

1. **State the Intent.** An Actor leaves an Artifact stating its Intent.
2. **Gather.** An Act puts into the maker's Context the Artifact stating the Intent, and what the step needs.
3. **Make.** An AI agent, within its grant, acts on its Context and leaves or changes an Artifact. It goes back to Gather until it is done.
4. **Validate.** A Standard Gate reads the change against the stated Intent. No change is reached without its pass: until then it is only a proposal.
5. **Record entry.** An Artifact records the change, its Intent and its Actor. A stop is recorded too.

Step 4 is what makes the change validated, and step 5 is what makes it traceable.

Each run ends in a validated, traceable change or in a recorded stop. Where a Gate escalates, the work goes on, back to the maker or up to somebody else, until it reaches one of the two.

This is a demand and not a forecast. An agent can die halfway, and a question can stay unanswered. In a factory, such a run still ends as a stop that is on record. The five steps demand that and do not say how it is done. § 8 has a Subroutine for it, Watch.

**An example.** Somebody writes a ticket: "Customers can export their invoices as a CSV file."

1. The ticket is the Artifact that states the Intent.
2. The ticket, the invoice code and the project's rules are loaded into the agent's Context.
3. The agent writes the export and a test for it.
4. A Gate reads the change against the ticket. The export leaves out the customer's own invoice numbers, so the Gate escalates and the work goes back to the agent. The second time it passes.
5. An entry says what was changed, for which ticket and by which agent.

Now take step 4 away and let only the linter and the tests run. They may all be green, and still no Gate has read the change against the ticket. By this text, such a system is not a factory yet.

## 8. The factory you want (normative)

The factory you want gets better by itself. It takes every improvement that is free, it pays for one only when that brings more than it costs, and it never stops doing either. Economics has exact names for these two, and the definition uses them:

> A normative factory is a dynamically efficient AI software factory: it stays Pareto efficient\*, and it changes its mechanisms\* whenever the change is a Kaldor–Hicks improvement\*, so that measurably better mechanisms produce measurably better artifacts.

- \*Pareto efficient: No free improvement is left untaken.
- \*mechanisms: Its controls, its Subroutines, its Routines and the shape of its Artifacts. Also a bar, but only where the old bar judges the new one. Never the definitions or what follows from them, its Records, its own grants, or the bar that judges the change at hand.
- \*Kaldor–Hicks improvement: The gain outweighs the cost.

The shape of an Artifact includes what it tells an agent. Rewriting a skill or a rule is therefore a change to a mechanism. A bar can change too: a stricter review rule comes in only if it gets through today's review.

What counts as an improvement:

- **Better:** it measures better against its Intent, or it measures the same and took less to make.
- **Never worse:** no change to the factory may make its artifacts measure worse. The Gate before the change can only judge what is expected. What the change really did is measured afterwards, and one that did not hold is looked at again.

The definition sets two limits:

- **The floor (Pareto):** never leave a free gain lying there. Free means that something gets better and nothing gets worse.
- **The roof (Kaldor–Hicks):** the gain has to be worth more than it costs. How much an hour is worth against a token is not fixed here. It is one of the conditions of the Gate that weighs the change.

So a trade is paid in tokens, attention, time or money, and never in the quality of the artifacts. A cheaper reviewer that misses more is refused, however much it saves.

Most of what follows is there to express these two and to manage them. To know that something is an improvement, a factory has to compare it with something, so what was gained and what was spent must be on record. No single run can promise that the factory *stays* efficient, so something has to outlive the runs (§ 9).

The normative factory can start small. It is the smallest factory with two of its steps made stricter and four more added. The four sentences further down and the Engines (§ 9) belong to it too.

![The factory you want, one change from start to end, with the places marked where an AI agent works and where an Engine does.](images/3-normative-factory.png)

- **Progressive disclosure**, in place of Gather. A Gate asks whether the maker has what the step needs, and no more. What is missing is gathered.
- **Independent check**, in place of Validate. No Actor is the only source of evidence for its own claim. An Actor is independent of a claim when it made none of these: the claim, the output the claim is about, the checks the claim rests on, the instructions, tools and references that the claim's maker loaded (the Intent excepted), or a change to the process that shaped any of them. By this list a fresh session of the same model can be the checker. The session that did the work cannot.
- **Specify.** A Gate asks whether the stated Intent is precise enough to check the change against.
- **Scope freeze.** What was accepted stays in force as long as the change it is about, and every later Act is checked against it, except the writing of a new set. Whoever gave the Intent can replace it by accepting a new set; nobody else can. (This is the scope of the work, not the primitive Scope.)
- **Find the leak.** It reads two things: the factory's own structure against its definitions, and the entry of every change and every stop. So the factory's structure has to be written down, and a factory can find what it lacks before its first run. The entry also states what the run spent. The step names where the factory bleeds or spends more than it needs.
- **Improve.** The factory changes its mechanisms\* when the gain outweighs the cost, by the same Process as any other change. A Gate, "never worse", stands before that change.

**How it improves itself.** A normative factory watches itself with the same Gate it uses on the work. The Gate looks at the factory's own structure and at the entry of every change and every stop.

- **Pass:** no leak, and everything carries on.
- **Escalate:** there is a leak and somebody can deal with it. It goes to Improve.
- **Stop:** there is a leak and nobody can deal with it. It goes on record.

![How a factory improves itself: a Gate looks for leaks in its structure and its Records, an agent proposes a change, a second Gate judges it, and what it did is measured.](images/4-improves-itself.png)

Improve takes what is free, and takes a trade only when the gain outweighs the cost. The expected gain is recorded before the change, measured after it, and a Gate compares the two.

The Engines (§ 9) keep this going across all runs: they keep the Records, start the look, and let a change in only after its Gate has passed.

**One Gate, different conditions.** The same Standard Gate does all of this work. Only what it checks, and against what, is different:

| where | the Gate checks | against |
|---|---|---|
| Validate | the change | the stated Intent |
| Specify | the stated Intent | "precise enough?" |
| Progressive disclosure | the Context | what the step needs |
| Approval gate | the next Act | the grant |
| Scope freeze | the next Act | the accepted set |
| Fix loop | what was sent back, and the entries of its tries | the conditions of the Gate that sent it back, and how many tries are allowed |
| Find the leak | the factory's structure and its entries | its definitions, and what it needs to spend |
| Improve | the change to the factory | "never worse", and worth its cost |
| Predict and measure | the measured gain | the expected gain |

Four more sentences hold in it:

- Every change is to the software project or to the factory itself, never to the record of its own run.
- An AI agent never widens its own grant.
- The chain of grants ends at a person.
- Records are immutable.

Eleven Subroutines recur in such a factory. Some of them do what the list above already demands, such as Progressive disclosure, the Independent check and Scope freeze. Every other one joins wherever its use is an improvement, free or worth its cost.

| Subroutine | in short |
|---|---|
| **Fix loop** | a Gate escalates, the maker acts again, the Gate asks again; each try is recorded, and how many are allowed is one of the Gate's conditions |
| **Progressive disclosure** | a Gate asks whether the Actor has in its Context what the Act needs; only what is missing is loaded, that is recorded, and the Act waits until the Gate passes |
| **Escalation ladder** | a Gate escalates, the matter goes one rung up, the answer is merged back; the chain ends at the Actor whose Intent it is, or at a Record that the factory's Actors cannot write |
| **Approval gate** | when the next Act is outside its Actor's grant, whoever holds that grant is asked, and the answer is recorded |
| **Guarded transition** | a Gate asks whether the Act that the new State speaks of is on record; then the State is changed, and that is recorded |
| **Independent check** | a checker is chosen, sees the work and not the maker's report, and its verdict is merged back |
| **Fan-out** | work is cut, the cut is checked, the parts run side by side, and once every part's run is over, what they return is merged and a Gate asks whether every part is there and good |
| **Scope freeze** | the accepted set is recorded, and every later Act, except the writing of a new set, is checked against it |
| **Optimize** | Find the leak and Improve in one: the factory's structure and the entries of its runs are read, a leak is named, and a change to the factory is proposed and judged |
| **Predict and measure** | the expected effect is recorded first, then measured, then compared |
| **Watch** | work that is out has a clock beside it, which is an Act of another Actor; when the clock finishes, that is an Event, and somebody asks whether the work is over and ends it if not |

The Subroutines work together in six Routines.

| Routine | what it is there to make sure of | what it is built from |
|---|---|---|
| **Specify** | the work starts only from an Intent that is precise enough, and the accepted set is on record | stating the Intent, the Gate that asks whether it is precise enough, Fix loop, Scope freeze |
| **Guarded act** | an Act starts only with what it needs, inside every accepted set in force and within its Actor's grant | proposing the next step, Progressive disclosure, Scope freeze, Approval gate, Make |
| **Checked change** | the State changes only on a verdict that still stands | Independent check, Fix loop, Guarded transition |
| **Close without loss** | what was delivered is in force and on record before the run is over | Independent check, Fix loop, Guarded transition, Scope freeze, the record of the run |
| **Rework and climb** | work that was sent back ends in a pass or in a recorded stop, and a question to someone above that hangs is ended | Fix loop, Escalation ladder, Watch |
| **Improve and prove** | a change to the factory is measured, and one that did not hold is looked at again | Optimize, Predict and measure |

A Subroutine can serve in more than one Routine. Fan-out belongs to none of the six: it joins when a step can be cut into parts.

**Outside this specification:** risk tolerance, actors in bad faith, rules on what may be requested, privacy, and behaviour that no Intent states.

## 9. The Engine (normative)

An agent decides what it makes. An Engine decides what happens next.

> An Engine is a named, deterministic\* composite of Routines, Subroutines, controls and primitives that answers for one responsibility\* in the working of the factory, across all its runs\*.

- \*deterministic: the same State and the same Event give the same next step. Its Actors are programs. It can start an AI agent, but that agent's work belongs to a run. An agent that is told to do an Engine's job is following an instruction; it is not an Engine.
- \*responsibility: one thing that has to hold across all runs, such as managing States, managing Events, loading what a step needs, managing Records, or watching whether the factory is well. A factory can have an Engine for each, and one program can fill several.
- \*across all its runs: it stands beside the runs and outlives them. It belongs to no single Intent, and what it keeps is outside every agent's Context until it is loaded.

A factory without an Engine is still a factory, but it leaks.

Agents and Engines each have what the other lacks:

| | agent | Engine |
|---|---|---|
| how it works | generative: the same Context can give another result | deterministic: the same State and the same Event give the same next step |
| what it works from | its Context, which is finite and is there for one Act | what it keeps across all runs, such as States and Records |
| what it does not decide | what happens next | what is made |

They look alike when an agent takes an Engine's place. To tell them apart, ask whether the agent that is meant to follow it could get past it by thinking differently. If it could, it is an instruction: it steers and does not decide. An agent can still judge the work inside a Gate. Its verdict may differ from run to run, but what follows from a verdict does not.

| Engine for | it makes sure that | example |
|---|---|---|
| States | where each thing stands is known, and one change to a thing happens after another | a state machine |
| Events | when something happens, or a clock runs out, what is due is started | an event bus, the hooks of an agent harness |
| Loading | the right instruction reaches the right step at the right time | a hook that holds a step back until the instruction has been read |
| Records | what happened, and what it cost, is on record and stays there | a ledger, a version control system |
| Watching | the factory itself is looked at, also when no run is under way | a scheduled check of the factory's structure and Records |

The list is open: another responsibility that has to hold across all runs can have its own Engine.

**How to draw one.** An Engine is not a step, so it is not a box in a flowchart. Draw it as a band under all the runs: a step's end goes down to the band, and the start of the next step comes up from it. Process diagrams already have this form. In BPMN it is the black box pool, a band that stands for a whole system, with arrows that end at its edge. The double-sided box of a flowchart (ISO 5807, predefined process) is something else: a step that is defined elsewhere, which here is a Subroutine.

![The Engines as a band under all the runs: each step ends into the band, and the next one is started from it.](images/5-engines.png)

**One Engine worked out, as an example: the Engine for States.** For each piece of work it keeps the latest answer of five guards:

| guard | what it asks | asked by |
|---|---|---|
| needs | does the Actor have what the Act needs? | Progressive disclosure |
| set | is the Act inside every accepted set in force? | Scope freeze |
| grant | is the Act within its Actor's grant? | Approval gate |
| verdict | does the work meet the Intent? | Independent check |
| record | is the Act on record? | Guarded transition |

From these answers it starts two things:

- **Make**, when needs, set and grant have passed and still stand.
- **Rework**, when those three still stand and the verdict sent the work back.

One thing it does itself:

- **The change of State**, when all five have passed and still stand.

The agent makes the work, the guards judge it, and the Engine changes the State.

## 10. What stands behind it

The definitions carry this text. We went through every point that we had listed as open ourselves, and each was answered by a definition or followed from one. We know of no open point in the definitions, and § 11 asks you to find one. What our formulas do not show yet is another matter. It follows here.

**The solver**

We use a solver to look for sentences that contradict each other or do not follow. It is a tool and not the condition for the text. 116 sentences of the definitions and rules are meant for it so far. For 47 the formulas say all that the sentence says. For 69 they still say less, and for some of those nothing yet (run of 2026-12-30).

**Real failures**

We collected 78 reports about failures of real systems, and we did not check all of them ourselves. 33 of them name no event that a rule could forbid: statistics, opinions and general claims. We asked of the other 45 whether the controls and the Subroutines rule them out:

| answer | cases |
|---|---|
| ruled out by the controls | 4 |
| ruled out by a Subroutine | 3 |
| ruled out only by the way the case is worded | 1 |
| not ruled out | 8 |
| cannot be asked yet: our write-up of the case lacks a fact the question needs, or the rule as we wrote it says too little | 28 |
| written down wrongly by us | 1 |

So this says little yet about how good the factory is.

**Not done at all**

- Nobody outside the project has read this text.
- The formulas, the checks and the write-ups of the cases behind it are not published.

## 11. How to argue with it

Pick a sentence and do one of these:

- Describe a software factory that breaks an invariant sentence and that you would still call a software factory.
- Describe a failure that a factory could have while every sentence of § 7 and § 8 holds.
- Take your own definition of a software factory and write it in the words of § 4 to § 6. Name what you could not say.

Each of these either changes the text or becomes a case that it is checked against.

You can also just use it. Draw your own setup with the five steps of § 7 and mark what is missing. Then take each place where you believe you have a Gate, and ask whether the agent that does the work could get past it by thinking differently. If it could, you have an instruction there and not a Gate.
