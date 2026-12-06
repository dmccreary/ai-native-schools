# The Factory Day vs. the AI-Native Day — Image Generation Prompt

This prompt makes the painted poster for the sim. It leaves an empty band of sky across the
top 15% of the image. The interactive overlay puts two column headers in that band:
**Factory School Model** over the left building and **AI-Native School Model** over the
right one (set in `headers` in `data.json`).

Save the result as `factory-vs-ai-native-day.png`, change `image` in `data.json` from
`factory-vs-ai-native-day-with-header-band.png` to that file name, then check the six zones
with `main.html?edit=true`. Every position below is measured from the top of the full image,
band included, so the zones should need little or no adjustment.

Please generate a new image.

## Critical Rule

**This image must contain absolutely no text, letters, numbers, labels, arrows, callout
lines or annotation marks of any kind — including a title, a heading, a sign on either
building, writing on the chalkboards, numerals on the clocks, or words on screens.**
All labeling, the column headers and the title are added by an interactive HTML overlay.
Chalkboards show only simple chalk shapes. Clock faces show only tick marks and hands.

## Image Specifications

- **Format**: PNG
- **Dimensions**: 1600 × 940 px (landscape, about 17:10)
- **Style**: warm, painted editorial illustration with soft brushwork and clean shapes, like a
  high-quality picture-book cross-section ("cutaway") of two buildings. Friendly, simple
  figures with readable poses; no caricature. Suitable for an adult education textbook.
- **View**: straight-on side elevation. Both buildings are cut open with the front wall
  removed, so every room is visible as a box. Floors are flat, horizontal and aligned
  between the two buildings.

## Palette

| Use | Color |
|---|---|
| Left sky (overcast) | #C9CCD1 fading to #E9E7E2 |
| Factory brick | #A9503A with mortar #8A3D2B |
| Factory interior walls | #D8D3C9; floors #9C9284; slabs #6D6A66 |
| Factory student uniforms (all identical) | #8094A8 |
| Chalkboards | #2F5E4A in a #8B5A2B frame; chalk #E8EFE9 |
| Right sky (clear) | #BFE3F6 fading to #F3FAF6 |
| AI-native walls | exterior #E9D8B4, interior #FBF3E2, wood floors #C9A97C |
| AI-native roof trim and coach clothing | #2A9D8F |
| Learning path | #E9C46A with a #FFF6DC dashed centerline |
| Student clothing on the right (varied) | #E76F51, #2A9D8F, #6A4C93, #F4A261, #3A86FF, #E5398A, #8ECAE6, #FFD166 |
| Ground | asphalt #8D8B86 under the left building, grass #7DB65E under the right |

## Overall Layout

The image is split down the middle. The left half (0–50% from left) has a grey, hazy sky;
the right half (50–100%) has a clear blue sky. Ground runs across the bottom 5.5% of the
image (from 94.5% from top to the bottom edge).

- **Header band (0–15% from top)**: open sky only, kept pale and calm — the light grey of the
  left sky on the left, the pale blue of the right sky on the right. **Nothing reaches into
  this band**: no roof, smokestack, smoke, solar panels, tree tops, birds or clouds. Two
  column headers are overlaid here, centered at 25% and 75% from left, about 7.5% from top.
- **Left building (factory school)**: outer walls from 1.9% to 48.1% from left, rising from
  the ground (94.5% from top) to a roof line at 25.6% from top.
- **Right building (AI-native school)**: outer walls from 51.9% to 98.1% from left, same
  ground and roof lines.
