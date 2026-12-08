### AI application engineering, measured

I build AI features where the model reads, explains and picks a next step, and ordinary code calculates, checks permissions and makes the decision. Each project starts from targets written before the first evaluation run. Its README reports the numbers, including the ones that missed.

**What every project shares**

- **The model never calculates.** Python computes money, tax, ratios and SQL results. The model reads documents, writes queries over a fixed set of views, and explains the result.
- **Every claim is checked before the user sees it.** Quotes must appear in the source, cited articles must be in force on the date asked about, and every number must match the query result. Sentences that fail are removed.
- **Permissions live on the server.** The customer or tenant comes from a token or a database login, never from tool arguments or model output.
- **Evaluation decides changes.** Each change is re-run on the same question set and compared with the previous run, including cost and latency.

---

#### [Wallet Support Agent](https://github.com/ihsanfarabi/wallet-support-agent) · tool calling over MCP

A support agent for e-wallet customers that investigates failed transfers and requests refunds. The backend decides whether to credit the balance or escalate to staff.

- The tools are exposed over **authenticated MCP (Streamable HTTP)**. The customer comes from the bearer token, not from tool arguments, and the agent can also be used from Claude Code.
- **70 of 72** evaluation conversations passed over MCP, and **12 of 12** access-control and prompt-injection runs passed.
- [Interactive replay in the browser](https://ihsanfarabi.github.io/wallet-support-agent/refund-replay.html), no API key needed.

Python · FastAPI · MCP · OpenRouter tool calling · React · SQLite

#### [Loan Review Agent](https://github.com/ihsanfarabi/loan-review-agent) · LangGraph workflow with human approval

Reviews synthetic Indonesian unsecured-loan applications from payslips and a bank statement. It auto-approves clean small loans and sends everything else to an analyst with a memo. It never declines on its own.

- Over 96 runs: **99.8%** of critical fields exactly right, **60 of 60** planted discrepancies caught, **0** wrong auto-approvals and **0 of 36** false flags.
- State is saved in SQLite, so after a crash the workflow resumes where it stopped. Tests check that it never disburses twice or pays twice for a model answer it already stored, and that a second click on the same decision gets a 409.
- After tracing every node and model call with OpenTelemetry, extraction was parallelized and median time to a decision fell from 32.1 s to 16.4 s. The p95 is still above the 30 s goal, and the README explains why.

Python · LangGraph · FastAPI · OpenTelemetry · OpenRouter structured output · Docker

#### [PPh 21 Assistant](https://github.com/ihsanfarabi/pph21-assistant) · RAG with dated rules on Azure

Answers Indonesian payroll tax questions with the rules in force in the month asked about, and cites the articles. The rules changed on 1 January 2024, so the same salary can have a different deduction a month apart.

- Retrieval filters articles by effective date before searching. Without the filter, **38 of 90** search results did not apply to the month asked about.
- Deductions were correct to the rupiah on **9 of 9** questions. Rule answers scored 13 of 14 on development questions and 7 of 10 on new ones, short of the 90% target, and the README shows the failures.
- RAG changes are compared with a full-context baseline by a judge calibrated against human labels.

Python · FastAPI · Azure OpenAI · Azure AI Search · OpenRouter judge

#### [Sales Analytics Agent](https://github.com/ihsanfarabi/sales-analytics-agent) · multi-tenant Text-to-SQL on PostgreSQL

Small business owners ask sales questions in Indonesian. The agent writes one SQL query over verified metric views and shows the table behind every number.

- Tenant isolation is enforced by PostgreSQL. Each tenant has its own read-only login, row-level security keys on that login, and the views run with the caller's rights. A SQLGlot guard checks every query before it runs.
- On 80 questions run three times each, querying metric views answered **219 of 219** numeric questions correctly, compared with 132 of 219 when querying raw tables, at under a fifth of the cost.
- Ambiguous questions got a clarifying question in **39 of 39** runs.

Python · PostgreSQL 17 · SQLGlot · FastAPI · OpenTelemetry · Docker Compose

#### [IDX Report Analyst](https://github.com/ihsanfarabi/idx-report-analyst) · multi-agent vs single-agent reading of annual reports

Answers Indonesian questions about Indonesia Stock Exchange annual reports. Every claim links to a PDF page, a consolidated XBRL fact, or a calculation from those sources. It is a reading aid, not investment advice.

- The same question can run with a lead agent and parallel readers or with one reader, under the same tools and token budget, so the two designs are compared directly.
- Python checks every quotation against the page and every number against its sources. Calculations use Decimal values resolved from evidence IDs.
- The evaluation judge matched human labels on **19 of 20** development examples. Of 16 recorded fixture runs, only 3 passed the graders, and the README explains why. Performance on real issuers is not measured yet.

Python · LangGraph · FastAPI · BM25 · OpenTelemetry and Jaeger · SQLite · Docker

---

**Stack across projects** · Python 3.14 · FastAPI · PostgreSQL · SQLite · LangGraph · MCP · Azure OpenAI · Azure AI Search · OpenRouter · OpenTelemetry and Jaeger · Docker · GitHub Actions · pytest · React
