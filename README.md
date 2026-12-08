Searched research paper LLM log anomaly detection root cause analysis Drain LogGPT RCACopilot arXiv

Searched research paper Socratic LLM coding tutor DSA time complexity feedback arXiv

Searched research paper LLM SQL query optimization index recommendation execution plan arXiv

Searched research paper AI Japanese language learning multimodal speech JLPT LLM tutor arXiv

Searched research paper IoT telemetry anomaly detection cloud serverless LLM explanation arXiv



Based on recent \*\*arXiv, EuroSys, and database/AI systems research papers\*\*, here is a research-backed breakdown of \*\*what already exists\*\*, the \*\*gaps in current systems\*\*, and the \*\*unique, professional system you can propose\*\* for each of the 5 ideas—all engineered to run \*\*nearly free on your AWS Student Credits\*\* (100% serverless, zero expensive GPU servers).



\---



\### 1. \*\*LogLens AI\*\* — Cloud Log \& Incident Root-Cause Agent \*(Developer Tool)\*



\* \*\*Existing Models \& Research:\*\*

&#x20; \* \*\*Drain\*\* (fixed-depth tree log parser): Converts messy raw logs into structured templates.

&#x20; \* \*\*LogGPT\*\* (\*arXiv\*): Uses LLMs for zero-shot log anomaly detection instead of training old LSTM models like DeepLog.

&#x20; \* \*\*RCACopilot\*\* (\*EuroSys / arXiv\*): Microsoft's LLM on-call assistant that aggregates cloud telemetry to predict root causes.

\* \*\*Research Gap:\*\* Existing papers either burn massive LLM tokens feeding raw noisy logs directly, or require enterprise-scale Microsoft/Kubernetes telemetry pipelines that solo devs and small teams can't use.

\* \*\*Your Proposed System \& Unique Features:\*\*

&#x20; 1. \*\*Drain-Style Log Compression Pre-Processor (in Lambda):\*\* Deduplicate and template raw logs \*before\* calling the LLM—cutting token costs by \~80% (huge engineering talking point for judges!).

&#x20; 2. \*\*Causal Fault-Timeline Graph (UI):\*\* Instead of a wall of text, render a visual timeline showing \*Trigger Event → Cascading Failure → Root Cause\* (uses your OS + CN\&NP + UI skills).

&#x20; 3. \*\*Actionable Fix + Severity Triage:\*\* Auto-generates a copy-paste code/config patch and assigns a P1–P4 incident severity badge, saved to an incident history dashboard.

\* \*\*AWS Student-Credit Stack:\*\* \*\*AWS Amplify\*\* (React UI) + \*\*API Gateway \& Lambda\*\* (log template parser + agent) + \*\*Amazon Bedrock\*\* (Nova Lite / Claude Haiku, pay-per-token) + \*\*S3\*\* (raw log files) + \*\*DynamoDB\*\* (incident history) + \*\*SNS\*\* (critical alert email).



\---



\### 2. \*\*AlgoPulse\*\* — Socratic DSA \& Complexity Interview Coach \*(AI Agent)\*



\* \*\*Existing Models \& Research:\*\*

&#x20; \* \*\*TreeInstruct\*\* (\*arXiv:2406.11709\*): Uses a hierarchical question tree to probe a student's debugging logic instead of fixing code directly.

&#x20; \* \*\*"Teaching an LLM Tutor to Withhold the Answer"\*\* (\*arXiv\*): Proves plain system prompts ("be Socratic") fail under pressure; introduces a \*\*deterministic supervisor + help ladder\*\* to strip leaked solution code.

&#x20; \* \*\*Complexity-Aware Code Feedback\*\* (\*arXiv:2505.23953\*): Connects structural code complexity metrics (nested loops, cyclomatic complexity) with iterative LLM guidance.

\* \*\*Research Gap:\*\* Standard AI coding assistants immediately "answer-dump" the optimal $O(N)$ solution, ruining interview preparation and failing to validate \*why\* a student's code is slow.

\* \*\*Your Proposed System \& Unique Features:\*\*

&#x20; 1. \*\*4-Rung Socratic "Help Ladder" Guardrail:\*\* A deterministic backend state machine (in Lambda) that tracks how stuck the user is (Rung 1: Edge-case question → Rung 2: Data structure hint → Rung 3: Complexity bottleneck → Rung 4: Pseudocode) and \*\*blocks full code leaks\*\*.

&#x20; 2. \*\*AST / Static Complexity Bottleneck Highlighter:\*\* Parse the user's Java/Python/JS code to highlight the exact nested loop or redundant scan causing $O(N^2)$ before the AI asks: \*"What happens when $N = 10^5$ here?"\* (directly showcases your DSA 1 \& 2 + AOOP skills).

