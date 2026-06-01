<div align="center">

# Nazm-AI

**Open-source AI tools for Quranic study — revealing the Book's inner coherence.**

In the classical Quranic sciences, *naẓm* (نَظْم) is the discipline of *coherence*: the study of how verses, words, and themes are ordered into a single, interconnected whole. Nazm-AI builds software that makes that coherence visible — using AI to surface the connections scholars have always known were there.

[Open Hikmah](https://openhikmah.com) · [Repositories](https://github.com/orgs/Nazm-AI/repositories) · [Discussions](https://github.com/orgs/Nazm-AI/discussions)

</div>

---

## 🌿 Open Hikmah

> **An AI-powered Quran knowledge graph.** Search any verse, drop it onto an infinite canvas, and let AI surface the connections — shared root words, thematic resonance, theological contrast. The Quran's internal architecture emerges as you explore.

🔗 **Live:** **[openhikmah.com](https://openhikmah.com)** &nbsp;·&nbsp; 📦 **Code:** **[Nazm-AI/open-hikmah](https://github.com/Nazm-AI/open-hikmah)**

### What it does

- **🕸️ Canvas** — An infinite graph of verse nodes joined by AI-generated edges. Expand any verse by **Theme**, **Root Word**, or **Contrast**, then click an edge to read the reasoning behind the connection.
- **🔍 Search** — Direct reference lookup (`2:255`), full-text keyword search, and **semantic search** powered by verse embeddings. One click adds any verse to the canvas.
- **🧩 Knowledge graph** — Connections are persisted and grow over time, so the graph gets richer the more the community explores it.
- **🔗 Shareable canvases** — Every canvas state serialises to a single URL you can copy and share.
- **🔊 Audio** — Play all verses on a canvas in Quran order with a single button.
- **✨ 99 Divine Names** — The complete Asmāʾ al-Ḥusnā with Arabic script, root morphology, a Maturidi taxonomy, a verse feed, and contemplative reflections.
- **🔖 Bookmarks** — Save verses to your account; synced across devices via the Quran Foundation API.
- **🏆 Social** — Daily engagement streaks, a friends leaderboard, and head-to-head challenges (24h / 48h / 7d).

---

## 🕌 Theological grounding

Software that touches sacred text carries responsibility. Open Hikmah is built to a deliberate standard:

- **Maturidi / Hanafi tradition** — the project's theological frame of reference. Positions are attributed with care; schools are never conflated.
- **Strict Tanzīh (transcendence)** — divine attributes are never described in ways that imply physical form, location, or resemblance to creation. This constraint is encoded directly into the AI prompts.
- **Verified references only** — every verse reference is validated against canonical sources before it is shown. The system rejects anything it cannot verify; the model is never trusted to recall scripture from memory.
- **Sacred data, even in tests** — real, plausible Arabic is used throughout — never placeholder text in place of the Word.

---

## 🛠️ Tech stack

| Layer | Choice |
|-------|--------|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Canvas | @xyflow/react |
| State | Zustand |
| Styling | Tailwind CSS v4 |
| AI | Anthropic Claude (adaptive thinking), with Google Gemini as fallback |
| Semantic search | Gemini embeddings + PostgreSQL `pgvector` |
| Quran data | alquran.cloud + Quran Foundation API |
| Auth | Quran Foundation OAuth2 (PKCE) |
| Database | PostgreSQL + Drizzle ORM |
| Testing | Vitest + Testcontainers |
| CI | GitHub Actions |

---

## 🤝 Get involved

We welcome contributors — engineers, designers, and people with knowledge of the Islamic sciences alike.

- 📖 Read the [contributing guide](https://github.com/Nazm-AI/open-hikmah/blob/main/CONTRIBUTING.md) before opening a PR.
- 🐛 Found a bug or have an idea? [Open an issue](https://github.com/Nazm-AI/open-hikmah/issues).
- 💬 Questions or discussion? Head to [Discussions](https://github.com/orgs/Nazm-AI/discussions).
- 🔒 Found a security issue? Please report it privately — see our [security policy](https://github.com/Nazm-AI/.github/blob/main/SECURITY.md).

Open Hikmah is released under the **MIT License** — free to use, study, and build upon.

---

<div align="center">

*"We have made it easy to learn lessons from the Quran: will anyone take heed?"*
**— Qur'an 54:17** (trans. Abdel Haleem)

<sub>Built with care by the Nazm-AI community.</sub>

</div>
