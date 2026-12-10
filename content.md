# Portfolio content (source of truth for index.html)

Edit this file first, then mirror changes into `index.html`.
Numbers come from the resume. The resume itself is not published on the site.

## Header

**Kassahun Sanayew** · Gainesville, FL
Software engineer and M.Eng student at UF. I build storage engines and real-time data systems, and I contribute to open-source database and CUDA libraries.

GitHub https://github.com/KassaSana · LinkedIn https://www.linkedin.com/in/kassahun-sanayew-a39164223/ · k.sanayew@ufl.edu

Theme: a normal portfolio with a light MapleStory and Wizard101 touch. Plain sections (Open source, Experience, Projects, Skills, Education). The game flavor is limited to a sky-blue header with clouds, a small pixel wizard by the name, pixel font on the name and dates, gold buttons, gold check marks on merged work, a green progress bar for the CCCL float128 work, and a grass strip with one slime in the footer. The pixel images are drawn in the page script.

## Open source (merged)

- NVIDIA stdexec #2383: MSVC miscompilation of `[[msvc::no_unique_address]]`, fixed, regression test added, reported to Microsoft
- NVIDIA CCCL #12253, #12308, #12398, #12567: `__float128` in eleven `cuda::std` functions; bit-exact against libquadmath on about 8 million inputs; nine more in review. Docs fix #12307
- DuckDB #27852: DISTINCT aggregates share a branch only with a matching ORDER BY
- DataFusion #25788, #25807: validate `execution.time_zone` at `SET` time; CLI respects `sql_parser.recursion_limit`

## Experience

**CVS Health**, Software Engineer Co-op (Aug 2026 to present): MarkLogic XQuery extracts to Java 21 plugins, filtering moved into aggregation pipelines; legacy Medicare benefits API rebuilt as a Spring Boot 4 service on ECS (3 MongoDB lookups, clear errors when the database is down); Spring Boot license service with batched `$in` query, JWT, IAM auth.
**CVS Health**, Software Engineer Intern (May to Aug 2026; Python, FastAPI, Flask, Azure OpenAI, MongoDB): chatbot backend over 3,300+ APIs with fixed query handlers and allow-list checks; improved an internal AI release-tracking tool (hybrid search for ticket and change-number lookups, guardrails, emergency-release flag); led a production deployment between another team and release management (change ticket, after-hours release with my lead).
**Amazon**, SDE Intern (May to Aug 2024): two Java REST APIs over DynamoDB rule graphs, saving an estimated 1 to 2 hours per test; one passing case per path, one failing case per condition.

## Projects

- Snapback (C++, React, TypeScript, SQLite): wait-free SPSC ring buffer, about 30 ns per push; UI reads use a published snapshot instead of the engine lock, p99 read latency 5.3 ms to 0.79 µs in a worst-case contention benchmark
- durablekv (C++20, POSIX): crash-safe LSM-tree KV store, kill -9 recovery tests
- ArbSync (Python asyncio, SQLite, React/TS): live order books for Gemini, Coinbase, Binance.US with arbitrage detection

Do not add: the old "p99 27µs" (from a retired benchmark) or a coverage % (not verified).

## Education

M.Eng, Computer Engineering · University of Florida · Aug 2025 to Dec 2026
B.S. Computer Science · University of Florida · Aug 2023 to Aug 2025
