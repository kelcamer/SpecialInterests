# Rules

## 1. Every new web app gets added to this index

When Kelsey publishes another web app, add it here. Not "eventually" — as
part of shipping it. An app that isn't on this page is invisible.

This is the front door to everything at `github.com/kelcamer`. It only
works if it stays complete.

### How to add one

Append an entry to the `APPS` array in [`src/data/apps.js`](src/data/apps.js).
That single object drives the count in the header, the spectrum band and
the card — there is nothing else to update.

```js
{
  id: "short-slug",              // unique, lowercase
  name: "What It's Called",      // use the app's real <title>
  kicker: "Category",            // 1–2 words, e.g. "Training", "Case atlas"
  measures: "what it shows",     // the small mono line, e.g. "50 grooves"
  blurb: "One or two sentences saying what it actually does.",
  url: "https://kelcamer.github.io/REPO/",
  repo: "REPO",                  // repo name, shown as /REPO
  pen: "blue",                   // colour identity — see below
  trace: "steps",                // readout drawn for it — see below
}
```

Then `npm run build` to check it compiles, commit, and push. The Pages
workflow deploys on every push to `main`.

### Writing the blurb

Take it from the app's own `<title>` and `<meta name="description">`
where those exist. Say what the app does, not why it's interesting.
Don't invent capabilities it doesn't have.

### Colours (`pen`)

`blue` · `rose` · `violet` · `green` · `teal` · `amber` · `red` · `lime`

One hue per app. Reusing a hue is fine once they are all taken, but give
neighbouring cards different ones so the grid stays readable. Any new
colour must clear 4.5:1 contrast against white, because the spectrum
bands carry white text on `--solid`.

### Readouts (`trace`)

Defined in [`src/components/Trace.jsx`](src/components/Trace.jsx):

| kind | what it draws | used for |
|---|---|---|
| `steps` | square wave | reaction-time drills |
| `ticks` | marks along a timeline | a dated register |
| `contour` | a sagittal outline | brain-region atlases |
| `diverging` | bars either side of a midline | values that run high or low |
| `histogram` | bars off a baseline | counts per period |
| `sixteenths` | a 16-step grid | rhythm |
| `strums` | down and up strokes on a 16-step grid | strum patterns |
| `tally` | five-bar gates | a running score |
| `channels` | four stacked live traces, one of them noisy | multi-channel recording |
| `tiles` | rows of fixed-width letter blocks | words as colour strips |
| `beams` | ceiling emitters with beams on and off | the Spy Fox laser hallway |

Reuse one if it fits. If the new app measures something none of these
describe, write a new generator rather than forcing a bad match — the
trace is supposed to say something true about the app.

## 2. The title is set in the Fisher-Price magnet colours

The letters of "Special Interests" are coloured like the Fisher-Price
plastic alphabet magnets (the set sold 1971-1990): the rainbow minus
indigo — red, orange, yellow, green, blue, purple — cycling from A. So A
is red, E is blue, and G starts the cycle over.

That set is not decoration. Witthoft, Winawer & Eagleman (2015, PLoS ONE
10(3):e0118996, [PMID 25739095](https://pubmed.ncbi.nlm.nih.gov/25739095/))
found more than 6% of American grapheme-colour synesthetes match these
exact colours, rising to 15% of those born 1975-1980 — the toy taught a
generation its letter colours. The paper notes G and Y are red in the
toy, which is what pins the phase of the six-colour cycle.

The colour belongs to the **letter**, not to its position in the title:
every "e" is the same blue, both "s"es the same red. If a letter's
colour ever varies by position, that's a bug — the consistency is the
entire point, and the toy gives it for free because the cycle is defined
on the alphabet.

The map lives in [`src/data/synesthesia.js`](src/data/synesthesia.js),
one line per letter. Change a hue there and nothing else needs touching.

The hexes in `styles.css` are the plastic colours, adjusted for light
mode only as far as legibility needs. Orange is darkened to clear the
3:1 that large bold text needs. Yellow is the exception: darkening it
that far turns it brown, so it keeps the highlighter brightness and
`.ltr-yellow` gives it a hairline dark outline instead — the edge
carries the letterform, not the fill. Copy that pattern for any future
hue that can't pass on its own rather than darkening it into a
different colour. Dark mode needs none of it.

The title's face is **Fredoka 700** (`--toy`), the nearest thing on
Google Fonts to moulded plastic: even stroke weight, round terminals,
wide apertures. Checked side by side against Baloo 2 800, M PLUS
Rounded 1c 900 and Nunito 900 at title size. It is the title's alone —
card names stay on `--display` (Bricolage Grotesque), so the toy
reference doesn't spread across the page. Tracking sits near zero;
magnets read as separate tiles and tight display tracking fights that.

The title is set in **capitals**, because the magnet set has no
lowercase. It's a `text-transform`, not retyped text — the markup still
says "Special Interests", so that's what a screen reader announces and
what the tab shows. Keep it that way.

## 3. Keep the structure predictable

The page is loud on purpose, but every card carries the same fields in
the same order, and nothing moves unless it's pointed at. Motion stays
behind `prefers-reduced-motion`. Colour is where the energy goes;
layout stays boring so the page is easy to scan.

## 4. Check the links still work

Apps get renamed and repos get restructured. Before shipping a change
here, confirm every `url` in `apps.js` still returns 200 — a dead link on
the front door is worse than a missing app.
