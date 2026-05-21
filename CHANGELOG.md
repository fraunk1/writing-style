# Changelog

All notable changes to the Executive Operator writing style card are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions are tagged on the [GitHub repo](https://github.com/fraunk1/writing-style/tags).

## [1.1] — 2026-05-21

### Added
- New **Template selection** section in `README.md` and parallel `template_selection` object in `style-card.json` — decision table mapping audience type to template, plus an explicit `internal_ops_at_fyi_scale` shape (~150 words paragraph prose, no headers/bullets, no formal signature block, "Sharing as an FYI." close)
- `TEMPLATE SELECTION` block added to the Prompt Insert (Full) for downstream paste targets (Gemini, Cursor, Claude Projects)

### Changed
- Clarified that template choice is driven by *audience type*, not *distribution width*. A C-suite-wide distribution alone does not by itself trigger `executive_brief` — what matters is whether recipients are external/board-chair or internal colleagues.

### Why
- Triggered by the 2026-05-21 Doctronic outcomes brief: drafted as `executive_brief` (~500 words, section headers, bulleted breakdown, formal signature block) but sent as `internal_ops` (~150 words plain prose, "Sharing as an FYI." close). Audience was full FSMB senior leadership — distribution looked like an executive brief, but the content was internal-staff FYI. The card had templates but no audience-routing guidance, so the wrong-template fit was easy to make.

## [1.0] — 2026-05-20

### Added
- Initial style card derived from Microsoft Copilot's analysis of real sent-email corpus
- 6 core principles, 3-tier tone definition, 5 voice characteristics
- 5 reusable templates (`executive_brief`, `formal_invitation`, `internal_ops`, `quick_alignment`, `scheduling_outreach`)
- 5 signature phrases observed across the corpus
- Two paste-ready prompt inserts (≤1500 chars for ChatGPT/Copilot, full for Gemini/Cursor)
- Companion guidance pointing to project-specific content rules

### Source corpus
- Microsoft Copilot analysis of Frank's actual sent email (May 2026)
- Descriptive, not aspirational — derived from real samples
