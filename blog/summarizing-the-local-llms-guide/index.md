# Summarizing the local LLMs guideThe Local LLM Guide outlived its usefulness before it was finished, but it produced something better: a co-programming method for local models, published as a repo of skills.

In this post, I am closing the Local LLM Guide and describing the method I built along the way.

## Why I am closing the guide

I started experimenting with local models on my own machine before coding agents existed. There was no agent to hand a feature to. You asked a model a question, got code back, and pasted it into your editor.

I started the [Local LLM Guide](/docs/guides/) much later, when coding agents were already common. It had a plan: setup, environment, experiments, workflow, assessment. A journey from a first model to a working day.

I finished setup, the OpenCode environment, and the experiments. Then the work stopped. I did not have the time to continue, and it stopped making sense. The field was moving too fast. Every section I finished was partly outdated by the time I got to the next one.

The hardware moved too. I started on an M1 Pro, moved to a Strix Halo mini PC for the big memory, then to two DGX Sparks so bigger models could run fast enough for interactive work. Today I run [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash), which is a big model. Each step changed what was possible, and the guide had to be rewritten around it.

So the guide is closed. But the time was not wasted. While working with local models, I found the thing I was looking for.

The result is not a longer guide about models. It is a way of working.

## What the guide found

The experiments were the useful part. I ran an ideation skill through 8 quantizations of two Qwen 3.5 models, 27B dense and 35B A3B mixture-of-experts.

The [v1 experiment](/docs/guides/local-ai/03-experiments/11-v1-ideation-skill-experiment-testing-local-models-on-feature-ideation/) found 18 failure modes. I rewrote the skill and ran the same test again. The [v2 experiment](/docs/guides/local-ai/03-experiments/12-ideation-coach-skill-experiment-testing-local-models-on-feature-ideation/) was better on every model. A Q4 model went from 29/50 to 37/50. Nothing about the model changed, only the instructions.

That is the lesson of the whole series: skill structure matters more than model size.

So the artifact worth building was not a guide about hardware. It was a small set of explicit instructions, plus a description of how a project actually works.

## The method: co-programming

I do not give an agent a feature and walk away anymore. I co-program.

I keep the idea, the taste, and the judgment. The model gets the typing speed and the boilerplate. I read every diff and write the parts that matter by hand.

The loop:

1. Plan the chunk: goal, done-when list, files, approach, decisions, risks, verify command.
2. Approve the plan. No code before I say yes.
3. Build only that chunk, reusing what already exists.
4. Run the verify command: analyze, lint, build, test.
5. Read the diff in the IDE and fix what is wrong.
6. Commit. One commit per chunk.
7. Capture the lesson in the project docs.

A chunk is one unit I can review, run, and commit in one sitting. Small when the fix is small. Medium when one behavior has to land end to end. A chunk too small to run is two reviews instead of one.

Chunk size is the equalizer, not model size. A chunk small enough to verify in the IDE is also small enough for a 27B or 35B A3B model like Qwen 4 or Inkling 2 Mini to do correctly, especially when the docs give it the real patterns. A big model like DeepSeek V4.1 Flash has an easier time with the same chunk, and the review stays just as cheap.

There is a personal reason too. [Self-Determination Theory](https://en.wikipedia.org/wiki/Self-determination_theory) says motivation needs autonomy, competence, and relatedness. Delegating everything hit all three. I was not in control, not learning, and not creating anything. Co-programming gives all three back, at least to some extent.

## Project docs give the model rules

I keep a `contribution/` folder in each project. Each file describes one concern: state, routing, tests, wiring. A root readme indexes them. The docs tell the model how code is built in this project: the rules, the commands, the patterns, the wiring order, and the traps.

This is not about making a weak model stronger. It is about giving any model the instructions it cannot guess. A model can write a widget. It cannot guess that this project registers routes in one specific file, in one specific order, and that missing one step breaks the screen.

The agent reads the whole concern, not one file. The wiring order and the traps sit at the bottom, and a partial read is how they get missed.

The downside is maintenance. Written rules rot. A doc that describes last year's pattern is worse than no doc, because the model follows it with confidence.

So I maintain them. At the end of a session, the agent presents the lessons. I pick the ones worth keeping, and only then does it write them in. Then it greps for stale copies of the old guidance and fixes them.

That costs a few minutes per session. It pays off when the project is big and not uniform, and the team wants to keep writing code the new way instead of the way the oldest files do it.

## The skills are public

All of this is in one repo: [MrOnyszko/skills](https://github.com/MrOnyszko/skills), MIT licensed.

| Skill | When I use it | What it does |
|---|---|---|
| `/duo` | Any normal feature or fix | Plans before coding, then builds one reviewable chunk at a time and verifies it. |
| `/duo-big-plan` | The feature spans many sessions | Writes a plan and a map so the direction survives a new session. |
| `/duo-code-review` | I want a second pair of eyes | Reviews in small passes with a verdict and ranked findings. |
| `/duo-gen-contribution` | The docs need to catch up | Refreshes the project docs from real code. |

The repo also has skills for specs, design thinking, prototypes, handoffs, unattended builds, code explanations, marketing, and creating your own skills. The README lists them all.

Install in three steps:

1. Clone the repo.

```bash
git clone https://github.com/MrOnyszko/skills.git
cd skills
```

2. Run the install script.

```bash
./install.sh
```

3. Restart your agent sessions.

The script copies the skills into `~/.pi/agent/skills` and moves an existing folder to `<name>.bak` first. Use `--link` for symlinks, `--dry-run` to preview, and `--target` for a different folder.

I call skills by name, for example `/duo I would like to add tags to tasks`. Automatic loading was unreliable for me. When I type the command, I know exactly which instructions the model is following.

## Where to start

If you want the background on models, hardware, and OpenCode, the [Local LLM Guide](/docs/guides/) stays online. The two ideation experiments are still worth reading, because they show how much a well-structured skill matters.

If you want the method, start with `/duo` on a small fix in a project you know. One chunk tells you whether it fits how you like to work.

## Key points

1. The Local LLM Guide is closed. It was an experiment, and it produced a result.
2. The field moved faster than the guide, so the answer is a method, not a document.
3. Skill structure matters more than model size: the v2 skill lifted every model in the test.
4. The method is co-programming: plan one chunk, build it, verify it, review it, commit it, capture the lesson.
5. Contribution docs give the model the rules of the codebase. The cost is keeping them from rotting.
6. The skills are public under MIT. Start with `/duo`.
7. Call skills by name. Explicit beats unreliable automatic loading.
