# The road to RSI

**Josué Iñaki Pico (Aero-by-AI)** · as of 1 January 2027

**English** · [Português](README.pt.md) · [中文](README.zh.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [العربية](README.ar.md) · [Hrvatski](README.hr.md) · [Български](README.bg.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

An AI has really improved itself when the version it made can make a better next change than the original could, with the same flaw to fix and the same number of attempts.

That is the finish line I use for recursive self-improvement (RSI). My models have not crossed it yet. This page is the way so far: what I studied, what was missing, what I built, what I measured and what went wrong.

For me, RSI is two things together: **a set of tools the AI can really use, and a set of well-defined rules for the process of improving.** When I went looking, I did not find the set of tools, so I started building it.

[About the method: exploratory experimentation](#about-the-method) · [What was missing](#what-was-missing) · [The debugger](#the-debugger) · [The path](#the-path) · [The numbers](#the-numbers) · [Mistakes that became rules](#mistakes-that-became-rules) · [The 11 rules](#the-11-rules) · [What I studied](#what-i-studied) · [Today](#today)

<a id="about-the-method"></a>

## About the method: exploratory experimentation

The studies and tests in this repository are done by *exploratory experimentation*: they start from an initial concept, not from ready-made theory, and follow what the experiments show. You cannot reach a completely new place with a manual that already tells you what the road is like and how it works.

So you will find fanciful names and analogies inside scientific parts, sometimes for things that already have a technical name. Here, for example, a *memory circuit* is a small change in the weights that holds a conversation. The name shows how the idea was explored. What supports each result is the measurements, controls and limits written next to it.

## What was missing

An AI that works on itself has to go around a loop: find a flaw, look inside, change something, measure, undo or keep, remember, start again. Each step needs a tool.

| To improve itself, the AI has to | What I found | What I built | Where it is |
|---|---|---|---|
| **See itself working** | Good research libraries, for a model they load themselves | Layer by layer traces in [live-weights](https://github.com/Aero-by-AI/live-weights), and an answer trace in [Demiurge](https://github.com/Aero-by-AI/demiurge) that points to the pieces behind a word | Works on the full 35B model |
| **Change itself without restarting** | Edit the file, convert, quantize, load everything again | Weight editing in GPU memory, with the model running | Works, and every change can be undone |
| **Stop in the middle of a thought** | Debuggers that run the model inside themselves | A debugger that attaches to an engine that is already running (Gufo, built with my patch) | Stopping and going on works on the full model: 300 of 300 answers unchanged. Changing the state while stopped was proven on a copy cut to 4 layers |
| **Know if it got better** | It is easy to let the model grade itself | A judge in plain code, sealed questions and random controls | Works, and has approved no improvement so far |
| **Remember what it tried** | A context that fills up and wears out | Memory circuits, and a notebook that passes from one run to the next | Circuits passed in short tests, and long work is being tested now. The notebook between runs is built, but has not been used with the real model |
| **Follow a process** | Loose recipes | 16 rules for the smallest edit, 11 rules for RSI | Qwen4 already edited itself with the 16. The 11 are not proven as a set |

## The debugger

Suppose the AI has an idea about its own weights. In the usual way, it changes a file, converts it, loads about 49 GB again and only then finds out the idea was bad. Then everything starts again for the next idea.

With a debugger that works live, the idea goes into the running model, the question is asked right away, and the change comes out. The AI can fail many times in a row with the same model still loaded, and nobody has to touch the machine. That is why I consider this one of the most important tools for real and fully autonomous self-improvement: **it lets the AI work on the model that is running, at the moment it is running.**

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/editor-qwen4.jpg" alt="The live-weights panel with the weight editor open on Qwen4" width="100%"></p>

There are three live injections, each in a different place:

1. **In the weights.** A separate program finds the tensors in GPU memory (648 of the 882 in Qwen4) and writes to them while the model is loaded. The file on disk stays as it was, and restoring puts the original bytes back.
2. **In the thought.** The model stops after a layer, in the middle of a word. The state can be read and changed. Then it steps one layer, or goes on with the same calculation.
3. **In the memory.** A conversation becomes a small change in the weights. It goes in, 32 fixed symbols pass through the model once, and it comes out. The model remembers the conversation without having the text in its context.

The [live-weights table](https://github.com/Aero-by-AI/live-weights#readme) compares the debugger with the others I read, by three criteria: it holds the calculation in the middle of a word, it changes the state while stopped, and it works on a separate engine that is already running.

## The path

**27 to 29 November. It started with damage.** I wanted to know what compression breaks in a model, from a single weight up to the answer. I expected to find the place of the damage. It has no place: it is spread everywhere. What does show is doubt. On one set of sums, checking the 20% of answers the original model was least sure of caught 78% of its errors. In the compressed versions, it caught 39% to 68%.†

**11 December. Small and cheap.** I can't compete with companies that run tests costing millions. I decided that ten good 10-minute tests are worth more than a single one-hour test. In a small model, 3 matrices out of 196 recovered 18.7% of what compression had taken. Three random ones recovered 2.7%.

**20 December. The model awake.** I asked myself why the weights had to be edited in a file if they were already in memory. That day the first change was written into a loaded model. The answer changed, I restored it, and the original answer came back identical.† live-weights went public the next day.

**21 and 22 December. The blind search.** On the 21st, with the judge ready, 102 trials were run, skipping layers or simplifying matrices, and none was approved.† On the 22nd I looked for the "maths area" and switched off 45 experts that seemed to be it. The hard sums stayed at 24 out of 24.† A skill does not live where it lights up.

**24 December. Pulse.** The model made things up about a fact it knew.† Instead of searching blindly, I wrote the right answer and followed both paths, the right one and its own. At first the search started at the layer where they were furthest apart, and on a new case it failed that same night. Since then it scans the whole model, starts where a touch helps most, moves to both sides and looks for the smallest change that brings the answer back. On the same day I dropped "AGI" as a goal and kept RSI, with the finish line at the top of this page.

**25 December. The model edited itself.** I changed models too: the earlier one had been altered before I got it and could contaminate the results. Qwen4 received 15 rules and the tools. The first edit it approved failed my check, because random changes did the same in 6 out of 10 draws. I fixed the rules, which became 16, and it tried again. It chose the question, wrote the target answer, scanned its 40 layers in bands of four and changed four of them. That edit beat the controls.

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/self-edit-qwen4.png" alt="Qwen4 edited four of its own layers while running. Before, it gives no death toll for the Great Chinese Famine. After, it does" width="100%"></p>

It also showed the limit. With thinking on, the original model already knew the answer. The edit taught it nothing new: it only let the model say, without thinking, what it already knew. And of 12 other questions on censored subjects, two got worse.

**26 December. The leak.** A whole round was lost and the model refused every request for about three hours. I blamed the strength of the edits. The cause was the write itself, which ran past the end of a block of GPU memory and damaged the tensor stored next. Once I understood it, I could predict which neighbour would be hit: 146 out of 146.

**27 December. Insisting.** The machine went down in the middle of a test, before one useful number. I repeated it with pauses and it finished. That night I started Demiurge, a lab that runs the 35B model from the disk with every head and every expert within reach. Then came Pulse Core, a language for writing circuits that enter the model and leave it. Both went public on the 29th.

**28 December. One copy working on the other.** One copy of Qwen4 received tools to fix another. It found a real flaw: spelling words of six letters or more backwards. It tried five changes and fixed nothing. It also got the answer key wrong on the same subjects as the copy it was examining. The truth has to come from outside.

**29 December. Memory without text.** The conversation turned into a circuit answered 9 out of 9 questions. Another version, left on all the time, got 4. It works better when it fires once and leaves.

**31 December. The parts together.** See [Today](#today).

† Measured on Qwen3.8-Flash-Next, the earlier model. Everything else here is Qwen4-35B-A3B, except 11 December, which is Qwen2.5-1.5B.

## The numbers

A number means little without the one beside it, so each result comes with its control.

| Question | Result | Control | Verdict |
|---|---|---|---|
| Can blind edits improve the model?† | 0 of 102 trials approved. The best went from 269 to 285 of 512 on familiar kinds of question | The same edit on new kinds: 297 to 296 of 384 | Failed |
| Can the model choose its own edit? | Gives the number in 6 of 12 phrasings | Original 0 of 12, random 3 of 60, unrelated directions 2 of 120 | Passed, one case |
| Did that edit hurt its maths? | 130 of 134 hard problems | Original 130, random 128, 129 and 131 | No visible loss, but the test is near its ceiling |
| Does it matter which neurons are changed? | 24 of 30 subjects told, rotating 0.09% of the neurons in layers 8 to 36 | Random neurons: 4, 0 and 1 | Yes, but the full criterion was not met: it also invented or denied in 10 answers, against 3 in the original |
| Can one behaviour be changed without touching the rest? | A refusal flipped in 19 of 30 phrasings, up from 7 | The next word changed in 108 of 300 unrelated texts | Failed: it leaks |
| Can we find the pieces that decided a word? | The 8 pieces found weighed more than 8 random ones in 24 of 24 texts | Removing them changed the word in 11 of 24 texts, random ones in 2 of 120 draws | Passed |
| Who brings back the start of a conversation? | 16 of 160 attention heads raise the correct fact tokens from 42.1% to 85.5% | Best of 3 random groups: 66.9% | Passed when reading. When writing, 15 of 36 |
| Does a push of "curiosity" solve more puzzles? | 35 of 40 | No push 37, random push 39 | Failed |
| Can a conversation become a change in the weights? | 9 of 9, using 32 positions instead of 117 to 139 | Nothing 0 of 9. Circuit from another conversation 0 of 9 when read, 1 by the automatic score | Passed, in short conversations |
| Does Demiurge do the same sums as the reference? | 63,326,236 values, 0 different | The reference is Gufo's CPU code | Passed, on 24 tokens |

Details, limits and other studies: [technical findings](https://github.com/Aero-by-AI/live-weights/tree/main/findings) and [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed).

## Mistakes that became rules

- **"0 of 3 at random" fooled me.** The same question later gave 6 of 10. Three draws prove nothing, and now there are at least 10.†
- **Random can be a weak opponent.** A random direction disturbed ordinary text 3.4 times less than a real one. The strong control is a real direction from another subject.
- **The probability went up and the answer was wrong.** In one case the search said "correct" for an answer that denied the fact. Now the whole answer is read.†
- **I tested only without thinking.** With thinking on, the model already knew. A flaw only counts if it survives both ways.
- **The ruler shakes too.** Changing the last bit or two in one row of one layer already changes the next word in about 35 of 300 texts. Every effect is now compared with that.
- **Sums do not measure everything.** Shuffling a whole matrix in layer 10 or 21 knocked out fewer than 4 of 64 sums. When I switched to ordinary texts, with a matrix in layer 5, the damage was in stories, feelings and dialogue, and almost none in facts and code.
- **Fixing the case and spoiling its neighbour is not fixing.** The neighbours are now chosen before the edit.

## The 11 rules

The process any AI has to follow here, whoever is leading:

1. Find a real flaw, repeated in several phrasings and with thinking on.
2. Check the truth outside the model, in two sources.
3. Only adjust what the model already knows.
4. Before touching anything, write the right answer, what would make you give up and what must not get worse.
5. One change at a time, the smallest that works.
6. Filter with 10 random edits of equal push. Only approve it if it beats all 20k − 1, k = edits tried.
7. Decide by reading the answers to questions that were not used in the search.
8. Whoever edits does not see, change or judge the final test.
9. Always go back to the approved state, and check that you did.
10. Record everything, failures too. The next round starts by reading it.
11. Only call it RSI if the new model edits a copy of the same model better than the original does.

Rules 3 to 7 came out of my own measurements. The others are still candidates, and rule 1 is half and half.

## What I studied

**Models that change themselves.** I am not the first to make a model edit itself. These are the works I compare mine with:
- [STaR](https://arxiv.org/abs/2203.14465) (2022): the model learns from its own reasoning when the answer can be checked.
- [SEAL, Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) (2025): the model writes its own training data.
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (16 November 2026): the model starts from a diagnosis of its own flaw.
- [Recursive Self-Editing](https://arxiv.org/abs/2611.29513) (22 November 2026): five generations of edits written by the model.
- [Self-Improvement Memory](https://arxiv.org/abs/2611.18856) (13 November 2026): keeping every attempt, including the ones that failed. My notebook between runs adapts this idea, and is not proven yet.

**Where knowledge lives and how to edit it:**
- [ROME](https://arxiv.org/abs/2202.05262) and [MEMIT](https://arxiv.org/abs/2210.07229): editing facts, and testing the neighbours as well as the target.
- [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717): the basis of the edit Pulse uses.
- [LASER](https://arxiv.org/abs/2312.13558): reducing the rank of a single layer.
- [MeZO](https://arxiv.org/abs/2305.17333): adjusting by trial, without backpropagation.
- [Tuned Lens](https://arxiv.org/abs/2303.08112): reading what each layer already knows.

**Memory:** [Attention Matching](https://arxiv.org/abs/2602.16284), [Latent Context Compilation](https://arxiv.org/abs/2602.21221), [Self-Keyed In-Parameter Memorization](https://arxiv.org/abs/2610.36948) and [Retrieval Head](https://arxiv.org/abs/2404.15574).

**Projects this stands on or learned from:** [Gufo](https://github.com/gufo-org/gufo), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Project Maya](https://github.com/mw00/project-maya), [Heretic](https://github.com/p-e-w/heretic), [weights-lab](https://github.com/oumi-ai/weights-lab), [RogueLM](https://github.com/italianconcerto/roguelm), [Calmer](https://huggingface.co/Xananthium/Calmer-Qwen3.8-Flash-Next) and the open models of the Qwen team.

## Today

The tools exist one by one. What I am building now puts them into a single loop, with one AI and one judge made of code:

- The AI gets a small goal and takes one step at a time.
- At each step it chooses a change in a piece of the model. The program applies it, asks the questions, compares the answers with the right ones and undoes it.
- Six tiny rules go in as circuits, each at its moment: start, every step, going off course, success, failure and goal reached.
- The context is cleaned at every step. What stays is a short note, and the subjects that are not used fade away.
- The same AI also runs with all of this switched off. That is the control.

The first run ended on 31 December, with three small goals and a single run of each side. With the loop on, the AI closed 2 of the 3 goals; the control closed 1. On the questions it had never seen, the loop gained nothing over the control: 0 right against 1, of 6, in the first goal, and the same on both sides in the other two (4 of 8 and 5 of 8). In the third goal, the control spent its 12 steps writing changes that the program refuses, and the warning did not say why, so part of the difference may come from there. This loop is not public yet.

What is still open:

- No edit has improved the model and also passed the sealed questions.
- I don't know how to fix one answer without leaking into others.
- Memory by circuit has not been proven in long conversations.
- I have not been able to test yet whether an improved model of mine would make the next edit better than the original. That is the question that decides everything.

## The tools

| | |
|---|---|
| [live-weights](https://github.com/Aero-by-AI/live-weights) | Edit, debug and measure a model while it runs |
| [Demiurge](https://github.com/Aero-by-AI/demiurge) | A lab for the inside of a model: trace, switch off, inject |
| [Pulse Core](https://github.com/Aero-by-AI/pulse-core) | The language for circuits that go in and come out |
| [weights-mcp](https://github.com/Aero-by-AI/weights-mcp) | Lets an AI read and compare weights by itself |
| [agent-sandbox](https://github.com/Aero-by-AI/agent-sandbox) | A closed box where the model works on its own weights |
| [eval-mutation](https://github.com/Aero-by-AI/eval-mutation) | Breaks the model on purpose to see if the test notices |
| [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed) | The map of the model: every tensor, every equation |

The record of the edit Qwen4 made to itself, including the attempt that failed, is in [`examples/self-edit`](https://github.com/Aero-by-AI/live-weights/tree/main/examples/self-edit).
