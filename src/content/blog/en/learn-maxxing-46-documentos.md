---
title: 'Learn-maxxing: 46 Documents to Discover the Problem Was Not the Method'
description: 'I spent weeks researching how learning actually works: 347 sources, 16 simulations and a Socratic tutor. The conclusion was not the one I expected: the system had zero real sessions.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/learn-cover.jpg'
heroImageAlt: 'A research design book on a desk with notebooks and highlighters'
tags: ['career', 'artificial_intelligence']
lang: 'en'
---

In 2025 I did a learning sprint: Kaggle, CS50, React, a project to organise my life. I wrote a retrospective that sounded great. A year later I asked myself whether all of that had taught me anything or had only made me feel productive.

So I started researching how learning works. Not a self-help book: 347 sources, 46 documents, 16 simulations, 4 blind evaluations and 2 external reviews. I wanted to redesign `pato`, a Socratic tutor I use to study programming.

The most important conclusion was not pedagogical. The system had zero real sessions. I had spent weeks optimising something I did not use.

## What does work

If I had to keep one idea, it would be this: learning is not consuming explanations. It is retrieving, spacing and getting corrective feedback.

The rest is nuance, but the nuance matters.

**Active retrieval.** Asking yourself questions before rereading. Rowland (2014) found a mean effect of 0.50 in favour of testing over restudying, and with corrective feedback it rose to 0.73 versus 0.39. Without feedback and with less than 50% initial success, the effect faded (g=0.03). In plain terms: if you ask yourself and fail, you need to know why. Otherwise you may just be practising the error.

**Spaced practice.** Cepeda and colleagues (2006) found that the optimal gap is around 20-40% of the horizon you want to remember. For a week, a few days; for a year, weeks or months. It is not "the more, the better". Too long a gap also hurts.

**Corrective feedback.** It has to be about the task or the process, not the person. "This condition does not cover the empty case" works. "You are bad at programming" does not. Kluger and DeNisi reviewed decades of studies and found that more than 38% of evaluative feedback makes performance worse.

**Worked examples for novices.** When you know nothing about a topic, seeing a complete example and then removing pieces works better than struggling blind. But it reverses with experience: what helps the novice gets in the way of the expert. It is the expertise reversal effect.

**Analogies with active mapping.** An analogy told without more transfers little. If the student has to say where it fits and where it breaks, it works much better. And do not expect far transfer: a music analogy does not teach you to program.

**Selective interleaving.** Mixing problem types helps when they are confused with each other. Mixing everything hurts. With word lists, the effect was negative (g=-0.39). It is not "make everything random".

**Error training.** A planted bug, with framing and correction, improves transfer (d=0.56). An uncorrected error plants a false memory. The difference is not the error, it is what you do afterwards.

**Sleep.** Sleeping before and after learning helps. But it does not replace review. The sleep modulation disappears when there is feedback, which is exactly what you want in a tutor.

**Deliberate practice.** Subgoals, feedback and difficulty at the edge of your ability. Hours alone explain between 18 and 26% of variance in structured domains, 4% in education and less than 1% in professions. It is not how much, it is how.

**AI tutors with guardrails.** Bastani and colleagues found that AI without guardrails made learning 17% worse, and that a tutor that did not give the answer eliminated the harm. They did not find a demonstrated gain. Khanmigo is around 0.06-0.08 standard deviations per year and is used one third of the days. The honest promise of a tutor is "do not harm" and force substantive use, not "teach more".

## What does not work

**Learning styles.** 89.1% of educators believe there are visual, auditory and kinaesthetic learners. The evidence does not support the matching hypothesis. Do not adapt the format to an invented style. Adapt the method to the observed level in the topic.

**The 10,000 hours.** Practice explains part of the difference between people, but not all of it. It weighs more in structured domains; much less in education and professions. A preregistered replication of the violinists study found that the best practised fewer solo hours than the good ones (22.7 versus 30.7 per week). The debate is still open, but "hours = progress" does not hold.

**Satisfaction.** Feeling that you are learning is not learning. Deslauriers and colleagues found that an active class produced more learning and less feeling of learning than a lecture. Uttl reviewed the relationship between teaching evaluation and outcomes and found correlations close to zero. In my simulations, 13 of 16 students gave themselves 4 out of 5, including the worst session.

**Rereading, highlighting and summarising.** Dunlosky and colleagues rated them low utility. They are comfortable, they feel productive and they leave little behind. Swap hours of rereading for questions.

