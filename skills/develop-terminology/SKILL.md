---
name: develop-terminology
description: Shared terms and decision steps for developing robots, drones, spacecraft and other vehicles. Use when choosing or trusting a simulator, planning or naming tests (MIL, SIL, PIL, HIL, real vehicle), turning a rule into a speed, turn or force limit, defining a flight or motion metric, or judging what a test result proves.
---

# Developing a vehicle: shared terms and decisions

Find the row that fits the task and follow that section. Most tasks need one or two.

| You are about to | Section |
| --- | --- |
| Start a project, or set its goal | 1 |
| Pick, build or trust a simulator | 2 |
| Plan tests, or say how far testing has come | 3 |
| Add, change or skip a limit because of a rule | 4 |
| Define or report a metric | 5 |
| Test faults and unusual conditions | 6 |
| Say that something works, or is better | 7 |

Labels: **[S1]** is a source in [references/sources.md](references/sources.md). **[Principle]** is a rule set by the owner of this repository, so follow it as written. **[Agreed]** was proposed by an AI and accepted by the owner. **[Guess]** is reasoning without a source, so question it.

Open these only when needed:
- [references/glossary.md](references/glossary.md): what a term means, and terms that people mix up.
- [references/cases.md](references/cases.md): what went wrong in a real project, and the section that would have caught it.

## 1. Name the target first

Write down three things before choosing tools:
1. **Target:** the real thing that finally decides. It can be a vehicle in its real surroundings, or a judge's simulator.
2. **Purpose:** the decision this work must support.
3. **Operating conditions:** where it must work, such as space, speed, load, light, computer speed, delays and disturbances. Road vehicles call this the operational design domain [S9].

A project can have more than one target, for example a simulated qualifying round and then a real robot. Keep evidence for each target separate. **[Guess]**

Then keep asking two different questions [S3]:
- **Verification:** was the product done right? It meets the written requirements.
- **Validation:** was the right product done? It does its job in its intended surroundings.

## 2. Choose the environment

> **[Principle]** The goal of vehicle research is to closely match the real world. Algorithms and profilers rely on the most rigorous environment, not on a quick simulator that we cannot prove is the best fit.

**Rigorous means shown to be close to the target, in the conditions you use.** More detail, better graphics or an official name is not proof. This follows NASA's definition of validation: how accurately a model represents the real world for its intended use [S1, S2].

1. List the environments you can use, from closest to the target to furthest.
2. For each, write what it was compared with, in which conditions, and how big the gap was. "Never compared" is a valid and important answer.
3. Develop and measure in the closest one you can run. If none was ever compared with the target, you don't know which is closest, so get a few recordings from the target first and compare. If the target can't be reached yet, say so beside every result.
4. Outside the conditions that were compared, put a warning on the result. NASA requires this [S1, items 24 and 26].

**When only a quick simulator is practical,** such as for training or screening many ideas, all of these must hold **[Agreed]**:
- There is a stated reason, such as the number of runs.
- Its gap to the rigorous environment is measured for this kind of result.
- Its results are called predictions until the rigorous environment confirms them.

**How to measure the gap** [S7, S8]:
- **Replay:** send the same recorded commands to both and compare the motion.
- **Same trials:** run the same versions on the same missions in both, and compare the numbers.
- **Ranking:** check that the better version in one is also better in the other. In one robot navigation study this correlation was only 0.18, because the robots had learned to slide along simulated walls. Tuning the simulator raised it to 0.844.

Write the predictions and the pass limits before the comparison. Include a deliberately poor model as a control. If it also passes, the check is too easy. **[Guess; it worked in one project, see cases]**

Measure the gap again when the simulator, the controller or the conditions change. **[Guess]**

## 3. Name the test stage

| Stage | Controller | Vehicle and world | Adds evidence about | Still unknown |
| --- | --- | --- | --- | --- |
| Model in the loop (MIL) | A model of it | Simulated | The control idea | The real code |
| Software in the loop (SIL) | The real code, on a development computer | Simulated | The code does what the model did | Speed on the real processor |
| Processor in the loop (PIL) | The real code, on the target type of processor | Simulated | It runs on that processor | Real signals and wiring |
| Hardware in the loop (HIL) | The real controller hardware and its connections | Simulated in real time | Signal delay and loss | What the simulated world leaves out |
| Partial real test | Real vehicle, some motion or effects limited | Real, but not the target surroundings | Real sensors, actuators and contact | The motion or effects left out |
| Real vehicle | Everything | Real, target surroundings | Real behaviour in the conditions tested | Conditions not tested |

