# ARK-Memory — initial deduplication report
Date: 2026-12-28
Branch: `cleanup/initial-audit`

## Method
- Original README preserved byte-for-byte in `archive/README_RAW_2026-12-28.md`.
- A separate cleaned copy removes only subsequent exact duplicate paragraphs whose normalized text is at least 100 characters.
- Short repeated labels, separators, and short phrases are retained.
- No paraphrasing, fact correction, chronology changes, or semantic merging was performed.
- This is a conservative first pass, not a claim that every repeated idea is redundant.

## Result
- Source size: 568,946 characters.
- Paragraph blocks removed from cleaned copy: 1066.
- Approximate characters removed: 196,421.
- Unique normalized paragraphs of at least 100 characters retained: 958.

## Important
The cleaned copy is a navigation/reading aid. The raw archive remains the authoritative historical source. Any future semantic consolidation must preserve attribution, dates, uncertainty, and disagreements between model contributions.
