# NAHIAN AKHTAR

**Systems, Protocol and QA Automation Engineer** | New York, NY | [Portfolio and Interactive Studio](https://nahianakhtar.github.io/)

I build Model Context Protocol (MCP) servers, exact-cent SQLite reconciliation pipelines, webhook automation bridges, and Rust or C11 runtimes. Before focusing on independent systems work, I spent six years in software quality assurance on payment and reservation systems at JetBlue Airways and AAA in New York. Every repository ships under the MIT license with offline test suites, strict schema checks, and green CI gates.

## Open Source Client Proof Repositories

| Repository | Stack | Core Scope | Offline Verification |
| :--- | :--- | :--- | :--- |
| [`agent-flight-recorder`](https://github.com/nahianakhtar/agent-flight-recorder) | Python 3.12, MCP `2025-11-25` | Tamper-evident flight recorder with Lamport logical clocks, binary SHA-256 Merkle proofs, Wagner-Fischer trace replay, tool-poisoning audit, and Shannon-entropy OPSEC scrubbing | `mypy --strict`, `ruff`, `11` `pytest` checks + `v1.0.0` (CI green) |
| [otlp-llm-cost-profiler-rs](https://github.com/nahianakhtar/otlp-llm-cost-profiler-rs) | Rust 2021, OpenTelemetry OTLP JSON | Exact picodollar LLM spend, `p50`/`p95`/`p99` tail latency, prompt-cache savings, and CI budget gates | `cargo test` + Python OTLP round-trip + `v0.1.1` binaries (CI green) |
| [mcp-billing-firewall](https://github.com/nahianakhtar/mcp-billing-firewall) | Python 3.12, MCP `2025-11-25`, SQLite WAL | Zero-dependency MCP security proxy blocking prompt injection and SSRF, atomic `HTTP 402` metering, Stripe/Polar webhooks, and SHA-256 audit chains | `mypy --strict`, `ruff`, 12-thread race `pytest` + `v1.0.0` (CI green) |
| [accounting-tax-doc-verifier](https://github.com/nahianakhtar/accounting-tax-doc-verifier) | Python 3.12, MCP `2025-11-25`, Vercel | 2026 IRS Form 1099-NEC (`$2,000` federal vs `$600` state and legal) verifier, 128-bit micro-dollar math, `24%` W-9 backup withholding, and SHA-256 Merkle proofs | `mypy --strict`, `ruff`, `pytest` + `v1.0.0` (CI green) |
| [invoice-audit-mcp-saas](https://github.com/nahianakhtar/invoice-audit-mcp-saas) | Python 3.12, MCP `2025-11-25`, SQLite WAL | Metered 128-bit micro-dollar invoice REST API and Streamable HTTP MCP server with `HTTP 402`, Stripe HMAC webhooks, Merkle proofs, and GitHub Action | Offline `pytest`, `ruff` + `v1.0.0` release (CI green) |
| [mcp-moe-hybrid-sdk](https://github.com/nahianakhtar/mcp-moe-hybrid-sdk) | Python 3.10+, SQLite FTS5, OAuth 2.1 | MCP `2025-11-25` Streamable HTTP server, OAuth 2.1 PKCE metadata, hybrid BM25 + cosine RRF retrieval, token rate limits, and PII redaction | `42` offline `pytest` tests, `1.0000` Recall@1 (`v1.9.0`, CI green) |
| [mcp-automation-demo](https://github.com/nahianakhtar/mcp-automation-demo) | Python 3.12, `uv`, `mcp==2.3.0`, SQLite | CSV and SQLite invoice reconciliation CLI with fixed-point `Decimal` math, read-only database mode, explicit write gates, and JSONL audit logs | `77` offline `pytest` tests + stdio smoke checks (CI green) |
| [api-glue-mcp](https://github.com/nahianakhtar/api-glue-mcp) | TypeScript, Node 22 `node:sqlite`, MCP v2 | Idempotent webhook and API sync bridge with HMAC replay checks, HTTPS allowlists, SQLite WAL deduplication, and dead-letter queue replay | `8` offline `node --test` suites + `tsc` `0` errors (CI green) |

## Systems Runtimes and Verification Lab

| Repository | Stack | Measured Results |
| :--- | :--- | :--- |
| [polyglot-agent-runtime-rs](https://github.com/nahianakhtar/polyglot-agent-runtime-rs) | Rust 2021, ISO C11 FFI (`-Werror`) | `2.94M ops/s` 64B cache-aligned CRC32C ring buffer (`0.3819 µs` p95) and `38.01M obs/s` Jain-Chlamtac `P²` quantiles |
| [fullstack-rag-eval-studio](https://github.com/nahianakhtar/fullstack-rag-eval-studio) | TypeScript, Node 22 HTTP and SSE | `100%` faithfulness and Recall@2 across `120` evaluation cases at `7,623.5 cases/s` offline |
| [zero-to-code-systems-lab](https://github.com/nahianakhtar/zero-to-code-systems-lab) | ES5/SVG Web + C# x64 WebView2 | `100` first-principles CS and systems lessons offline with CPU/ALU simulators (`407 KB` portable zip) |

## Live Browser Workbenches and Technical Notes

Run Sparse Top-2 MoE routing, OAuth 2.1 RFC 9728 metadata checks, PKCE S256 verification, 128-bit Merkle ledger proofs, and compiled `wasm32` telemetry explorers directly in the browser without external API keys.

- **Portfolio and Protocol Studio**: [nahianakhtar.github.io](https://nahianakhtar.github.io/)
- **8 Interactive Workbenches**: [LLM Cost & Latency Profiler](https://nahianakhtar.github.io/demos/llm-cost-profiler/) | [MCP Billing Firewall](https://nahianakhtar.github.io/demos/mcp-firewall/) | [2026 Tax & 1099 Verifier](https://nahianakhtar.github.io/demos/tax-doc-verifier/) | [MoE + Hybrid RRF](https://nahianakhtar.github.io/demos/moe-rag/) | [128-Bit Ledger Merkle](https://nahianakhtar.github.io/demos/ledger-audit/) | [64B Rust Ring + DAG](https://nahianakhtar.github.io/demos/rust-ring-dag/) | [120-Case Guardrail Eval](https://nahianakhtar.github.io/demos/guardrail-automaton/) | [Per-Monitor V2 UIA DPI](https://nahianakhtar.github.io/demos/uia-metrology/)
- **4 Browser Calculators**: [GPU VRAM & KV Cost](https://nahianakhtar.github.io/tools/rag-vram-cost/) | [Freelance Net Tax & ACH](https://nahianakhtar.github.io/tools/freelance-net-tax/) | [Benford Invoice Auditor](https://nahianakhtar.github.io/tools/benford-invoice-audit/) | [Little's Law p95 Queue](https://nahianakhtar.github.io/tools/littles-law-throughput/)
- **4 Engineering Notes**: [Architecture Briefs](https://nahianakhtar.github.io/articles/)
- **Open Source Sponsorship**: [GitHub Sponsors](https://github.com/sponsors/nahianakhtar)

## Core Engineering Stack

- **Protocols and Security**: MCP (`stdio` and Streamable HTTP), JSON-RPC 2.0, OAuth 2.1 PKCE, HMAC-SHA256 webhooks, SSRF and secret redaction guards
- **Languages and Storage**: Python 3.12 (`uv`, `pytest`, `ruff`, `mypy --strict`), TypeScript, Node.js 22 (`node:sqlite`), Rust 2021, ISO C11, SQLite WAL and FTS5
- **Verification Discipline**: Read-only defaults, explicit write gates, exact integer-cent or `Decimal` financial math, Playwright and API test automation, GitHub Actions CI