**AI that gives you the answer.** An Anthropic essay found a negative effect of -0.738 on a programming task when the AI solved the problem. LLM hints fail between 9 and 32% of the time. An AI that asks and forces you to think is not the same as an AI that writes the code for you.

**Bloom's 2 sigma.** Human tutoring is around d=0.79; step-by-step intelligent systems, 0.76; systems that only give the answer, 0.31. The 2 sigma does not survive review. Do not sell miracles.

**Ceremony.** In a stress test, the full version of the tutor multiplied turns by 5 or 7 and generated more friction after delivery than during design. Minimum compliance started at turn 19. Ceremony kills adherence.

**N-of-1 as judge.** A personal experiment informs, but does not arbitrate. With a threshold of d≥0.8, the instrument would retire everything by construction. It is a machine for dismantling with a certificate of rigour.

**The confidence interval with n=3.** "Three out of three, so I have mastered it" is statistical theatre. The lower bound of a Wilson interval with 3/3 is 0.438. It is not "mastered".

## My history under the lens

When you look at your own experience through this lens, some things change meaning.

**42.** Learning by doing, no classes, peer-to-peer and C. I keep the doing and the peer feedback. What I would add is corrective feedback and spaced review. And I would not romanticise suffering: struggle without feedback and with less than 50% success does not pay.

**CS50.** Structure, fundamentals, a final project. My Game of Life had MVC, Tkinter and an architecture that was too much for the assignment. The community told me and it hurt. The lesson is not "do not architect", it is "understand the scope before you architect". Scope beats complexity.

**Kaggle.** Methodical progression, pipelines, cross-validation, data leakage, feature engineering, 50 epochs at 6 minutes. I keep the progression and the patience. What I would change is the metric: do not confuse GPU hours with progress.

**My first job.** Real code, bugs that affect people, legacy code, communicating blockers. That is where I learned that a change of mine affected people I could not see. I keep the responsibility. What was missing was reflection: close the day and ask what I learned, not only what I shipped.

**NASA Space Apps.** Intensity, team, deadline and the feeling of learning more in a weekend than in months. That feeling is not a measurement. I keep the intensity and the project. What I would measure is what remains a week later.

**Building tools.** `energylog`, `devflow`, `pato`. Automation is useful, but the bottleneck is use. The perfect tool you do not use is worth zero.

## The experiment: a tutor that does not give me the answer

`pato` was born as a Socratic tutor for programming. The idea was simple: do not give the solution, ask questions, give graded hints and force you to debug. If you are wrong, it does not validate you falsely.

The research left me with a better version, but it also showed me its flaws.

I ran 16 simulations with student profiles, 4 blind evaluations, 4 stress tests and 2 external reviews. The operational findings:

- In 12 of 16 sessions the tutor anticipated the answer, denied a hypothesis or answered itself the question it later used as a test. The dominant failure was not content, it was protocol.
- Numerical confidence did not discriminate. 13 of 16 said 4 out of 5. The worst session tied with the best.
- The student's own work correlated with plausible retention. Sessions with borrowed or rehearsed content had worse retention.
- Expertise reversal reproduced: the same pace that helped a novice frustrated someone with more level. Calibration fixed it.
- Immediate feedback killed missteps; delayed feedback produced a personal eureka. I do not know which is better for retention. The evidence does not decide.
- Full ceremony broke the flow: 30 turns versus 4-6, and 19 extra turns after delivery.
- Quick mode worked, but drifted to the default mode. People used it to avoid friction.

Simulations are not evidence of efficacy. They are operational evidence. The same model played tutor and student. The only thing I can defend is what I saw in the protocol, not what a real person would learn.

## The errors in the process

This is the part that was hardest to write.

**46 documents and zero sessions.** `repaso.json` had 0 questions. `Diario/` was empty. The profile was not confirmed. Every pedagogical number in the project was transferred literature, not local measurement. The first operational conclusion was not pedagogical: make the system run for a week before optimising anything.

**SM-2 by hand.** The LLM did the arithmetic, rewrote the whole JSON and the ease factor had no cap. With 10 answers of 5, the interval jumped to 258 days in 5 reviews. In the extreme case, 57,298 days. No alarm. The lesson: the LLM talks, the script computes.

**The query that failed silently.** The "previous sessions" source queried legacy tables. Current content lives in other tables. Only 12 of 82 sessions had data in the old ones. It did not throw an error. It is the worst kind of bug: the one that makes you believe there is no data.

**Example H.** One tutor example denied a correct answer from the student. The document was teaching the worst possible behaviour. It was not a code bug, it was a design failure.

