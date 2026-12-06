---
layout: post
title: Pruning Your Test Suite
category:
- ruby
- testing
- AI
date: 2026-12-06 18:55 -0500
byline: Researched and drafted using AI, edited by me
---
I love working test first. A failing test gives me something to aim at, and once it passes it sticks around to make sure I don't break that behavior later. But I've noticed something about the suites I work in as they get older: they grow and grow, and not all of that growth is healthy. Some tests don't really test much (a test that visits a page just to check that it's there, or one that asserts a model has an attribute). Others test the exact same rule three times at three different levels. And somewhere along the way, a lot of the edge-case testing ended up in slow browser tests that boot Chrome to check how a word gets pluralized.

Coverage numbers don't show any of this. A line that three tests run looks just as "covered" as a line one test runs, and a test that stubs out everything it touches can cover a line without proving anything about it. What I actually care about is whether the flows people use in the app are tested, not how many times a given line gets executed.

So I've been thinking about what it would look like to regularly "prune" a test suite, and I built an agent skill to help me do it. Here's the problem as I see it, what I learned trying it by hand first, and how I'm hoping the skill will help.

## A Suite That Reads Like a Spec

When I picture a healthy suite, I picture a specification of the app. It should be documentation of what the app does, with the nice bonus that you can run it to prove the documentation is still true. Pruning is the work of keeping it that way. I want a pass over the suite that:

- keeps the suite focused on the flows people actually go through in the app
- asserts each behavior once, at the cheapest level of the [test pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) that can prove it
- names each test so it reads as a requirement, not as a description of the code
- finds gaps, not just extra tests
- doesn't quietly lose any protection along the way

That last one is the scary part. Deleting tests feels a lot like removing smoke detectors because they're noisy; you'd better be sure you're not taking out the one in the kitchen. So the core rule I landed on is that pruning isn't deleting for its own sake. Every removal needs one of two justifications:

1. **This was never behavior.** It tests structure, the framework, its own stubs, or implementation details.
2. **This behavior is still specified somewhere else**, and you can point to the `file:line` of the test that survives.

If a test fits neither, it stays.

## Trying It By Hand First

Before writing anything down, I wanted to try this on real code that had some history to it. I picked one flow in an older app at work, let's call it "returning a book" (I'm changing the domain specifics to protect the identity and information of the actual app), and went through every test that touched it: browser tests, request specs, and unit specs. That came to 11 files and about 1,700 lines.

The first thing I learned is that you have to look at the whole flow at once. Read in isolation, almost every file looked reasonable! The problems only showed up when I laid out each behavior against the levels that tested it. Here's what that looks like, using an invented library app where members borrow and return books:

| Behavior | Browser | Request | Unit |
|---|---|---|---|
| Overdue loans charge a fine on return | returns_spec:40 | loans_request:55 | fine_spec:12, loan_spec:88 |
| Returning another member's loan is refused | | loans_request:20 | loan_spec:30, :41, :52 |
| Renewing a loan already renewed twice | | | |

The first row is tested four times across three levels, which makes it a good candidate for trimming. The second row is actually the shape you want: one request spec proves the pieces are wired together, and unit specs cover the variations underneath it. The last row is a gap; nobody tests it at all.

In the real flow, the same kinds of things kept turning up:

- **Dead specs.** Several browser specs had been skipped instead of deleted when the feature they tested was removed. They'd been showing up as "pending" in every run for months.
- **Tests that only test their own stubs.** These are sneaky because they look like real tests:

```ruby
allow(Loan).to receive_message_chain(:where, :overdue, :count).and_return(3)
expect(desk.overdue_count).to eq(3)
```

That will pass no matter what `overdue_count` does. The linter cops that catch this (`RSpec/MessageChain`, `RSpec/SubjectStub`, and `RSpec/AnyInstance`) were all turned off in the project's config, but running them with `rubocop --only` turns them back on just for that run, without changing the config. That found most of these in seconds.
- **The same rule, four times over.** One rule about which loans count toward a member's limit was asserted in a browser test, a request spec, and two different unit specs.
- **Browser tests for edge cases.** Pluralizing "1 book" vs "2 books" was getting checked by booting a browser.
- **Names that didn't say anything.** Three examples in a row were named "creates a record with the correct attributes", which hid the actual rule they all shared.