&#x20; 3. \*\*Amazon-Style Interview Scorecard:\*\* Generates a structured rubric (Problem Solving, Time/Space Complexity, Edge Cases, Code Cleanliness) saved as a shareable report.

\* \*\*AWS Student-Credit Stack:\*\* \*\*AWS Amplify\*\* (Monaco code editor UI) + \*\*API Gateway \& Lambda\*\* (state machine + AST analyzer + Bedrock caller) + \*\*Amazon Bedrock\*\* + \*\*DynamoDB\*\* (user session state \& scorecards) + \*\*S3\*\* (exported PDF/JSON reports).



\---



\### 3. \*\*QueryForge AI\*\* — Visual SQL \& Execution Plan Optimizer \*(Developer Tool / DBMS)\*



\* \*\*Existing Models \& Research:\*\*

&#x20; \* \*\*LLM-PM\*\* (\*arXiv:2506.05853\*): Training-free query optimization using execution plan embeddings and similarity voting.

&#x20; \* \*\*LLMOpt \& LLM4Hint\*\* (\*arXiv\*): Uses LLMs to recommend join orders, scan methods, and optimizer hints.

&#x20; \* \*\*LLMIdxAdvis\*\* (\*2025\*) \& \*\*LLM-Driven Index Tuning\*\* (\*arXiv:2603.09181\*): Evaluates LLMs for automated index recommendation, noting that \*\*LLM guesses must be verified with real execution feedback\*\* because pure cost estimates can be wrong.

\* \*\*Research Gap:\*\* Pure LLM SQL rewriters hallucinate indexes that don't actually speed up queries because they never verify against a real database execution plan (`EXPLAIN`).

\* \*\*Your Proposed System \& Unique Features:\*\*

&#x20; 1. \*\*Real `EXPLAIN` Execution-Feedback Loop:\*\* Run the user's query against a lightweight sandbox DB, capture the actual `EXPLAIN` plan (Seq Scan vs. Index Scan, cost, rows), feed \*that\* into the LLM, and \*\*verify\*\* the optimized query's new plan before showing it!

&#x20; 2. \*\*Interactive Visual Query Plan Tree \& ER Graph:\*\* Render the SQL execution tree visually in React, lighting up expensive Full Table Scans or Nested Loops in red (uses your DBMS + UI Engineering skills).

&#x20; 3. \*\*Safe Index-Impact Estimator:\*\* Recommends exact `CREATE INDEX` statements while warning about write-overhead trade-offs.

\* \*\*AWS Student-Credit Stack:\*\* \*\*AWS Amplify\*\* (visual UI) + \*\*API Gateway \& Lambda\*\* (SQLite/DuckDB in-memory sandbox inside Lambda for \*\*$0 database cost\*\*, or Free-Tier RDS PostgreSQL) + \*\*Amazon Bedrock\*\* + \*\*DynamoDB\*\* (saved optimization workspaces).



\---



\### 4. \*\*NihonLens\*\* — Multimodal JLPT \& Speaking Coach \*(Unique Niche AI App)\*



\* \*\*Existing Models \& Research:\*\*

&#x20; \* \*\*J-Moshi\*\* (\*arXiv\*): Full-duplex Japanese spoken dialogue model capturing natural turn-taking and conversational nuance.

&#x20; \* \*\*ASR-LLM with Generative Error Correction (GER)\*\* (\*arXiv:2408.16180\*): Benchmarks using LLMs to correct Japanese speech recognition errors and learner grammar mistakes.

&#x20; \* \*\*JLPT-Aligned Mobile Conversational Tutors\*\* (\*ResearchGate/arXiv\*): Tracks learner "conversation depth" and JLPT grammar progression over time.

\* \*\*Research Gap:\*\* General chatbots ignore \*\*Japanese politeness registers\*\* (\*Keigo\* / polite \*Desu-Masu\* vs. casual form) and rarely combine native audio, grammar correction, and JLPT-level vocabulary tracking in one loop.

\* \*\*Your Proposed System \& Unique Features:\*\*

&#x20; 1. \*\*Politeness Register (Keigo/Casual) Meter:\*\* Scores every user sentence on whether it matches the scenario (e.g., talking to a boss vs. a friend at a café) and rewrites it into natural Japanese.

&#x20; 2. \*\*Native Japanese Voice Loop with AWS Native AI:\*\* Uses \*\*Amazon Polly\*\* (native Japanese neural voices like \*Kazuha/Takumi\*) for listening + browser speech/Amazon Transcribe for speaking practice, with Generative Error Correction explaining \*why\* a particle (`は` vs `が`) was wrong.

