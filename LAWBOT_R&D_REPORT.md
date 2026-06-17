# LawBot Sri Lanka - Comprehensive R&D Report
### A Legal Information Chatbot for Sri Lankan Citizens
**Date:** March 2026 | **Version:** 1.0

---

## Table of Contents

1. [Similar/Existing Projects](#1-similar-or-existing-projects)
2. [Recommended Tech Stack](#2-recommended-tech-stack)
3. [Data Sources for Sri Lankan Laws](#3-data-sources-for-sri-lankan-laws)
4. [Can an LLM Give Accurate Legal Answers?](#4-can-an-llm-give-accurate-legal-answers)
5. [Legal Liability for Wrong Answers](#5-legal-liability-if-the-bot-gives-wrong-answers)
6. [Can You Legally Create This Product?](#6-can-you-legally-create-this-product)
7. [Scaling from CV Project to Production](#7-scaling-from-cv-project-to-production)
8. [How to Involve Your Law Student Friend](#8-how-to-involve-your-law-student-friend)
9. [Real Projects, GitHub Repos & References](#9-real-projects-github-repos--references)
10. [Concepts to Master Before Building](#10-concepts-to-master-before-building)

---

## 1. Similar or Existing Projects

### Key Finding: No established AI chatbot for Sri Lankan law exists. This is a genuine gap.

### 1.1 Sri Lankan Legal Tech Landscape

| Project/Organization | What It Does | Status |
|---|---|---|
| **LegalDojo** | Sri Lankan legal education platform | Active, but not AI chatbot |
| **LawNet (lawnet.gov.lk)** | Government legal database - legislation & case law | Active, main data source |
| **Legal Aid Commission** | Government body providing free legal assistance | Active, manual/human service |
| **ICTA e-Government** | General government digitization initiatives | Ongoing |
| **University Research (Colombo/Moratuwa/SLIIT/IIT)** | Academic NLP/AI research | Various papers published |

**Bottom line:** There is NO AI-powered legal chatbot specifically for Sri Lankan law. You would be the first.

### 1.2 Global Legal Chatbots (Inspiration & Learning)

| Project | Country | What It Does | Key Lesson |
|---|---|---|---|
| **DoNotPay** | USA | "Robot lawyer" for parking tickets, subscriptions, small claims | Settled with FTC for $193K for overclaiming. DON'T call your bot a "lawyer" |
| **ROSS Intelligence** | USA | AI legal research tool (shut down 2021) | Was sued by Thomson Reuters over data usage |
| **Harvey AI** | USA | Legal AI for law firms (backed by OpenAI) | Enterprise-focused, $2B+ valuation |
| **Casetext / CoCounsel** | USA | AI legal research, acquired by Thomson Reuters | RAG-based, strong citation system |
| **JusticeBot** | Canada | Free chatbot for landlord-tenant disputes | **Most similar to your project** - focuses on making law accessible |
| **Nyaaya** | India | Plain-language explanations of Indian law | **Best model for LawBot** - similar common law system |
| **Ailira** | Australia | AI legal assistant for tax and business | Australia-specific, paid service |
| **LegalKart/Vakilsearch** | India | Legal services platforms with AI features | Indian legal tech ecosystem |

### 1.3 Most Relevant Models for Your LawBot

**JusticeBot (Canada):** Built by Cyberjustice Laboratory at University of Montreal. Helps self-represented litigants understand their rights in landlord-tenant disputes. Uses decision trees + NLP. Open source research.

**Nyaaya (India):** Explains Indian law in plain language. India's legal system (common law, codified statutes) is very similar to Sri Lanka's. Great UX reference.

---

## 2. Recommended Tech Stack

### 2.1 For Personal/CV Project ($0/month)

```
+----------------------------------------------------------+
|                    ARCHITECTURE                           |
+----------------------------------------------------------+
|                                                          |
|  User --> Next.js (Vercel) --> API Route /api/chat       |
|               |                      |                    |
|               |                1. Embed user query        |
|               |                2. Search pgvector          |
|               |                3. Build prompt + context   |
|               |                4. Stream LLM response      |
|               |                      |                    |
|               |                Supabase                    |
|               |                (PostgreSQL + pgvector)     |
|               |                - Law chunks + embeddings   |
|               |                - Chat history              |
|               |                - User accounts             |
|               v                                          |
|          Chat UI (React + shadcn/ui)                     |
|          Streaming response display                      |
+----------------------------------------------------------+
```

| Component | Choice | Why |
|---|---|---|
| **Frontend + Backend** | Next.js 14+ (App Router) | Full-stack in one codebase, free deployment on Vercel |
| **UI Components** | shadcn/ui + Tailwind CSS | Beautiful, accessible, free |
| **LLM** | Google Gemini 2.0 Flash | Most generous free tier (15 RPM, 1M TPM, 1500 RPD) |
| **RAG Framework** | Manual RAG or LangChain.js | Keep it simple for learning |
| **Vector Database** | Supabase pgvector | Free tier, combines DB + vectors in one |
| **Main Database** | Supabase PostgreSQL | Free tier: 500MB, built-in auth |
| **File Storage** | Supabase Storage | For legal PDFs |
| **Deployment** | Vercel (free) | Auto-deploy from GitHub |
| **Embeddings** | Gemini embeddings (free) | Or sentence-transformers locally |
| **Monthly Cost** | **$0** | Everything on free tiers |

### 2.2 For Production Version ($50-150/month)

| Component | Choice | Why |
|---|---|---|
| **Frontend** | Next.js on Vercel Pro ($20/mo) | Better limits, edge functions |
| **Backend** | Python / FastAPI on Cloud Run | Full Python AI ecosystem |
| **LLM** | GPT-4o-mini (primary) + Claude Haiku (fallback) | Best quality-to-cost ratio |
| **RAG Framework** | LlamaIndex (Python) | Superior document structuring for legal texts |
| **Vector Database** | Pinecone serverless or Qdrant Cloud | Scales automatically |
| **Embeddings** | OpenAI text-embedding-3-small ($0.02/1M tokens) | Industry standard quality |
| **Main Database** | Supabase Pro ($25/mo) | Or AWS RDS PostgreSQL |
| **Caching** | Redis (Upstash) | Cache common legal queries, save LLM costs |
| **Monitoring** | Langfuse (open source) | Track LLM costs and quality |
| **Monthly Cost** | **$50-150** | Depending on usage |

### 2.3 LLM Provider Comparison

| Provider | Model | Cost (per 1M tokens) | Context Window | Best For |
|---|---|---|---|---|
| Google | Gemini 2.0 Flash | **FREE** (generous limits) | 1M tokens | **Student project (start here)** |
| OpenAI | GPT-4o-mini | $0.15 input / $0.60 output | 128K | **Best budget paid option** |
| OpenAI | GPT-4o | $2.50 input / $10 output | 128K | Complex legal reasoning |
| Anthropic | Claude Haiku | $0.80 input / $4 output | 200K | Good budget + large context |
| Anthropic | Claude Sonnet | $3 input / $15 output | 200K | **Fewest hallucinations** |

**Key decision: RAG vs Fine-tuning**

| | RAG (Recommended) | Fine-tuning |
|---|---|---|
| Cost | Low (just API calls) | High ($25+/1M training tokens) |
| Accuracy | High (answers from real documents) | Risk of hallucination |
| Updatability | Easy (add new documents) | Requires retraining |
| Citations | Built-in (cite source chunks) | Difficult |
| **Verdict** | **Use this for LawBot** | Maybe later for response style |

---

## 3. Data Sources for Sri Lankan Laws

### 3.1 Primary Sources (Start Here)

| Source | URL | What's Available | Format | Scraping Difficulty |
|---|---|---|---|---|
| **CommonLII/AsianLII** | `commonlii.org/lk/` | Legislation + case law | Clean HTML | **Easy - Start here** |
| **LawNet Sri Lanka** | `lawnet.gov.lk` | Most comprehensive consolidated laws | HTML + PDF | Medium (may need registration) |
| **Parliament of Sri Lanka** | `parliament.lk/en/acts-of-parliament` | All acts by year | PDF | Medium (some scanned PDFs) |
| **Government Gazette** | `documents.gov.lk/en/gazette.php` | All new legislation | PDF | Medium-High |
| **Supreme Court** | `supremecourt.lk` | Selected judgments | HTML + PDF | Low-Medium |

### 3.2 Specialized Sources

| Source | URL | Covers |
|---|---|---|
| **ILO NATLEX** | `ilo.org/dyn/natlex` | Sri Lankan labour laws (well structured) |
| **FAOLEX** | `fao.org/faolex` | Agriculture, food, environment laws |
| **SriLankaLaw.lk** | `srilankalaw.lk` | Legislation collection, case summaries |
| **Legal Aid Commission** | `legalaid.gov.lk` | Simplified legal guides |
| **Bar Association (BASL)** | `basl.lk` | Legal updates |

### 3.3 Priority Acts to Include First

**Criminal Law (Critical):**
- Penal Code (Ordinance No. 2 of 1883) - covers theft, cheating, assault, murder
- Code of Criminal Procedure Act (No. 15 of 1979)
- Evidence Ordinance (No. 14 of 1895)
- Computer Crimes Act (No. 24 of 2007)

**Consumer Protection (Critical - covers your examples):**
- Consumer Affairs Authority Act (No. 9 of 2003)
- Sale of Goods Ordinance (Chapter 82)

**Constitutional/Fundamental Rights (Critical):**
- Constitution of Sri Lanka (1978) - especially Chapter III (Articles 10-17)

**Employment Law (High Priority):**
- Shop and Office Employees Act (No. 19 of 1954)
- Workmen's Compensation Ordinance
- Industrial Disputes Act (No. 43 of 1950)

**Family Law (High Priority - Complex due to multi-legal system):**
- General Marriage Ordinance (Chapter 19)
- Kandyan Marriage and Divorce Act (Chapter 113)
- Muslim Marriage and Divorce Act (Chapter 114)
- Maintenance Act (No. 37 of 1999)

**Other Important:**
- Motor Traffic Act (No. 14 of 1951)
- Prevention of Domestic Violence Act (No. 34 of 2005)
- Right to Information Act (No. 12 of 2016)
- Personal Data Protection Act (No. 9 of 2022)
- Rent Act (No. 7 of 1972)

### 3.4 Your Specific Examples - Relevant Laws

#### Bus Conductor Not Returning Balance
- **Penal Code Section 388** - Dishonest Misappropriation of Property (up to 2 years imprisonment)
- **Penal Code Section 366** - Theft
- **Penal Code Section 403** - Cheating
- **Consumer Affairs Authority Act, Section 18** - Unfair trade practices
- **National Transport Commission Act (No. 37 of 1991)** - Bus fare regulation
- **Where to complain:** NTC Hotline: **1955** | Consumer Affairs: **1977**

#### Shops Charging Extra "Refrigerator Charges"
- **Consumer Affairs Authority Act, Section 18** - Unfair trade practices
- **Consumer Affairs Authority Act, Section 20** - Price marking requirements
- **Consumer Affairs Authority Act, Section 37** - Penalties
- **Charging above MRP is ILLEGAL** - CAA regularly raids offending shops
- **Where to complain:** Consumer Affairs Authority: **1977**

### 3.5 Important Government Hotlines (Include in Bot Responses)

| Service | Number |
|---|---|
| Police Emergency | 119 |
| Consumer Affairs Authority | 1977 |
| National Transport Commission | 1955 |
| Legal Aid Commission | 011-2323883 |
| Human Rights Commission | 011-2505580 |
| Women's Helpline | 1938 |
| Child Protection | 1929 |
| Labour Department | 011-2581998 |
| Mental Health (Sumithrayo) | 011-2692909 |

### 3.6 Data Collection Tech Stack

```python
# For HTML scraping (CommonLII, LawNet)
from bs4 import BeautifulSoup
import requests
import scrapy  # For larger projects

# For PDF extraction
import pdfplumber          # Text-based PDFs
from pdf2image import convert_from_path  # Scanned PDFs
import pytesseract         # OCR

# For chunking
from langchain.text_splitter import RecursiveCharacterTextSplitter
```

### 3.7 Language Availability

| Language | Legislation | Court Judgments |
|---|---|---|
| **English** | Most comprehensive | Most judgments |
| **Sinhala** | Constitution + major acts | Some lower courts |
| **Tamil** | Constitution + major acts | Northern/Eastern courts |

**Recommendation:** Build the knowledge base in English (most complete), provide responses in English first, add Sinhala/Tamil later using multilingual LLM capabilities.

---

## 4. Can an LLM Give Accurate Legal Answers?

### 4.1 The Honest Answer: Not Alone, But With RAG - Yes

**Without RAG (using LLM memory alone):**
- Stanford study found LLMs hallucinate on **75-88%** of legal queries
- Models frequently invent fake case names, citations, and holdings
- They confidently present wrong information as fact
- **VERDICT: NEVER rely on LLM memory for legal facts**

**With RAG (grounding answers in real documents):**
- Hallucination rates drop from 75-88% to approximately **5-20%**
- The LLM answers based on actual retrieved legal text, not "memory"
- Every answer can cite the specific section/act
- Easy to update - just add new documents
- **VERDICT: This is the approach to use**

### 4.2 Types of Legal Hallucinations to Watch For

| Type | Example | How RAG Helps |
|---|---|---|
| **Fabricated case citations** | Invents non-existent cases | RAG only cites real cases in your corpus |
| **Incorrect holdings** | Real case, wrong outcome | RAG provides actual case text |
| **Jurisdictional confusion** | US law applied to Sri Lankan question | Your corpus contains only SL law |
| **Outdated information** | Cites repealed provisions | Keep your corpus current |
| **Confident fabrication** | Wrong answer stated with authority | Confidence thresholds + citations |

### 4.3 The Mata v. Avianca Incident (Famous Warning)

In 2023, a New York attorney used ChatGPT for legal research. ChatGPT fabricated 6 entirely fake case citations with fake holdings. The attorney was fined $5,000 and referred for disciplinary proceedings. **This is exactly why you need RAG - never trust LLM memory for legal facts.**

### 4.4 Best Practices for Your LawBot

1. **Always use RAG** - Never rely on LLM parametric knowledge
2. **Mandate citations** - Every answer must cite specific Act, Section, Sub-section
3. **Set confidence thresholds** - If retrieval similarity is low, say "I don't know"
4. **Narrow the domain initially** - Start with 2-3 areas of law, not everything
5. **"I don't know" is a feature** - Better than a wrong answer about law
6. **Regular testing** - Use your law student friend's Q&A pairs as evaluation data
7. **Keep corpus updated** - Laws change; your database must reflect amendments

---

## 5. Legal Liability If the Bot Gives Wrong Answers

### 5.1 The Critical Distinction: Information vs. Advice

This is the **single most important concept** for your project.

| Legal Information (SAFE) | Legal Advice (RISKY) |
|---|---|
| "Under the Penal Code Section 388, dishonest misappropriation is punishable by up to 2 years" | "In your case, you should file a police complaint because the conductor committed theft" |
| General statements about what the law says | Applying law to a specific person's situation |
| Explaining concepts, procedures, rights | Recommending a course of action |
| **Anyone can provide this** | **Only licensed attorneys can provide this** |

### 5.2 What Could Go Wrong Legally

| Risk | Description | Mitigation |
|---|---|---|
| **Unauthorized Practice of Law** | If bot gives personalized advice | Stay on the "information" side |
| **Negligence** | User relies on wrong information, suffers harm | Disclaimers + citations + "consult a lawyer" |
| **Consumer protection** | Overclaiming bot's capabilities | Never call it a "lawyer" or "advisor" |
| **Data privacy (PDPA)** | Users share sensitive personal info | Comply with Sri Lanka's PDPA |

### 5.3 Lessons from DoNotPay (What NOT to Do)

DoNotPay called itself "the world's first robot lawyer" and was:
- Fined **$193,000** by the US FTC for overclaiming
- Sued in class action for unauthorized practice of law
- Required to notify all subscribers about the FTC action

**Lessons:**
- DON'T call your product a "lawyer" or "robot lawyer"
- DON'T claim it can "replace" a lawyer
- DON'T make unsubstantiated accuracy claims
- DO call it a "legal information tool" or "legal education assistant"

### 5.4 Required Disclaimers

**On-screen persistent disclaimer (always visible):**
```
This is an AI-powered legal information tool. It is NOT a lawyer and does
NOT provide legal advice. Information may not be current or complete.
For advice about your specific situation, consult an Attorney-at-Law.
```

**First-use acknowledgment (before user can ask questions):**
```
Before using this tool, please understand:
1. This provides general legal INFORMATION only, not legal ADVICE
2. This is NOT a substitute for an Attorney-at-Law
3. No attorney-client relationship is created
4. Information may not be current or complete

[I Understand and Accept] [Find a Lawyer Instead]
```

**Per-response footer:**
```
Note: General information only, not legal advice. Source: Section XX
of [Act Name]. Consult an Attorney-at-Law for your specific situation.
```

### 5.5 Language to Use vs. Avoid

| AVOID (Advisory) | USE INSTEAD (Informational) |
|---|---|
| "You should..." | "The law generally provides that..." |
| "In your case..." | "In situations like this, the relevant law is..." |
| "I advise you to..." | "A person may wish to consider consulting a lawyer about..." |
| "You have a strong case" | "The law provides protections in this area" |
| "You are entitled to..." | "Under [Act], persons may generally be entitled to..." |

---

## 6. Can You Legally Create This Product?

### 6.1 Short Answer: YES, with caveats

Building a tool that provides **general legal information** is broadly permissible. Government entities, NGOs, libraries, and websites routinely provide legal information without being law firms.

**There is NO specific Sri Lankan law prohibiting building an AI legal information tool.**

### 6.2 What You Must Be Careful About

| Area | Concern | Solution |
|---|---|---|
| **Unauthorized Practice of Law** | Don't cross from "information" to "advice" | Never apply law to specific situations |
| **Sri Lanka PDPA (Act No. 9 of 2022)** | Users may share sensitive personal info | Consent, data minimization, privacy policy |
| **Consumer protection** | Don't overclaim capabilities | Honest disclaimers, no "lawyer" branding |
| **Intellectual property** | Using published laws | Statutory text is public domain; avoid commercial compilations |
| **Cross-border data** | If using overseas LLM APIs | Comply with PDPA transfer requirements |

### 6.3 Sri Lanka Personal Data Protection Act (PDPA) Compliance

Since users may share sensitive information when asking legal questions:

1. **Get explicit consent** before users start chatting
2. **Minimize data collection** - don't store conversations unnecessarily
3. **Disclose clearly** what data you collect, how it's processed, where it's stored
4. **Cross-border transfers** - if using OpenAI/Google APIs (US-hosted), ensure PDPA compliance
5. **Right to erasure** - users can request deletion of their data
6. **Security measures** - encrypt stored data, secure API keys

### 6.4 Are Sri Lankan Laws Public Domain?

- **Statutory text (Acts, Ordinances):** YES - public domain, freely usable
- **Court judgments:** YES - generally public
- **Government Gazette:** YES - official publication
- **Commentaries and textbooks:** NO - copyrighted, don't include in your RAG corpus
- **Commercial database compilations (e.g., LawNet formatting):** NO - may be copyrighted

**Recommendation:** Source legal texts from official government publications (Parliament, Gazette, CommonLII).

### 6.5 Product Naming Guidelines

| AVOID | USE |
|---|---|
| "AI Lawyer" | "Legal Information Assistant" |
| "Robot Attorney" | "Law Explainer" |
| "Legal Advisor" | "Legal Reference Tool" |
| "Your Legal AI" | "Legal Knowledge Base" |

### 6.6 Recommended: Get a Legal Opinion

Before launching publicly, get a formal legal opinion from a Sri Lankan Attorney-at-Law about:
- Whether your specific implementation complies with the Attorneys-at-Law Ordinance
- PDPA compliance requirements
- Terms of Service review

---

## 7. Scaling from CV Project to Production

### 7.1 Cost Estimates at Scale

| Users (Daily Active) | LLM API | Infrastructure | Database | Total/Month |
|---|---|---|---|---|
| 100 (CV project) | $5-15 | $0 (free tiers) | $0 | **~$5-15** |
| 1,000 | $100-200 | $50-80 | $25-50 | **~$200-400** |
| 10,000 | $500-1,000 | $200-400 | $100-200 | **~$1,000-2,000** |

### 7.2 Technical Upgrades Needed for Production

| Area | CV Project | Production |
|---|---|---|
| **Backend** | Next.js API routes | Separate Python/FastAPI |
| **LLM** | Single provider (Gemini free) | Multi-provider with routing |
| **Caching** | None | Redis (cache common queries, save 35-50% LLM costs) |
| **Monitoring** | Console logs | Langfuse/LangSmith |
| **Auth** | Basic (Supabase) | Full OAuth + rate limiting |
| **Vector DB** | Supabase pgvector | Pinecone/Qdrant (scales better) |
| **Security** | Basic | Prompt injection prevention, input sanitization, encryption |
| **Testing** | Manual | Automated evaluation with RAGAS |

### 7.3 Key Performance Optimizations

1. **Streaming responses** - Show text word-by-word (like ChatGPT) instead of waiting for full response
2. **Caching** - Cache common legal queries (reduces LLM API costs by 35-50%)
3. **Model routing** - Use cheap model (Gemini Flash) for simple questions, expensive model (GPT-4o) for complex ones
4. **PWA** - Make it installable on phones (Sri Lanka has ~70% mobile web traffic)
5. **Edge deployment** - Use CDN/edge functions for low latency

### 7.4 Business & Monetization Strategies

| Strategy | Description | Viability |
|---|---|---|
| **Freemium** | Free basic queries, paid premium features | High |
| **B2B (Law firms)** | Sell as a tool for law firms to help clients | Medium |
| **Government partnership** | Partner with Legal Aid Commission | High (social impact) |
| **NGO funding** | Access-to-justice grants (UNDP, World Bank) | High |
| **Advertising** | Legal services ads | Medium |
| **API licensing** | License the API to other legal platforms | Long-term |

### 7.5 Sri Lankan Funding Sources

- **Lanka Angel Network** - Angel investors
- **BOV Capital** - Venture capital
- **ICTA Grants** - Government technology grants
- **Surge/Sequoia** - Regional accelerator
- **UNDP/World Bank** - Access-to-justice technology projects
- **Dialog Axiata/SLT** - Telecom innovation programs

### 7.6 Team Needed for Production

| Role | When | Est. Monthly Cost (LKR) |
|---|---|---|
| **You (Full-stack developer)** | Day 1 | Founder equity |
| **Legal advisor (your friend initially)** | Day 1 | Equity/part-time |
| **Additional backend dev** | At 1,000+ users | 150K-300K |
| **Content moderator** | At 5,000+ users | 80K-150K |
| **Legal consultant (attorney)** | Ongoing, part-time | Project-based |

---

## 8. How to Involve Your Law Student Friend

### 8.1 Roles She Can Play

| Role | What She Does | When |
|---|---|---|
| **Legal Content Curator** | Identifies which laws to include, organizes by topic | Phase 1 |
| **Q&A Dataset Creator** | Creates question-answer pairs for testing | Phase 1-2 |
| **Accuracy Reviewer** | Reviews chatbot responses for correctness | Phase 2 onwards |
| **Plain-Language Writer** | Rewrites complex legal text in simple English | Phase 1-2 |
| **Scenario Tester** | Creates edge cases to test the bot | Phase 2-3 |
| **Disclaimer Drafter** | Writes legally appropriate disclaimers | Phase 1 |
| **Legal Research** | Finds relevant acts, sections, case law | Ongoing |

### 8.2 Recommended Collaboration Workflow

```
PHASE 1: Content Creation (Law Student leads)
  - Identifies a legal topic area (e.g., Employment Law)
  - Creates 20-30 Q&A pairs for that topic
  - Writes plain-language summaries of relevant acts
  - Submits via shared Google Sheet

PHASE 2: Integration (Developer leads)
  - Adds legal documents to vector database
  - Adds plain-language summaries to knowledge base
  - Tests chatbot against the Q&A pairs
  - Records chatbot responses

PHASE 3: Evaluation (Law Student leads)
  - Reviews chatbot responses for accuracy
  - Marks: Correct / Partially Correct / Wrong / Dangerous
  - Suggests corrections
  - Submits evaluation via Google Form

PHASE 4: Iteration (Both)
  - Developer adjusts chunking, prompts, retrieval
  - Law student refines Q&A pairs based on gaps
  - Both discuss edge cases
  - Cycle repeats weekly
```

### 8.3 Tools for Collaboration

- **Google Sheets** - For Q&A pair collection and evaluation tracking
- **Google Drive** - Shared folder for legal documents
- **Notion** - For organizing legal topics hierarchically
- **WhatsApp/Telegram** - Quick discussions
- **GitHub Issues** - Track content requests
- **Weekly 30-min call** - Sync and plan

### 8.4 Structured Document Format for Legal Content

Ask your friend to create documents in this format (optimized for RAG):

```markdown
# Topic: Employee Rights to Salary Payment

## Applicable Legislation
- Shop and Office Employees Act No. 19 of 1954 (as amended)

## Key Provisions
- Section X: Employer must pay wages within Y days
- Section Z: Penalty for non-payment is...

## Common Questions
Q: Can my employer delay my salary?
A: Under the Act, [specific answer with section reference]...

## Important Case Law
- [Case name] established that...

## Practical Steps for Citizens
1. Attempt to resolve with employer in writing
2. File complaint with Department of Labour
3. Apply to Labour Tribunal if unresolved

## Limitations and Caveats
- Applies only to employees covered by the Act
```

### 8.5 Benefits for Your Law Student Friend

**CV Enhancement:**
```
Legal Technology Research Collaborator | LawBot Sri Lanka
- Curated and validated legal content for AI-powered legal information system
- Created 500+ Q&A pairs covering Sri Lankan civil and criminal law
- Conducted accuracy evaluations of AI-generated legal responses
- Authored plain-language legal summaries for public consumption
```

**Career Opportunities:**
- Legal tech is the fastest-growing legal sector
- Law firms increasingly want tech-savvy lawyers
- International organizations (UNDP, World Bank) fund access-to-justice tech
- Could lead to a joint research paper

**Potential Research Paper Topics:**
- "Evaluating AI-Generated Legal Information in the Sri Lankan Context"
- "Building Legal AI for Mixed Legal Systems: A Sri Lankan Case Study"
- "Access to Justice Through AI in Developing Countries"

---

## 9. Real Projects, GitHub Repos & References

### 9.1 GitHub Repositories

| Repository | Stars | What It Does | Link |
|---|---|---|---|
| **ChatLaw** | 5K+ | Chinese legal LLM | `github.com/PKU-YuanGroup/ChatLaw` |
| **LaWGPT** | 3K+ | Legal AI model | `github.com/pengxiao-song/LaWGPT` |
| **Legal-BERT** | - | BERT model trained on legal text | `huggingface.co/nlpaueb/legal-bert-base-uncased` |
| **Blackstone** | - | SpaCy model for legal NER | `github.com/ICLRandD/Blackstone` |
| **PrivateGPT** | 53K+ | Chat with documents privately (RAG) | `github.com/zylon-ai/private-gpt` |
| **Quivr** | 35K+ | Chat with documents using RAG | `github.com/QuivrHQ/quivr` |
| **LangChain** | 80K+ | RAG/LLM framework | `github.com/langchain-ai/langchain` |
| **LlamaIndex** | 35K+ | RAG framework (best for docs) | `github.com/run-llama/llama_index` |
| **Vercel AI Chatbot** | - | Production-ready chat template | `github.com/vercel/ai-chatbot` |
| **CourtListener** | - | US legal data platform | `github.com/freelawproject/courtlistener` |

### 9.2 Academic Papers

| Paper | Year | Key Finding |
|---|---|---|
| **"Retrieval-Augmented Generation" (Lewis et al.)** | 2020 | Foundational RAG paper - combines retrieval with generation |
| **"Legal-BERT" (Chalkidis et al.)** | 2020 | BERT model trained on legal corpus outperforms general models |
| **"ChatLaw" (Cui et al.)** | 2023 | Open-source legal LLM with RAG integration |
| **"LegalBench"** | 2023 | Benchmark of 162 legal reasoning tasks for LLMs |
| **"JusticeBot" methodology** | 2022 | How to build access-to-justice chatbots |
| **"GPT-4 Bar Exam"** | 2023 | GPT-4 scored 90th percentile but still hallucinates on specifics |
| **"Hallucinating Law" (Stanford HAI)** | 2024 | LLMs hallucinate on 75-88% of legal queries without RAG |
| **"Pile of Law"** | 2022 | Large legal corpus for training/research |

### 9.3 Key Articles and Resources

| Resource | URL |
|---|---|
| Stanford HAI - Hallucinating Law | `hai.stanford.edu/news/hallucinating-law-legal-mistakes-large-language-models-are-pervasive` |
| LegalBench Benchmark | `legalbench.github.io` |
| FTC vs DoNotPay | `ftc.gov/legal-library/browse/cases-proceedings/232-3042-donotpay-inc` |
| OWASP Top 10 for LLM Apps | Search "OWASP Top 10 LLM Applications" |
| Vercel AI SDK Docs | `sdk.vercel.ai/docs` |

---

## 10. Concepts to Master Before Building

### 10.1 Learning Roadmap (Priority Order)

#### PHASE 1: Foundations (Weeks 1-3) - Learn These First

**1. RAG (Retrieval Augmented Generation) - THE most important concept**

How RAG works for your project:
```
1. STORE: Sri Lankan legal docs -> chunks -> embeddings -> vector database
2. QUERY: User asks question -> embed question -> search vector DB
3. RETRIEVE: Get top 5 most relevant law chunks
4. GENERATE: Feed chunks + question to LLM -> grounded answer with citations
```

Key sub-concepts:
- **Embeddings** - Converting text to numbers that capture meaning
- **Vector databases** - Storing and searching embeddings
- **Chunking** - Breaking long legal documents into pieces
- **Retrieval** - Finding relevant chunks for a query

| Resource | Type | Time |
|---|---|---|
| DeepLearning.AI "LangChain Chat with Your Data" | Free course | 3-4 hours |
| DeepLearning.AI "Building and Evaluating Advanced RAG" | Free course | 3-4 hours |
| LangChain RAG Tutorial | Official docs | 2-3 hours |
| LlamaIndex Starter Tutorial | Official docs | 2-3 hours |

**Weekend Exercise:** Build a RAG system that answers questions about ONE Sri Lankan act PDF.

**2. Python Fundamentals** (if needed)
- Async programming (for FastAPI)
- API interaction (requests, httpx)
- Virtual environments
- Resources: Corey Schafer YouTube, Real Python

**3. Git & GitHub**
- Resources: `skills.github.com`, FreeCodeCamp Git course

#### PHASE 2: Core Skills (Weeks 3-6)

**4. Prompt Engineering for Legal Domain**

System prompt example for your bot:
```
You are a legal information assistant for Sri Lankan law. You provide
general legal information based ONLY on the provided context. You are
NOT a lawyer. Always cite the specific act and section. If the context
doesn't contain relevant information, say "I don't have information on
this" clearly. Never make up citations.
```

Resources: DeepLearning.AI "ChatGPT Prompt Engineering", OpenAI/Anthropic prompt guides

**5. Document Processing**
- PDF extraction (pdfplumber, pymupdf)
- OCR for scanned documents (pytesseract)
- Text cleaning and preprocessing
- Structured chunking for legal documents

**6. Frontend: Next.js + React**
- Resources: `nextjs.org/learn` (free interactive), `react.dev/learn`
- Vercel AI SDK for streaming chat UI

**7. Backend: Python FastAPI**
- Resources: `fastapi.tiangolo.com/tutorial/`
- Build REST API + WebSocket for streaming

#### PHASE 3: Intermediate (Weeks 6-10)

**8. Evaluation Metrics**
- How to measure if your chatbot is actually good
- Tools: RAGAS framework, DeepEval
- Use your law student's Q&A pairs as test data

**9. Vector Databases Deep Dive**
- Start with ChromaDB (local), move to Pinecone (cloud)
- Understand similarity search, filtering, metadata

**10. Security**
- Authentication (JWT, OAuth)
- Prompt injection prevention
- Rate limiting
- OWASP guidelines for LLM apps

#### PHASE 4: Deployment (Weeks 10-12)

**11. Docker** - Containerize your application
**12. CI/CD** - GitHub Actions for automated testing/deployment
**13. Cloud Deployment** - Vercel (frontend) + Railway/Render (backend)

### 10.2 Complete Resource List

#### Free Courses (DeepLearning.AI - all at `learn.deeplearning.ai`)
- "LangChain Chat with Your Data" (START HERE)
- "Building and Evaluating Advanced RAG"
- "ChatGPT Prompt Engineering for Developers"
- "Vector Databases: from Embeddings to Applications"
- "LangChain for LLM Application Development"

#### YouTube Channels
| Channel | What They Cover |
|---|---|
| **Sam Witteveen** | LangChain, RAG deep dives |
| **James Briggs** | RAG, vector databases |
| **Krish Naik** | Comprehensive ML/AI + RAG |
| **Traversy Media** | React, Next.js |
| **Web Dev Simplified** | React, JavaScript |
| **Jack Herrington** | Advanced React/Next.js |
| **Fireship** | Quick technology overviews |
| **NetworkChuck** | Docker, DevOps |

#### Documentation to Bookmark
| Doc | URL |
|---|---|
| LangChain | `python.langchain.com/docs/` |
| LlamaIndex | `docs.llamaindex.ai/en/stable/` |
| FastAPI | `fastapi.tiangolo.com` |
| Next.js | `nextjs.org/docs` |
| Vercel AI SDK | `sdk.vercel.ai/docs` |
| React | `react.dev` |
| OpenAI API | `platform.openai.com/docs` |
| Anthropic API | `docs.anthropic.com` |
| ChromaDB | `docs.trychroma.com` |
| RAGAS | `docs.ragas.io` |

### 10.3 Sri Lankan Legal System - Quick Overview

Sri Lanka has a **unique mixed legal system** you need to understand:

```
Sources of Law:
├── Constitution (1978) - Supreme law
├── Statutory Law - Acts of Parliament (override common law)
├── Roman-Dutch Law - Default/residuary law
├── English Common Law - Commercial, criminal, evidence
├── Kandyan Law - Personal law for Kandyan Sinhalese
├── Thesawalamai - Personal law for Jaffna Tamils
└── Muslim Law - Personal law for Sri Lankan Muslims

Court Hierarchy:
├── Supreme Court (highest)
├── Court of Appeal
├── High Courts (Provincial)
├── District Courts (civil) | Magistrate's Courts (criminal)
├── Primary Courts
└── Special: Labour Tribunals, Quazi Courts, Mediation Boards
```

**Important:** For family law and property questions, the bot MUST ask about the user's personal law (Sinhalese/Kandyan/Tamil/Muslim) because different rules apply.

---

## Summary: Your Action Plan

### Immediate Next Steps (This Week)
1. Set up a GitHub repository for the project
2. Sign up for Google AI Studio (Gemini API - free)
3. Sign up for Supabase (free tier)
4. Download one Sri Lankan Act as PDF from `parliament.lk`
5. Start the DeepLearning.AI "LangChain Chat with Your Data" course

### First Milestone (Week 2-3)
- Build a basic RAG system that can answer questions about ONE Act
- This is your "Hello World" - everything builds on this

### Share With Your Law Student Friend
- Show her this document
- Set up a shared Google Sheet for Q&A pairs
- Ask her to start with one legal area (e.g., Consumer Protection)
- Get 20-30 Q&A pairs written

### The Big Picture

| Phase | Timeline | Goal |
|---|---|---|
| **MVP** | Months 1-3 | Working chatbot covering 2-3 areas of law |
| **Beta** | Months 3-6 | Broader coverage, user testing, evaluation |
| **Launch** | Months 6-9 | Public release with proper disclaimers |
| **Growth** | Months 9-12 | Seek partnerships, funding, expand coverage |
| **Scale** | Year 2+ | Production infrastructure, team building |

---

> **Final Note:** This project fills a genuine gap in Sri Lanka. No one has built an AI-powered legal information chatbot for Sri Lankan law. The technology exists, the data is accessible, and the need is real. Start simple (one act, one topic), get the fundamentals right, and expand from there. Your law student friend's involvement is invaluable - treat her as a co-creator, not just a reviewer. Good luck!

---
*This R&D report was compiled on March 6, 2026. All URLs and information should be verified before use, as websites and services may have changed.*
