# Test results 2026-12-03 (Linux sandbox, no mic/browser)

- npm install + build: OK (needed --onnxruntime-node-install-cuda=skip).
- Bridge boot with ANTHROPIC_BASE_URL pointed at fcc: OK, /health returns ok.
- fcc 6.19.71 installed (needs Python 3.14).
- Groq free tier (gpt-oss-120b): fails. Claude Code request is ~20k tokens, Groq limit is 8k tokens/min.
- Gemini free tier (AI Studio): 2.5-flash retired for new keys; 3.5-flash-lite and 3.8-flash hit 429 quota after the first tool call.
- Not tested: NVIDIA NIM (needs a free key from build.nvidia.com, not in the vault).
