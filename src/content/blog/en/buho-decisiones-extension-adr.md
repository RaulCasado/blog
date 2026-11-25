---
title: 'Búho de Decisiones: what it means to save an ADR properly'
description: 'A form that saved Markdown ended up needing concurrency tests, per-number reservations and decisions about partial failures. This is how my VS Code extension is evolving.'
pubDate: '2026-10-25'
heroImage: '../../../assets/blog/buho-notas-stock.webp'
heroImageAlt: 'Open notebook and pencil next to a laptop and a phone on a white table'
tags: ['web_development', 'devops']
lang: 'en'
updatedDate: '2026-11-26'
---

> **Update (November 26, 2026):** the `muere-con` cascade, undo replacement, the consistency scan, the Mermaid graph and the lifecycle CodeLens are implemented now. The sentences in this post that say those pieces are still pending describe how things stood in October. At the end there's a summary of what changed and what's still missing.

Two clicks on Save could end up with two different decisions using the same number. And if they also shared a title, one could overwrite the other without anyone noticing.

My VS Code extension only saved Markdown. That's why the bug was easy to underestimate: the form closed, the file existed, and everything looked fine.

The project is called **Búho de Decisiones**. It records technical decisions next to the code, saves notes, and takes you from a reference back to the document that explains a choice. While building it I've been working through questions with Claude Code that I needed to understand before moving on: why a queue didn't cover two windows, what `wx` reserves, or why we had to re-read after getting the lock.

This is the story of that save path and the tests that made it more precise. It's also the story of the next problem, still half integrated: what happens when a new decision replaces another one and several files have to change.

## What saving an architecture decision is for

An **ADR**, Architecture Decision Record, stores the context of a decision, the option chosen, the alternatives considered and their consequences. The code says what's being used; the document explains why it made sense to choose it and when it's worth revisiting.

In Búho each decision is a numbered Markdown file inside `.decisions/`. The form collects context, the decision made, alternatives and future intent, plus a title and a category. An example adapted from the project itself would be:

```md
---
id: 0003
categoria: arquitectura
fecha: 2026-10-17
status: decidido
titulo: Reservar el número antes de guardar
---

## Contexto
Dos guardados pueden calcular el mismo número y perder contenido.

## Decisión tomada
Reservar el ID con un archivo creado de forma exclusiva.

## Alternativas consideradas
Una cola en memoria no coordina dos procesos de extensión.

## Intención futura
Probar el recorrido completo con varios procesos y revisar
la colisión de números entre ramas de Git.
```

The block between `---` is the **frontmatter**, the metadata. Below it comes the text I can read and edit like any other Markdown. The example summarizes the real ADR for the reservation, it isn't a literal copy.

The files can be versioned next to the code, and they stay readable even if I stop using the extension some day. That format also invites editing them by hand, so I have to validate what I read and live with outside changes.

Once there are several decisions, other needs show up: knowing which ones still apply, which ones ask for review, and which document replaced an earlier one. Búho tries to bring those operations into the editor without adding a backend.

### The number is also used from code

The extension recognizes a reference like this, with a sample number:

```ts
// @adr 7
```

**CodeLens** is the VS Code feature that puts a link above a line. Búho looks up the decision and offers to open it, or warns that it can't find it. It also recognizes `@nota` and `@todo` to capture text as a note or a task.

That's why a duplicate ID hurts beyond folder order: `@adr 3` no longer identifies a single decision.

## The race between reading and writing

The save calculated the next number by reading the files and adding one to the maximum. Then it wrote the document:

```text
Leer nombres → calcular máximo + 1 → escribir Markdown
```

Between those operations there were several `await`s. While one read waits, another save can move forward. Two lines of JavaScript don't have to run at the same instant to interleave.

With `0001` and `0002` in the folder, the bug looked like this:

| Step | Save A | Save B |
| --- | --- | --- |
| 1 | Reads max 2 | |
| 2 | | Reads max 2 |
| 3 | Picks 3 | Picks 3 |
| 4 | Writes | Writes |

If the titles were different, you ended up with `0003-usar-docker.md` and `0003-usar-kafka.md`. If they were the same, the full name matched and one write could stomp on the other's content.