- **Each building has three floors of the same height**, separated by thin floor slabs:
  - Top floor (the teacher's room): interior from 26.9% to 45.6% from top.
  - Middle floor (the morning): interior from 46.9% to 69% from top.
  - Bottom floor (the afternoon): interior from 70.3% to 93.2% from top.
  - Room interiors run from 2.5% to 47.5% from left (left building) and from 52.5% to
    97.5% from left (right building).
- **Keep the top 5% of each room calm** (plain wall), since an overlay label chip appears
  there at the horizontal center of each room when the reader hovers.

## What to Draw

### 1. Factory school exterior

**Position**: left building, 1.9–48.1% from left. **Visual**: red brick walls; a grey
sawtooth factory roof of six teeth from 20.1% to 25.6% from top, each tooth with a strip of
glazing; a brick smokestack from 40.6% to 43.1% from left, rising to 16.7% from top, with a
short wisp of grey smoke drifting to the right and staying below 15% from top. No sign, no
lettering.

### 2. AI-native school exterior

**Position**: right building, 51.9–98.1% from left. **Visual**: warm cream walls; a flat
roof with a teal (#2A9D8F) trim band at 24.4–25.6% from top; five dark blue solar panels from
53.8% to 74.8% from left (21–24.4% from top); a rooftop garden of low rounded shrubs and two
small trees from 77.5% to 96% from left, with the tree tops staying below 16% from top. A
leafy tree stands at the far right edge on the grass, also below 16% from top. Two small
white clouds may float in the right sky between 16% and 20% from top, beside the roof
garden.

### 3. Between the buildings

**Position**: the narrow gap, 48.1–51.9% from left. **Visual**: a thin white dotted line
running down from 46.9% to 93.2% from top; a small red apple at 36.3% from top (beside the
teacher floors); a pale yellow rising sun with short rays at 57.5% from top (beside the
morning floors); a deeper orange sun at 81.7% from top (beside the afternoon floors).

### 4. Factory top floor: the teacher as lecturer and grader

**Position**: 2.5–47.5% from left, 26.9–45.6% from top. **Visual**: dull grey-beige room. A
chalkboard with a chalk triangle and circle at 4.4–16.3% from left (31.2–39.7% from top); an
empty wooden lectern with a pointer leaning on it at 17.8–20.3% from left. A small window
at 24.7–29% from left showing a dark night sky with a crescent moon and two stars. A tired,
grey-haired teacher sits slumped at about 31% from left, facing right toward a long desk
(32.5–43% from left) piled with four tall, uneven stacks of paper, a mug, and a small blue
desk lamp. A large clock at 45% from left, 31.2% from top.

### 5. Factory middle floor: the morning

**Position**: 2.5–47.5% from left, 46.9–69% from top. **Visual**: a chalkboard with a
triangle and circle at 3.9–11.4% from left (49.9–57.9% from top). A teacher stands at 6.6%
from left, pointing at the board. A large clock at 16% from left, 51.6% from top, and a red
wall-mounted school bell at 20.6% from left, 51.1% from top. Two plain windows at
37.5–46% from left (49–55% from top). **Two rows of seven identical students** fill
15–46% from left, all in the same blue-grey uniform (#8094A8), all the same size, all
seated at small wooden desks facing left toward the board, like a production line. The
back row is slightly higher and smaller than the front row, offset by half a desk.

### 6. Factory bottom floor: the afternoon

**Position**: 2.5–47.5% from left, 70.3–93.2% from top. **Visual**: exactly the same room as
the morning, one floor down: chalkboard (now showing a chalk map outline and a globe) at
3.9–11.4% from left, 73.7–81.3% from top; a different teacher standing beside it; the same
large clock (16% from left, 75.4% from top) and red bell (20.6% from left, 74.5% from top);
windows with warm late-day light. The same two rows of identically dressed students, but
four of them have their heads down on their desks, bored or tired.

### 7. AI-native top floor: the teacher as coach and mentor

**Position**: 52.5–97.5% from left, 26.9–45.6% from top. **Visual**: a warm, sunlit room. A
large window at 53.8–60.6% from left (29.9–39.7% from top). A white planning board covered
with colored sticky notes (no writing) at 63.1–75% from left, 30.3–40.5% from top. Two
armchairs facing each other: a teacher in teal sits in a teal chair at about 79% from left,
leaning in toward a student in orange sitting in a coral chair at about 92% from left.
Between them, a low table at 83.8–87.5% from left holds a tablet showing a small bar chart
of colored bars (no numbers). A potted plant at 96% from left; a small clock at 95% from
left, 31.2% from top.

### 8. AI-native middle floor: the compressed morning

**Position**: 52.5–97.5% from left, 46.9–69% from top. **Visual**: a winding golden
learning path painted along the back wall, curving up and down from 53.8% to 96.9% from
left between 49% and 58.4% from top. Six small triangular flags stand on the path at
different points (about 56%, 63%, 69%, 76%, 83% and 92% from left), each flag the color of
one student's shirt, showing that every student is at a different place. Below the path,
on the floor (floor line at 67.5% from top):

- Three students at small desks with laptops at about 55.6%, 61.6% and 67.5% from left,
  each in a different color and slightly different size (mixed ages).
- A student standing and stretching both arms high, away from the screen, at 72.5% from left.
- A round table at about 80.6% from left with paper on it (no screens): two students sit
  at it while a coach in teal with a yellow lanyard stands and leans in to help.
- One student in pink sits alone at a laptop in the far corner at about 92% from left,
  hunched forward (the isolation risk).
- A small clock at 96.3% from left, 58.4% from top.

### 9. AI-native bottom floor: the pro-social afternoon

**Position**: 52.5–97.5% from left, 70.3–93.2% from top. **Visual**: an open, busy space with
four areas from left to right:

- **Project table** at 55–64.4% from left with a small wheeled robot on it (about 59.6%
  from left, 82.2% from top). Four students crowd around it, one pointing; an adult
  facilitator in teal with a lanyard watches at 67.2% from left.
- **Stage** at 69.1–79.6% from left: a low wooden platform with red curtains hanging from
  72.8% from top; two students perform with arms open wide under a soft spotlight.
- **Workshop** at 81.3–88.1% from left: a pegboard of tools (saw, hammer, wrench) on the
  wall (74.5–81.3% from top) above a wooden workbench with a block of yellow wood; a student
  in blue swings a hammer.
- **Garden** at 89.4–96.9% from left: a tall glass wall to the outside, with a raised
  wooden planter bed (87.7–91.9% from top) of green plants and red tomatoes; a student in
  orange waters it with a watering can.

## Layout Notes

- **Leave the top 15% of the image as empty, pale sky.** The two column headers are laid
  over it, so any object, smoke or cloud there would collide with them.
- Keep the floor slabs, outer walls and the gap between the buildings exactly where the
  percentages say, because the six interactive zones are the six room interiors.
- The two buildings must read as the same three-floor structure, so the comparison is
  floor by floor: same heights, same slab lines, very different use.
- The left building should feel uniform, grey and clock-driven; the right building warm,
  varied and full of movement. Avoid making the left building sinister: it is orderly and
  tired, not cruel.
- Figures must be readable when the image is shown about 800 px wide: clear silhouettes,
  no tiny detail that carries meaning.
- **Again: no text, letters, numbers or symbols anywhere in the image — no signs, no
  writing on boards or screens, no clock numerals, no title, and no header text in the top
  band.**
