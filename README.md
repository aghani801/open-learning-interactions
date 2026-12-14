# OpenInteract

Create portable quizzes, flashcards and matching activities for digital learning. Visual authoring, learner preview, answer feedback, and local JSON or HTML exports. Part of OpenLearning Tools, an early-stage open-source collection.

[Launch on GitHub Pages](https://aghani801.github.io/open-learning-interactions/) (requires Pages deployment) · [Example quiz](examples/sample-quiz.json) · [Automated checks](https://github.com/aghani801/open-learning-interactions/actions)

![Workflow diagram](docs/workflow.svg)

## Run locally

Run `python3 -m http.server 8000 --bind 127.0.0.1` and open http://127.0.0.1:8000. Choose an activity type, click **Load sample**, and check the learner preview. Create or edit visual items and use **Use visual items** to update the preview. Advanced authors can also edit or import JSON.

## Functionality and limits

- Multiple-choice quizzes, flashcards and matching exercises with keyboard-friendly native controls.
- Visual authoring, input validation, score and feedback for quiz and matching previews.
- Save editable JSON or standalone script-free HTML with answer reveal. Exported matching activities reveal definitions rather than scoring selections, and exported quizzes do not calculate a score. No SCORM or xAPI tracking, branching or LMS integration yet. Up to 50 items.
- HTML export escapes untrusted text and has a restrictive CSP. No runtime third-party libraries or external data transmission.

## Development

Node.js 22 or later: `npm test` and `npm run check`. Export before refresh. Local source checks are heuristic, not malware certification. See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [ROADMAP.md](ROADMAP.md) and [LICENSE](LICENSE) (MIT). No certification or affiliation claims.


## Interface preview

![Cropped preview of the locally tested application](docs/preview.webp)
