# TRACE-Tutor (cloud deployment)

Deployment copy of TRACE-Tutor for Streamlit Community Cloud. Main entry: `app_smart.py`.
Python version: **3.12** (choose it under Advanced settings when deploying).

Pages: 💬 Ask (text + photo + voice in one message, picture answers, textbook figures,
"did you mean...?" chapter check) · 🧠 Brain Check (adaptive Bloom-level testing loop) ·
🗺️ My Map (mastery map + textbook concept web) · 📊 Research (architecture, literature,
RAG ablations, cognitive testing, models, Retrieval v2, findings).

Answers: Explain mode = a hosted open model writes ONLY from the NCERT evidence the TRACE
pipeline selects, then the faithfulness gate scores it. Textbook-only mode (sidebar switch)
quotes NCERT sentences with no model at all.

Research features (sidebar → 🔬): conformal chapter check and textbook figures are on by
default. Knowledge-graph rerank and MMR are off (evaluated: no significant gain).

Secrets (share.streamlit.io → app → Settings → Secrets):

```toml
LLM_PROVIDER = "groq"
LLM_MODEL = "qwen/qwen3.8-27b"
LLM_VERIFIER_MODEL = "openai/gpt-oss-20b"
LLM_FALLBACK_MODELS = "openai/gpt-oss-120b,openai/gpt-oss-20b"
GROQ_API_KEY = "<your key>"
TRACE_TUTOR_PIN = "<pin for visitors>"
```

Optional:
- `TRACE_TUTOR_MODE = "textbook"` locks the app to textbook-only answers.
- `TRACE_TUTOR_NO_CLIP = "1"` saves ~600 MB of memory: textbook figures still show, but photo
  matching against textbook figures is switched off. Use it if the app restarts with
  "resource limits" errors.

`data/figures/` holds compressed copies (JPEG, max 900 px) of the NCERT figures.
NCERT-derived content: research and evaluation use only. Keep this repository private.
