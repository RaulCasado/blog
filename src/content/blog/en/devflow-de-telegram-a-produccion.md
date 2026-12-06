---
title: 'DevFlow: What Happens Between a Telegram Request and a Production Deploy'
description: 'I built a task queue for my projects. This is how agents hand off work, acceptance tests and visual QA catch mistakes, and a change makes it to production.'
pubDate: '2026-12-06'
heroImage: '../../../assets/blog/laptop-cover.jpg'
heroImageAlt: 'A laptop displaying code on a work desk'
tags: ['artificial_intelligence', 'devops', 'web_development']
lang: 'en'
---

I once asked for a change to the homepage of my father's website. The visual reviewer said a section was missing. I went back to the page and there it was, further down. The browser had captured the whole page, but we had given the model a 900-pixel crop. From the picture in front of it, the site could have ended just below the headline.

I mentioned this in [the post about the site](/en/blog/ttbike-de-las-rutas-a-un-vps). It helped me separate two things that looked much the same in a Telegram notification: “this is missing” and “I can't check this from here.” If I treat them the same, I send another agent off to fix code that might be fine. Then I rebuild, take more screenshots and ask the reviewer again. All because a section fell outside one image.

DevFlow started as a way to ask for changes to my repositories without opening my laptop every time. It became a queue that keeps track of the work, separates writing from checking, and gives me something better than the last chat message when I come back hours later. Most of the work went into deciding what each step has to show before the next one can start.

## The path a task takes

I used Agentflow before. It was a TypeScript CLI I ran by hand, handy for trying models. If a run stopped halfway through, I had to piece together what it had done. I also had no cost per step to compare attempts. When I moved to DevFlow, I kept the separate roles and put the queue in a Python service backed by SQLite.

Telegram is where I usually start. If I write a request in plain language, Hermes can identify the registered project and propose a level of work. For a status check or a specific action, the plugin has direct commands that call the same local API as the CLI. Checking a task's status takes no model call.

SQLite stores tasks, steps and events. A task records its current phase and base commit. It can wait for plan approval or more budget without keeping a process running while I decide. A step records its duration and, if it used a model, its usage. Events preserve decisions such as a retry or the reason I sent a plan back. QA reports and images are stored separately. After a restart, the service returns interrupted work to the queue at the saved phase. Depending on where it stopped, it may repeat that phase. The queue runs one task at a time.

Before editing, DevFlow clones the configured branch locally and creates a branch for the task. If I had work I hadn't committed, it tells me that work is still in my own checkout. It installs dependencies and records the baseline. What happens next depends on the request:

| Level | What I use it for | What the workflow adds |
| --- | --- | --- |
| 1 | A small change I can describe in a sentence | Implementation and project QA. Model-based visual review has a higher threshold. |
| 2 | A change that needs some understanding of the code | A specification and smaller steps where useful. Code review kicks in above a diff size threshold. |
| 3 | A feature with decisions affecting several parts of the project | A plan, research if needed and code review. If the plan needs approval, the task waits. I can give a reason and have it replan within the same task. |

Model assignments live in the role configuration. In the setup I reviewed, DeepSeek Flash does ordinary implementation, Opus plans the more involved changes, Codex reviews code and Haiku reviews images. The worker edits the task clone in a container. Review roles get different tools and access depending on whether they need to read code or images. The planning, diagnosis and review roles have fallbacks for availability problems. Research is the exception. If the role that can search fails, the workflow records the failure and continues without the research. A gap in a plan is easier to deal with than a list of sources nobody opened.

## The worker kept running out of turns while looking around

In my [token audit](/en/blog/gastaba-tokens-como-si-fueran-gratis), I measured the first 47 tasks. Sixteen of the worker's eighteen failures hit the same turn limit. The pattern was familiar: list the repository, look for instructions, open the scripts, check what had changed, then try to finish everything in one go as time ran out. The partial edits stayed on disk, but QA was checking a half-finished implementation.

The coordinator now prepares a short repository map, a list of project scripts and a note about instructions the tool has already loaded. A level 2 request can also be split into steps. When a worker runs out of turns or time, DevFlow checkpoints the work in Git and gives a fresh call the remaining objective, a summary of the edits and the last usable notes. The configuration I reviewed allows one handoff. Other errors still come back as errors.

The notes passed between steps fit in 1,500 characters. I ask the worker to leave what it did, what it decided, which files matter and what remains. The next call starts fresh. If the interrupted call never got as far as writing a note, the handoff gets the notes from the last completed step. The diff is still there even when the model has lost its place.

I also moved the stable part of the prompt up front and put the changing bits at the end: the diff summary, the current step and the review comments. That gives the provider a prefix it can reuse. Looking for savings everywhere is fun until you run the benchmark. Lowering the worker's effort didn't give me enough reason to change the setting, and rearranging context for the reviewer that starts a fresh session every time didn't produce a gain I could establish. I could at least explain the time saved by giving the worker a map before it started exploring.

