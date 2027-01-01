# Karthik Parameshwara

**48 pull requests merged into other projects since October 2026**, including [Zed](https://github.com/zed-industries/zed), [t3code](https://github.com/pingdotgg/t3code), [huggingface.js](https://github.com/huggingface/huggingface.js), [fasteval](https://github.com/intuit/fasteval), [Haystack](https://github.com/deepset-ai/haystack), [assistant-ui](https://github.com/assistant-ui/assistant-ui), [Arize Phoenix](https://github.com/Arize-ai/phoenix), [jiff](https://github.com/BurntSushi/jiff) and [Kiri](https://github.com/libracoder/kiri).

I write Rust libraries that ship to Python and JavaScript from a single core, and developer tools that run in the browser. Full-stack software engineer, backend-leaning, based in Bengaluru.

**Try something in your browser:** [query a CSV with SQL](https://blinkql.karthik.nz) · [work out an SLA deadline](https://workclock.karthik.nz/playground/) · [find a date's fiscal quarter](https://fiscalclock.karthik.nz/playground/)

## Maintaining

### <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/bellrope-dark.svg"><img src="https://raw.githubusercontent.com/Karthik-beta/bellrope/HEAD/docs/design/mark.svg" width="29" height="29" align="absmiddle" alt=""></picture>&nbsp;[Bellrope](https://github.com/Karthik-beta/bellrope): an open-source on-call pager

Messages the right people one by one on Telegram until someone answers. Rust on Cloudflare Workers. In testing, before its first release.

### <img src="https://raw.githubusercontent.com/Karthik-beta/Blinkql/HEAD/brand/icon/blinkql-icon.svg" width="29" height="29" align="absmiddle" alt="">&nbsp;[Blinkql](https://github.com/Karthik-beta/Blinkql): SQL on your local files, in the browser

Open a CSV, Excel, Parquet, JSON, DuckDB or SQLite file and query it with SQL in milliseconds. The engine runs inside the tab, so your files never leave your machine: no account, no server, no upload. Every performance change is benchmarked and published.

<a href="https://blinkql.karthik.nz">
<!-- <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Karthik-beta/Blinkql/main/docs/screenshots/workbench-dark.png">
  <img src="https://raw.githubusercontent.com/Karthik-beta/Blinkql/main/docs/screenshots/workbench-light.png" alt="The Blinkql workbench: tables in the sidebar, a SQL query in the editor and its results in the grid below" width="720">
</picture> -->
</a>

TypeScript, React, DuckDB-WASM, Apache Arrow · [Try it](https://blinkql.karthik.nz) · [Case study](https://karthik.nz/work/blinkql) · [Good first issues](https://github.com/Karthik-beta/Blinkql/issues?q=is%3Aopen+label%3A%22good+first+issue%22)

It's built in the open, with a public [roadmap](https://github.com/Karthik-beta/Blinkql/wiki/Roadmap-and-Milestones) and a [contributing guide](https://github.com/Karthik-beta/Blinkql/blob/main/CONTRIBUTING.md). I review PRs quickly.

### <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/workclock-dark.svg"><img src="https://raw.githubusercontent.com/Karthik-beta/workclock/HEAD/website/assets/mark.svg" width="29" height="29" align="absmiddle" alt=""></picture>&nbsp;[workclock](https://github.com/Karthik-beta/workclock): business-time arithmetic for Rust, Python and JavaScript

Working hours, SLAs, shifts, holidays and time zones, computed by one Rust core and published to all three ecosystems. A maintained replacement for `businesstimedelta`, with a compatibility layer.

[![crates.io](https://img.shields.io/crates/v/workclock?label=crates.io)](https://crates.io/crates/workclock) [![PyPI](https://img.shields.io/pypi/v/workclock?label=PyPI)](https://pypi.org/project/workclock/) [![npm](https://img.shields.io/npm/v/workclock?label=npm)](https://www.npmjs.com/package/workclock)

```sh
cargo add workclock jiff   # or: pip install workclock / npm i workclock
```

Also in the works, not released yet: a [Polars plugin](https://github.com/Karthik-beta/workclock-polars), [Airflow timetables](https://github.com/Karthik-beta/workclock-airflow), a [DuckDB extension](https://github.com/Karthik-beta/workclock-duckdb), an [MCP server](https://github.com/Karthik-beta/workclock-mcp), and [Go](https://github.com/Karthik-beta/workclock-go) and [PHP](https://github.com/Karthik-beta/workclock-php) bindings.

Rust, PyO3, WebAssembly, TypeScript · [Docs](https://workclock.karthik.nz/docs/) · [Playground](https://workclock.karthik.nz/playground/) · [Case study](https://karthik.nz/work/workclock)

### <img src="https://raw.githubusercontent.com/Karthik-beta/fiscalclock/HEAD/assets/brand/icons/icon-tile.svg" width="29" height="29" align="absmiddle" alt="">&nbsp;[fiscalclock](https://github.com/Karthik-beta/fiscalclock): fiscal calendars from a JSON definition

Describe a fiscal calendar (4-4-5 week patterns, 52/53-week years, fixed-date years) and get the fiscal year, quarter, period and week of any date. The Rust, Python and JavaScript packages are checked against shared conformance vectors and must return identical output.

[![crates.io](https://img.shields.io/crates/v/fiscalclock?label=crates.io)](https://crates.io/crates/fiscalclock) [![PyPI](https://img.shields.io/pypi/v/fiscalclock?label=PyPI)](https://pypi.org/project/fiscalclock/) [![npm](https://img.shields.io/npm/v/fiscalclock?label=npm)](https://www.npmjs.com/package/fiscalclock)

Rust, PyO3, WebAssembly, TypeScript · [Docs](https://fiscalclock.karthik.nz)

## Upstream

I fix things in the tools I use. Some highlights:

- <img src="https://github.com/zed-industries.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[Zed](https://github.com/zed-industries/zed/pull/67827):** opening a folder with `Zed.exe` on Windows no longer changes the saved CLI open behavior.
- <img src="https://github.com/pingdotgg.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[t3code](https://github.com/pingdotgg/t3code/pull/63899):** searching the command palette for "merge request" or "mr" now finds the link commands.
- <img src="https://github.com/huggingface.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[huggingface.js](https://github.com/huggingface/huggingface.js/pull/2799):** added the Intel Core 14th Generation i9, i5 and i3 to the hardware list.
- <img src="https://github.com/intuit.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[fasteval](https://github.com/intuit/fasteval/pull/55):** tools expected more than once are now scored correctly in the tool call accuracy and tool sequence metrics.
- <img src="https://github.com/deepset-ai.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[Haystack](https://github.com/deepset-ai/haystack/pulls?q=is%3Apr+author%3AKarthik-beta+is%3Amerged):** input validation for `InMemoryDocumentStore` and `SASEvaluator`, and `MSGToDocument` handling files without a path.
- <img src="https://github.com/assistant-ui.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[assistant-ui](https://github.com/assistant-ui/assistant-ui/pulls?q=is%3Apr+author%3AKarthik-beta+is%3Amerged):** 12 merged PRs, including run and thread state recovery in the Python backend and API reference fixes in the docs.
- <img src="https://raw.githubusercontent.com/shaongitbd/doory/HEAD/frontend/public/icons/icon-192.png" width="18" height="18" align="absmiddle" alt="">&nbsp;**[doory](https://github.com/shaongitbd/doory/pulls?q=is%3Apr+author%3AKarthik-beta+is%3Amerged):** 11 merged PRs in an open-source Canva alternative, mostly cropping, layers and brand kits.
- **[jiff](https://github.com/BurntSushi/jiff/pull/788):** comparison and hash traits for the Diesel nullable wrapper types.
- <img src="https://raw.githubusercontent.com/libracoder/kiri/HEAD/brand/icon/kiri-app-icon.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;**[Kiri](https://github.com/libracoder/kiri/pulls?q=is%3Apr+author%3AKarthik-beta+is%3Amerged):** `docker load` accepts gzip-compressed archives, and the Logs tab no longer restyles every line for each new one.
- <img src="https://github.com/Arize-ai.png?size=36" width="18" height="18" align="absmiddle" alt="">&nbsp;**[Arize Phoenix](https://github.com/Arize-ai/phoenix/pull/17512):** the annotation config table shows each config's optimization direction.

[All my pull requests to other projects](https://github.com/search?q=author%3AKarthik-beta+is%3Apr+-user%3AKarthik-beta&type=pullrequests)

## Shipped

- <img src="https://raw.githubusercontent.com/Karthik-beta/Aria/HEAD/site/icons/favicon-default.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;**[Aria](https://github.com/Karthik-beta/Aria) (Pivotr):** the asset and inventory modules of a modular B2B ERP, built from data model to deployment. The Asset Management module went through 12 customer deployments. TypeScript, NestJS, tRPC, Prisma, PostgreSQL. [Case study](https://karthik.nz/work/aria)
- <img src="https://raw.githubusercontent.com/Karthik-beta/AI-Job-Resume-Matcher/HEAD/docs/brand/mark.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;**[Job Matcher](https://github.com/Karthik-beta/AI-Job-Resume-Matcher):** a self-hosted tool that watches job boards and scores each listing against a resume with an LLM, with queued, idempotent, budget-aware runs. TypeScript, Bun, Effect, BullMQ. [Case study](https://karthik.nz/work/job-matcher)

I co-founded Pivotr and built core modules of its ERP, with 30+ customer deployments across two companies.

**Stack:** TypeScript, Node.js, NestJS, Next.js, React, PostgreSQL, Docker, Rust, Python.

## Get in touch

**Available now** for roles in Bengaluru or remote in India.

<img src="https://karthik.nz/icon.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;[karthik.nz](https://karthik.nz) · [Resume](https://karthik.nz/resume) · [karthikparam10@gmail.com](mailto:karthikparam10@gmail.com) · [LinkedIn](https://www.linkedin.com/in/karthik-paramesh)
