# A2 Editorial
A small macOS application for preparing bilingual technical publications.

## Design problem
A technical note in two languages needs readable right-to-left typography, consistent source references and an accurate record of what has been booked. A finished graphic alone says nothing about whether a publisher accepted the post.

## Engineering decisions
- Python validates language coverage, repeated openings, graphic labels and calendar slots before rendering.
- AppKit measures each line and lays out Persian and English independently on a portrait canvas. Oversized labels fail a build so they can be rewritten.
- A local proof sheet groups each bilingual note with its source and publication state. A booking requires a separate confirmation step.
- A local lock serializes updates. A fingerprint protects the approved copy during reconciliation.

## Scope
The application prepares editorial assets and records confirmations. Publication happens through a separate scheduling service. The source code, unpublished material and operational records remain private.

## Release notes
### v1.0.0
Added paired daily slots, bilingual image rendering and a calendar preview. The initial test suite checks language and timing, rejects duplicate or malformed content and verifies transitions from reserved to scheduled to published.

### v1.1.0
Added feature covers with bilingual headlines, accessible descriptions and photographic or illustrated source material. The layout keeps typography separate from the photograph, preserving legibility when the image is viewed at phone size. A preflight check links the selected asset to the right calendar entry.

### v1.1.1
Writers can now phrase the English and Persian versions independently. A technical walkthrough can end with the result of a test, while an interview can close with a question. Validation catches empty paragraphs in either version. Regression tests cover mixed endings, missing language coverage and repeated content.
