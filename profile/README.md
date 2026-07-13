<div align="center">

# OpenHikmah

### Open-source AI tools for Quranic study — revealing the Book's inner coherence.

<br/>

[![Open Hikmah — Live](https://img.shields.io/badge/Open_Hikmah-openhikmah.com-1f8a4c?style=for-the-badge&logo=safari&logoColor=white)](https://openhikmah.com)
[![CI](https://img.shields.io/github/actions/workflow/status/OpenHikmah/openhikmah-web/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI)](https://github.com/OpenHikmah/openhikmah-web/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](https://github.com/OpenHikmah/openhikmah-web/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/OpenHikmah/openhikmah-web?style=for-the-badge&logo=github&logoColor=white&color=383838)](https://github.com/OpenHikmah/openhikmah-web/stargazers)

<br/>

In the classical Quranic sciences, *naẓm* (نَظْم) is the study of **coherence** — how verses, words, and themes are ordered into a single interconnected whole.
**OpenHikmah builds software that makes that coherence visible, using AI to surface the connections scholars have always known were there.**

[**Explore the app**](https://openhikmah.com) &nbsp;•&nbsp; [**Browse the code**](https://github.com/OpenHikmah/openhikmah-web) &nbsp;•&nbsp; [**Join the discussion**](https://github.com/orgs/OpenHikmah/discussions)

</div>

---

## Open Hikmah

> **An AI-powered Quran knowledge graph.** Search any verse, drop it onto an infinite canvas, and let AI surface the connections — shared root words, thematic resonance, theological contrast. The Quran's internal architecture emerges as you explore.

<div align="center">

[![Visit openhikmah.com](https://img.shields.io/badge/Try_it_now-openhikmah.com-1f8a4c?style=for-the-badge)](https://openhikmah.com)

</div>

### What it does

| Feature | Description |
|---------|-------------|
| **Canvas** | An infinite graph of verse nodes joined by AI-generated edges. Expand any verse by **Theme**, **Root Word**, or **Contrast** — click an edge to read the reasoning behind the connection. |
| **Search** | Direct reference lookup (`2:255`), full-text keyword search, and **semantic search** powered by verse embeddings. One click adds any verse to the canvas. |
| **Knowledge graph** | Connections are persisted and grow over time — the graph gets richer the more the community explores. |
| **Shareable canvases** | Every canvas state serialises to a single URL you can copy and share. |
| **Audio** | Play all verses on a canvas in Quran order with a single button. |
| **99 Divine Names** | The complete Asmāʾ al-Ḥusnā — Arabic script, root morphology, a Maturidi taxonomy, a verse feed, and contemplative reflections. |
| **Bookmarks** | Save verses to your account; synced across devices via the Quran Foundation API. |
| **Social** | Daily engagement streaks, a friends leaderboard, and head-to-head challenges (24h / 48h / 7d). |

---

## Theological grounding

Software that touches sacred text carries responsibility. Open Hikmah is built to a deliberate standard:

- **Maturidi / Hanafi tradition** — the project's theological frame of reference. Positions are attributed with care; schools are never conflated.
- **Strict Tanzīh (transcendence)** — divine attributes are never described in ways that imply physical form, location, or resemblance to creation. This constraint is encoded directly into the AI prompts.
- **Verified references only** — every verse reference is validated against canonical sources before it is shown. The model is never trusted to recall scripture from memory.
- **Sacred data, even in tests** — real, plausible Arabic throughout — never placeholder text in place of the Word.

---

## Built with

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
<br/>
![Anthropic Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

</div>

<details>
<summary><b>Full stack details</b></summary>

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

</details>

---

## Get involved

We welcome contributors — engineers, designers, and people with knowledge of the Islamic sciences alike.

[![Contributing Guide](https://img.shields.io/badge/Contributing_Guide-blue?style=for-the-badge)](https://github.com/OpenHikmah/openhikmah-web/blob/main/CONTRIBUTING.md)
[![Open an Issue](https://img.shields.io/badge/Open_an_Issue-red?style=for-the-badge)](https://github.com/OpenHikmah/openhikmah-web/issues)
[![Discussions](https://img.shields.io/badge/Discussions-7048e8?style=for-the-badge)](https://github.com/orgs/OpenHikmah/discussions)
[![Security Policy](https://img.shields.io/badge/Security_Policy-181717?style=for-the-badge)](https://github.com/OpenHikmah/.github/blob/main/SECURITY.md)

---

<div align="center">

*"We have made it easy to learn lessons from the Quran: will anyone take heed?"*
**— Qur'an 54:17** (trans. Abdel Haleem)

<sub>Built with care by the OpenHikmah community.</sub>

</div>