## Acceptance tests come before the implementation

A website's existing suite can be green without a test for the thing I just asked for. I want to know that the suite still passes, and I also need a way to check the request. That's why I added an acceptance phase for levels 2 and 3 on projects where I enable it.

A separate role gets the request and its criteria, and writes tests before the worker implements anything. The tests go into their own commit and run on the baseline. If a test already passes, the report flags it. It may describe something the site already does, or it may be too permissive. Anything that calls for human judgment stays a manual check. QA then runs each acceptance file separately, so a failed criterion doesn't get buried in the output of the main suite.

DevFlow keeps track of which files each role touches. It reverts changes outside the test directory made by the test author. If the implementation changes or deletes an acceptance test, DevFlow restores it from the initial test commit and records that it happened. An agent can see a red assertion, assume the test is outdated and “fix” it. Keeping the original assertion lets me see where the implementation and the test disagree.

Two failures made this phase more useful. In one, the specification used all its turns looking around and never returned any criteria. The task reached “ready” without acceptance tests or a warning. Now it gets one rescue attempt with the files and searches from the first call. If there's still no specification, the acceptance role can infer criteria from the request. The report marks them as inferred and warns if nothing could be run.

The other failure came from an HTML assertion. Node printed the whole document on one line, around 180 KB. The tail of the log filled up with markup and lost the name of the test. DevFlow now clips individual lines before extracting the useful part. The next correction sees the test name, the assertion message and a readable piece of the difference.

## What the browser sees and what the reviewer gets

QA starts with things I can repeat: the checks declared by the project, such as a build and tests. If the project has browser QA, Playwright then opens pages at several widths. On this site I used 390, 768 and 1,440 pixels. It can perform an action first, like expanding a detail view, and scroll the page to load lazy images. It saves full-page screenshots and records console errors, requests, horizontal overflow and accessibility issues detected by axe.

The same project runs before and after the edit. If a check was already failing, the report says so. A new failure can block the task. The check containers usually run without network access. A failed external request gets recorded separately as something the environment couldn't check. That saves me from trying to repair internet access in a container I deliberately took offline.

The full screenshot and the image a model sees are different things. For review, DevFlow prepares 900-pixel strips, compares them with the baseline and picks a sample. Pages that the specification marked as affected come first, spread across widths. The selection considers new strips and looks for the first one that changed, on the assumption that many differences further down are the same content pushed out of place by a change above. That keeps repeated images out of the prompt. It can also leave out a second change much further down.

That led to an “unable to verify” category. If the crop doesn't show the area, the reviewer can flag missing evidence and the notice can say so without spending a correction. For a performance or SEO task explicitly marked as having no visible change, identical pixels are what I expect. Regressions still count. And if nobody wrote a specification, DevFlow no longer pretends someone declared that the interface would stay the same.

Code review has a limit too. The reviewer gets a diff with context and the acceptance criteria. Generated files and lockfiles are excluded, and omissions due to size are noted. On the second pass it gets the previous blockers so it can check whether they still apply. If the review didn't reach a conclusion, the report says so. I learned to qualify “ready” when part of verification was missing.

## Where the QA time went

I first measured a clone of my father's site with 13 views at three widths. That was 39 screenshots. Going from sequential capture to three in parallel cut that part from 130 to 86 seconds, with identical pixels in the comparison. The test suite took about 82 seconds. Raising its concurrency didn't save time. I also left tests and browser QA sequential. They reset the same fixture data, and either one could change what the other was looking at halfway through.

The other improvement was reusing the baseline. In that measurement, retrieving the reference and rebuilding what was needed took about 2 seconds instead of roughly 144. The cache key includes the project, base commit, effective QA settings, container image and resources, capture script and day. One page depended on the date, so a screenshot from before midnight could differ even with the same commit. If captures are missing, the previous run was interrupted or the build can't be reconstructed, QA computes the baseline again.

For small changes, DevFlow can follow the files each configured page depends on. That means imports, relative image and stylesheet references, and a few other loading patterns. I extended it when I found dependencies that didn't go through an import. A file read at runtime can affect a page the graph doesn't connect to it. When a dependency is opaque, a file was deleted, or shared code makes the scope uncertain, it captures everything. The report says which pages were selected and which were left out.

A project can also declare files that never affect its pages. If the entire diff falls in that set, the after pass keeps the build and tests and skips the screenshots. I wouldn't carry a rule like “all Markdown files” over to this blog. Here a Markdown file can be an entire page.

## Two corrections and a decision about the last one

