![Vivek Soni banner](https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Vivek%20Soni&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Technical%20Program%20Manager%20%C2%B7%20Fraud%20%26%20Risk%20%C2%B7%20Cloud%20%C2%B7%20Responsible%20AI&descSize=18&descAlignY=60)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sonivivek) [![Roadmap](https://img.shields.io/badge/Roadmap-public%20board-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/users/VivekSoni663/projects/1) [![Based in Scottsdale, AZ](https://img.shields.io/badge/Based%20in-Scottsdale%2C%20AZ-0f2027?style=for-the-badge&logo=googlemaps&logoColor=white)](https://github.com/VivekSoni663)

I'm a **Technical Program Manager with 25+ years of delivery** across fintech, fraud and risk, and cloud. I turn complex, cross-team technology work into reliable delivery, and I now apply that discipline to **AI/ML products**. AI programs fail differently from traditional software: quality is probabilistic, regressions are silent, and "done" depends on evals, cost and a rollback plan. I share the playbooks, templates and small tools I use, in public.

- 🏢 **Now:** Director, Program and Project Management at LTIMindtree Banking & Financial Services
- 📈 **Track record:** cloud and enterprise migrations · 200+ legacy forms moved to PowerApps · real-time observability for card authorization systems · rules engines for fraud and compliance checks
- 🛡️ **My niche:** fraud and risk programs, from rules engines and scorecards to modern ML, and what AI teams can learn from that history
- 🔭 **Exploring:** evals-based go/no-go for LLM features · cost and capacity planning · LLMs for program-management work
- 💬 **Ask me anything** about TPM craft, launch readiness, risk registers or AI delivery: [open an issue here](https://github.com/VivekSoni663/VivekSoni663/issues)

<!-- Optional: add one personal line here, e.g. "🎯 Outside work: ..." -->

---

## 🤖 How I run an AI launch

```mermaid
flowchart LR
    A([Idea]) --> B[Define success and risks]
    B --> C[Build the eval set]
    C --> D{Evals pass?}
    D -- No --> C
    D -- Yes --> E{Cost and capacity OK?}
    E -- No --> B
    E -- Yes --> F[Launch readiness review]
    F --> G{Go or no-go?}
    G -- No-go --> B
    G -- Go --> H([Staged rollout with a rollback plan])
```

| Principle                      | What it means in practice                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| **Evals before opinions**      | A fixed test set and a score decide "ready", not a demo that looked good once.      |
| **Regressions are silent**     | Re-run the same evals on every model, prompt or data change and compare.            |
| **Cost is a launch criterion** | Estimate monthly spend and peak capacity before committing, not after the invoice.  |
| **Plan the rollback first**    | If you cannot switch it off or revert it safely, it is not ready to ship.           |
| **Name the dependencies**      | Model vendors, data owners and review teams are dependencies with owners and dates. |

---

## 🛡️ From rules to AI: how fraud and risk modeling evolved

Before AI, fraud programs ran on rules engines and statistical scorecards. Those eras taught lessons that AI teams are relearning: validation discipline, shadow-mode rollouts, the cost of false positives, and drift monitoring.

| Era             | Approach                    | Strength                    | Limitation                         |
| --------------- | --------------------------- | --------------------------- | ---------------------------------- |
| **Rules**       | Hand-written if-then logic  | Transparent, fast to change | Brittle, easy to probe, rule bloat |
| **Scorecards**  | Logistic regression         | Explainable, stable         | Limited non-linearity              |
| **Classical ML**| Trees and gradient boosting | Higher lift                 | Harder to explain                  |
| **Modern AI**   | Deep learning, LLMs, agents | Unstructured data, scale    | Opacity, drift, new failure modes  |

**What carries over:** the false-positive tradeoff, validation discipline, monitoring and governance. **What changes:** evals, hallucination risk and prompt-level controls.

🚧 **In progress:** a "Fraud Detection Evolution" repo with a runnable example per era on one synthetic dataset. Follow it on the [roadmap](https://github.com/users/VivekSoni663/projects/1). All examples use synthetic or public data only.

---

## 🚀 Start here

| Project                                                                                              | What it is                                                         |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [**ai-program-management-playbook**](https://github.com/VivekSoni663/ai-program-management-playbook) | Running AI/ML programs: lifecycle, go/no-go, rollbacks, dependencies |
| [**eval-starter-kit**](https://github.com/VivekSoni663/eval-starter-kit)                             | Dependency-free kit for LLM evals: test sets, scoring, regressions |
| [**llm-cost-calculator**](https://github.com/VivekSoni663/llm-cost-calculator)                       | Estimate monthly cost and request capacity                         |
| [**llm-status-report-generator**](https://github.com/VivekSoni663/llm-status-report-generator)       | Weekly status reports from raw updates with an LLM API             |
| [**ai-glossary-for-tpms**](https://github.com/VivekSoni663/ai-glossary-for-tpms)                     | Plain-language AI/ML vocabulary for TPMs                           |
| [**tpm-playbook**](https://github.com/VivekSoni663/tpm-playbook)                                     | Kickoff, risks, stakeholder comms, launch readiness, retros        |
| [**tpm-templates**](https://github.com/VivekSoni663/tpm-templates)                                   | PRD, RFC, RACI, risk register, postmortem, status report           |
| [**til**](https://github.com/VivekSoni663/til)                                                       | My running learning log                                            |

---

## 🆕 Recently updated

<!-- IMPORTANT: replace these marker names with the ones your existing GitHub Action looks for, or the weekly update will stop working. -->
<!--RECENT_REPOS:START-->
| Repository                                                                                       | What it is                                                                         | Last updated |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | ------------ |
| [llm-status-report-generator](https://github.com/VivekSoni663/llm-status-report-generator)       | Generate weekly status reports from raw updates using an LLM API                   | 2026-12-09   |
| [llm-cost-calculator](https://github.com/VivekSoni663/llm-cost-calculator)                       | Estimate monthly cost and request capacity for LLM-backed features                 | 2026-12-09   |
| [eval-starter-kit](https://github.com/VivekSoni663/eval-starter-kit)                             | Dependency-free starter kit for LLM evals: test sets, scoring, regression tracking | 2026-12-09   |
| [ai-program-management-playbook](https://github.com/VivekSoni663/ai-program-management-playbook) | Running AI/ML programs: lifecycle, evals-based go/no-go, rollbacks, dependencies   | 2026-12-09   |
| [ai-glossary-for-tpms](https://github.com/VivekSoni663/ai-glossary-for-tpms)                     | Plain-language AI/ML glossary for technical program managers                       | 2026-12-09   |
<!--RECENT_REPOS:END-->

*Updated automatically every week by a GitHub Action.*

---

## 🛠 Toolbox

**Program and delivery:** Program Management · SAFe · Risk Management · Stakeholder and Vendor Management · Rally
**DevOps, SRE and cloud:** GitHub Actions · Jenkins · OpenTelemetry · Observability · Cloud Migration · Oracle · PowerApps
**Security and risk:** Fraud and Risk · Vulnerability Management · Security in CI/CD
**AI delivery (learning in public):** LLM Evals · Cost and Capacity · Go/No-go Criteria · AI Risk Registers

---

## 🤝 Let's connect

Happy to compare notes on program management, launch readiness, fraud and risk, and AI delivery. Reach me on [LinkedIn](https://www.linkedin.com/in/sonivivek) or [open an issue](https://github.com/VivekSoni663/VivekSoni663/issues). Full career history is on LinkedIn.

*Views are my own. Everything here is generic and anonymized; nothing is confidential employer material.*