I asked Claude for an example of that race and then asked what changed between one process and two windows. Each window can have its own extension process, so a queue kept in one window's memory doesn't coordinate with the other.

Before touching anything I had to decide what to protect: **the number the names share**, along with the content of each file.

## The test had to check that both decisions survived

The test prepares two earlier documents and launches two saves without waiting for the first to finish. The snippet comes from the project's test and needs its simulated filesystem setup, so it can't be run on its own:

```ts
await Promise.all([
  saveDecision(buildDecision('Usar Docker', 'contexto A')),
  saveDecision(buildDecision('Usar Docker', 'contexto B'))
]);

expect(files.size).toBe(4);
const contents = [...files.values()].join('\n');
expect(contents).toContain('contexto A');
expect(contents).toContain('contexto B');
```

Success meant keeping both new contexts and both old documents. If it had only checked that the promise resolved, the loss would have gone unnoticed.

Another case uses different titles and expects different IDs. Between the two, both shapes of the bug were covered: overwriting and an ambiguous reference.

I also asked about `Promise.all`. With two sequential `await`s, A finishes before B starts and the test may not trigger any race. What matters here is overlapping asynchronous operations. The simulated filesystem yields execution at specific points with `setImmediate` and lets the other save move forward.

<details>
<summary>A miniature of the bug you can run without touching any files</summary>

This teaching example uses an in-memory `Map`. It represents two writes to the same destination, not the whole extension, and it doesn't use its code. Save it as `carrera.mjs` in a test folder and run it with `node carrera.mjs`:

```js
import assert from 'node:assert/strict';

const files = new Map([[1, 'anterior A'], [2, 'anterior B']]);
const tick = () => new Promise(resolve => setImmediate(resolve));

async function saveUnsafe(context) {
  const id = Math.max(...files.keys()) + 1;
  await tick();
  files.set(id, context);
}

await Promise.all([saveUnsafe('contexto A'), saveUnsafe('contexto B')]);

assert.equal(files.size, 4); // Falla: quedan 3; ambos eligieron el ID 3.
```

The assertion failing is the expected result. To cover this risk in your project, force the overlap in an isolated test and check that both entries survive. A sequential run that passes doesn't exercise the same case.

</details>

## Why we reserve the ID with another file

We chose to create a reservation as `.0003.lock` with Node's `wx` mode: create the file for writing, exclusively. If it already exists, Node returns `EEXIST`. The check and the creation happen as one indivisible operation on the local filesystem.

If we had applied the reservation only to the Markdown, we would have covered identical names. With different titles, both full names could be created without a collision. The reservation depends only on the ID.

These were the real alternatives:

| Option | Advantage | Limit for this problem |
| --- | --- | --- |
| Disable Save | Avoids the normal double click | Doesn't coordinate another window |
| In-memory queue | Orders saves from one process | Another window has another memory |
| Exclusive creation of the Markdown | Protects the same name | Two titles can share an ID |
| Reservation by ID | Shares one exclusion between writers | Depends on the filesystem and a common protocol |
| Hashed or dated IDs | Avoid part of the numeric collision | Change human references and existing files |

I implemented the reservation and also made Save disable itself when the form is submitted. I asked for that button defense to go into the ADR: it removes one cause of overlap, while the reservation keeps covering other possible callers.

Readable numbers were good for `@adr 7`. If the core requirement were coordinating distributed writes or independent branches, I'd have to rethink that identity before extending the local lock further.

## The part that was missing: re-reading once the lock is held

Getting the reservation still left a race:

1. B calculates that the next number is 3.
2. A reserves 3, writes the ADR and releases.
3. B now gets reservation 3, which is available again.
4. If B uses its old calculation, it repeats the number.

That's why **the folder is scanned again under the reservation**. It only writes if the candidate is still free. If it already appeared, it releases and retries with another one.

One test makes `0003` appear between the first read and the rescan, and expects a single new write in `0004`. Another forces twenty failed attempts and expects a clear error, without writing anything.

