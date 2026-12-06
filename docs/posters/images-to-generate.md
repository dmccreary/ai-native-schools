# Poster Images to Generate

All 13 overlay posters already work. Each one has a background SVG drawn by a
`make-*-svg.py` script, and every image named in a `data.json` exists on disk.
The images below are **optional painted upgrades**. Generate them from the
listed prompt, using a text-to-image tool, wherever a painted scene would look
better than flat SVG shapes.

Every image must contain **no text at all**: no title, labels, numbers, signs or
writing on screens. All words live in `data.json`.

## Generated painted upgrades (active)

| # | Poster | Chapter | Prompt | Save as | Notes |
|---|---|---|---|---|---|
| 1 | Promise and Peril: Five AI-First Cases | 22 | `docs/sims/promise-and-peril-cases/image-prompt.md` | `promise-and-peril-cases.png` | Ideas doc says "best painted". Highest priority |
| 2 | The Factory Day vs. the AI-Native Day | 3, 20 | `docs/sims/factory-vs-ai-native-day/image-prompt.md` | `factory-vs-ai-native-day.png` | The book's core comparison |
| 3 | The Student Record Vault | 10 | `docs/sims/student-record-vault/image-prompt.md` | `student-record-vault.png` | Callout markers may need small nudges |
| 4 | The EdTech Hype Cycle | 15 | `docs/sims/edtech-hype-cycle-overlay/image-prompt.md` | `edtech-hype-cycle.png` | Positions match the SVG |
| 5 | Crossing the Chasm | 15 | `docs/sims/crossing-the-chasm-overlay/image-prompt.md` | `crossing-the-chasm.png` | Recalibrate markers afterwards |

## Generated alternative (SVG remains active)

| # | Poster | Chapter | sim-id | Notes |
|---|---|---|---|---|
| 6 | What a Textbook Costs per Student | 7 | `textbook-cost-per-student-poster` | Generated `textbook-cost-per-student.png` using the new `image-prompt.md` in this sim folder. The SVG remains active because the painting does not preserve exact cost proportions |

## SVG is the right choice (no image needed)

These posters are diagrams built from simple shapes, so a painting would add
little: Five Levels: Textbooks and Cars (Ch 6), Seat Time vs. Mastery (Ch 3, 11),
Anatomy of a Learning Record (Ch 8), Answer Machine vs. Thinking Tutor (Ch 12),
The Rider, the Elephant and the Path (Ch 19), Kotter's Mountain Trail (Ch 17),
and Schein's Culture Iceberg (Ch 17, 18).

## After generating an image

1. Save the PNG in the sim's folder under the name in the table.
2. Change `image` in `data.json` (and `src` in `main.html` where the prompt says so).
3. Open `main.html?edit=true` and check that every marker or zone still lines up.
4. Leave `status: built`. Only the author moves a sim to `approved`.

## Generation results — November 5, 2026

All six requested PNGs were generated with the built-in image-generation tool and
saved in their respective `docs/sims/<sim-id>/` folders. The five active upgrades
use the prompt files listed above. The cost alternative uses
`docs/sims/textbook-cost-per-student-poster/image-prompt.md`.

The first five posters now reference their PNGs. Their interactive coordinates
were recalibrated and checked in browser edit mode. All six lesson pages remain
`status: built`; the original SVGs are retained. The cost PNG is an optional
illustration only: the SVG remains the teaching graphic because exact heights
encode the illustrative costs.

Native output dimensions are 1672 × 941 for Promise and Peril and 1774 × 887 for
the other five images. They preserve the requested approximate aspect ratios;
they are not the exact pixel dimensions requested in the prompts.

Validation: `mkdocs build --strict` passed. Browser checks confirmed that all five
active PNGs load in edit mode without JavaScript errors. No `scripts/` directory
exists in this repository. Existing build notices list this work-list page and
three claims files outside the navigation.
