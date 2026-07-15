# AI pairing review checklist

The tool drafts. This list decides. Run it on every AI-assisted change before it ships.

**Correctness**
- [ ] I can explain every line. Anything I cannot explain gets rewritten or deleted.
- [ ] Types are strict: no any that a real type could replace, no assertions papering over a design problem.
- [ ] The change does what the task asked, and nothing else moved.

**Accessibility**
- [ ] Semantic elements, not styled divs.
- [ ] Focus is visible, trapped where required, and restored on close.
- [ ] Every interaction has a keyboard path.
- [ ] prefers-reduced-motion is respected by anything that moves.

**Quality**
- [ ] States exist for loading, error, and empty, not just the happy path.
- [ ] No secrets, keys, or internal names in the diff.
- [ ] Tests cover the behavior a user relies on, not the implementation.
- [ ] The commit message says what changed and why, in craft language.
