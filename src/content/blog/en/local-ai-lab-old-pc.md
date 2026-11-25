---
title: 'My Local AI Lab on an Old PC: What Actually Worked'
description: 'A detailed diary of building a private local AI setup on a Ryzen 5 5600 and GTX 1080 Ti: failed installs, model tests, context limits, RAG, agents, email classification, and the decisions that survived real validation.'
pubDate: '2026-08-23'
updatedDate: '2026-08-23'
heroImage: '../../../assets/blog/local-ai-gpu.jpg'
heroImageAlt: 'A graphics card beside a keyboard and mouse on a wooden desk'
tags: ['artificial_intelligence', 'linux', 'devops']
lang: 'en'
featured: true
---

## Introduction

I wanted to run AI locally on my own computer.

Not because I thought a home PC was going to beat the best cloud models. Looking at a GTX 1080 Ti in 2026 with that much optimism takes some nerve. I wanted privacy, a model that worked without internet, cheap background jobs, RAG over my own notes, and a way to understand what the new agent tools actually do instead of treating them as magic boxes.

The computer is not new:

- Ryzen 5 5600, 6 cores and 12 threads.
- GTX 1080 Ti with 11 GB of VRAM.
- 16 GB of RAM.
- Windows 11 IoT Enterprise LTSC.

This post comes from a few days of testing, breaking, fixing and testing again, and from finding out that a green `success` field did not always mean anything useful had happened.

Short version: local AI is very useful on this machine, but only after I stopped asking it to be a cloud agent on a much smaller budget.

## 1. What I actually wanted to build

At the start I had several goals mixed together:

- A daily conversational model in Spanish and English.
- A coding model for small changes and scripts.
- A larger model for long, slow, offline research.
- RAG over Markdown notes and local documents.
- A private classifier for email and other structured data.
- An agent that could use tools, write files and work unattended at night.
- A local web interface, mainly Open WebUI on top of Ollama.

That was the first problem: those are different tasks with different bottlenecks.

A pleasant chat model is not necessarily good at writing valid JSON. One that writes code quickly can be bad at research. One that can read a lot of context does not always remember the right document. And an OpenAI-compatible API is not an agent: it is a way of talking to a model server.

Before going further, this is the map I wish I had on day one:

![The five layers of a local AI setup: model, runtime, server, harness and tools](../../../assets/blog/local-ai-stack.svg)

The model is the neural network. Its weights are the large file that contains what it learned during training. The model can generate text, JSON or a structured request like "call the test tool with these arguments". It does not automatically have access to my files or a terminal.

