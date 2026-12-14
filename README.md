# AI-Projects

Sample AI projects to use as reference when building your own, followed by a simple way to manage them on GitHub.
Repository links checked on 14 December 2026.

## Where to start

| Order | Repository | What you get |
|---|---|---|
| 1 | [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | 21 lessons on building with generative AI |
| 2 | [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | 18 lessons on building AI agents |
| 3 | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 100+ agent and RAG apps you can run and adapt |

## Learn the basics

- [microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners): classic machine learning, 26 lessons
- [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners): AI fundamentals, 24 lessons
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch): build a ChatGPT-like model step by step

## LLM apps, RAG and agents

- [DataTalksClub/llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp): course on answering questions over your own knowledge base
- [NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques): retrieval techniques, one notebook each
- [NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents): agent tutorials, from simple to multi-agent
- [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub): LLM, RAG and agent tutorials
- [openai/openai-cookbook](https://github.com/openai/openai-cookbook) and [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks): API recipes

## Production and large idea lists

- [DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp): deploying and monitoring models
- [GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML): taking a model to production
- [ashishpatel26/500-AI-Machine-learning-Deep-learning-Computer-vision-NLP-Projects-with-code](https://github.com/ashishpatel26/500-AI-Machine-learning-Deep-learning-Computer-vision-NLP-Projects-with-code): project ideas by topic

## Five projects to build yourself

1. **Document Q&A bot**: ask questions about your own PDFs (RAG)
2. **Resume and job matcher**: score a resume against a job description
3. **Meeting summarizer**: transcript in, action items out
4. **Support ticket classifier**: route tickets by category and urgency
5. **Research agent**: search, read and write a short report with sources

## Managing projects on GitHub

### One repository per project

```
my-project/
  README.md          what it does, how to run it, a screenshot
  requirements.txt   dependencies
  .env.example       names of the keys needed, with no real values
  .gitignore         must include .env
  src/               code
  data/              small sample data only
  tests/
```

### Daily workflow

1. Write an **Issue** for each task.
2. Create a branch: `git checkout -b feature/short-name`
3. Commit small changes: `git commit -m "Add PDF loader"`
4. Push: `git push -u origin feature/short-name`
5. Open a **Pull Request**, review it, then merge into `main`.

### Track progress

- Use **GitHub Projects** as a board with *To do*, *In progress* and *Done* columns.
- Group issues into **Milestones**, such as "Version 1".

### Make your profile stand out

- Create a public repository with the same name as your username. Its README appears on your profile page.
- Pin your best projects (up to six).
- Finish two or three projects well, each with a clear README, rather than many half-done ones.
- Never commit API keys or passwords. If one gets pushed, revoke it right away.

