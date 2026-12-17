<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=F3EDE3&height=140&section=header&text=Keerthana%20Devi%20Govindaraj&fontColor=2B2622&fontSize=38&fontAlign=50&fontAlignY=50" alt="Keerthana Devi Govindaraj"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=20&pause=1200&color=B9502F&center=true&vCenter=true&width=780&lines=Software+engineer;I+build+AI+systems+that+show+their+work;Backend%2C+cloud+and+full+stack;Open+to+full-time+SWE+roles+from+January+2028" alt="Software engineer. I build AI systems that show their work. Open to full-time SWE roles from January 2028."/>

M.S. Software Engineering Systems @ Northeastern University, Boston

[![Portfolio](https://img.shields.io/badge/Portfolio-2B2622?style=for-the-badge&logo=githubpages&logoColor=F3EDE3)](https://keerthanadevigovindaraj.github.io/Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-2B2622?style=for-the-badge&logo=linkedin&logoColor=F3EDE3)](https://www.linkedin.com/in/keerthanadevig28062002/)
[![Resume](https://img.shields.io/badge/Resume-2B2622?style=for-the-badge&logo=readme&logoColor=F3EDE3)](https://keerthanadevigovindaraj.github.io/Portfolio/Keerthana_Devi_Govindaraj_Resume-SDE.pdf)
[![Email](https://img.shields.io/badge/Email-2B2622?style=for-the-badge&logo=gmail&logoColor=F3EDE3)](mailto:govindaraj.ke@northeastern.edu)

![Open to full-time SWE roles](https://img.shields.io/badge/Open%20to-Full--time%20SWE%20roles%20from%20Jan%202028-B9502F?style=flat-square&labelColor=2B2622)

</div>

---

## About

I'm a software engineer finishing an M.S. in Software Engineering Systems at Northeastern (Dec 2027). I like problems where the hard part is not writing the code. It is deciding what the system should do when it is wrong, and then proving it behaves that way.

That shows up in how I work:

- **Define the failure modes first.** [Scam Interrupt](https://github.com/KeerthanaDeviGovindaraj/scam_interrupt) has guardrails that stop its agent from releasing a held transfer while the family is still deciding. [IntentTrace](https://github.com/KeerthanaDeviGovindaraj/intenttrace) answers ALLOW, BLOCK or ASK_HUMAN with reasons, and writes every decision to a signed, tamper-evident log.
- **Measure before claiming, and publish the misses.** On a 10-answer held-out set, Scam Interrupt caught all 5 scams and raised 3 false alarms on 5 honest answers. I fixed the cause and said the set was no longer held out. IntentTrace labels its synthetic benchmark as a pipeline test, not real-world accuracy.
- **Test how it breaks.** Property-based tests in [IntentTrace](https://github.com/KeerthanaDeviGovindaraj/intenttrace) (Hypothesis) and [HeatSink](https://github.com/KeerthanaDeviGovindaraj/HeatSink) (fast-check), a hand-labeled accuracy benchmark that gates CI in [SchemaLens](https://github.com/KeerthanaDeviGovindaraj/schemalens), and offline test suites with mocks, so tests need no API keys.
- **Own the whole path.** Terraform and CI at the bottom, REST APIs in the middle, the React screen on top.

---

## Experience

**Linedata, Product Co-op** (Sep 2026 to Present, Boston)
- Built a web-admin proof of concept for Linedata Longview, moving 13 legacy desktop screens to the web as embeddable micro-frontends (React, GraphQL, .NET).
- Grouped all 122 admin screens into 3 reusable UI patterns, giving the full migration a repeatable path at about 2 to 3 days per screen with AI-assisted development (Kiro).
- Uncovered undocumented legacy business rules through live-database testing, preventing silent data corruption; merged with 140/140 tests passing.

**FITA Academy, Software Engineer** (Jan to Aug 2025, Chennai)
- Built a full-stack student management platform end to end, with 20+ secure REST APIs in Java Spring Boot (JWT, RBAC, MongoDB) and reusable React, Next.js and Angular components.

**Aican Automate, Machine Learning Engineer** (Jan to Mar 2023, Chennai)
- Built an NLP support-ticket classifier at 87% precision, and containerized training with Docker so 5+ engineers could retrain and deploy it reproducibly.

---

## Start here

| Project | What it is | Evidence |
|---|---|---|
| [SchemaLens](https://github.com/KeerthanaDeviGovindaraj/schemalens) | Makes legacy PostgreSQL databases readable: lineage parsed from PL/pgSQL, AI explanations audited against static analysis, and an MCP server for AI assistants. It reads system catalogs only, never row data. | [Live demo](https://web-sigma-six-99.vercel.app), CI with a benchmark gate |
| [IntentTrace](https://github.com/KeerthanaDeviGovindaraj/intenttrace) | A forensic investigator for AI agent purchases, plus a pre-payment gate. Replays a purchase without the suspicious text to tell a legitimate buy from a manipulated one. | [Live demo](https://intenttrace.onrender.com), CI, 300-case labeled benchmark |
| [Scam Interrupt](https://github.com/KeerthanaDeviGovindaraj/scam_interrupt) | HackPrinceton, team of 2. Holds risky bank transfers, asks one follow-up built from the customer's own words, and brings in an opted-in family member. I built the agent, bank integration, risk scorer and coaching detector. | 22 offline tests, held-out evaluation with false alarms reported |
| [Cloud-Native Serverless App](https://github.com/KeerthanaDeviGovindaraj/tf-infra-fork) | AWS in 1,300+ lines of Terraform: a VPC across availability zones, an Auto Scaling group behind an ALB, KMS-encrypted RDS, Route53 and ACM TLS. SNS to Lambda to DynamoDB email verification. App code in [webapp-FORK](https://github.com/KeerthanaDeviGovindaraj/webapp-FORK). | Terraform CI, Packer image builds, GitHub Actions |
| [HeatSink](https://github.com/KeerthanaDeviGovindaraj/HeatSink) | Built with a teammate. A screening tool for where a seawater-cooled data center harms the ocean least. | [Live demo](https://keerthanadevigovindaraj.github.io/HeatSink/), [video](https://youtu.be/4AGqKQUWBaI), property-based tests, CI deploy |
| [Dry Run](https://github.com/KeerthanaDeviGovindaraj/Dry-Run) | A seven-role AI stakeholder panel that pressure-tests a product decision and tags every claim as given, benchmark or assumption. | Offline pipeline tests with a stubbed LLM |

**In progress:** [Fine Print](https://github.com/KeerthanaDeviGovindaraj/fine-print) checks health claims against published research and explains how they mislead. It is in week 1 of 4. The data collection pipeline and project docs are in place, and the benchmark numbers are still marked TBD.

**Team and earlier work:** [GLIMPSE](https://github.com/KeerthanaDeviGovindaraj/GLIMPSE) (AI sports commentary on the Gemini API), [Value Investing RAG](https://github.com/KeerthanaDeviGovindaraj/Value-Investing-RAG) (course final project with a team of 4: LangChain, FAISS, Groq), [InboxTriage](https://github.com/KeerthanaDeviGovindaraj/inboxtriage) (AI email triage), and [eye-tracking ASD classification](https://github.com/KeerthanaDeviGovindaraj/Autism_Eye) (CNNs).

---

## Publications

Two IEEE conference papers, 2024, as co-author:

- *Gaze-Assisted Autism Spectrum Disorder Identification: A Fusion of Machine Learning and Deep Learning Approaches for Preemptive Identification.* ICMCSI 2024. [IEEE Xplore](https://ieeexplore.ieee.org/document/10493902)
- *DBQA: A Comprehensive Query Performance Analyzer with Django Framework.* ACCAI 2024. [IEEE Xplore](https://ieeexplore.ieee.org/document/10601734)

---

## Stack

<div align="center">
<img src="https://skillicons.dev/icons?i=py,ts,js,java,react,nextjs,redux,fastapi,spring,nodejs,aws,terraform,docker,postgres,mongodb,githubactions,vite,tailwind,tensorflow,opencv,git&perline=11&theme=light" alt="Python, TypeScript, JavaScript, Java, React, Next.js, Redux, FastAPI, Spring Boot, Node.js, AWS, Terraform, Docker, PostgreSQL, MongoDB, GitHub Actions, Vite, Tailwind CSS, TensorFlow, OpenCV, Git"/>
</div>

- **Languages:** Python, Java, TypeScript, JavaScript, C#, SQL
- **Backend and APIs:** FastAPI, Spring Boot, .NET, Node.js, REST, GraphQL, JWT and RBAC
- **Cloud and DevOps:** AWS (EC2, RDS, Lambda, DynamoDB, S3, IAM, KMS, ALB), Terraform, Packer, Docker, GitHub Actions
- **AI:** LLM apps (OpenAI, Gemini, open models on Groq), LangChain Deep Agents, MCP servers, retrieval with FAISS, TensorFlow, OpenCV
- **Testing:** pytest, Vitest, property-based testing, labeled benchmarks in CI

---

<div align="center">

### Let's talk

Open to full-time software engineering roles from January 2028. If your team builds systems that have to be right, I would like to hear about it.

[Portfolio](https://keerthanadevigovindaraj.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/keerthanadevig28062002/) · [Email](mailto:govindaraj.ke@northeastern.edu)

</div>
