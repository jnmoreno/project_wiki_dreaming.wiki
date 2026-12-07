Anyone who has built a generative AI application knows the usual routine: split documents into chunks, generate embeddings, store everything in a vector database, and hope similarity search brings the right pieces when a user asks a question.

This model works up to a point, although it hits an uncomfortable limit: **AI suffers from structural amnesia.**

With every new question, the model has to "rediscover" and stitch knowledge together from scratch. Nothing builds up over time. Adding five separate notes during the week about the same topic only leaves five isolated fragments waiting for someone to ask, without the system connecting the dots on its own.

I decided to move past theory over the last few days and get hands-on to test a different approach, inspired by two ideas gaining momentum: the **LLM-Wiki** pattern (proposed by Andrej Karpathy) and the **Dreaming** cycle (introduced by Anthropic for long-running agents).

The question that guided this experiment was direct: **what if, instead of splitting texts into vectors, the AI itself acted as an editor that organizes, connects, and reviews Markdown files while it "sleeps"?**

---

### What was built in practice

I set aside vector databases and complex infrastructure. I created a modular system in pure Python, focused on readability and transparency, where all memory lives in folders and text files that you can open directly in VS Code or Obsidian:

* **The original drawer (`raw/`):** Every piece of material that enters is kept untouched in this directory. The AI never modifies these files, preserving an immutable source of truth.
* **The living Wiki (`wiki/`):** Whenever new text arrives, the model reads the content, decides whether to create a new page or enrich an existing one, creates links between topics (`[[like-this]]`), and cites exactly where each piece of information came from. An index (`index.md`) and a logbook (`log.md`) keep the map always up to date.
* **The "Sleep" cycle (`Dreaming`):** Inspired by how our brain consolidates memories during rest, this process runs in the background. The agent rereads the entire wiki, removes duplicate information, resolves contradictions between old and recent notes, and checks that no link points to nowhere.
* **The X-ray panel (`Observability`):** A dedicated monitor measures the time of each operation, actual token usage, the percentage of pages saved during queries, and runs a non-AI audit to ensure the structural integrity of the graph.

---

### The test: feeding and operating memory step by step

I chose a technical domain I know well to observe how the system would react in daily use: **Software Quality Engineering**.

I ran the full workflow by switching between the main console operations throughout the experiment:

1. **Initial batch load (`Ingest all files from the 'input/' folder`):** I started by dropping six complete documents into the input folder covering quality fundamentals, testing techniques and strategy, metrics, automation, and DORA Metrics. I triggered batch ingestion to build the foundation of the knowledge base, when the AI read each file in sequence, created the first topic pages, and cleared the input folder.
2. **Quick notes throughout the day (`Type/paste a quick note manually`):** After the initial load, I began feeding the memory bit by bit, pasting new concepts paragraph by paragraph about **Quality as Risk Management** and *Risk-Based Testing*. I even included repeated notes on purpose to see if the base would turn into a mess.
3. **Inspecting the mental map (`View current Wiki summary`):** After each round of manual ingestion, I opened the current summary (`index.md`) via the console to watch in real time how the agent reorganized page descriptions and integrated new topics without blowing up the number of files.
4. **Cleanup and consolidation (`Run Dreaming cycle`):** With several fragmented notes and duplicates added to the base, I triggered the *Dreaming* cycle outside query hours. The agent scanned the whole wiki, merged redundant sections about risk management, and validated the `[[wikilinks]]` between pages.
5. **Cross-topic queries (`Ask the Wiki a question`):** Finally, I began questioning the consolidated base — first with direct questions about risk management, and then asking for cross-topic summaries, such as the relationship between *Risk-Based Testing*, *DORA Metrics*, and *Defect Escape Rate*.

---

### What the numbers (and practice) showed

Watching the execution in the terminal brought revealing results:

