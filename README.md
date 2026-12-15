### Trevor J. Romack

**I design, build, and verify data and AI systems.**

I'm in Chicago and work in healthcare data, where most of the job is getting messy files from one organization into another organization's systems and proving nothing broke on the way. Outside of that I build my own tools, usually because some public dataset or file format is harder to use than it should be.

**[tjromack.com](https://tjromack.com)** · [Case studies](https://tjromack.com/work/) · [LinkedIn](https://www.linkedin.com/in/tjromack/) · [Email](mailto:tjromack@gmail.com)

---

#### What I like working on

**Messy public data.** Files that are published, important, and painful to use.
- [clear-pricer](https://github.com/tjromack/clear-pricer): hospital price files and the national provider registry, cleaned into something you can query
- [x12-validator](https://github.com/tjromack/x12-validator): finds exactly where a healthcare claim file breaks its format
- [open311-pipeline](https://github.com/tjromack/open311-pipeline): a year of Chicago 311 requests, and how long they really take to close

**Checking whether AI is right.** A fluent answer and a correct one look the same until something checks.
- [spancheck](https://github.com/tjromack/spancheck): tests whether an AI system's citations support what it said
- [pub-benchmark](https://github.com/tjromack/pub-benchmark): when the answer isn't in the document, does the model say so?
- [filing-delta](https://github.com/tjromack/filing-delta): what a company added, dropped, or reworded between SEC filings

**AI tools with limits built in.** Cite the source or decline, and leave the decision to a person.
- [project-suver](https://github.com/tjromack/project-suver): document tools that quote your own file or abstain ([live demo](https://suver-demo.onrender.com), slow to wake)
- [payment-integrity-reviewer](https://github.com/tjromack/payment-integrity-reviewer): rules flag a claim, a model explains the flag, a human decides
- [biomed-evidence-mcp](https://github.com/tjromack/biomed-evidence-mcp) and [clear-pricer-mcp](https://github.com/tjromack/clear-pricer-mcp): clinical, drug, and price data an AI assistant can query

#### How I work

- **Decide what "correct" means first**, then build the check next to the thing it checks.
- **Publish the misses.** Each case study says what broke and what the project doesn't prove.
- **Make it runnable.** If you can't try it from a fresh clone, it isn't finished.
- **Build with AI, verify without trusting it.** I use Claude Code heavily. The tests, audits, and decision logs are how I know what it produced is right.

Mostly Python, SQL, and TypeScript, with DuckDB, Postgres, dbt, and Airflow underneath.

If you work with any of this data, or one of these tools is nearly what you need, I'd like to hear about it.