From all this I keep something more useful than "use a lock": you have to look at which piece of data may have gone stale even after you obtained it.

### Closing the file does not remove the reservation

`fs.promises.open` returns a **FileHandle**, an object that represents the open file. `close` releases that resource, but the file still exists. The reservation lasts until another operation deletes it.

I asked about that difference and about why `fs.promises.writeFile` with a path takes care of opening and closing, while keeping a FileHandle makes that my responsibility. The [Node API](https://nodejs.org/api/fs.html#filehandlewritefiledata-options) shows the usage with an explicit close.

The ADR write goes in a `try` with release in `finally`. The tests also look at errors: if the document was saved and then cleanup fails, the result must preserve that the save happened. If both fail, the write error is kept instead of being hidden by the release error.

Old reservations are cleaned by age, with a 60-second threshold. That compromise has a limit: age doesn't prove the owner is dead. If a live process gets paused and cleanup takes its reservation away, the protocol stops guaranteeing the exclusion we were after.

All writers have to respect the same reservation. The lock also doesn't coordinate a manual edit or an external operation that ignores it.

## What a mock, a fake and the real disk prove

I separated the logic that understands Markdown from file access and editor commands. That way I can test numbering and states without opening VS Code. The separation has a very concrete effect: I control what a read returns and check whether there should have been a write.

A **mock** replaces a dependency with controlled responses and lets you observe its calls. A **fake** implements a small version, like the in-memory files and reservations in the concurrent test.

In that fake, checking and adding the reservation happens without an `await` between the two steps. If I put another race in there, it would stop representing the property it's meant to simulate.

| Existing tests | What they check |
| --- | --- |
| Store with substituted dependencies | Numbering, format, transitions, errors and preserving the text |
| Overlapping saves with a fake | That the interleavings tested keep both contents and IDs |
| Primitives with real temporary directories | `wx` semantics, release and filesystem cleanup |

The disk test launches **20 attempts to get the same lock** and expects exactly one winner. That checks a property the fake takes for granted. It's still a single-process test: the full `saveDecision` path across real processes or windows is still missing.

In virtual workspaces that don't offer that local primitive, the extension warns and continues on a path without a reservation. It's a weaker guarantee, and it should stay visible to anyone using that environment.

## The manual test that opened another problem

Then I opened the editor with several project folders, a *multi-root* workspace. It asked me where to save three times: once on open and twice on create.

The initial refresh checked pending items, the save resolved the destination again, and the later refresh could ask once more. The store tests checked rules, but not the real user path.

I separated the **silent** resolution from the one that can open a picker. A background query may not know the folder yet; it should represent that state without opening a dialog or announcing zero pending items when it doesn't know.

I also passed the already resolved destination to the operations that needed it and remembered the choice for the session. The tests check that it gets reused, that cancelling doesn't fix it, and that it asks again if the folder stops belonging to the workspace.

There was a very specific case: two folders called `api`. The picker worked with labels and then looked for the first match by name, so it could pick the wrong one. The option started storing the full folder object, without rebuilding its identity from the visible text.

Here my questions about string, `Uri`, `WorkspaceFolder`, `.toString()` and `.fsPath` stopped being a discussion about types. They were about saving to the right project and telling a virtual resource apart from a local path. After the changes I did a manual test and confirmed that the picker asked when it should.

## Stryker forced a decision about broken documents

Vitest runs the tests you write. **Stryker deliberately changes small parts of the code** and reruns the tests to see if they catch the change. A surviving mutant can point to a missing check or an equivalent change that doesn't alter behavior.

An August commit documents an improvement in the store's mutation score, from 78.51% to 97.87%, and two functional decisions: warn about broken files that used to disappear from the listing, and detect duplicate IDs without destroying documents.

Those cases mattered because Markdown can be edited by hand. A file with an ADR name and broken frontmatter deserves a visible error; a copy with another name can stay out of the listing. And a state-change test checks that only the `status` line of the frontmatter is touched, even if the same text appears in another field.

The latest development logs show **222 tests passing**, lint and compilation clean, and 100% mutation in the scope analyzed. Those are results from that moment. The analysis focuses on store and utilities, it doesn't cover the whole interface. Also, [Stryker counts timeouts as detected mutants](https://stryker-mutator.io/docs/mutation-testing-elements/mutant-states-and-metrics/), and in those runs there was one.

The bug where the picker appeared three times explains that limit better than the percentage: I still had to open the extension and walk through the real action.

## When a decision stops being useful

Búho recognizes `decidido`, `pendiente-revisar`, `revisado`, `obsoleta` and `reemplazada`. A pending one is still in force, but needs review. An obsolete one no longer applies; a replaced one has a specific successor. Reviewing adds history to the document and keeps the earlier reasoning.

The allowed changes live in one shared table. Marking something obsolete asks for a reason, and reactivating sends the decision back to pending review. The interface helps fill things in properly, and the domain validates on its own to protect calls that don't go through the form.

There's a small edge that shows why: when updating a relationship, a value with a line break could introduce another field into the frontmatter. The tests reject those line breaks and check that the body stays intact. Declaring a TypeScript type doesn't validate a file written by hand.

### Linking decisions without inventing dependencies

The design uses `reemplaza-a`, `reemplazada-por` and `muere-con`. The last one states explicitly that a decision stops making sense when another one stops applying.

A fictional example from the design: decision 10 replaces 3, and 8 declares `muere-con: 0003`. The intent is to mark 3 as replaced by 10 and 8 as obsolete through the cascade. It doesn't remove any decision that only shares context with 3.

We chose a single replacement ID. Allowing lists widened the parser, the validations and the partial failures. The current parser works with simple `clave: valor` pairs, not the whole YAML syntax.

That example describes the agreed scope. The cascade isn't implemented yet.

## The next limit: create one file and fail while updating another

`planReplacement` and `applyReplacement` already exist. The first validates the target without writing anything, and its tests tell apart missing, broken, duplicate or incompatible state. The second can mark the target as replaced and add the corresponding pointer and section.

Applying reads the state again and, if it already changed, rejects the operation. Another change can still slip in between that read and the write: the two don't form an indivisible operation.

**The form and `saveDecision` still don't connect those helpers to complete the replacement.** Having the pieces and their tests doesn't close the user flow.

The full design will coordinate at least two documents. If the new ADR is saved and updating the old one fails, you're left with content created and a half-finished operation. That result needs a different message and recovery from the case where nothing was written.

We agreed on a **Plan** phase, read-only, to validate the set, and an **Apply** phase that writes file by file. We discarded a parallel JSON index because editable Markdown would become another source of truth to reconcile. We also discarded a custom rollback for this scope: undoing what was written needs more writes that can fail again. Git helps recover the history, but the extension still has to explain what happened.

That's why the consistency scan goes into the first version: it has to find missing pointers, incomplete relationships and cycles. Recovery and how to report it are still pending.

## What's missing for the first publishable version

When I closed this stage, the changes described were confirmed in Git. Creating decisions and notes, reviewing, opening references, reserving numbers on the local filesystem and remembering the folder per session already work. You can also mark a decision obsolete and bring it back, though without a cascade.

To complete the MVP, the minimum viable product we agreed on, these milestones are missing:

- Join creation, form and replacement, telling a partial save apart from a complete operation.
- Implement `muere-con`, protect the flow against cycles and allow undoing replacements.
- Add the replacement notice in CodeLens and the consistency scan.
- Test partial failures, the path across windows and keeping the form when something fails: today it closes even on error.

The visual graph, renumbering between branches and access from agents are future work. Two branches can still create their own `0003` separately: the local lock doesn't coordinate their histories or decide which ADR the references belong to after a merge. And note and state updates haven't gained mutual exclusion just by sharing helpers.

In a file-based tool, "saving properly" ends up including identity, keeping the text and clarity when something fails. What I take to another project is the method: write the interleaving, force it in a test and check the data that must survive. Then open the application and walk through the case the mock doesn't represent.

Búho's next change goes that way: the user has to be able to tell "my document was created" from "all the replacement updates finished." Until that flow and its tests are closed, the first version is still pending.

## Update: what changed after October

The first part of this post told how to save an ADR properly. This second part tells what happens when a decision stops being useful.

The `muere-con` cascade works now. A decision can declare that it stops making sense when another one stops applying. The system calculates the transitive closure, rejects cycles and writes a Plan before touching anything. If a node fails, it blocks its subtree but not its siblings, and returns `applied`, `failed` or `blocked` instead of a generic exception. There's no rollback: Git is better at undoing than a homemade WAL, and the operation is idempotent.

Undo replacement is there too. The state machine had a terminal state with no exit, `reemplazada`, and now it can go back to `pendiente-revisar`. The command clears the successor's back-pointer and restores the old one. If cleanup fails, restoration continues; if restoration fails, the old one stays as it was. Not every failure in an escape operation is fatal.

The consistency scan finds dangling pointers, missing or mismatched back-pointers, `muere-con` to a target that's already dead, cycles and malformed relationships. The Mermaid graph is generated from the same frontmatter: nodes by state, replacement edges, dotted `muere-con` edges, red nodes for what doesn't exist, a legend and a warnings section. It opens a native Markdown preview and doesn't write any file. It needs VS Code 1.121 or later to render Mermaid; on earlier versions you see the block as code.

CodeLens grew too. If a decision is replaced, it shows `⚠️ Reemplazada por 0010 →` and jumps to the successor. If it's obsolete, it warns and opens the reason. If a read fails, only that reference shows an error; the rest stays alive. Before, one unreadable file turned off every link in the document.

And `@nota` stopped duplicating. The `✅ Nota guardada` was session-only; after reloading VS Code, the lens offered to save again. The solution wasn't persisting the lens state, it was making `saveNote` idempotent: it looks for the exact line inside the day's section and doesn't repeat it. The guarantee lives in the store, not in the interface.

The numbers: from 222 tests to 409. The mutation score is still 100% in `src/store/**` and `src/utils/**`, with 130 of 130 mutants killed in the graph and 5 timeouts that Stryker counts as detected. `workspaceFs`, `commands`, `providers` and `views` stay out of mutation and are tested by hand with F5. It's not "the whole project at 100%", it's the scope that makes sense to mutate.

### What I learned from this second part

**The size of the `try/catch` decides the size of the failure.** Isolating per reference turns a total failure into a local warning.

**Cache invalidation is part of the feature.** If a lens depends on a per-document cache, creating a new decision doesn't change the text and the lens goes stale. You have to fire `onDidChangeCodeLenses` after every command.

**UI state is sugar; the guarantee goes in the store.** The `✅` can disappear on reload. The note doesn't duplicate because the store knows about it.

**Every terminal state needs a way out.** And the way out has to decide which failure is fatal and which is only a warning.

**"Pure domain" is a hypothesis you check with `grep`.** The MCP plan assumed that `store/` could be imported in a separate Node process. `grep` said 29 uses of `vscode.Uri`, 2 `joinPath` and a `workspaceFs` that mixes choosing a folder with doing I/O. That's where the transport options and the stdio decision with ports and adapters came from.

### What's still missing

The MCP server is designed, not implemented. ADR 0006 chooses stdio, a separate process, ports and adapters, `FileRef` as a string with a URI, and hand-written JSON-RPC, no SDK. The estimate was about 10 or 11 hours. There's no code, no `AGENTS.md` and no Node adapter. The sentence that sums up the decision is this: a prompt is a suggestion; a tool is a guarantee.

Renumbering between branches, the lock for `notas.md`, mutual exclusion in `markAsReviewed`, the test across real processes and publishing to the Marketplace are missing too. The extension is still at 0.0.1.

When the MCP exists, there'll be a third part. Until then, the replacement flow is closed: a decision isn't deleted, it's replaced, and the system reports what happened even when it could only write half of it.

*Cover photo: [JESHOOTS.COM on Unsplash](https://unsplash.com/photos/an-open-empty-notebook-on-a-white-desk-next-to-an-iphone-and-a-macbook-pUAM5hPaCRI), under the [Unsplash license](https://unsplash.com/license). Stock photo about note-taking; it's not a screenshot of Búho.*
