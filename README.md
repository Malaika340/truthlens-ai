# 🔎 TruthLens AI

**Look beyond the headline. Examine the evidence.**

TruthLens AI helps people check what they read online. Paste a headline, an article excerpt, a social media post or a single claim. The app finds the factual claims in it, searches the web for evidence, and explains whether each claim is supported, contradicted or unverified, with links to the original sources.

🔗 **Live app:** https://truthlens-ai-zbncxzatrfpbrkwmufehci.streamlit.app/

## The problem

Misinformation spreads faster than people can check it. Most readers don't have time to search for sources, compare them and judge for themselves. TruthLens AI does that first step in seconds and shows its evidence, so the reader can decide.

## How it works

1. **Extract claims:** Gemini finds up to 5 specific, checkable factual claims in the text. Opinions and predictions are ignored.
2. **Search the web:** Tavily searches for relevant results for each claim. Searches run in parallel.
3. **Assess the evidence:** Gemini compares each claim only with the retrieved results, not with its own memory.
4. **Show the result:** Each claim gets a verdict, a plain-language explanation, supporting and contradicting evidence, and the original source links.

## Verdicts

| Verdict | Meaning |
|---|---|
| 🟢 Supported | The evidence backs the claim |
| 🔴 Contradicted | The evidence disagrees with the claim |
| 🟡 Partially Supported | Some parts are backed, others are not |
| ⚪ Unverified | The results don't settle it |
| ⚪ Insufficient Evidence | The results are too limited or irrelevant |

Lack of evidence never counts as proof that a claim is false.

## Features

- Claim extraction from long text
- Live web search with source links
- Two modes: **Fast** (all claims assessed in one request) and **Detailed** (one request per claim)
- Caching, so repeated checks cost nothing
- A session request budget to protect API quota
- Verdict filter, summary chart and a timing breakdown
- Downloadable Markdown report
- Clear error messages and optional fallback model

## Built with

- [Streamlit](https://streamlit.io) for the interface
- [Google Gemini](https://ai.google.dev) for claim extraction and evidence analysis
- [Tavily](https://tavily.com) for web search
- Python

## Limitations

TruthLens AI is an aid, not a final judge. Its verdicts depend on what the web search returns and can be wrong. Always verify important claims with primary sources.

## Author

Malaika Khalid 
Syeda Zahra Hassan 
Anabia Tahreem
Afifa
