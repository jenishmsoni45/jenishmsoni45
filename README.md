# Jenish Soni

Computer Science co-op student at Toronto Metropolitan University, graduating August 2028.
I build backend systems, and I care most about what happens when things go wrong:
retries, duplicates, crashes and overload.

I'm a software engineer intern on the Enterprise AI team at Foresters Financial.
Before that I interned at TD Bank and Compugen.

## Projects

- **[job-queue](https://github.com/jenishmsoni45/job-queue)** (Go, Postgres): a multi-tenant durable job queue. When one tenant sends
  100x its normal traffic, the others' p99 wait stays under 400 ms. Under FIFO it reaches 160 s
  or more.
- **[tally](https://github.com/jenishmsoni45/tally)** (Java, Spring Boot, Kafka): a double-entry ledger where a retried request moves
  money once. 1,800 transfers/s at p99 under 50 ms, tested through database cuts, a Kafka
  outage and `kill -9`.
- **[vaultline](https://github.com/jenishmsoni45/vaultline)** (Rust): a CLI that injects secrets from an encrypted vault into a process
  at run time, with a written threat model and 45 CPU-hours of fuzzing.
- **[risk-engine](https://github.com/jenishmsoni45/risk-engine)** (Python, Redis, Kafka): an allow/hold/block decision engine over a
  ledger's event stream. p99 of 6 ms at 800 decisions/s.
- **[eval-harness](https://github.com/jenishmsoni45/eval-harness)** (Python, Docker, Inspect): an
  evaluation harness for coding agents, with 20 sandboxed bug-fix tasks, hidden-test grading and
  cheat detection. Checked with scripted agents whose true success rates are known: all 107
  cheating attempts were flagged, with no false flags in 360 honest ones.
- **[Jira-Triage-Agent](https://github.com/jenishmsoni45/Jira-Triage-Agent)** (Java, Spring Boot, MCP):
  an MCP server that triages issues and finds near-duplicates with MinHash/LSH. On 50,000
  synthetic issues, tuning cut the index's memory by 39% and still found 99.4% of similar pairs
  in separate 1,000-issue tests. It runs on bundled sample issues, not a live Jira.

## Tools

Java, Python, Go, Rust, SQL · PostgreSQL, Kafka, Redis · Docker, Kubernetes, Terraform, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/jenishsoni/) · [jenishsoni.com](https://jenishsoni.com)
