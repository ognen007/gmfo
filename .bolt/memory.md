# Project memory

## Product intent & audience

- Bilingual (English + Macedonian, EN/MK toggle) publication site for the Global Macedonian Foundation Eternal (GMFE), framework: Vite + React.
- Publishes scholarly "Knowledge Series" content: research papers derived from recorded academic roundtables (e.g., paper GMFE-RP-2026-004 on Macedonian history, identity and cultural continuity; roundtable held 20 Nov 2026, moderated/broadcast by Kire Trajkov on YouTube).
- Audience: English- and Macedonian-speaking academic and public readership interested in Macedonian heritage, history, and identity.

## Brand personality & voice

- Scholarly, institutional, yet accessible; formal editorial tone.
- Careful attribution: historical interpretations belong to speakers; concluding assessments are editorial (explicit editorial note pattern).
- Foundation framing tied to "Vision Eternal 2035" and its Macedonian Heritage & Knowledge Initiative.

## Visual design & UX direction

- Existing site has a research papers list plus detail pages; paper data lives in a central data file; detail pages render per-paper sections.
- Established content pattern per paper: abstract, keywords, research context, recommended citation, research areas, PDF download link, and (for roundtable papers) principal conclusion, roundtable video section, contributor profiles, editorial note.
- Roundtable video CTA styled as a red "Watch the Roundtable / Погледни ја тркалезната маса" YouTube button.
- Contributor profiles: role heading + bilingual bio + external institutional link; link labels render in the active language (EN/MK).
- All content is bilingual — every new section needs both EN and MK strings.

## Decisions, constraints & rationale

- Roundtable video embed/link: https://www.youtube.com/watch?v=h8z8KM_CaVQ (used for both the paper's video button and recording section).
- General contact: contact@gmfe.org; website www.gmfe.org.
- Contributor profile links for paper 2026-004 (five contributors) are now real, user-verified URLs:
  - Kire Trajkov — YouTube channel https://www.youtube.com/@trajkovkire
  - Florian Bieber — University of Graz research portal profile
  - Stefan Troebst — GWZO (Leibniz Institute) alumni/team page
  - Stojko Stojkov — Goce Delčev University (ugd.edu.mk) blog feature page
  - Branislav Svetozarević-Pokorni — arhiv.mk (State Archives) article page
- Long non-ASCII URLs (e.g., arhiv.mk percent-encoded link) are stored as-is in the data file.

## Open questions & assumptions

- Assumed the papers data structure can be extended with new optional sections (video, contributors, editorial note) without breaking existing papers.
- Assumed future roundtable papers will reuse the same bilingual paper-template pattern and contributor-profile link structure.