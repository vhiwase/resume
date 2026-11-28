# Vaibhav Hiwase

Lead Palantir Foundry & AIP Engineer — Ontology, Pipelines, AIP Agents, RAG/OAG

Nagpur, India · Open to relocation · [(+91) 8999382164](tel:+918999382164) · [hiwase.vaibhav@gmail.com](mailto:hiwase.vaibhav@gmail.com) · [linkedin.com/in/vaibhav-hiwase](https://www.linkedin.com/in/vaibhav-hiwase)

---

## Professional Summary

Palantir Foundry & AIP engineer with 8+ years in data and AI engineering. As Lead AI/ML Engineer and Platform Admin at Aptia Group, own two production AIP solutions end to end: an employee benefits copilot on AIP Agent Studio and AIP Logic, grounded with RAG and Ontology-Augmented Generation (OAG), and a document-verification decision workflow on Automate, plus the AIP Evals suites and pipelines behind them. Strong in Python, PySpark, SQL and data modelling, and work directly with non-technical business users. Before Foundry: 7 years of LLM, RAG, document AI and data pipelines on AWS, Azure and Databricks.

---

## Technical Skills

- **Palantir AIP:** RAG and Ontology-Augmented Generation (OAG), AIP Agent Studio (copilots), AIP Logic (intent routing, decision support), AIP Evals, Automate (workflow automation), Foundry ML (models, inference), AI FDE
- **Foundry Ontology & Apps:** Ontology design and data modelling (object, link and action types, interfaces, function-backed actions), Functions (Python/TypeScript), Workshop, Slate, Contour, Fusion Sheets, OSDK, Developer Console, Compass API
- **Foundry Data & DevOps:** Pipeline Builder, Code Repositories & Workspaces (Python/PySpark transforms), Data Connection (batch, streaming, CDC), Media Sets, Restricted Views & Markings, Global Branching, Marketplace, multi-environment releases
- **Data Engineering:** Python (advanced), PySpark, SQL, Spark, Polars, DuckDB, Pandas, Delta Lake, Databricks, Unity Catalog, incremental ETL and transformations, schema evolution, data quality and reconciliation, lineage and governance
- **GenAI & LLM:** OpenAI, Claude, Gemini, Llama, vLLM, LangChain, LlamaIndex, embeddings, vector search (FAISS, Pinecone, Weaviate, Chroma), agentic workflows, MCP, tool calling, guardrails, hallucination mitigation, prompt optimisation, cost tracking
- **LLM Evaluation:** LLM-as-a-judge, judge–expert alignment, critique shadowing, eval datasets, regression testing, release gates
- **Cloud, MLOps & Databases:** AWS (SQS, Step Functions, S3), Azure (AKS, ML Studio, Functions, Key Vault, APIM), Kubernetes, Docker, KEDA, Redis, PostgreSQL, MySQL, MLflow, Arize Phoenix, Git, GitHub Actions, OAuth 2.0 / OpenID Connect
- **ML & Document AI:** PyTorch, Scikit-learn, Sentence Transformers, Azure Form Recognizer, Azure Custom Vision, Mask R-CNN
- **Domains:** employee benefits, payroll and KYC document verification, federal government contracting, insurance risk (research)

---

## Experience

### Lead AI/ML Engineer — Palantir Foundry & AIP
**[Innovecture](https://www.innovect.com/)** (Client: **[Aptia Group](https://www.aptia-group.com/)**) · Remote, India · December 2025 – Present

*Global IT consulting and AI services firm; client Aptia Group is a US and UK benefits and pensions administrator.*

- Built and own a production benefits assistant on **Agent Studio** and **AIP Logic**, replacing manual lookups with deterministic (canned) **Ontology** answers for plans, coverage, dependents and ID cards, and **RAG** for non-deterministic questions.
- Implemented **response guardrails** in **Agent Studio** and **AIP Logic** that escalate legal, medical, tax and financial advice requests to human agents, and validate every answer against the employee's plan data before it is sent.
- Built **AIP Evals** regression suites using **LLM-as-a-judge** to score AIP Logic and Agent Studio outputs on hallucination, boundary respect, completeness and helpfulness, keeping every suite above 90% before release.
- Calibrated the judges against domain experts with **critique shadowing** (Hamel Husain's method) to ~90% agreement, using test cases designed across user, persona, feature and query complexity.
- Developed dependent eligibility and life event verification (**DEV/LEV**) entirely in **Automate**: LLM checks flag missing details, name mismatches and failed rules in uploaded documents and send unclear cases to a manual review process.
- Built **Workshop modules** and **dashboards** with **business KPIs** on live assistant and DEV/LEV data (usage, issues, acceptance rate, thumbs-up/down feedback, failed checks), used in sprints to fix LLM logic gaps and prioritise features.
- Designed the **Ontology** data model for both products and rebuilt Salesforce, Postgres, Pendo and S3 feeds as **incremental Python pipelines**.
- As **Platform Admin**, own end-to-end releases and **L3 support**, packaging pipelines as **Foundry Marketplace** products for one-click installs. Built a one-click **environment health check** that replaced hours of manual pre-release checks.

### Technical Lead — ML & AI
**[TechnoMile](https://technomile.com/)** · Remote, India · Sept 2023 – Nov 2025

*SaaS company building an AI-native CRM, contract management and compliance platform for US government contractors.*

- Built the LLM extraction engine for TechnoMile's **Contract Lifecycle Management** and **Pre-Award** products (**OpenAI, Claude, Llama**), raising CLIN accuracy on federal contracts from **58% to 90%** across 7 contract domains.
- Shipped contract question-answering with **RAG**, chunking and embedding documents into a **FAISS/Chroma** vector store so answers are grounded in retrieved text rather than model memory.
- Built Pre-Award **Copilot** features that extract clauses, deliverables and risk indicators from government solicitations, plus **Model Context Protocol (MCP)** agents that answer plain-language questions from internal APIs and databases.
- Split a monolithic extraction service into four CLIN, Clause, Section and Form services orchestrated with **AWS Step Functions**, cutting CLIN processing time **40%** (370s to 220s) with parallel chunk handling.
- Built QA tooling that scores each extracted field against ground truth and boxes its source location in the PDF, so reviewers catch invented fields. Tracked models with **MLflow** and **Arize Phoenix**.

### Senior Consultant
**[Celebal Technologies](https://celebaltech.com/)** · Remote, India · Sept 2021 – Aug 2023

*Data engineering, AI and cloud consulting firm serving enterprise clients.*

- Led payslip forgery detection for a payroll client (**85.23%** accuracy) with **Azure Form Recognizer** and tamper checks.
- Built key-information extraction for KYC documents and receipts at **94%+** accuracy, and payslip classification and blur detection models on **Azure Custom Vision** at **90.87%** and **95.72%** accuracy.
- Architected a secure serving platform on **Redis, AKS, Docker, Azure API Management, Key Vault and OAuth 2.0**, with queue workers autoscaled by **KEDA**, cutting processing time **10x**.
- Partnered with **Microsoft** on a forecasting platform for energy portfolio management, adding training-loss monitoring across **DeepMC, TFT, N-BEATS and TCN** models with pipelines on **Azure ML Studio** and **Azure Functions**.
- Fine-tuned a Spanish sentence-embedding model on Walmart Mexico catalog data on **Databricks**, adding **FLAN-T5** keyword generation and **FAISS** search to improve ad recommendations, validated against add-to-cart data.

### Machine Learning Engineer
**[Konverge.AI](https://konverge.ai/)** · India · Aug 2018 – Aug 2021

*AI and data engineering consulting firm building custom AI solutions for enterprises.*

- Led a team of **10** on solution architecture and work breakdown for Smart Content Extraction.
- Built data ingestion APIs with **Airbyte** connectors for the WEAV Core libraries.
- Built eKYC components that match faces across video frames and read identity cards with OCR.

---

## Education

**Master of Technology, Computer Science and Engineering** — [RCOEM](https://www.rknec.edu/), Nagpur, India · Aug 2016 – Aug 2018

**Bachelor of Engineering, Information Technology** — [SVPCET](https://www.stvincentngp.edu.in/), Nagpur, India · Aug 2012 – Aug 2016

---

## Publications

- [Dimensionality Reduction for Improving the Performance of Risk Calculation Using Machine Learning Algorithms](http://helix.dnares.in/2018/09/07/dimensionality-reduction-for-improving-the-performance-of-risk-calculation-using-machine-learning-algorithms/), HELIX, 2018
- [Review on Application of Data Mining in Life Insurance](https://www.sciencepubco.com/index.php/ijet/article/view/20035), International Journal of Engineering & Technology, 2018

## Certifications, Achievements & Languages

- **Certifications:** [Statistical Learning, StanfordOnline](https://courses.edx.org/certificates/b51d9b57b98e40238921a7430ad46f73) · OAuth 2.0 · Docker · [Data Science](https://www.udemy.com/certificate/UC-FCRNNE54/)
- **Achievements:** [Microsoft AI/ML competition (2022)](https://www.credly.com/badges/02d6cb29-e29e-44cc-8823-3533df0c423f?source=linked_in_profile) · [Artificial Intelligence and Machine Learning Workathon (2021)](https://www.credly.com/badges/74f831f7-aa06-4aa5-8a63-40e27ff0048c?source=linked_in_profile)
- **Languages:** English (C1 Advanced, professional working proficiency)
