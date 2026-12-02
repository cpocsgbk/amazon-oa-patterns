# Amazon Online Assessment Questions: OA Format by Level, Real Coding Questions and Edge Cases, Behavioral Sections, and the Patterns Worth Practicing (New Grad, Intern, and SDE II)

Amazon's online assessment is a timed, unproctored test sent after your application passes the resume screen. The exact shape depends on your level: SDE II candidates get a 90-minute, two-question coding challenge plus a short System Design section (this is Amazon's own published format), while new grad and intern candidates report a 70-minute two-question coding section followed by judgment and work style rounds. Candidate reports from 2026 also describe a newer format that swaps the second coding question for an AI-assisted repository task, which changes how you should prepare.

This guide covers the structure and timing for each level, real question types reported by recent candidates, the edge cases that actually decide pass or fail, how the behavioral sections are judged, the official rules that get people locked out, and which practice resource fits each situation.

> **Quick take:** most OA failures come down to two things: slow pattern recognition in the coding section, or a weak non-coding section. For the coding half, drilling patterns beats grinding random problems. If your prep will span more than one application cycle (internship now, new grad later, or SDE II after that), a one-time Pro Lifetime plan costs less over time than stacking subscriptions; for a single application window, the subscription covers everything. 👉 [See AlgoMonster's Pro Lifetime offer and current plans](https://algo.monster/special-offer?fpr=li69)

## Amazon OA plans at a glance

AlgoMonster sells its full prep content under two purchase models, plus a small set of specialized partner courses sold separately. Here is how the two main options compare:

| Plan | What's included | Billing | Best for | Link |
| --- | --- | --- | --- | --- |
| Pro subscription | All Pro content: Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation course, LLM Fundamentals, Agentic Workflows, plus free updates, a personalized roadmap, and an unlimited AI assistant | Recurring; current monthly and annual rates shown at checkout | One application season | [Check AlgoMonster's subscription plans](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Everything in the subscription, paid once and kept forever, including future updates; the offer page also lists the template library (around 48 patterns), the Flowchart, a curated set of 300 problems, Speedrun drills, and the Discord community | One-time payment | Prep spanning multiple cycles, or anyone who dislikes subscriptions | [See the current Pro Lifetime offer](https://algo.monster/special-offer?fpr=li69) |

A few courses built with external partners, such as Quant SWE Interview Prep, are sold separately and are not part of either plan, so skip them unless you are targeting quant roles. Prices change with promotions, so confirm the current rate on the checkout page before paying.

## What the OA looks like, level by level

The single most useful fact here: Amazon runs different OA versions for different levels, and most articles online mix them together. Here they are, separated.

| Version | Coding section | Other sections | Total time to reserve |
| --- | --- | --- | --- |
| SDE II (Amazon's official page) | 90 minutes, 2 questions, on HackerRank; syntactically correct code only, no pseudocode | System Design (~15 min), Work Styles (~10 min), optional 1-min survey | ~2 hours |
| New grad SDE (candidate reports) | 70 minutes, 2 DSA questions | Workplace Judgment (~15–20 min), Business Case trade-offs (~15–20 min), Work Style (~10–20 min) | ~2 hours |
| Intern (candidate reports) | Similar coding; candidates report no Work Simulation | Shorter overall | ~90 minutes |
| Newer format (2026 candidate reports, US/Canada) | 100 minutes total: one traditional DSA question (40 min) plus one AI-assisted repository task (60 min) | Work Simulation (45 min), Work Style Survey (~6 min) | ~2.5 hours |

Your invitation email is the final word on which version you get. Amazon states that official rules differ by country and role, and candidates receiving the 2026-style format should plan around three distinct tasks instead of two similar coding problems.

A few official logistics worth knowing before you start: you get 7 days from the date the link is sent, Amazon notifies you within about 2 days of completion, and a failed OA means waiting 6 months before reapplying. Use a laptop or desktop, since phones and tablets are not recommended. If you need accommodations for a disability, Amazon has a dedicated team (ACAT) you can contact through recruiting.

## The coding section: seven patterns cover most questions

Amazon publishes a topic list for the SDE II coding challenge and tells candidates the OA is deliberately not a mystery. Based on aggregated candidate reports, recent questions fall into a small set of patterns, usually dressed up in Amazon-flavored stories about packages, warehouses, and delivery routes:

| Pattern | What you actually do | Typical story wrapper |
| --- | --- | --- |
| Arrays and strings | Loop once, keep a running result | Longest stretch of days with rising sales |
| Hash maps | Count or group items by a key | Tally packages per weight class |
| Sliding window | Move a range across the array, update a total | Best k consecutive days of deliveries |
| Prefix sums | Store running totals so any range sum is one subtraction | Load between two warehouse stops |
| Sorting plus greedy | Sort, then take the best local choice each step | Fewest trucks to carry all packages |
| Heaps for top-k | Keep the k best items in a heap | The k most popular products |
| BFS or DFS | Visit a grid or graph one neighbor at a time | Shortest route across a warehouse floor |

The story never changes the algorithm. Write down the input, the output, and the size limits, and you will usually see one of these seven shapes. This is also why pattern-based courses work well for Amazon specifically: a platform built around recognizing patterns, like AlgoMonster with its Flowchart and reusable templates, maps directly onto this list rather than onto an unbounded question bank. 👉 [Browse AlgoMonster's pattern-based prep](https://algo.monster?fpr=li69)

## Two real questions from a recent SDE-1 OA

A candidate who took the SDE-1 OA in 2026 shared both questions in detail. Yours will likely differ, since Amazon tailors questions per candidate, but the structure holds.

**Question 1: median of a k-subsequence.** Given an array and a number k, pick any k elements as a subsequence to produce the minimum (or maximum) possible median. The solution is to sort and take the smallest or largest k elements. The trap is the median index: get it wrong for your specific k and your answer is off even when your reasoning was right.

**Question 2: MEX greedy.** MEX is the smallest non-negative integer missing from a set. The task asks you to rearrange the array to produce the lexicographically maximum result using a greedy MEX-based approach. You need a frequency map, dynamic MEX updates, and careful state management. The reported difficulty was higher than the first question.

For pacing, that candidate's advice matches what works generally: spend the first 5 minutes reading both problems, aim to finish question 1 within 25 minutes, and leave the remaining 45 for question 2. Both problems must compile and pass for you to move on, so a working partial solution beats an elegant unfinished one.

## Edge cases decide pass or fail

Across candidate reports, the difference between passing and failing is almost never the core logic. It is the edge cases. Before you consider a solution done, stress-test it against:

- All elements identical
- k equal to the array length, and k equal to 1
- MEX equal to 0
- A single-element array
- Duplicates of every value
- Large inputs, for performance

Amazon's hidden test cases are built to find exactly these. Trace a small example by hand before coding, then run through the list above before submitting.

## The behavioral and judgment sections carry real weight

The coding section filters people technically, but Amazon determines culture fit in the behavioral rounds, and candidates consistently report that these sections are scored, not decorative.

- **Workplace Judgment (~15–20 min):** realistic workplace scenarios where you evaluate possible responses. Answers are judged against the Leadership Principles, especially Ownership, Earn Trust, Bias for Action, Customer Obsession, and knowing when to escalate versus handle something yourself.
- **Business Case / Trade-off (~15–20 min):** statements about short-term versus long-term thinking, cost versus scalability, and similar strategic calls.
- **Work Style (~10–20 min):** paired statements where you pick the one closer to how you work. There is no time limit and no "correct" answer, but your choices feed directly into Amazon's culture-matching evaluation.

Two warnings from candidate reports that most prep articles skip: failing the Work Simulation fails the entire OA even if every coding test case passes, because each section is judged independently. And passing all test cases does not guarantee you advance either. One 2026 candidate scored 15/15 on the DSA question, 4/6 on the repository task, and reported strong behavioral answers, yet still expected a rejection.

## A newer format: the AI-assisted repository task

Candidates taking the OA in late 2026 report a revised structure: a 100-minute coding block where the first 40 minutes hold one traditional DSA question (difficulty reported anywhere from medium-leaning-easy to medium-hard, with up to 15 hidden test cases) and the final 60 minutes hold an AI-assisted repository task. For the repository task, you pick from a limited set of backend frameworks (one candidate used Spring Boot), then work inside an existing codebase with an AI coding assistant available.

That task tests something LeetCode never does: reading an unfamiliar codebase, tracing existing behavior, reading failing tests, making a small targeted fix, and verifying the AI's suggestions instead of accepting them blindly. Practical tips from candidates who took it:

- Complete the mock repository exercise before the real assessment if one is offered.
- Confirm your chosen framework actually loads in the environment; dependency install problems burned one candidate's clock.
- Practice navigating an unfamiliar repo quickly, since the task is about adding a small feature or fixing a bug, not building from scratch.
- Budget buffer time for setup and debugging instead of spending the full block on one stuck path.

The Work Simulation in this format runs about 45 minutes: you get fake emails and rate five or six potential replies on a usefulness scale. Candidates advise answering as the Leadership Principles would dictate, consistently, with the customer and long-term correctness prioritized.

## Official rules that trip people up

Amazon's own prep pages state rules that catch candidates off guard:

- **You may use publicly accessible online resources** (think JDK or STL documentation), but anything requiring a login is off limits, and your browser usage is logged.
- **Pressing print screen terminates your session and locks you out.** Copy-pasting code is also discouraged; Amazon expects the work to be yours.
- **The feedback survey at the end is required.** Skipping it delays your results.
- **A free practice test exists** with two sample questions. It is unscored and does not affect your outcome.
- For two-part OAs, if no completion email arrives within 24 hours of finishing a part, contact recruiting and check your spam folder.

## How to pick a prep resource

Any resource works only if it matches what the OA actually tests. Pattern-based platforms fit this OA unusually well, because the seven patterns above are exactly what such platforms teach. AlgoMonster structures its entire method this way: learn a pattern once, use the Flowchart to route a new problem to it, write code from templates, then verify recall with Speedrun drills. Its curated set is 300 problems chosen to teach patterns, rather than thousands of random ones, which suits a candidate on a two-to-four-week OA timeline. One learner review on the site credits the platform with a role at Amazon Alexa after a year of unproductive self-study; treat it as one data point, not proof.

Other options exist if you want them: JobTestPrep sells role-specific practice including Work Simulation samples, and designgurus publishes an Amazon-focused course. Neither point needs to be your main prep for the coding sections, but Work Simulation practice material is genuinely scarce, so it is worth a look if you know you will face the 45-minute simulation.

## FAQ

**Can I look things up during the coding section?** Yes, publicly accessible resources are explicitly allowed. Logged-in sites, private repos, screenshots, and copy-paste are the violations to avoid.

**Is the OA proctored?** No human watches you. The environment still enforces rules: browser logging and the print-screen lockout are real.

**How hard are the coding questions?** Candidates consistently report easy to medium. The hard part is finishing two questions in 70 minutes (or handling the unfamiliar repo in the newer format) while dodging edge cases.

**Do I need Amazon-specific knowledge?** Amazon says no for the new grad and intern OA. Read the Leadership Principles before the behavioral sections, though; that is where the evaluation standard lives.

**What happens if I fail?** For SDE II, Amazon's official page states you can reapply after six months. Use the wait to fix whichever section sank you.

## Choosing by level, and before you click buy

Intern or new grad with a single application window ahead: the Pro subscription covers everything you need, and you stop paying when the window closes. Prepping across multiple cycles, or aiming at SDE II eventually with its System Design section: Pro Lifetime makes more sense, since the Low-Level Design course and future updates are included in the one-time price.

Three things to confirm before you pay: check your invitation email for your exact OA structure, since it overrides everything written online; run the free official practice test first so you know what you are buying prep for; and if your format includes the repository task, verify the mock exercise works on your machine. Then lock in your plan: 👉 [Compare AlgoMonster's subscription and Pro Lifetime before your OA window opens](https://algo.monster?fpr=li69)