&#x20; 3. \*\*JLPT N5/N4 Auto-Flashcard \& Kanji Breakdown:\*\* Automatically extracts weak vocabulary/grammar from each roleplay conversation into a spaced-repetition deck.

\* \*\*AWS Student-Credit Stack:\*\* \*\*AWS Amplify\*\* + \*\*API Gateway \& Lambda\*\* + \*\*Amazon Polly\*\* (Free Tier: 1M neural chars/month!) + \*\*Amazon Bedrock\*\* + \*\*S3\*\* (cached audio clips) + \*\*DynamoDB\*\* (JLPT progress \& flashcards).



\---



\### 5. \*\*EdgeGuard\*\* — Serverless IoT Telemetry \& Explainable AI (XAI) Alerting \*(IoT + Cloud + ML)\*



\* \*\*Existing Models \& Research:\*\*

&#x20; \* \*\*IoT-LLM\*\* (\*Patterns / arXiv\*): Enhances LLM reasoning directly on real-world multivariate sensor/telemetry streams.

&#x20; \* \*\*Adaptive \& Explainable AI Agents for Critical IoT\*\* (\*arXiv:2510.03859\*): Combines lightweight anomaly detection with LLM contextual reasoning to explain messy sensor failures in human terms.

&#x20; \* \*\*Silent Failures in Stateless Serverless Systems\*\* (\*arXiv\*): Highlights detecting anomalies in event-driven serverless pipelines without heavy always-on servers.

\* \*\*Research Gap:\*\* Traditional ML detectors (Isolation Forest, Z-score) only output a black-box number ("Anomaly Score: 0.94") without telling operators \*what broke\* or \*what to check first\*.

\* \*\*Your Proposed System \& Unique Features:\*\*

&#x20; 1. \*\*Two-Tier Edge-Cloud Detection (Cost-Optimized):\*\* Tier 1 runs a fast statistical/ML detector (Z-score / Isolation Forest in Lambda) on every incoming sensor packet (\*\*\\$0 LLM cost\*\*). Tier 2 triggers the LLM \*\*only when an anomaly fires\*\* to explain the root cause.

&#x20; 2. \*\*Built-In Live Sensor Simulator \& Fault Injector:\*\* Since judges test via browser, include a control panel where anyone can click \*"Inject Voltage Spike"\* or \*"Simulate Cooling Failure"\* and watch the live chart, anomaly alert, and AI diagnosis fire in real time!

&#x20; 3. \*\*Automated Runbook \& SNS Alerting:\*\* Sends a plain-English incident email via Amazon SNS with recommended mitigation steps.

\* \*\*AWS Student-Credit Stack:\*\* \*\*AWS Amplify\*\* (real-time dashboard) + \*\*API Gateway / AWS IoT Core\*\* + \*\*AWS Lambda\*\* (Tier-1 ML + Tier-2 Bedrock XAI) + \*\*DynamoDB\*\* (time-series telemetry) + \*\*Amazon SNS\*\* (instant alerts).



\---



\### Quick Comparison for Your Decision



| Idea | Uniqueness | Resume / Amazon SDE Signal | 4-Day Solo Feasibility | Student Credit Cost (4 Days) |

| :--- | :---: | :---: | :---: | :---: |

| \*\*1. LogLens AI\*\* | High | \*\*Highest\*\* (AIOps + Serverless) | High | \*\*< \\$2\*\* |

| \*\*2. AlgoPulse\*\* | High | \*\*Very High\*\* (DSA + Guardrails) | \*\*Highest\*\* | \*\*< \\$2\*\* |

| \*\*3. QueryForge AI\*\* | Very High | \*\*Very High\*\* (DBMS + Systems) | High | \*\*< \\$1\*\* |

| \*\*4. NihonLens\*\* | \*\*Highest\*\* | High (Multimodal AWS Polly) | High | \*\*< \\$2\*\* |

| \*\*5. EdgeGuard\*\* | High | High (IoT + ML + Cloud) | Medium-High | \*\*< \\$2\*\* |



> \*\*AWS Student Credits Golden Rule:\*\* Stick to \*\*serverless pay-per-use services\*\* (Amplify, API Gateway, Lambda, DynamoDB On-Demand, S3, Polly, and Bedrock with lightweight models like \*\*Amazon Nova Lite\*\* or \*\*Claude 3.5 Haiku\*\*). Avoid leaving EC2/RDS/SageMaker instances running 24/7, and your entire hackathon will cost under \\$2 of your credits!



Which \*\*one\*\* of these 5 proposed systems feels like \*your\* signature project? Pick your favorite (or tell me if you want to tweak any feature), and next we will finalize your \*\*official Project Title, System Architecture Diagram, and 9-Day Prep + 4-Day Build Plan\*\*.

