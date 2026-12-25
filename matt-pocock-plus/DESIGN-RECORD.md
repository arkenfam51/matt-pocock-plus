# Writing DESIGN.md

One file, `DESIGN.md` at the repo root, is the single source of truth for how the app looks. It follows the open [DESIGN.md format](https://raw.githubusercontent.com/google-labs-code/design.md/main/docs/spec.md) (still marked alpha, so read the current spec before writing). The format in short:

- YAML front matter with the tokens: `name`, `colors` (at least `primary`), `typography`, `rounded`, `spacing`, `motion`, `components`. Components point at tokens, such as `"{colors.primary}"`.
- Then `##` sections in this order, leaving out what does not apply: Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Motion & Micro-interaction, Voice & Content Strategy, Components, Do's and Don'ts.

Tokens hold values. Prose holds what a value cannot say: when to use it, and why it was chosen. Write the prose in the language of the repo's other docs.

Place the rows without a section of their own like this: users, devices, impression and references under Overview (per image: what was taken and what was left); navigation, home screens, density and small screens under Layout; formats and wording under Voice & Content Strategy; states, forms, tables, charts and printed output under Components.

Record only what the user accepted, plus assumptions marked as such. A decision that is hard to reverse, surprising and a real trade-off also earns an ADR, by the rules of `domain-modeling`.

## Finish

1. Run `npx @google/design.md lint DESIGN.md`. Fix every error and every contrast warning. If the tool cannot be reached, check references and contrast with your own script and say so.
2. Make the theme in code (CSS variables or Tailwind theme) match the tokens, or name the ticket that will.
3. Under `## Agent skills` in `CLAUDE.md` (or `AGENTS.md`, whichever holds that section), make sure this pointer exists:

   ```markdown
   ### Design

   Read `DESIGN.md` before building or changing any screen. Change it through `/matt-pocock-plus`.
   ```

Done when the lint is clean, every settled row can be found in the file, and the pointer is in place.
