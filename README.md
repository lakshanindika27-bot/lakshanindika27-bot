# Hi, I'm Lakshan Indika

**AI / ML Engineer** working on LLM applications, MLOps and ML systems. Based in Sri Lanka.

I build small projects and measure them. Every project README reports its numbers and lists its limitations.

## Projects

All in one repo: [ai-lab](https://github.com/lakshanindika27-bot/ai-lab)

| Project | What it is | Key result |
|---|---|---|
| [Local RAG pipeline](https://github.com/lakshanindika27-bot/ai-lab) | RAG with Ollama + ChromaDB: structured answers, grounded abstention, caching, FastAPI serving, Docker, CI | Tuning sets: 9/10 easy and 3/4 hard questions answered with correct citations, 11/11 out-of-scope questions refused. Small held-out set: 10/10 answered, 9/9 refused (optimistic, see the repo's caveats). |
| [Text classifier API](https://github.com/lakshanindika27-bot/ai-lab/tree/main/text-classifier) | TF-IDF + logistic regression on 4 newsgroup topics, FastAPI, Docker, pytest. Optional explanations from Claude or a local Ollama model, grounded in the classifier's top terms | Accuracy 0.89 (macro F1 0.89) on 1,492 test documents |
| [Lane detection](https://github.com/lakshanindika27-bot/ai-lab/tree/main/self-driving) | OpenCV pipeline with temporal smoothing and short-term lane memory | Both lanes shown in 98% of frames of a 1,949-frame dashcam clip; line jitter cut from 18 px to 3 px per frame |
| [RL highway driving](https://github.com/lakshanindika27-bot/ai-lab/tree/main/rl-driving) | DQN agent on highway-env, CPU only, compared with a random-action baseline | Crash rate 96% to 70% after 30k steps (single seed; it still crashes in most episodes) |

## Tools

Python, scikit-learn, PyTorch, stable-baselines3, OpenCV, FastAPI, Pydantic, pytest, Docker, GitHub Actions, Ollama, ChromaDB

<!-- Add your contact line here if you want one (LinkedIn or email). -->

**Demo video (3 min):** [Watch on YouTube](PASTE_YOUTUBE_LINK_HERE)
