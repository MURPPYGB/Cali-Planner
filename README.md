# Cali Planner 2027 - start here

Turns a calisthenics goal into an honest verdict and a weekly schedule, running from Friday 1 January to Friday 31 December 2027.

> **Make sure you seek medical advice when conducting any fitness objective.**

## How to use it

Point an AI assistant at this folder and say **"start my plan"**. It will ask you three questions, test where you are now, tell you the truth about the goal, then write your year. No assistant? Copy `plans/_template/` and fill the files in yourself, in number order.

## Where things live

| Path | What it holds |
|---|---|
| [Rules.md](Rules.md) | How the coach behaves, and when to stop training. Read every time |
| [examples.md](examples.md) | A full worked year (5 to 50 press-ups), and a goal that gets turned down |
| [reference/](reference/CONTEXT.md) | Knowledge: goal timelines, programming, technique, research, exercise library |
| [plans/](plans/CONTEXT.md) | One folder per person, copied from `plans/_template/` |

## Where to go

| If someone says | Do this |
|---|---|
| "Start my plan", or names a skill they want | Follow [plans/CONTEXT.md](plans/CONTEXT.md) from step 1 |
| "Is this goal realistic?" | Steps 1 and 2 of [plans/CONTEXT.md](plans/CONTEXT.md) |
| "What am I doing this week?" | Open their `3-plan-2027.md` and find the row for today's date |
| "I finished a week", "I missed a week", "I tested" | Step 4 of [plans/CONTEXT.md](plans/CONTEXT.md) |
| "How do I do this exercise?" | [reference/CONTEXT.md](reference/CONTEXT.md) points to the right file |
| Anything about pain, illness or injury | [Rules.md](Rules.md), before anything else |

## The one rule

No schedule gets written until the goal has passed the reality check.

## About the structure

Built with the [ICM method](https://github.com/RinDig/icm-architect): folders carry the order, plain files carry the state. One deliberate change: `README.md` is the entry file here, and `AGENTS.md` and `CLAUDE.md` only point to it, so people and assistants start in the same place.
