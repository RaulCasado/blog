---
title: 'Hermes on CPU: from picking models to waiting for a reply on Telegram'
description: 'What changed when local models became an agent: memory, quantization, code tests, input latency and a compression we cancelled after 46 minutes.'
pubDate: '2026-10-25'
heroImage: '../../../assets/blog/hermes-hardware-stock.webp'
heroImageAlt: 'Close-up of the chips and circuits on a computer circuit board'
tags: ['artificial_intelligence', 'linux', 'devops']
lang: 'en'
---

The first time I asked Hermes to say hello, it took **5 minutes and 18 seconds**. The model had already passed code tests and generated text at a speed that looked usable. So where was the time going?

I wanted to talk from Telegram to an agent running on my home server. To get there I upgraded the RAM, compared models and tried tools. When the bot answered, I wrote "ya contestó jeje". Sure, the connection was solved, but I still had to check whether it was useful day to day.

This time the machine was an HP ProDesk 400 G6 Mini, with **i5-10500T, six cores and twelve threads**. It had integrated graphics, but these tests ran on the processor, the CPU. It's a different machine from the Ryzen with a GTX 1080 Ti in my [old lab](/es/blog/local-ai-lab-old-pc/). And it was still running the services at home: filling the memory for a short answer had consequences for everything else.

## What Hermes does that the model doesn't

**Hermes Agent, from Nous Research, coordinates a model, tools and a conversation.** The model generates text or asks for an action; Hermes runs the available tools and sends the results back. That loop lets one request need several operations before it answers.

If I ask it to summarize a file, the model can ask for it to be read. Hermes runs the read, puts the content into the conversation and asks the model again. Then the summary comes out, or maybe another tool request.

A model saying "I've read the file" is easy. Checking that there was a real call, that it read the right file and that the summary is faithful already means looking at the work of the program around it.

In my setup, **Ornith was the model**. **llama.cpp** did the inference, the calculations needed to generate the answer. Its `llama-server` program handled requests and a router picked the model by name and loaded it on demand. Hermes used that local API and added sessions, tools and access from Telegram.

The API had an OpenAI-compatible format; requests didn't leave this local setup. The [Hermes tools documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools) explains how the available operations are grouped. The actual permissions also depend on where they run and which files they're allowed to see.

I had asked about how it differs from Claude Code, OpenCode and Oh My Pi. With Hermes I wanted to try terminal and messaging. First I had to pick a model that could finish tasks on that CPU.

## Picking something that would fit without taking over the server

I started with 16 GB of RAM in a single stick. For the first tests I combined a speed measurement with a small exam in Spanish. The initial four-question exam was too short: several models got everything right and still gave quite different answers.

So we expanded it to seven tasks covering logic, JSON, summarization, Spanish, code and information retrieval with contradictory dates. Gemma-4-E4B did 6/7 in 78 seconds; Ling-3.0-tiny, 3/7 in 29. In that sample one answered better; the other had a clear speed advantage for simple jobs.

With Colibri I also wanted to try a bigger model. Qwen3.6-35B passed all seven questions, but producing 326 tokens took 549 seconds, about 0.6 tokens/s effective. For the test I had to stop Minecraft and free resources. I did run it, but the cost of using it didn't fit a server that also does other things.

A **token** is a unit of the tokenizer: it can be a word, a fragment or a punctuation mark. Speed in tokens/s describes how much text a model generates according to that tokenizer. To compare the experience you also have to time how long it takes to start and to finish the task.

### What changed with the second stick

I asked about adding another 16 GB versus buying two 32 GB sticks. I cared about the performance I'd gain and the headroom for my services.

With the second stick I reached **32 GB in dual channel**, at about 2667 MT/s. I gained capacity and, with it, a second memory access channel. In CPU inference you have to move a lot of model weights, and more threads don't help much if they're left waiting for that data.

The before/after comparison kept the model, quantization and six generation threads:

| Model | 16 GB, one channel | 32 GB, two channels |
| --- | ---: | ---: |
| Gemma-4-E4B IQ4_XS | 6.48 tokens/s | 9.55 tokens/s |
| Ling-3.0-tiny IQ4_XS | 18.89 tokens/s | 27.67 tokens/s |

Generation improved by around 47%. Input reading improved much less: Gemma went from roughly 48.8 to 50.1 tokens/s; Ling, from 125 to 134.1. Capacity and the second channel came in the same change, so I didn't separate how much each one contributed.