The normal loop allows two corrections. At first, the last one meant calling the same worker again with another summary of what had failed. Now, before spending that last attempt, a read-only role looks at the diff, the criteria, the checks and the previous attempts. It can suggest a fix, recommend a different approach, dispute the review findings or say it's time to stop.

If it recommends continuing, the last attempt can use a stronger model within the same worker environment and cycle limit. If it says a reviewer got something wrong, that opinion can leave the task ready with a warning only when it disputes every blocker and the required automated checks are green. A failing test still fails. If diagnosis errors out or can't run, the correction follows the usual route if the task has budget left.

One case made me write a more precise rule. A crop with zero changed pixels can cast doubt on a regression attributed to that image. To decide whether a requested change was delivered, I need a different kind of evidence. If a reviewer says the change is missing, DevFlow only downgrades that finding automatically when acceptance tests actually ran and all the executable criteria passed. That rule doesn't apply to a new screenshot or when DevFlow can't tell which image the reviewer was referring to.

## Telegram when there's a decision to make

A useful notification tells me what was attempted, what failed and what I can do. That comes from the saved results, with no extra model call to write it. An install failure gives me the install output. A review that couldn't reach a conclusion says so. Minor comments go into the report, and the notice shows a handful without turning them into required work.

In Telegram, putting a space before the task number meant that only the first word was clickable. I switched to sending commands like `/fusionar_42`, which the plugin translates into the normal command and number. Sending notifications also moved onto a separate thread. It used to take long enough for the client to give up even when the task was already queued. That was a bad moment to hit “create task” again.

There's also a separate supervisor for breaking a long assignment into smaller tasks. It reads state and results from the same service, checks a decision against the task's current state and stops after repeated failures or when it needs me to decide something. It can handle merges in that mode. Publishing has its own confirmation. I can still use DevFlow from the CLI or Telegram when the supervisor isn't choosing the next piece of work.

## Ready, merged and live

A ready task is still on its own branch. When I ask to merge, DevFlow tries it in a temporary clone. A conflict leaves the project's checkout alone. If the project branch advanced since the task started, DevFlow reruns the configured checks against the combined result. That extra pass covers builds and tests and skips another round of screenshots. If the branch advances again during verification, it asks me to repeat the merge. Once merged, the change can be reverted with another commit.

To publish, DevFlow first shows the project branch's commit and what's coming along with it. Confirmation is tied to that commit. If something else moved the branch forward in the meantime, I go back to the preview. It packages that Git revision, so uncommitted changes someone has in their checkout stay there.

On the deployment side, a restricted operation checks the package, backs up the database, starts the new version and switches back if it fails to start healthy. Once it starts, a smoke test sends read requests and checks response codes and, where configured, some expected text. It can wait and retry routes that haven't come up yet. If the smoke test fails, I get an alert and the option to roll back. That operation does not restore the database. The previous application version has to live with any migration that already ran.

Lighthouse runs separately. It takes several measurements from the same environment, keeps the median and compares it with the previous run using the same strategy. A failed measurement leaves the previous result intact. It gives me a clue about performance between deploys. A shift of a few points in one run can be noise, and a good Lighthouse score won't fix a page that returns an error.

## What the task log tells me

By the end of November, the log held 70 tasks and 653 step records, including model calls and checks. Of those tasks, 34 were merged, 20 cancelled, 7 failed, 6 discarded and 3 ready. Thirteen of the merged tasks got there without correction cycles or failure and retry events. These are my tasks, with changes of mind and do-overs mixed in. Dividing merges by total tasks lumps cancellations and failures together into a figure that's easy to put on a slide and hard to interpret.

To compare changes to the workflow, I look at how long QA and model calls take, how often a call gets cut short, which merges ended in a revert, and how many attempts a similar change takes. I track fresh input, cache usage and output separately. I also keep actual charges apart from what the subscription models would cost at list prices. The estimate helps compare roles. The charges count towards the budget that can stop a task.

All 376 tests for the coordinator and plugin passed while I was preparing this post. They cover things like restoring a test the worker edited, refusing to merge after a conflict, resuming after a restart and warning that a screenshot doesn't establish whether something changed. The suite uses stand-ins for external services. The project has a separate end-to-end simulation with fake models and a real browser. The timings above come from the QA measurements on the website clone.

When I go back to the missing homepage section, the first thing I want to see is which width and which part of the page the reviewer got. Then I open the full screenshot. If the section only goes missing after someone clicks a button, I can add that state to Playwright and give it a test that reproduces the problem. That will help on the next task too. Swapping the reviewer's model and handing it the same crop would just leave me looking at the same 900 pixels.

*Cover photo: [Dawit on Unsplash](https://unsplash.com/photos/laptop-displaying-code-on-a-desk-dTmj5aXbKp4), under the [Unsplash license](https://unsplash.com/license).*
