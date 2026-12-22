---
title: How we stopped running every test on every pull request
author: Luam Maul
layout: post
lang: en
path: /blog/test-impact-analysis
date: 2027-01-11
comments: true
---

In 2022, we wrote about [how we decreased the execution time of our backend test suite](https://engineering.loadsmart.com/blog/how-we-decreased-pipeline-time) from 22 to about 6 minutes, mostly by running the tests in parallel.

Then the codebase kept growing. That suite had more than 15,000 tests at the time, and today it has about 30,000. By the second half of 2026, a pull request in this Django application was waiting about 18 minutes for its test results, even when it changed a single line. The topic came up in one of our sprint retrospectives: CI time was slowing us down.

We could have added more machines again. Instead, we started asking why a small change needed 30,000 tests in the first place.

## Running only the tests that matter

Test impact analysis (TIA) keeps a map of which source files each test file exercises, built from code coverage. When a pull request changes a file, CI runs only the tests connected to it.

CircleCI, which we already used, was offering this as [Smarter Testing](https://circleci.com/changelog/smarter-testing-is-now-generally-available), in beta at the time. Getting it to select tests was quick. Knowing whether we could trust it took about two months, because if the map is missing a connection, the test that would catch your bug doesn't run and the pull request is green.

## Two months in the shadow

In August we added the selection as a second CI job, next to the full suite and without blocking anything. For every push, we compared the tests that failed in the full suite with the tests the selection had picked.

In the first five weeks, two changes broke tests that the selection had not run. One removed a feature flag check, exposing code the map had never seen running. The other changed a model together with its migration. If the selection had already been our gate, both would have looked fine.

We also found that a safety limit in our own setup was making 17% of the early shadow runs skip the tests and still report success. Since then, a job that can't prove it ran its tests fails.

## What the map couldn't see

Those misses led us to audit the map. We found several patterns, all common in a large Django project, that coverage alone doesn't connect to a test:

- **Fixtures.** Code that runs during a test's setup wasn't attributed to the test. We now add those connections from the raw coverage data.
- **Re-exports.** With `from package import Model`, the connection stopped at the package's `__init__.py`. We follow it to the file that defines the model.
- **Migrations.** Model fields are declared on import, before any test starts, so no test gets credit for them. Any change with a migration now runs the full suite.
- **File patterns.** We keep a list of files that always trigger the full suite. When we tested it, `**` matched only one directory level, so our pattern for `conftest.py` reached 2 of 57 files. We now list every depth.

The fixes gave the map about 40% more connections. We reproduced each kind of miss on real CI, first to see the selection wrongly pass, and then to see it closed.

## Breaking things on purpose

With those fixes in place, the next 115 pushes went through the shadow without a miss. But only one of them had a failure caused by its own change, so that didn't tell us much. Waiting for more real failures could have taken months.

So we created them. We injected 121 small bugs, one at a time, on throwaway branches in our real CI. Most were realistic mistakes on lines that recent pull requests had changed. The others targeted places where we suspected the map was weak.

- The full suite caught 78 of the realistic bugs, and the selection caught the same 78.
- It caught 31 of the targeted ones, and the selection missed 3 of those.

The three misses had two causes: code that runs when a Django app starts (`ready()` in `apps.py`), and constants pulled in through `import *` while tests were being collected. We fixed both before going further. This doesn't prove the selection will never miss a bug, but it gave us enough confidence to move on.

## When in doubt, run everything

At the end of October, the selection became the gate for our pull requests, with a few rules around it:

- Changes to shared code run the full suite: fixtures, settings, URLs, dependencies, CI config, migrations and feature flag removals.
- If the rules can't decide, everything runs.
- One CI variable turns the selection off, with no code change needed.
- The main branch still runs the full suite on every merge. If a pull request lets something through, we find out there.

![How CI picks the tests: changes to shared code run the full suite in about 18 minutes, other changes run only the affected tests in about 5, and every merge to main runs the full suite and updates the map](./how-it-works.png)

## How we used AI agents

We used coding agents, mostly Claude Code, for research, CI data analysis, implementation, code review and the bug injection. One engineer coordinated the work. Each agent got a narrow task with a written brief, and people approved the specifications and the pull requests.

The agent that wrote the code never reviewed it, and we didn't take an agent's conclusion as evidence. What counted was a CI run, or a test that failed before the fix and passed after it. This mattered: in one review round, agents reported 84 findings, of which 53 were confirmed and fixed, and 10 turned out to be wrong.

Agents made it practical to investigate this many edge cases. Checking their work was a big part of ours.

## Where we are now

These numbers go up to December 21, almost eight weeks after the switch:

- **47% of pull request test runs finish in about 5 minutes instead of 18.** This is the rate since mid-November, up from 24% in the first week.
- **Pull request tests use about a third less machine time.**
- **In 341 merges to main, we found no failure that the selection had let through.** In 134 of them, the pull request had run only the affected tests.

More than half of the runs still execute everything, mostly because of our own rules. Teams that work in one area of the code benefit more than teams that often touch the shared parts.

We had expected our total CI cost to go down, and it stayed about the same, because keeping the map updated on main costs about as much as the pull requests save. What we gained is time: more than 80 hours less waiting since the switch, by our estimate.

## If you want to try it

Start with a shadow job, and leave it there until it has seen real failures. If your suite rarely fails, inject some bugs. Keep the full suite on main, and measure the cost of maintaining the map from the beginning.

If your tests take three minutes, this is a lot of machinery for a small gain. For a large codebase with a slow suite and many small pull requests, it was worth it for us.

Have you tried something similar? We'd love to hear how it went in the comments.

Like to solve challenges like this one? Check out our [engineering culture](https://github.com/loadsmart/culture) and the [careers page](https://loadsmart.com/careers/).
