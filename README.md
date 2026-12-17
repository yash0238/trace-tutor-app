# TRACE-Tutor (cloud deployment)

Deployment copy of TRACE-Tutor for Streamlit Community Cloud. Main entry: `app_smart.py`.

The cloud copy runs in **textbook-only mode**: every answer is the set of NCERT sentences
chosen by the TRACE pipeline (hybrid retrieval → rerank → PS-Evidence selection →
sentence extraction → faithfulness check), quoted verbatim. No language model is used.

Settings live in the app's **Secrets** on share.streamlit.io:

```toml
TRACE_TUTOR_MODE = "textbook"
TRACE_TUTOR_PIN = "<pin for visitors>"
```

NCERT-derived content: research and evaluation use only. Keep this repository private.