1. **The AI learned to "extend, not duplicate":** I inserted 12 different sources (totaling about 19 KB of raw text), including 6 standalone notes. Avoiding the pattern of creating 12 scattered files, the agent consolidated everything into just **7 well-structured topic pages**. When receiving a paragraph about *Risk-Based Testing*, the system realized on its own that the topic belonged to the `qualidade_de_software.md` page, wove the text inside it, and updated the index.
2. **Knowledge gained a network topology:** When extracting the full graph of connections generated between `raw/` and `wiki/`, an organic structure emerged with **20 `[[wikilinks]]` across the 7 pages** and **88 explicit citations** pointing to the 12 original sources. Pages like **Test Automation** and **DORA Metrics** naturally took on the role of central navigation *hubs*, while **Software Quality** grew to 7.6 KB, acting as a major distributor of concepts with 11 links pointing to 6 different destinations.


![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/ogatqtcuql6fecyyzmw5.png)

*Topology of the compiled memory after the experiment: 7 topic pages connected by 20 wikilinks and backed by 88 citations to the 12 original notes in `raw/`.*

3. **Less reading, faster answers:** In the queries run afterward, the agent checked `index.md` first and opened only the strictly necessary files. On average, the system **saved 74.3% of base reading**. Direct questions required opening only 1 of the 7 pages (86% savings, answering in 2 seconds); when cross-referencing *Risk-Based Testing* with *DORA Metrics* and *Defect Escape Rate*, the agent read 3 pages and delivered a complete summary with all sources cited in 2.35 seconds.
4. **The cost of organization pays off at query time:** Each ingestion used between 7,300 and 9,500 tokens, reflecting the effort of reading and cross-referencing. Once the knowledge was compiled, each query dropped to around **2,471 tokens**. The cognitive effort happens once on entry and generates speed and savings across all future questions.
5. **Nightly cleanup works:** The *Dreaming* cycle spotted the repeated notes I had inserted, merged the redundant parts, and connected pages that were previously isolated.

---

### What stays from this experience

Building this prototype changed the way I look at memory in AI agents. The most tiring part of maintaining a knowledge base — updating links, summarizing, connecting old ideas with new ones, and cleaning up what became outdated — is the exact work humans give up on, while an LLM performs this maintenance without complaining.

Even though this was a small-scale experiment, the observed numbers already prove the model's efficiency, and the sense of effectiveness tends to be even greater when applied at large scale. Replacing cold vector search with a living Markdown wiki, cared for by periodic review cycles, not only saves tokens in living, constantly evolving domains: it makes AI reasoning transparent, auditable, and much closer to how we organize our own ideas.

All the source code, architecture diagrams, and complete results of this experiment are available in the repository: [github.com/jnmoreno/project_wiki_dreaming](https://github.com/jnmoreno/project_wiki_dreaming).

---

### References and inspirations for this experiment

| Source | What it proposes | Where it shows up here |
| --- | --- | --- |
| **[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)**, by Andrej Karpathy | Instead of running RAG over raw documents on every query, an LLM incrementally builds and maintains a persistent, interlinked Markdown wiki: immutable raw sources, an LLM-owned wiki, and the operations *ingest*, *query*, and *lint*. | The `raw/` $\rightarrow$ `wiki/` split, ingestion that extends existing pages, `[[wikilinks]]`, source citations, index-guided queries, and deterministic *lint*. |
| **[Dreams — Claude Platform Docs](https://platform.claude.com/docs/pt-BR/managed-agents/dreams)** (Anthropic) | An asynchronous job that reviews an agent's memory store and past sessions, merges duplicates, replaces stale or contradicted entries with the latest value, and surfaces new insights. | The *Dreaming* cycle: resolving contradictions (keeping the latest fact), merging duplicate pages/sections, and fixing links. |
| **[Memory and dreaming for self-learning agents](https://www.youtube.com/watch?v=99b3135c404c)** (Anthropic, video) | Memory as a primitive for agents that keep learning over long horizons, and *dreaming* as an out-of-band batch process that finds patterns in recent sessions and updates memory. | The idea of consolidation as a separate maintenance step, running outside the ingest and query flow.
