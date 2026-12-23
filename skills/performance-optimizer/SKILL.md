---
name: performance-optimizer
description: Make a specific piece of code faster or use less memory without changing its behaviour, with measurements before and after. Use when the user reports something slow, heavy on memory or badly scaling, asks to optimize, speed up, profile or reduce allocations in a function, flow, query or command, or wants a performance finding or issue fixed. Not for surveying a whole repository for problems.
---

# Performance optimizer

Find what makes the code slow, remove that cost with the smallest reasonable change, and prove two things: it's faster where it matters, and it still does the same thing.

A performance change is easy to doubt and easy to get wrong. Reviewers will ask whether the gain is real, whether anyone will notice it, and what it breaks. Have those answers before proposing the change.

## 1. Check that it's worth doing

- Find who calls the code and how often. Skip code that is deprecated, unused or rarely run, even if it could be much faster.
- Work out what a user would notice: a request, an import, a startup, memory over days of running.
- Look for existing issues, PRs and branches that cover the same problem.

If the gain won't matter in practice, say so and stop.

## 2. Measure first

Reproduce the problem with a small script or benchmark that calls the code directly. Don't start the whole application unless the user asks. Use the project's own benchmarks if they fit.

- Use realistic data and at least three sizes, so you can see how the cost grows. Growth matters more than a single number.
- Profile to find the cause. Don't guess from reading the code.
- Measure what the problem is about: time, peak memory, allocations, queries or I/O. For memory that grows over time, find what holds on to it.

Keep benchmarks and test data outside the repository unless the user wants them committed.

## 3. Make the smallest fix

Try these in order:

1. Don't do the work: remove a redundant call, sort, copy or lookup, or skip it when it isn't needed.
2. Do it once instead of for every item.
3. Use a better data structure or algorithm.
4. Do it later or in smaller pieces.
5. Cache it, once you know when the cache becomes invalid and what limits its size.
6. Write low-level or specialised code.

Reuse what the project and its standard library already have. If a simple version gets most of the gain, prefer it over the fastest one and tell the user what the difference is. Maintainers often turn down a faster version that is harder to read.

Fix one cause at a time, so each gain can be measured and reviewed separately. Leave unrelated cleanup out.

## 4. Prove that behaviour is the same

Passing tests aren't enough, since they rarely cover the cases an optimization breaks. Run the old and new code side by side on many inputs and compare results, errors and output. Include empty and null values, duplicates, unusual types, encodings and boundaries, and generate inputs when the range is wide.

Also check what a result comparison can miss:

- order of results, events and callbacks
- objects that used to be changed or copied and now aren't, or the other way round
- laziness, caches and shared state under concurrent use, and in processes that handle many requests
- error handling, retries and cleanup

If something changes, restore it or point it out to the user as a decision. Add a regression test for behaviour the existing tests don't cover. Avoid tests that assert timings, since they fail at random.

## 5. Measure again

- Run the old and new versions alternately, several times, on the same machine and data. If the machine is busy, use CPU time or wait.
- Measure the changed code and also a full flow that uses it. A function that is 10 times faster may save 1% overall.
- Check small inputs and the common case too, so a fix for large data doesn't slow down everyone else.
- Check that memory didn't grow in exchange for speed.

If the difference is within the noise, revert the change and say so.

## 6. Report

Keep it short:

- what was slow and why, in one or two sentences
- what changed
- a small before and after table with units, input sizes and environment
- any difference in behaviour, trade-offs, and what wasn't tested

Give rounded numbers from your own runs, and describe the everyday effect as well as the best case. Use the same content for a commit message or PR description, in the project's format.