**Judge and jury.** The same agent taught, graded in secret, set intervals and changed levels. The v2 rubric with "with a hint = failure" and the deterministic flag are the answer, but the conflict of interest was structural.

**The style question after every block.** It learned satisfaction, not learning. Without an escape or decay, the profile was contaminated with mechanical answers.

**The diary per block.** It does not scale. 120 notes a month at 4 blocks a day. In the stress test, the diary was 4 words long.

**Review mode without valves.** It produced 5-8 new questions a day with no cap, no leeches and no redistribution of overdue items. The eternal daily failure punished the difficulty the system itself trained.

**"Agreed" is not "written".** The second external review verified 6 of 6 honest arguments, but 0 of 6 concessions were merged into the design files. `leech`, `spread`, the cap, the `verbatim`, the deck split and the replacement for confidence existed only in the response document. The process confused "agreed" with "written".

**The 9 residual errors.** The second review found nine new errors: the valve arithmetic did not close, the alarm against 0.90 suffered selection bias, decay resurrected retired items, the rubric contradicted itself on hints and "zero cost" was false in three rules. The verdict was "not ready as a package; yes after merging seven lines".

## The honest plan

If I started today, I would do this:

1. **Run the system for a week.** No profile, no diary, no calibration. Just use it and log.
2. **Measure retention at 3-7 days and transfer.** Not satisfaction, not confidence, not "I feel productive".
3. **One variable at a time.** Preregister the change, fix the delay and freeze the scheduler.
4. **First, do no harm.** Socratic guardrails as a seatbelt, not as the engine. The engine is retrieval + spacing.
5. **The repo as a deck.** A failing test is a question that asks itself: verifiable, no tokens and with immediate feedback. It is the cheapest idea in the whole project.
6. **Fixed SM-2 with the v2 rubric first.** FSRS-6 only after about 50 real reviews. The FSRS benchmark is vocabulary and is not strictly fair for code.
7. **Deterministic harness.** The LLM talks; the script stores the log, computes intervals and warns if the ease factor drifts.
8. **Minimal ceremony.** Close in 2 turns, one diary per session and a quick mode with a delegation counter.

## What I take away

The best learning system is the one you use. The rest is decoration.

I have gone from accumulating courses and projects to trying to design the system that forces me to do what I already knew worked: retrieve, space and get feedback. And I discovered that the problem was not the method. It was that I did not use it.

I do not know whether Socratic friction adds gain. I know it removes harm. I do not know whether immediate feedback is better than delayed. I know that without feedback, testing loses strength. I do not know whether my tutor teaches more than a book. I know that a system without use teaches nothing.

If you keep one idea, let it be this: before optimising how you study, measure what actually remains a week later. It is uncomfortable. It is the only ruler that does not lie.

## References

- Rowland, C. A. (2014). The effect of testing versus restudy on retention: a meta-analytic review of the testing effect. *Psychological Bulletin*. [DOI](https://doi.org/10.1037/a0037559)
- Cepeda, N. J. et al. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin*. [DOI](https://doi.org/10.1037/0033-2909.132.3.354)
- Dunlosky, J. et al. (2013). Improving students' learning with effective learning techniques. *Psychological Science in the Public Interest*. [DOI](https://doi.org/10.1177/1529100612453266)
- Kalyuga, S. et al. (2003). The expertise reversal effect. *Educational Psychologist*. [DOI](https://doi.org/10.1207/S15326985EP3801_4)
- Rohrer, D. et al. (2015). Interleaved practice improves mathematics learning. *Journal of Educational Psychology*. [DOI](https://doi.org/10.1037/edu0000001)
- Deslauriers, L. et al. (2019). Measuring actual learning versus feeling of learning. *PNAS*. [DOI](https://doi.org/10.1073/pnas.1821936116)
- Uttl, B. et al. (2017). Meta-analysis of faculty's teaching effectiveness. *Studies in Educational Evaluation*. [DOI](https://doi.org/10.1016/j.stueduc.2016.08.007)
- VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist*. [DOI](https://doi.org/10.1080/00461520.2011.611369)
- Bastani, H. et al. (2024). Generative AI can harm learning. [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4895486)
- Macnamara, B. N. et al. (2014). Deliberate practice and performance: A meta-analysis. *Psychological Science*. [DOI](https://doi.org/10.1177/0956797614535810)

*Cover photo: [Yen Vu on Unsplash](https://unsplash.com/photos/research-design-book-on-a-desk-with-notebooks-07d1RdYYRjM), under the [Unsplash license](https://unsplash.com/license).*
