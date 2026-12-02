# LinkedIn Character Limits & Plain-Text Formatting Reference

## 1. Platform Ceilings & Safe Target Bands

| Field | LinkedIn Max | Recommended Target | Why Stay Below Max |
| :--- | :--- | :--- | :--- |
| **Headline** | 220 chars | 120 – 165 chars | Truncates cleanly on mobile search results without cutting primary keywords. |
| **About** | 2,600 chars | 1,600 – 2,350 chars | Leaves headroom for future edits and keeps recruiter scan time under 20 seconds. |
| **Experience** | 2,000 chars | 1,000 – 1,550 chars | Prevents truncation on paste and avoids wall-of-text fatigue. |

## 2. Plain-Text Formatting Rules (`.txt` Files)

LinkedIn strips or displays raw Markdown characters literally. Always follow these rules for `.txt` outputs:

- **Bullets:** Use standard Unicode dot `• ` (U+2022) — never `- ` or `* `.
- **Emphasis:** Use clear `Category Label: Description` prefixes instead of `**bold**` Markdown.
- **Emojis:** Use sparingly and structurally (at most 1–3 subtle section anchors like `🛠️`, `💬`, `📧`), never emoji clutter on every bullet.
- **Separators in `experiences.txt`:** Wrap metadata headers with `====` dividers so the user knows **not** to copy the header line into LinkedIn's description box.

## 3. Above-the-Fold Rule for `About`

LinkedIn collapses the `About` section after roughly **250–300 characters** on desktop and **~120 characters** on mobile behind a *"...see more"* toggle.
- Paragraph 1 MUST state: **Target Seniority + Years of Experience + Core Stack + Primary Engineering Domain**.
- Avoid generic openings (*"Passionate developer who loves solving complex challenges..."*).

## 4. Sober Engineering Scope vs. Metric Stacking

A common failure mode in AI-generated LinkedIn `About` sections is repeating every percentage from the resume in one dense list (e.g., *"70% faster, 40% lower latency, 30% cheaper, 80% coverage, 50% fewer bugs"*).
- **In `About`:** Describe **engineering scope and problem classes** (*high-volume migrations, event-driven microservices, regulatory integrations, cloud modernization, AI agent engineering*).
- **In `Experiences`:** Anchor each role with **concrete, verified metrics** scoped to that exact job.
