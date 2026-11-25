# Online CV and animated project diagrams

The same career bank that feeds `/apply` also builds an online CV. Its Projects section has an animated diagram for
each of 15 projects, designed and checked by two Claude Code subagents. The site's source lives in a separate private
repository, because it holds the career record; this page describes how it works.

## The site

- **Static pages from the record.** A Python build script turns JSON files drawn from verified career-bank records
  (projects, timeline, skills, key numbers) into the pages. It refuses to build if a page asks for a project, skill
  group or number that is not in those files.
- **Regional versions from one template.** Each target market gets its own title, summary, project order and skill
  order. A small Cloudflare Worker serves the version that fits the visitor's country; each version also has a fixed
  path for links printed on a CV.
- **A visual one-pager.** A single-page version with a career timeline and a skill-depth chart, plus a PDF, for sending
  directly to a person. ATS uploads stay on the single-column text CV.
- **One list of allowed facts.** Per-application pages may quote only a signed-off facts file in which every number is
  listed as an allowed token. The deploy script copies that file to the NAS, so the pipeline and the site quote the
  same facts.
- **Private by default.** Every page is `noindex`. `robots.txt` admits only the search engines (so they can read the
  `noindex` rule) and LinkedIn's preview fetcher (so a shared link shows a title, summary and image card).

## The diagrams

Each project card shows one SVG that tells one story, played once when the card scrolls into view, with a replay
button.

| Rule | Why |
|---|---|
| One outcome first: a big number or a before/after, then the scale, then the role | A recruiter gives a card about 3 seconds, usually on a phone |
| Four story types: before → after, flow, time, failover | Motion has to explain the project, not decorate it |
| About 3 s for one change; about 6 s on desktop and 5.5 s on a phone for multi-step stories | 3.4 s was too fast to follow |
| CSS keyframes inside the SVG only: no script, no SMIL, no web fonts, no external files | One self-contained file that any page can inline |
| Every animation sits under a `.play` class; without it, every element rests in its final position | The static PNG, visitors without JavaScript and `prefers-reduced-motion` all get the finished picture for free |
| A phone variant (600×800 portrait), not a shrunk desktop one | Text stays at least 24 px in that viewBox |
| Logos embedded as `data:` URIs, at their own aspect ratio, with a trademark footer | Company logos make the card recognisable at a glance |
| A company-free copy of every diagram, checked by `grep` for every employer name | Contract-track pages must not identify past employers |

### Two agents: designer and reviewer

Both are Claude Code subagent definitions (Markdown files with a front-matter header). The main session briefs them;
neither deploys, commits or pushes.

**Designer** (strongest model). For each project it writes down two lines before drawing: "the one thing a viewer must
remember is …" and "the animation shows that by …". It then extends a Python generator that writes the desktop SVG, the
phone SVG, a preview page and the company-free copies; renders frames at fixed times; looks at them; and fixes
overflowing text, overlaps and weak starting frames before it reports. Its report lists every label with the record it
came from.

**Reviewer** (a cheaper model, read-only). It never trusts the designer's frames and renders its own. For each diagram
it runs five tests and returns PASS or a ranked fix list:

1. **3-second test.** Glance at the final frame at 375 px wide and write what a recruiter would remember. It must
   match the card's chip.
2. **Story test.** Do the frames from 100 ms to 7 s tell one story that ends on the result, at the right length?
3. **Facts test.** Every label and number must trace to the career bank. Anything without a source blocks the diagram,
   and so do invented in-between values (for example monthly rates between a recorded "before" and "after").
4. **Craft test.** Minimum text size, contrast, overflow, overlaps, no red resting states, at most three KPI tiles,
   no tile that repeats the hero number.
5. **Robustness test.** Animations only under `.play`, a reduced-motion rule, no external URLs, no script, and a
   resting state identical to the final frame.

Examples of what it caught: exchange logos on a "global markets" picture for exchanges that were never connected; a
vendor's published latency figure presented as a measured result; a company-free copy that could still be traced
through a public licence register.

### Rendering frames reliably

Headless Chrome's `--virtual-time-budget` does not advance composited CSS animations (opacity, transform), so frames
taken that way all look the same. The frame script copies the SVG into a temporary page, adds `.play`, then pauses
every animation through the Web Animations API (`document.getAnimations()`) and sets `currentTime` to the exact
millisecond before taking the screenshot. `static` renders the page without `.play`, which must match the last frame.

### What the loop looks like in practice

1. The main session briefs the designer with project keys and the owner's feedback.
2. The designer builds and self-checks; the reviewer renders and tests independently.
3. The main session applies the fixes, re-renders, and deploys once the frames pass.
4. The owner reviews the live site later. Corrections ("that logo is wrong", "this was done at more firms",
   "don't name that client") go into the career bank first, so the next build and every later CV inherit them.