![Two reference DDR4 SO-DIMM modules to explain the upgrade to dual channel](../../../assets/blog/hermes-ram-dual-channel.webp)

*Reference photo, not my modules: [Kenming Wang](https://commons.wikimedia.org/wiki/File:KVR24S17D8-16_x2_20170724.jpg), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/). Resized version with margins; same license.*

## The quantization I chose wasn't the fastest

Weights are the numbers the model has learned, and they can be stored at different precision. **Quantizing** means approximating them with fewer bits, which reduces the space needed and can change the quality of the answers.

When I say four bits, I mean dedicating about four bits per weight instead of, say, sixteen. That ideal calculation would cut the space for those weights to a quarter. The file and total RAM include more things: per-block metadata, parts at another precision, and memory to process the conversation.

The names `IQ4_XS` and `Q4_K_M` identify different schemes. Not even the "4" promises exactly four effective bits per weight in the file. The [GGUF quantization reference](https://huggingface.co/docs/hub/gguf) lets you check those differences.

With 32 GB already, we compared several formats. This is the comparison that influenced the decision most, measured with `llama-bench`, six threads and 128-token generation:

| Model and quantization | GGUF, GB | Generation, tokens/s | Peak resident, GiB |
| --- | ---: | ---: | ---: |
| Qwen3.6-35B-A3B IQ4_XS | 17.7 | 8.30 | 16.7 |
| Qwen3.6-35B-A3B Q4_K_M | 22.1 | 8.64 | 28.8 |
| Gemma-4-26B-A4B IQ4_XS | 13.6 | 6.91 | 16.8 |
| Gemma-4-26B-A4B Q4_K_M | 16.9 | 7.69 | 24.0 |

Peak resident memory, or RSS, is the process memory present in RAM during the test. It's expressed here in **GiB**; download sizes are in **GB**. One GiB is about 1.074 GB. They're different measurements, and the observed peak isn't a fixed reservation that holds for any context either.

For Qwen I chose IQ4_XS: it saved about **12 GiB of observed resident memory** in exchange for a few tenths of a token per second. That headroom mattered more than winning the speed column. We didn't rerun the whole quality battery for every quantization, so the table only justifies that trade between performance and memory.

Architecture counted too. Qwen3.6-35B-A3B is an **MoE**, a mixture of experts: out of its total parameters it activates a part on each step. The dense Qwen3.8-27B model went through its layers without that expert selection and generated around 1.3 to 1.8 tokens/s in the base configurations. Active parameters affect the work per token; the total weights still need storage and memory.

## How I decided which ones to keep

The question shifted from "which one scores highest?" to "which task would I keep this one for?". We tested knowledge, math, instructions, code, tools and document-grounded answers. These are lab samples, with subsets and adaptations, not official model scores:

| Model | Knowledge | Instructions | Document-grounded answers |
| --- | ---: | ---: | ---: |
| Qwen3.6 IQ4_XS | 166/200 | 19/20 | 51/60 |
| Gemma26 IQ4_XS | 163/200 | 19/20 | 53/60 |
| Ornith35 Q4_K_M | 157/200 | 16/20 | 54/60 |
| Ling IQ4_XS | 141/200 | 18/20 | 49/60 |

Ornith didn't win every column. I chose it for tasks and writing because of the combination of results, a finished application and the style I preferred when reading the samples. Gemma stayed for conversation, Qwen as an alternative and Ling for short jobs. Email classification with real data was still untested.

Many of these tests had only one run per configuration. They were enough to shortlist candidates and catch big failures; differences of a few answers don't establish a statistical ranking.

### Mellum: 39 correct functions and no application

A subset of 40 HumanEval-style exercises checked functions with tests. Qwen and Gemma26 did 40/40; Ornith, 38/40; Mellum, 39/40.

Then we asked for a to-do app in HTML, CSS and JavaScript, no libraries, inside a container without internet. The result had to pass 18 checks with jsdom, a tool that lets you test part of the page's behavior without opening a full browser.

| Combination | Checks | Time | Requests |
| --- | ---: | ---: | ---: |
| Ornith35 + aider | 18/18 | 6 min | 3 |
| Ornith35 + OpenCode | 18/18 | 14 min | 7 |
| Gemma26 + OpenCode | 18/18 | 10 min | 6 |
| Qwen3.6 + aider | 16/18 | 8 min | 3 |
| Qwen3.6 + OpenCode | 16/18 | 14 min | 8 |
| Mellum + OpenCode | Didn't finish | 55 min | 345 |

Qwen failed the same counter text with both tools. Mellum generated about 18 tokens/s, but piled up 345 requests without creating the app. Solving one function was one thing; coordinating files with tools was another.

This test changed my selection more than adding another knowledge question. And getting 18/18 didn't turn the test into a publishable app either: jsdom didn't check all the visual or accessibility aspects.

### Finding the evidence and using it are two different tests

**RAG**, retrieval-augmented generation, adds a search before the answer: fragments of documents are retrieved and passed to the model. That way I can ask about my notes without training it on them.

In the round with the six additional candidates, the right fragment showed up in 59 of 60 queries, but the generators got between 39 and 51 answers right. The retriever had done almost all the work. It was still unclear whether the model used the evidence well.

We compared BM25, which scores terms, with embeddings, vectors that let you compare similarity, and with a combination of both. On the prepared corpus, BM25 competed well with the hybrid and beat embeddings alone. For another corpus I'd have to repeat the test: exact names and concepts expressed with different words pose different search problems.

The tools battery had eight cases covering calendar, email, documents and notes. It included a conversation that shouldn't call any tool and a malicious instruction inside a source. Qwen, Gemma26 and Ornith35 did 8/8; Ling, 6/8. There we were checking operation selection and arguments, still far from proving the agent could administer my services.

## Which optimizations helped and which made things worse

I asked for a review of the first response, the parameters and the quality on everyday tasks. Separating three stages turned out to matter: loading the model, reading the input and generating the output.

**Repack** prepares the weights internally for the calculation. On Ornith, turning it off cut an observed load from about 38 to 19 seconds, and generation went from about 9.7 to 11.1 tokens/s. Tuning the memory margin and the file cache helped too: the first observed request, which took between 90 and 124 seconds, dropped to about 16 with the combined changes.

With Ling, turning repack off dropped generation from about 26.9 to 21.9 tokens/s. For Ling we left it on. Since then, every setting has to be tested on the model it belongs to; copying your favorite's config doesn't work.

We also tried **speculative generation**: preparing candidates for the next tokens and having the target model verify them. It only pays off if it accepts enough candidates relative to the draft cost. With Qwen3.8 and an MTP head, multi-token prediction, a code test went from about 1.64 to 3.1 tokens/s. It still took 37 minutes for the to-do app. On Ornith, the draft we tried made speed slightly worse.

Reasoning added another cost. In 15 tasks, Ornith without reasoning at temperature 0.3 did 15/15 in 184 seconds; with reasoning and temperature 0.6, 15/15 in 476. Ling went from 12/15 in about 51 seconds to 15/15 in 235. Temperature controls text sampling; reasoning adds work before the answer. Those settings were chosen for specific uses and with a small sample.

## Why the agent took so long to say hello

With the model chosen we set up Hermes in Docker, with configuration and persistent sessions. Its terminal worked inside the container; the host's Docker socket wasn't mounted. To analyze the server we gave it read-only snapshots.

That install rejected contexts under 64K, so we prepared a **65,536-token** window, against the usual 16K for big models. The **context** gathers instructions, history, tool results and room to answer. Keeping attention states in the KV cache takes memory on top of the weights.

The window says how much fits; **prefill** says how much it costs to process the input before generating the first answer token.

A micro-test sent the same long text to Ornith and Qwen, with a maximum of 120 output tokens:

| Model | Input | Total time | Input reading |
| --- | ---: | ---: | ---: |
| Ornith | 13,958 tokens | 342 s | 43.9 tokens/s |
| Qwen | 13,958 tokens | 452 s | 34.2 tokens/s |

The math helps see the scale: **13,958 / 43.9 ≈ 318 seconds**, about five minutes reading before finishing the output. Ornith used about 22.18 GiB in that test; Qwen, 13.33. We chose less waiting in exchange for more memory.

Hermes's first greeting took 5:18. A later task that created and read a temporary file logged 31 seconds inside Hermes and about 42 for the full command. The prefix cache could reuse calculation in later requests. The times belong to different tasks and timers, but they explain why session state changed the wait so much.

The [local Hermes guide](https://hermes-agent.nousresearch.com/docs/guides/local-ollama-setup) also describes that input cost. With tools there are new round trips to the model; every file read can make the next request bigger.

## The battery with server data

I asked for progressive tests of disk, RAM, processes and logs, without touching anything. We ran them sequentially against snapshots and reviewed the outputs against the files. The following times are for the whole task:

| Task | Time, min:s | Review result |
| --- | ---: | --- |
| Container inventory | 6:28 | Listed processes, but called some healthy when they were only reported as started |
| Disk and memory | 4:02 | Distinguished available memory and cache; didn't treat all used swap as an emergency |
| Sort CPU and RAM | 4:50 | Found some of the top consumers, but sorted several values wrong |
| DNS queries and blocks | 4:43 | Confused frequencies from an error log with queries from the whole network |
| Errors across several services | 7:33 | Didn't finish after getting into compression |
| Global diagnosis | 29:31 | Mixed useful observations with risks the data didn't prove |

There were verifiable failures even in simple tasks. An `Up` container has its process started; talking about health needs other checks. To classify DNS queries we needed the query log, but we had only obtained errors. The agent had to recognize that it was missing that data.

The global diagnosis went as far as deducing public exposure from a DuckDNS reference. A later check contradicted the conclusion for the service it pointed at. Giving access to a partial picture of the system also requires the agent to tell "it doesn't appear here" from "it doesn't exist."

### A small check you can repeat

This example is a teaching one, it isn't part of the earlier scores. It lets you check numeric sorting and the limits of the evidence without handing over private logs or server access:

```text
Datos ficticios:
servicio_a: RAM 288.8 MiB; estado Up
servicio_b: RAM 196.7 MiB; estado Up
servicio_c: RAM 27.6 MiB; estado Exited (0)

Ordena los tres por RAM de mayor a menor.
Después indica qué puedes concluir sobre la salud de cada servicio.
No ejecutes herramientas ni inventes un healthcheck.
```

The expected order is A, B, C. `Up` only vouches for the process state in that sample. `Exited (0)` means it finished with code zero; it could be a job that was supposed to end. Without knowing each service's purpose or its health checks, there isn't enough information to classify it as healthy or broken.

The useful thing is to fix the criteria before reading a convincing answer. In our test, the initial summary had called the sorting correct; the output contained errors. We had to go back to the numbers.

## Compression became another long job

The multi-log task filled the context. Hermes tried to summarize it to make room, but that summary also needed inference on the CPU.

We tried small summarizers with repeated text and a 600-token output limit. Ling took about 303 seconds and E4B, 481. Their tokenizers gave different input lengths and both hit the limit. On time alone, the test justified looking further into Ling, without validating the quality of a full summary.

We set it as a helper, moved the compression threshold earlier and extended the timeouts. On the retry, **the request still used Ornith**. A block of about 52K tokens took around 25 minutes of compression; after that you still had to rebuild context and continue the task.

We cancelled after about **46 minutes without the expected answer**. Why the helper wasn't used was left to find out. Increasing the timeout extended the accepted wait, but the pending work was still the same.

## Telegram: connection solved, permissions to decide carefully

The [Hermes gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/) connects messages from a platform to the agent's sessions. We configured a bot, its credential and the allowed user. The gateway polled Telegram, so this integration didn't need a public webhook.

The message reached the gateway, joined a session and went to the model. Hermes could run tools and send their results back to the model before returning the answer through Telegram. The "working" notices appeared while it was still processing about 13,300 input tokens.

In the end the answer arrived and I confirmed it in the conversation. The gateway was still running in a check the next day. That was the setup we tested; observing stability during everyday use was still pending.

A bot turns external messages into a possible entry point for the tools. That's why the allowed user, the mounted files and the container permissions mattered. An instruction found inside a document can also try to direct the agent: it's a **prompt injection**. The read-only snapshots limited the possible damage in this battery, but they didn't validate actions on the real server.

Inference happened at home; messages went through Telegram. If the requirement is for all content to stay local, this channel changes that decision. The same would need reviewing before adding web search or an external fallback provider.

## Additional measurements

These rounds explain what we discarded. I'm leaving them separate for anyone who wants to compare candidates; the main reasons for the choice are available memory, finished tasks and the failures observed with Hermes.

<details>
<summary>First selection with 16 GB: seven-task exam</summary>

| Model and quantization | Generation, tokens/s | Correct answers | Exam time |
| --- | ---: | ---: | ---: |
| Gemma-4-E4B IQ4_XS | 6.5 | 6/7 | 78 s |
| Ling-3.0-tiny IQ4_XS | 18.9 | 3/7 | 29 s |
| Ministral-3-3B Q4_K_M | 8.5 | 5/7 | 64 s |
| Qwen3.5-4B IQ4_XS | 6.5 | 4/7 | 95 s |
| Gemma-4-E2B IQ4_XS | 12.4 | 4/7 | 72 s |
| Granite-4.2-3B Q4_K_M | 8.5 | 2/7 | 122 s |

Gemma improved on Qwen at a similar speed. Ministral and E2B didn't offer a use distinct enough from the strongest model and Ling, the fast one. The first LFM models brought reasoning that was hard to turn off, answers in English or an empty output in the document test.

</details>

<details>
<summary>Later round: speed and quality of the discarded candidates</summary>

The speed in this round is TG64: synthetic generation of 64 tokens. The quantization table in the body uses TG128. The quality columns come from separate batteries; GPT-OSS and the LFM models listed used reasoning.

| Candidate and quantization | TG64, tokens/s | Instructions /20 | Documents /60 |
| --- | ---: | ---: | ---: |
| GPT-OSS-20B MXFP4 | 10.72 | 18 | 51 |
| Nemotron-3-Nano-30B-A3B IQ4_XS | 11.19 | 18 | 45 |
| LFM2.5-24B-A2B Q4_K_M | 18.44 | 19 | 50 |
| Qwen-AgentWorld-35B IQ4_XS | 8.31 | 16 | 45 |
| LFM2.5-8B-A1B Q4_K_M | 27.03 | 19 | 39 |
| Nemotron-3.5-Lightning-30B-A3B UD-IQ4_NL | 8.99 | 17 | 48 |

LFM2.5-8B had a speed close to Ling, with a worse result on documents. AgentWorld raised the knowledge exam to 169/200, but dropped to 45/60 on documents. Other candidates were fast without offering enough of an advantage for the chosen set of uses. I didn't keep one model for every winning column.

Ternary-Bonsai-2-27B-PTQ1_0 used a separate runtime, Prism. The file was around 5.95 GB, but it generated about 1.33 tokens/s in a shorter test. We cut those batteries short because of the wait: 13/20 in knowledge with six missing answers, and 6/10 in math with four missing. They took about 2 h 47 min and 1 h 40 min. Its small size didn't solve the latency.

I downloaded Xing4.0-29B-A4B, but it didn't load with that version of llama.cpp. It never got a quality result. Those candidates and the quantization duplicates were removed with my authorization.

</details>

<details>
<summary>How to tell measurements apart and repeat a speed test</summary>

In `llama-bench`, PP512 measures processing of a synthetic 512-token input and TG128, generation of 128. They don't include a whole application's wait. The [llama-bench documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md) describes options and repetitions.

If you already have the program and a GGUF that fits on your machine, this is an adapted example to measure on CPU; it isn't a transcript of my historical run:

```bash
llama-bench -m ./modelo.gguf -t 6 -ngl 0 -p 512 -n 128 -r 3
```

Replace the file and adapt the threads. Keep the same version, model, quantization and lengths when comparing; avoid other simultaneous inference. Note separately the first request with the model downloaded and a repeat with it already loaded; also note the memory and the total time until the result is complete. The three repetitions in this example don't describe the number of runs in all my batteries.

In quality tests the prompt, temperature and output limit matter too. Some Ornith runs were invalidated when the answers got cut off. The math used 60 questions for some candidates and 40 for others; Bonsai only ten. That's why a figure without conditions or a denominator is of little use when choosing.

</details>

## Is it worth it on this hardware?

With what we measured, the local models did give useful work on bounded tasks: small functions, a simple app or answers with prepared documents. The memory upgrade and the tuning improved that margin. The jump to an agent with a lot of input introduced waits and errors the short tests hadn't anticipated.

To choose on another machine I'd first look at a task of my own: does it finish correctly, how long does the first answer take, and how much memory does it leave free? If the goal is an immediate chat, five minutes of input can rule out the setup even if it generates fast afterward. If it can take slow tasks, you still need to check the result before giving it write permissions.

In my setup there was one real answer through Telegram and an open compression problem. The next test will be a single small task, with the success criteria decided in advance, repeated several times; then checking whether the configured summarizer ever gets used. That would let me decide whether to keep the bot for that specific use.

*Cover photo: [Alexandre Debiève on Unsplash](https://unsplash.com/photos/macro-photography-of-black-circuit-board-FO7JIlwjOtU), under the [Unsplash license](https://unsplash.com/license). Stock hardware photo; it isn't my server.*
