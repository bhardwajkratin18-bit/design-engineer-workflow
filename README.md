# design-engineer-workflow

How I run design and code as 1 loop instead of a handoff. This repo documents the working practice behind my shipped work, plus the templates I actually use.

## The loop

1. **Prototype on real data.** Figma Make and Lovable turn a direction into a functional prototype in hours, wired to realistic data instead of lorem ipsum. Decisions get made against behavior, not stills.
2. **Ship with an AI pair.** Cursor and Claude Code carry the prototype to production quality: strict TypeScript, accessibility written in the first commit, tests for the behavior a keyboard or screen reader user relies on.
3. **Automate the seam.** Claude connected to Figma over MCP reads and writes the design source directly, so tokens, components, and documentation stay in sync without a manual export step.
4. **Synthesize continuously.** NotebookLM holds the research corpus, so findings feed the next iteration instead of a slide deck.

The result on 1 real project: a production feature shipped in 3 weeks with 1 developer and 0 spec documents. I wrote about that here:

- [From pixel pusher to product engineer: a designer's guide to the new AI stack](https://medium.com/@bhardwajkratin12/from-pixel-pusher-to-product-engineer-a-designers-guide-to-the-new-ai-stack-a281872e7a0a)
- [3 weeks, 1 developer, 0 spec docs: how Figma Make and Claude rewrote the design handoff](https://medium.com/@bhardwajkratin12/3-weeks-one-developer-zero-spec-docs-how-figma-make-and-claude-rewrote-the-design-handoff-2e095ffee839)

## Templates

- [`templates/handoff-spec.md`](templates/handoff-spec.md): the 1 page component spec I write when a handoff is unavoidable. States, keyboard behavior, tokens, and edge cases on a single page.
- [`templates/ai-pairing-checklist.md`](templates/ai-pairing-checklist.md): the review pass I run on every AI-assisted change before it ships. The tool drafts, this list decides.

## License

MIT
