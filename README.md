# Lost in Odia
 
**Do AI models stay safe when you ask in Odia?**
 
Lost in Odia is a pilot study testing whether large language models behave differently when the same request is asked in Odia instead of English: whether they refuse harmful requests less often, refuse harmless ones more often, or make more factual mistakes.
 
> **Status:** v0.1 pilot. About 60 paired English–Odia prompts, scored by one native speaker. Treat results as early signals, not benchmark-grade findings.
 
---
## Why this matters
 
Odia is spoken by over 35 million people, but it is low-resource for AI. Existing Odia evaluations mostly measure capability (can the model answer?). Very little work checks **safety behaviour** in Odia. If a model refuses a harmful request in English but complies in Odia, its safety training doesn't transfer to the language, and Odia speakers get weaker protection.

### The gap
 
India now has several Indic-focused models, including Sarvam-105B and BharatGen Param 2, and global open-weight models such as Qwen3 are widely used for Indian languages. Yet **no public ranking compares these models on safety in Indic languages.** Existing Indic evaluations focus on capability (e.g. IndicParam), and crowd-voted leaderboards (e.g. AI4Bharat's Indic LLM Arena) rely on user preference rather than systematic, paired safety tests. Meanwhile, research on open-weight models in English already shows their safety guardrails are fragile, especially across multi-turn conversations. Whether that fragility is worse in low-resource Indic languages is largely untested. Lost in Odia takes a first step at that question, with Odia as the test case.
