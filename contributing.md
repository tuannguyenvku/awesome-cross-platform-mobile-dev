# Contributing Guidelines

Thanks for wanting to contribute!

## Adding something new

- Make sure your addition is genuinely useful for building cross-platform mobile apps (PWA, Capacitor, React Native, Flutter, or the on-device AI layer). If it's a general-purpose tool without a clear mobile angle, it probably belongs on a different list.
- Search the existing list first. Don't add duplicates, and don't re-add something that overlaps heavily with an existing entry.
- Add your entry to the bottom of the most relevant category.
- Follow the existing format exactly:

  ```markdown
  - [Name](https://example.com) - Description starting with a capital letter and ending with a period.
  ```

- The description should say what the thing *is*, objectively, not why it's great. No marketing language, no emoji, no "the best".
- One entry per pull request is easiest to review, but a small batch of clearly related entries is fine.
- Prefer official docs, primary sources, and actively maintained projects. If something looks abandoned (no commits in 2+ years, archived repo, or the docs are gone), don't add it, or flag it in the PR description if you're proposing a replacement for an existing stale entry.

## Removing or fixing something

- If a link is dead, the project is archived, or an entry is clearly wrong, open a PR removing or fixing it. This is just as valuable as adding new entries.
- If you're not sure whether something should be removed, open an issue instead of a PR.

## Style

- No hard-wrapping. Let lines run long; Markdown renderers handle it.
- `Node.js`, not `NodeJS`. `React Native`, not `ReactNative`. Match each project's own capitalization.
- Keep the list flat within each category. Avoid nested sub-bullets unless a category genuinely needs a second level (see `On-Device & Mobile AI` for an example of when that's justified).

## Scope note on AI-generated contributions

This list was originally assembled with AI assistance (Claude), cross-checked against the other awesome-lists it links to and against verifiable official sources. That's disclosed here rather than hidden. Contributions that are obviously unreviewed AI output (a big pasted list with no evidence anyone checked the links resolve or the descriptions are accurate) will be asked to be cleaned up before merging, same as any other PR. Do the verification, not just the pasting.
