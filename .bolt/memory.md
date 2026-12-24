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
- Contributor profiles: role heading + bilingual bio + optional external institutional link (e.g., university/GWZO/YouTube profile pages).
- All content is bilingual — every new section needs both EN and MK strings.

## Decisions, constraints & rationale

- Roundtable video embed/link: https://www.youtube.com/watch?v=h8z8KM_CaVQ (used for both the paper's video button and recording section).
- General contact: contact@gmfe.org; website www.gmfe.org.
- External contributor profile links for the 2026-004 paper are placeholders pending verified URLs (Goce Delčev University, GWZO, University of Graz, State Archives, Kire Trajkov's channel) — flagged to user; either replace with real URLs or strip links to text-only.

## Open questions & assumptions

- Actual URLs for the six contributor profile links on paper 2026-004 are unverified placeholders — awaiting user-provided links or a decision to remove them.
- Assumed the papers data structure can be extended with new optional sections (video, contributors, editorial note) without breaking existing papers.
- Assumed future roundtable papers will reuse the same bilingual paper-template pattern.