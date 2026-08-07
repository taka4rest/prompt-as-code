# Contributing to the Prompt Engineering Standards

Thank you for your interest in paving the road.
To establish a global standard, we prioritize **reproducibility**, **universality**, and **engineering rigor**.

## Governance Model

This project currently operates under a "Benevolent Dictator for Life" (BDFL) model to ensure rapid initial iteration and consistency.
However, our roadmap includes transitioning to a **Steering Council** model as the community matures, inviting maintainers from diverse organizations to ensure vendor neutrality.

## How to Contribute

### 1. Report Issues
If you find a syntax that behaves inconsistently across models (e.g., works in GPT-4 but breaks in Gemini), please file an Issue with reproduction logs.

### 2. Submit a PEP (Prompt Engineering Proposal)
We treat prompt patterns like software protocols. Major changes require a PEP.

**PEP Requirements:**
1.  **Fork & Create**: Create `peps/pep-XXXX.md`.
2.  **Strict Verification**: Your proposal must include a "Verification Grid".
    * ✅ **Universal**: Works on GPT-5.6, Claude Opus/Fable/Sonnet 5, Gemini 3.x.
    * ⚠️ **Model-Specific**: Clearly marked as "Vendor Extension" (e.g., specific to Claude).
3.  **No "Vibes"**: Proposals like "Add 'Please'" will be rejected unless accompanied by statistically significant benchmark data (N>50).

### 3. Verification Guidelines (The "No Magic Spells" Rule)
We are engineers, not wizards.
* **Do not** propose superstitious prompts ("Take a deep breath", "I will tip you $20").
* **Do** propose structural improvements (Delimiters, Chain-of-Thought structures).
* **Evidence**: Attach a link to a Gist or log demonstrating the improvement.

### 4. Translations
We welcome translations in `translations/`.
Please ensure technical terms map to the Glossary in `STANDARDS.md`.

## License & CLA

By contributing, you agree that your contributions will be licensed under **CC-BY-SA 4.0**.
For major corporate contributions, we are open to discussing dual-licensing or foundation ownership in the future.