In the end, the flow went from 132 examples to 97, and from 24 browser scenarios to 14. I also added a couple of tests for gaps the matrix turned up.

## But Are We Still Covered?

To make sure I wasn't fooling myself, I ran SimpleCov before and after and compared the results line by line and branch by branch. No line or branch that was covered before lost its coverage. A few lines actually *gained* coverage, because one of the tests I replaced had been stubbing out the exact method it claimed to be testing. Yikes!

Speed improved, but less than I expected: about 79 seconds down to about 65 seconds. Cutting 42% of the browser tests only saved about 20% of browser time, because the first browser test in every run pays 15 to 40 seconds just to boot the server and the browser, and some of the merged scenarios are longer now. I think that's worth being honest about. The real payoff wasn't speed; it was a suite that reads more like a spec, with fewer tests that can't fail.

A few other lessons from the trial ended up shaping the skill:

- **Search for a flow's tests by its routes and code, not its file names.** I missed a spec on my first pass because it lived in a shared controller's spec file with a generic name.
- **Check names the way RSpec prints them.** Failure messages and `--profile` output join every `describe` and `context` into one long line, so a name that reads well nested can still be a jumbled mess once it's flattened.
- **Coverage only shows which lines ran, not what was asserted.** When I merged two tests into one, the only real way to know the merged test still caught both problems was to break the code on purpose and watch it fail.

## Enter the Skill

Doing all of that by hand took a lot of careful bookkeeping, which is exactly the kind of work an AI coding agent is good at. So I turned the process into an agent skill called [`spec-prune`](https://github.com/rreinhardt9/ai-skills/tree/main/plugins/spec-prune). It works with RSpec and Minitest, and it walks through the same steps I did:

1. Pick one flow, phrased as something a user does ("return a book", "sign up").
2. Map the flow by its routes and code, and read every test that touches it.
3. Take a baseline: two timed runs, the coverage results, and the test names as they're printed.
4. Gather signals with linters and a script that flags dead, duplicate, and vaguely named tests.
5. Build the behavior by level matrix and classify every test.
6. **Stop and present a plan.** Nothing changes until I approve it.
7. Make the changes on a branch, one commit per kind of finding, so each commit is easy to review.
8. Verify: run it all again, compare coverage, and compare the names before and after.

Step 6 is the important one for me. The agent does the tedious mapping and gathering, but deciding which flows matter and which behaviors are intentional still needs someone who knows the product. Each deletion in the plan names the test that survives it, so I'm reviewing reasoning rather than taking anything on faith.

It ships with a few small scripts too: one compares two SimpleCov results and fails if anything lost coverage, and the other two list every test in a suite without running it and flag the likely problems. I tried the Minitest side out on a side project, which turned up one fun surprise: Rails only runs tests in parallel when there are more than 50 of them. A flow that went from 56 tests down to 46 looked twice as fast, but mostly because it stopped booting eight browsers in parallel! The skill now times runs with parallel tests turned off so the comparison is fair.

If you want to try it, you can install it with the GitHub CLI:

```bash
gh skill install rreinhardt9/ai-skills spec-prune --agent claude-code --scope user
```

## Honey, I Shrunk the Suite

What I'm really hoping for is to make pruning a habit instead of a big cleanup project. I already try to follow the rule of leaving working code alone unless I'm working in that area; when I am, I want to leave it better than I found it. A pass over one flow's tests fits that rule nicely. Whenever I'm in a flow for a feature or a bug, I can take a few minutes to prune its tests, and over time the whole suite moves a little closer to being a real spec.

There are some great sources behind a lot of these ideas. Sandi Metz's [The Magic Tricks of Testing](https://www.youtube.com/watch?v=URSWYvyc42M) is still my go-to guide for which tests to write and which to delete; Kent Beck's [Test Desiderata](https://testdesiderata.com/) is a great checklist for what makes a test valuable; and Ham Vocke's [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) makes the case for pushing tests down the pyramid and dropping the duplicates higher up.

A test suite is a story about what your app does, written for the future developers who'll work on it (very possibly future you). Like any story, it reads better with a good editor. Happy pruning!