Sources: MIL to HIL [S4]. The last column and the "partial real test" row are a **[Guess]** built from how free-flying space robots were tested: Astrobee used software simulation, a flat air-bearing table that allows 3 of 6 directions, and a gimbal rig [S5]. Int-Ball2 used a software simulator, hardware in the loop and an air-bearing table [S6].

**The stage says how much of the controller is real. It says nothing about how good the simulated world is.** Always give both, for example "SIL, in the official simulator" or "HIL, with a world model never compared with flight".

Moving on:
- Run the same test cases before and after each step, and explain the differences. Between model and code this is called back-to-back testing [S4].
- When a result surprises you, stop and record it, then find out whether the product or the test was wrong [S3].
- After a change, repeat the tests that the change could affect [S3].
- Not every project needs every stage. Skip one only by saying which unknown stays open. **[Guess]**
- On a real vehicle, start with slow, easy conditions. Predict each next step, and go on only if the last prediction held. **[Guess]**

## 4. Turn a rule into a limit

> **[Principle]** For rules and movement design, align on our perspective first, so there are no excessive or ignored limits.

1. **Quote** the exact words, with the document, version and section.
2. **Separate** what is written from what you read into it.
3. **List the readings** if a word is vague. NASA's checklist warns against words that can't be tested, such as "easy", "safe" and "adequate" [S3]. "Stable" and "smooth" have the same problem.
4. **Compare the readings on real cases:** what would each allow, forbid and cost?
5. **Agree** with the person who owns the decision. Ask the rule's author if the words can't settle it. Until then, don't add the limit. If people could be hurt, or the vehicle lost, don't run in that situation until it is settled. **[Guess]**
6. **Write one testable sentence:** quantity, value, tolerance, time window, and why.
7. **Check both ways:** every limit points to a rule or a physical reason, and every rule points to a check.

Keep three kinds of limit apart, because each is changed by different evidence **[Guess]**:

| Kind | Comes from | Can change when |
| --- | --- | --- |
| Rule limit | A written rule | The rule or its agreed reading changes |
| Physical limit | Hardware, contact, sensors | New measurements |
| Chosen margin | Our own caution | A test shows it is too wide or too thin |

NASA's checklist asks the same of requirements: is each one needed, is its reason written down, is its tolerance too tight, and what is the worst that happens without it [S3]?

## 5. Define a metric

A metric is ready when someone else could compute the same number from the same recording. State:
- **Question** it answers, and the decision it supports
- **Signal**, its unit, its frame, and whether it is the true value or the vehicle's estimate
- **Reference:** compared with what
- **Formula**
- **Time window:** the exact start and end events
- **Ideal value**, and why that is ideal
- **Environment** it came from

If one is missing, define it, or remove the metric. **[Guess, from a real case where "overshoot" had no reference and no ideal]**

Example: textbook overshoot is how far a response goes past its *final value*, in percent of the step [S10]. A vehicle that flies through a point without stopping has no final value there, so the word means nothing until a reference is chosen. "Largest distance from the planned path between checkpoint 3 and 4, in cm, true position, ideal 0" can be computed.

## 6. Test what goes wrong

Normal runs can't show how a vehicle fails.

- List faults by part: sensors, position data, actuators, computer speed, messages, power, and wrong mass or shape. Add disturbances such as pushes and wind.
- For each, write how it is **detected**, what the vehicle **does**, and what **result** is acceptable.
- Cause each fault on purpose in the most rigorous environment that allows it. NASA's draft fault handbook describes this as scenario tests with injected faults [S11].
- Write down hidden assumptions, especially in reused code. Ariane 5 was lost through reused code whose assumed value range no longer held. The specification did not contain the new flight path, and system tests used a simulated unit instead of the real one [S12].
- After fixing the test setup, run the test again. On Mars Polar Lander, wrongly wired sensors hid a fault in a test, and the test was not repeated with correct wiring [S13].

## 7. Say what was shown

Put this beside every claim:

```
Claim:       what is true, and for which version
Target:      what finally decides
Shown in:    stage + environment, and its known gap to the target
Conditions:  number of runs, difficulty, disturbances, faults
Not shown:   the most important thing this test could not reveal
```

- "Works in simulation" is not a result. Name the simulator, the conditions and the number of runs.
- One good run shows that something is possible, not that it is reliable. **[Guess]**
- Never move a claim from one environment or target to another without new evidence. Say "predicted" instead.

## Keeping this skill useful

When a new term, principle or case is agreed, propose the change to the owner. Put terms in the glossary and cases in the case file. Do not present your own idea as a principle. This repository is public, so leave out names, project details and unpublished results.
