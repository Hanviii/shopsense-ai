# ShopSense AI 🛍️

**Share any product. See if it really fits your needs.**

A mobile-first AI assistant for product discovery and buying decisions.
Built for the **iQOO Builders Cup** · Productivity track

> **Status:** idea stage. Everything below describes the planned build, not finished features.

## 🎯 The problem

Buying a laptop with a clear need still means repeating filters on every store, copying specs between tabs and guessing which compromise is worth it.

## 💡 The solution

Say what you need once. ShopSense AI turns it into must-haves and preferences, then applies the same test to every product.

> “I need a laptop under ₹70,000 for programming and machine learning, with at least 16 GB RAM and good battery life.”

| Must have | Prefer |
|---|---|
| Price ≤ ₹70,000 | Longer battery life |
| RAM ≥ 16 GB | Strong CPU / GPU for ML |

## ✨ Planned features

- **Natural-language requests** by text or voice, editable before searching
- **Share to ShopSense:** send a product link or screenshot from a shopping app
- **Clear verdicts:** pass or fail on each must-have, with reasons and data source
- **Trade-off advisor:** when nothing matches, shows the smallest compromises
- **Side-by-side comparison** of shortlisted products

### Trade-off example (illustrative)

Request: 32 GB RAM, dedicated GPU, budget ₹50,000. Nothing qualifies.

| Closest option | You give up | You keep |
|---|---|---|
| ₹58,000 · 16 GB · dedicated GPU | ₹8,000 extra, half the RAM | GPU |
| ₹50,000 · 16 GB · integrated GPU | GPU, half the RAM | Budget |
| ₹74,000 · 32 GB · dedicated GPU | ₹24,000 extra | All specs |

## ⚙️ How it works

```mermaid
flowchart LR
    A[Text / voice] --> C[Requirement extraction<br/>Gemini]
    B[Link / screenshot<br/>on-device OCR] --> D[Matching engine<br/>rules + semantic ranking]
    C --> D
    E[(Product catalogue<br/>PostgreSQL + pgvector)] --> D
    D --> F[Ranked results, explanations,<br/>comparisons]
```

**Design principle:** the LLM never decides whether a product passes. Catalogue data and rules do. The LLM reads the request and words the explanation. Unknown specs are shown as “not verified”.

## 🏗️ Tech stack

| Layer | Technology |
|---|---|
| Mobile app | React Native + Expo (development build) |
| On-device | ML Kit text recognition, Android share target |
| Backend | Python + FastAPI |
| LLM | Google Gemini API |
| Embeddings | Sentence Transformers |
| Database and vector search | PostgreSQL + pgvector |
| Design | Figma |

## 📦 Product data

The first version covers **laptops only**, using a curated catalogue that records the source and date of each entry. Authorised APIs and affiliate feeds may be added later. ShopSense AI does not rely on unrestricted scraping or claim live access to every store.

## 🗺️ Roadmap

- [ ] **Prototype:** laptop catalogue, text requests, screenshot sharing, rule-based ranking
- [ ] **Next:** link sharing, voice input, trade-off advisor, comparison view
- [ ] **Later:** more categories and stores, barcode scanning, Indian languages, price alerts

## 📏 How we will measure success

The same buying task, with and without ShopSense AI: time to a shortlist, apps opened and must-haves missed.

---

**ShopSense AI: Search less. Compare smarter. Decide better.**