The runtime, also called a runner or backend, loads those weights and does the maths needed to generate the next token. [Ollama](https://ollama.com/) and [llama.cpp](https://github.com/ggml-org/llama.cpp) are two examples. They are not the model: they are the programs that make it run on CPU and GPU.

The server is the door another program uses to talk to the runtime. It receives a prompt through an API and returns the model's answer. An OpenAI-compatible API only means that door has a familiar shape. There may be no tools, memory, permissions or agent behind it.

The harness is the coordinator around the model. It decides which tools exist, validates the model's requests, runs approved operations, feeds the results back, checks the output and decides whether the task is done. People also call a model plus this loop an "agent". In my tests the battery was driven by my own Python harness, not OpenCode, even when one experiment used an agent-style interface.

The last layer is the tools: reading a file, writing it, running a test, opening a browser or querying a permitted URL. Those permissions have to be implemented somewhere. If the model says `I ran the tests` and nobody gave the harness a test tool, the tests were not run. That sentence is only text.

I treated the whole stack as one product, and it is not. Keeping the layers separate made almost every later failure easier to understand.

That sounds obvious after writing it down. Less so while you watch a model confidently announce a result it could not possibly have checked.

## 2. The first mistake: choosing by size

My first instinct was the usual one: find the biggest model that would fit somehow, quantize it hard, give it plenty of context and hope the extra parameters made up for the rest.

That led me to Qwen3.8 in a Q4-style build. The file was around 17 GB. The card had 11 GB of VRAM and the computer had 16 GB of RAM. The numbers were not encouraging, but I tried anyway because "offload" sounds more magical than "put a huge part of the model in memory that is already nearly full".

The model technically loaded. Being usable is another matter. It was painfully slow, sometimes taking more than two minutes without producing anything useful, and it pushed the machine into memory pressure where every other test stopped making sense.

Three numbers get mixed up easily:

- The size of the model file on disk.
- The amount of VRAM on the graphics card.
- The amount of RAM available to Windows and the rest of the programs.

They are related, but not interchangeable. VRAM is the fast memory next to the GPU. RAM is the computer's main memory. If the model does not fit in VRAM, the runtime can move some layers to RAM. That may let it load, though every trip between RAM and VRAM costs time. If RAM fills up, Windows starts moving pieces to disk. Then the computer can look frozen even if the process has not crashed.

![Why a model needs more than space for its file](../../../assets/blog/local-ai-memory-budget.svg)

Parameters and weights are also different things. "27B" means roughly 27 billion learned parameters. It describes the model, but it does not promise a file size in gigabytes. That depends on how the parameters are stored.

Quantization is how the weights are stored with fewer bits. A Q4 build uses roughly four bits per weight, plus some extra information per block. An IQ2 build compresses further. It takes less space and usually runs better on a small GPU, but it loses numerical precision. It is a trade: IQ2 helped this experiment fit and run, but it did not make the model smarter.

The practical question stopped being "what is the biggest model I can download?" and became "what model, precision, context and runtime can finish a real task without taking the computer hostage?"

A model that fits on paper may not fit in a workflow. That was the lesson, not that large models are bad.

I also reached a false conclusion about GPU support. An early llama.cpp build found no device, so I wrote down that this route was CPU-only on my machine. Later I found the package was incomplete. A newer CUDA build detected the GTX 1080 Ti correctly. The installation had been the problem, not the GPU.

This kind of failure can send anyone down the wrong path for a whole weekend. Before comparing models I should have validated the native runtime with a small known request and checked that the GPU was actually working.

The official [llama.cpp repository](https://github.com/ggml-org/llama.cpp) is useful because it makes the runtime layer clear. It is an inference engine with different build and acceleration options, and those options change the experiment.

## 3. How I tested instead of trusting the first output

I built a battery around isolated workspaces and repeatable tasks. The tests covered three main areas:

- Closed-corpus research, where the answer had to come from the supplied material.
- Code generation, including static checks and a real browser test.
- RAG over a small local knowledge base.

The important part was defining what passing meant. A benchmark is a repeatable test with measurements. In my case I measured completion time, generated tokens per second, RAM, VRAM, GPU temperature and whether the required result was actually correct.

At first the harness called a run successful when the process ended, the expected file existed and the response looked structurally valid. The problem is that a file can exist and be full of junk. A web project can pass a static check and render a blank page. A model can produce perfect JSON with the wrong labels.

So I added more checks:

- Required files had to exist.
- The harness had to reread them instead of trusting the model's summary.
- JSON had to be valid and contain the expected IDs.
- Generated code had to pass static checks.
- Web projects had to open in a browser.
- Research answers had to be checked against the supplied evidence.
- The logs had to say which tools were actually available.
- Temperature, context, max output and model loading had to stay controlled.

There was another, more boring rule that mattered more: if Ollama and llama.cpp were both holding models in memory, I threw the measurement away. Otherwise I would not know which process was using RAM or VRAM, or why the second model was slower. That is a contaminated benchmark: the number may be real, but the test no longer measures what I thought. I reset the machine and ran it again instead of keeping a nice-looking figure.

![A clean benchmark unloads the first model before measuring the second one](../../../assets/blog/local-ai-benchmark-isolation.svg)

The battery ended up with 24 combinations, plus focused RAG and email tests. I ran the models in sequence instead of trying to squeeze several into the GPU at once. The machine needed to unload one model before loading the next, and the watchdog stopped processes when the GPU got close to a dangerous zone or free RAM dropped too low.

The watchdog measured the physical temperature of the computer, not a model setting. Around 85 °C means the GPU was hot. That is different from a parameter called `temperature`, which controls how predictable or random the model's word choices are. I changed the hardware temperature because I did not want to cook the card; I would change the model temperature because I wanted a different style. Same word, different things.

Some numbers in the notebook are not perfectly comparable. The early tests were exploratory. The later battery is the one I trust most, because it isolated the variables better.

## 4. The Qwen3.8 story: from unusable Q4 to a viable IQ2

The most interesting experiment was turning Qwen3.8 from "this is not practical here" into "this can do one very specific job", and it did not come out clean.

I tried different runtimes and quantizations. The Q4 version under Ollama was close to exhausting the machine. The IQ2 build was around 7.8 GB and lost precision compared with Q4, but it left enough room for the runtime to breathe.

The llama.cpp setup that worked used several flags that are easy to copy without understanding. Here is each one in plain English.

### CUDA offload of all available layers

A model is made of layers, repeated blocks of neural-network calculations. `-ngl all` tells llama.cpp to put as many layers as possible on the CUDA GPU. More work on the GPU is usually faster than doing it on the CPU, but "all" does not mean "ignore the size of the card". If there is not enough VRAM, the runtime leaves part in RAM or fails to load the model.

In my first llama.cpp package the GPU was not detected. The model ran at about 2.2 to 2.3 tokens per second and that led me to blame Pascal support. The later CUDA build detected the GTX 1080 Ti and produced around 11 tokens per second. The lesson was to check GPU detection before blaming the hardware.

### Flash Attention

Attention is the part of the model that compares the current token with the tokens already in the context. The direct calculation needs a lot of temporary memory. Flash Attention does those calculations more efficiently. It does not add knowledge to the model or enlarge the context window. It can reduce memory use and improve speed when the GPU and the build support it.

### The KV cache at 8 bits

While it reads the prompt, the model creates intermediate information about the tokens it has seen. The runtime keeps that in a key/value cache, usually called the KV cache, so it does not recalculate the whole conversation for every new token. More context means a bigger cache.

I used `q8_0` for that cache. It stores the cache in 8-bit format instead of a higher precision. That saves memory, especially with a 16K context. It is not the same as turning the model into IQ2: IQ2 changes the model weights, KV quantization changes the temporary working memory of the conversation.

### Direct I/O

Direct I/O tells the loader to read the model file without relying so much on the operating system's normal cache. It makes loading more predictable and avoids filling RAM with another copy of a huge file. It does not turn a slow disk into a fast GPU or reduce the calculations needed to generate text.

### One sequence and a controlled context

I used one sequence, meaning one active conversation at a time. Several simultaneous conversations need several KV caches. Context is the maximum token budget for the prompt, previous messages, tool results and the new answer together. It is not "what the model remembers for free".

The improvement was a better fit between the weights, the runtime and the hardware.

The official [Qwen3.8 project](https://github.com/QwenLM/Qwen3.8) documents a much larger theoretical context than I could use comfortably: a model can advertise a huge window while the local computer only gives you a smaller practical one, after the weights, the KV cache, the operating system and the application have taken their share.

I tested context in stages:

| Context | What happened |
| --- | --- |
| 4K | It could complete most of the research battery, but one check failed. |
| 8K | It completed the closed-corpus battery in the later run. |
| 16K | It was the recommended working point. Around 14K tokens were remembered in one stress test at roughly 11 tok/s. |
| 32K | It loaded, but I did not consider it validated for real work. |

At 16K the GPU reached about 79 degrees during the heaviest run. Generation was around 11.27 tokens per second in one measurement. A token is a small piece of text, not always a whole word. Tokens per second are an approximate measure, but they work for comparing runs with the same setup. It is slow compared with the small models, though acceptable for a night-time synthesis job if it has checkpoints and a clear output contract.

The model also failed in several instructive ways before the harness improved:

1. The context was too small and the answer was truncated.
2. A JSON response was cut in the middle.
3. The model answered in chat instead of creating the required file.
4. Unicode handling caused a file-writing problem.
5. I then changed the harness to validate UTF-8, required files, IDs, tool lists and artifacts.

Once those contracts were enforced, the task worked. The main improvement came from the runtime and the harness, not from Qwen suddenly becoming a much better reasoner.

Qwen3.8 IQ2 is viable on this computer for slow synthesis and architectural reasoning. It is not the model I want writing every small file in a repository while I am away.

## 5. The small models won the jobs they were given

The small models were less spectacular and much more useful.

### Ornith for fast code and structured work

[Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF) in Q4_K_M was the fastest code-oriented option in the final tests. It produced around 32 or 33 tokens per second, used roughly 7 GB of RAM and 7.2 GB of VRAM, and stayed in the mid-80s Celsius during the hardest runs.

In the static code battery it completed 18 out of 19 checks. More importantly, browser validation showed that the generated project actually worked. One early failure was not the model's fault: the harness mentioned a `run_project_command` tool in the prompt but had not exposed it. After I fixed the tool bank, the behaviour was different.

That failure belongs in the article because it is very easy to blame the model for a broken experiment. The prompt said one thing, the available tools said another, and the model was judged on that contradiction.

Ornith is now my first candidate for:

- Small components and scripts.
- Classification and extraction.
- Fast first drafts.
- Tasks where a deterministic validator can catch mistakes.

It still needs tests. "Fast" does not mean "safe".

### Gemma for reliable everyday coding

The Gemma variant was slower, around 25 to 29 tokens per second in the battery, but it reached 19 out of 19 static checks and passed the real browser test. It was the best overall code result when I combined compliance and functionality.

Tokens per second are not the same as useful work per second. If the fast model needs three repair rounds and the slow one gets it right on the first try, the slow one may be the fast choice in real life.

### Qwen14 for a middle ground

The 14B agent model was slower than the small ones, usually between 15 and 22 tokens per second depending on the runner and the task. It was solid for bounded code and tool work, but it did not justify being the default for everything.

### Qwen3.5 4B for RAG and JSON

The 4B model surprised me. In the exact-evidence RAG control it reached 7 out of 7 checks in about 18 seconds and generated around 57 tokens per second in that run. It was not the most capable model in the room, but it did that specific job well when the context contained the right evidence.

That is the model I would use for local extraction, short answers over retrieved notes and structured JSON. It is cheap enough to run many times and small enough that the machine stays usable while it works.

### Nomic embeddings are not a chatbot

The embedding model had one job: turn text into vectors for retrieval. It did that. At first I treated embeddings as a secondary detail, but retrieval quality ended up mattering more than model size in several tests.

When the retriever brought back the wrong document, a bigger generator did not magically recover the missing evidence. It wrote a more convincing answer from the wrong evidence.

## 6. The browser test changed the ranking

A static check reads the generated files and looks for known errors without using the application. A browser test starts the project, opens the page, clicks or types like a user, and watches what appears on screen and in the JavaScript console. It is slower, but it catches broken connections between HTML, CSS and JavaScript.

The static code score told a different story: Qwen3.8 produced something that looked close enough in the static report, but the real browser showed zero notes. Its JavaScript wrote into an element called `#cards` that did not exist in the HTML. The console threw a TypeError, which here means the code tried to use something that was not there, and the result was broken.

The experiment where Qwen3.8 planned and Ornith executed failed in another way. Ornith produced a working project, but Qwen3.8 never created the expected `PLAN.md`. Ornith then invented a different contract instead of following a shared plan, so the chain was technically alive and semantically disconnected.

This is where many agent demos hide the hard part. A model can produce a lot of text and a lot of files and still fail at the interface between two steps. The handoff needs a schema, a required artifact and a validator. Otherwise the second model is not implementing the first model's plan. It is guessing what the first one meant.

When I say "contract" I mean a small, explicit agreement between phases: the first model has to create `PLAN.md` with concrete sections, the second has to read it and the validator has to check that those sections and files exist. It is closer to an API contract than to a polite instruction inside a prompt.

My final code ranking:

1. Gemma for the best balance of compliance and browser functionality.
2. Ornith for speed, with tests and repair available.
3. Qwen14 for solid bounded work.
4. Qwen3.8 for architecture, review and slow synthesis, not for routine implementation.

## 7. RAG: the retrieval step is the whole game

RAG means Retrieval-Augmented Generation. In plain terms: first I search my notes, then I give the model the relevant fragments and ask it to answer using them. It does no extra training and stores no magic memory: it is a search step followed by text generation.

For memory I kept the source of truth in Markdown, with SQLite and FTS5 around it for indexing. I used [Basic Memory](https://github.com/basicmachines-co/basic-memory) and its local embedding path, and I also tested lexical retrieval with [SQLite FTS5](https://www.sqlite.org/fts5.html). An embedding is a numerical representation of a text. Similar meanings should end up close, so it can find a paraphrase even when it does not use exactly the same words. FTS5 is the simpler word search: very fast when the query shares words with the document.

![The local RAG flow: search notes, select evidence, then ask the model](../../../assets/blog/local-ai-rag-flow.svg)

The setup was deliberately boring. Markdown is readable without the AI system. SQLite can be inspected. FTS5 gives fast lexical search. Embeddings help with paraphrases. No layer should become an opaque memory I cannot review and repair.

The small benchmark showed the trade-off:

- FTS5 was extremely fast and perfect on exact matches, but worse on paraphrases.
- Hybrid text plus embedding search improved paraphrases, at the cost of several seconds instead of milliseconds.
- A multilingual embedding cache I tried was worse on this small corpus, so I removed it instead of keeping it because it sounded more sophisticated.

The most important RAG test failed for a very good reason. I asked an ambiguous question. The first retrieval returned the wrong document. Splitting the question into two concrete queries found the right review, but a third query still returned a README instead of the exact evidence I needed.

The scores reflected that:

- No RAG: 2 out of 7.
- Single retrieval: 4 out of 7.
- Multiple retrieval queries: 5 out of 7.
- Exact-evidence control with the small Qwen model: 7 out of 7.

From this I did not conclude that I should always use more queries. I concluded that retrieval has to be inspected. The generator cannot answer from a document it never received. A bigger model can make the wrong retrieval look more polished, and that is worse than an obvious failure.

For local RAG I would now do this:

1. Search with more than one formulation when the question is ambiguous.
2. Show the retrieved titles and evidence to the user or validator.
3. Require citations or exact snippets for important claims.
4. Ask the model to abstain when the evidence is missing.
5. Keep the Markdown source outside the model so I can inspect and repair it.

That is also why I did not build a huge "memory agent" first. I wanted a database I could query before I wanted an agent that claimed to remember everything.

## 8. The email experiment: coverage is not accuracy

I also tested local email classification. The data stayed local and is not reproduced here. The test used 99 real messages with no human-labelled gold standard and 9 synthetic messages with known labels.

Coverage and accuracy are different things: a classifier saying it processed 99 out of 99 messages only proves coverage. It does not prove that the 99 classifications were correct.

Ornith processed all 99 real messages and got 8 out of 9 synthetic labels right. Gemma got 74 out of 99 real messages through the full path and also got 8 out of 9 synthetic labels right. Other small models were faster but worse on the synthetic set.

Both of the better models made the same interesting mistake with an ambiguous commercial introduction: they classified it as promotion when the test expected review. That did not lead me to pick the model that sounded more confident. It led me to create a `REVIEW` path.

I also stopped treating the confidence field written by the model as real confidence. Asking an LLM to write `confidence: 0.93` does not calibrate the number. The design now separates:

- The prediction.
- The evidence used.
- The escalation decision.

For a serious classifier I would use log-probability margins when the runtime exposes them, exact evidence checks, deterministic business rules and a labelled calibration set of a few hundred messages. Ambiguous, incomplete, invalid or business-critical cases go to `REVIEW`.

The system must not move, delete, reply to or send anything automatically. Just because something is local does not mean it is harmless. A private mistake is still a mistake, only with fewer witnesses.

## 9. The agent and harness experiments

This was the part where I installed and evaluated too many options, which is probably how these experiments are supposed to go.

### My own restricted harness

The first practical harness was a small Python layer around the local model. It exposed a limited set of operations:

- List files inside the workspace.
- Read approved files.
- Write approved files.
- Verify required artifacts.
- Search or fetch from an explicit public URL list when the experiment allowed it.

There was no arbitrary shell, no delete tool and no access to personal directories. Nor did I assume that a tool mentioned in a prompt existed. It was less exciting than giving the model a terminal, but it made failures understandable.

The harness also enforced a maximum number of turns, max tokens, timeouts, required files, UTF-8, JSONL traces and checkpoints. None of that is glamorous, but it is the difference between an experiment and a process that eats the computer overnight without anyone noticing.

### DeepSeek Harness

I tested [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), which describes itself as a plugin-based open-source agent harness and is still in developer preview. The idea is interesting because the runtime, tools and integrations are treated as separate pieces.

My local smoke tests were promising for starting up, reading a known file and going through a restricted wrapper. I deliberately disabled PowerShell, web access, subagents and the more experimental orchestration features. The version I tested was still changing fast and had dependency problems around some ambitious capabilities.

So I did not make it the foundation of the lab. I kept the experiment as a reference and preferred a smaller harness whose permissions I could explain line by line.

### Qwen Code, OpenCode, Pi, Hermes, Aider and Goose

I looked at several tools because each one solves a different problem:

- [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/) has an interesting tool-based workflow and local provider documentation, but agent quality still depends on the model and the permission limits.
- [OpenCode](https://opencode.ai/docs/) is an interesting coding interface, especially if you are willing to use WSL on Windows, but adopting another full agent runtime would have added complexity before model routing was stable.
- [Pi](https://pi.dev/docs/latest/models) has clear documentation on models and security. I liked the explicitness, but I did not need another general shell agent for this experiment.
- [Hermes](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/reference/faq.md) supports local OpenAI-compatible endpoints, including Ollama and llama.cpp, and documents memory and local provider configuration. That makes it relevant, but its normal value comes from a fairly broad agent surface. On this PC I preferred to start with fewer tools.
- [Aider's lint and test loop](https://aider.chat/docs/usage/lint-test.html) represents a good principle: generated code should be checked with real tools instead of being accepted because the model says it is finished.
- [Goose](https://block.github.io/goose/) and [Graphify](https://github.com/Graphify-Labs/graphify) were interesting names to keep on the map, but neither solved the main bottleneck of this setup, which was running reliably on local hardware with limited memory.

I did not dismiss these projects as bad. Installing another agent did not solve the problem I was measuring.

### AirLLM

[AirLLM](https://github.com/lyogavin/airllm) was especially tempting because its project presents 70B inference on a 4 GB GPU as a goal. I did not install it in the final setup.

The short answer to "was it because it only worked on Linux?" is: partly, but that is not the whole story. The install path I was looking at was much more comfortable in a Linux-style Python environment. It depended on PyTorch, Transformers, Hugging Face model files and, for some compression paths, CUDA-related packages. Windows was not an absolute impossibility, but it added another compatibility problem before I had even tested the model.

The bigger blocker was the model format. My working Qwen3.8 was a GGUF IQ2 file loaded with llama.cpp. AirLLM's documented path used original Transformers-style weights such as safetensors and split the model into layers. It was not a direct way to load the GGUF I had already validated. I would have had to download another copy of the model, build another Python/PyTorch stack and measure a different runtime.

There was also the performance question. AirLLM keeps only part of the model on the GPU and moves layers through memory as it works. That can make a huge model start on a small card, but disk and CPU↔GPU traffic become part of every response. On a PC with 16 GB of RAM, that is a very different trade from keeping a 7.8 GB IQ2 file in a llama.cpp profile that already produced around 11 tok/s.

For me it would have been a second PyTorch experiment, fairly Linux-oriented, that does not use the format or runtime I had already made reliable. I already had a smaller model working with a validated runtime and a job that finished before the computer turned into a heater.

One detail is worth writing down because software changes fast: the current AirLLM repository already lists support for Qwen versions newer than the documentation I used when I made this decision. That may make a future test reasonable. It does not change what I tested and it does not turn AirLLM into a drop-in replacement for GGUF/llama.cpp.

## 10. The fixed three-model pipeline that I abandoned

One of the more appealing designs was:

1. Qwythos reads and summarizes the sources.
2. Qwen3.8 makes the architecture and the decisions.
3. Ornith writes the code and the final presentation.

It worked just enough to look like a serious architecture. It was not consistently better than using the right model for each task.

In the research battery, Qwythos produced a summary and Qwen3.8 reasoned over it, but the combined run took about four minutes and did not beat Qwen3.8 working directly on the source set. The chain only made sense if the summary was going to be reused, if the corpus was large or messy, or if that first pass had value on its own.

The worst result came from using Ornith as the final presentation step after a correct Qwen output. It generated thousands of tokens, returned an HTTP 500, which is a server error, and left no valid `index.html`. The full chain scored 1 out of 9 in that final phase. A small model placed at the end can destroy a correct output.

The lesson was painful and useful: an orchestrator has to validate the contracts between phases. A model cannot be the judge of its own output. For normal work the router is now simpler:

| Job | Preferred local path |
| --- | --- |
| Local notes and short RAG | Qwen3.5 4B plus retrieval and citations |
| Fast code and extraction | Ornith plus static and browser tests |
| Everyday coding | Gemma, with tests |
| Bounded tool work | Qwen14 |
| Long offline synthesis | Qwen3.8 IQ2 at 8K or 16K |
| Source digestion for reuse | Qwythos, only when the digest is worth keeping |
| Important review | Codex, Claude, or a human |

That last row is a boundary: the local PC is a private worker, not a replacement for every other tool.

## 11. What I optimised

Final performance came from a group of small decisions.

### Runtime and memory

- Use a CUDA build of llama.cpp and check GPU detection first.
- Use Flash Attention when the model and the build support it.
- Use an 8-bit KV cache to make longer contexts possible.
- Keep one large model loaded at a time.
- Unload models before the next benchmark.
- Stop near the thermal and RAM limits instead of waiting for the system to become unstable.
- Measure the whole task, not just token generation.

### Context

- Treat the context number as a budget, not a promise.
- Count the prompt, the history, the tools, their output and the generated answer.
- Split long research into phases.
- Save `summary.md`, `task.md` and artifacts instead of keeping an endless chat alive.
- Use 8K for safer Qwen3.8 work and 16K when the task justifies the heat and time.

### Harness design

- Make the tool list real and visible.
- Require output files instead of accepting a chat answer.
- Reread the files after generating them.
- Validate IDs, JSON, encoding and expected structure.
- Use deterministic checks wherever possible.
- Log enough to reproduce a failure without logging private content.
- Give the model a small workspace instead of the whole computer.

### RAG

- Keep Markdown as the source of truth.
- Use FTS5 for fast exact matches.
- Add embeddings for paraphrases, not as a replacement for inspection.
- Retrieve with several formulations when the question is imprecise.
- Include evidence and citations in the answer contract.
- Allow the model to abstain.

### Security

Local services stayed on loopback. I did not expose the model API to the internet. Agents worked in dedicated workspaces with minimal permissions. The email classifier had no delete, move or send action. Web access was disabled or limited to an explicit list of public URLs.

The lab also had a watchdog around 88 degrees Celsius and stopped runs before the computer reached the point where the operating system started fighting the experiment. This is a home PC, not a data centre with someone paid to watch the rack.

## 12. What I would keep today

If I had to rebuild the setup from zero, I would do it in this order:

1. Verify the CUDA runtime with a small model and a known GPU check.
2. Install a small model and make it pass a file-writing and validation test.
3. Add Markdown plus SQLite/FTS5 memory.
4. Add local embeddings and compare them with word-based retrieval on a real mini-dataset.
5. Add browser validation for code tasks.
6. Add a medium coding model.
7. Test the large IQ2 model only when there is a job that really needs it.
8. Keep all autonomous actions behind explicit approval.

I would not start with a 70B model, a 1M-token promise, three chained agents, a general shell or a mailbox with delete permissions. All of that can be interesting later. It is a bad foundation for finding out whether the local system works.

## Conclusions

More than a tokens-per-second figure, what I keep is the boundary I found between useful local AI and wishful thinking.

The GTX 1080 Ti can run a surprisingly capable private stack when the jobs are split properly. Small models handle fast extraction, code, classification and local RAG. A larger IQ2 model can do slow synthesis if the context is controlled and the task has checkpoints. The runtime matters, and the harness, and retrieval quality, and the validator.

The things that failed taught me more than the clean demos:

- A large Q4 model can load and still be a terrible fit for the machine.
- A missing CUDA build can look like a hardware limitation.
- A model cannot use a tool the harness has not exposed.
- Static checks can miss a broken contract in the browser.
- A model can write a confident answer from the wrong document.
- A confidence score written by the model is not calibration.
- A chain of models can make a good result worse.
- Local privacy is not a substitute for permissions and validation.

I am not going to say that local AI replaces cloud AI. On this computer the useful answer is more specific:

Local AI is an excellent private, cheap, asynchronous layer. It can prepare data, classify things, retrieve notes, draft small changes and work overnight. It is much less convincing as an unsupervised replacement for Codex or Claude on a complex repository.

That is a result I can actually use.

## Documentation and further reading

These are the public references I used to understand the tools and technologies involved. The benchmark numbers and the decisions in this post come from my own local runs.

- [Qwen3.8 official repository](https://github.com/QwenLM/Qwen3.8)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama context length documentation](https://docs.ollama.com/context-length)
- [Ollama FAQ](https://docs.ollama.com/faq)
- [Ornith 1.5 9B GGUF model card](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF)
- [Basic Memory](https://github.com/basicmachines-co/basic-memory)
- [Basic Memory semantic search documentation](https://github.com/basicmachines-co/basic-memory/blob/main/docs/semantic-search.md)
- [SQLite FTS5 documentation](https://www.sqlite.org/fts5.html)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [Hermes Agent FAQ and local providers](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/reference/faq.md)
- [AirLLM](https://github.com/lyogavin/airllm)
- [Qwen Code documentation](https://qwenlm.github.io/qwen-code-docs/en/)
- [OpenCode documentation](https://opencode.ai/docs/)
- [Pi models documentation](https://pi.dev/docs/latest/models)
- [Pi security documentation](https://pi.dev/docs/latest/security)
- [Aider lint and test loop](https://aider.chat/docs/usage/lint-test.html)
- [Goose](https://block.github.io/goose/)
- [Graphify](https://github.com/Graphify-Labs/graphify)
- Hero image: [graphics card photo by Trần Chính on Pexels](https://www.pexels.com/photo/a-computer-graphics-card-lying-on-a-desk-next-to-a-keyboard-and-a-mouse-20391484/)
