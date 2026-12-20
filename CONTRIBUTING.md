# Contribution guidelines

Thank you for helping to improve this list. Please read these guidelines before opening a pull request.

## What belongs on the list

An entry must meet all of the following:

1. **Open source.** It has a public repository under an open source licence. Projects without a licence file are not listed.
2. **Relevant.** It is a Rust crate, or a tool written mainly in Rust, for running, serving or building on language models: inference engines, bindings, servers, tokenizers and other building blocks, or applications and client libraries for local models. Projects that only call hosted APIs belong in a general list.
3. **Active.** It has had commits in roughly the last two years and the repository is not archived. Archived or unmaintained projects are removed.
4. **Usable.** It is a working project with documentation that explains how to install and use it, not a placeholder, a tutorial snippet or a marketing page.

## Entry format

```markdown
- [Name](https://link) - One factual sentence ending with a period.
```

- Use the project's own name and link to its canonical repository.
- Keep the description to one sentence. Say what it is and what it does in plain language.
- Use neutral, factual wording. Avoid superlatives, marketing terms and pricing or business language.
- Do not add badges, emoji or star counts.

## Ordering

Entries are ordered alphabetically by name within each section, ignoring case. Place your entry in the right position; do not append it to the end of a section.

## Pull requests

- **One entry per pull request.** This keeps review and discussion focused. Fixes to several existing entries (for example several broken links) may be grouped.
- Use a title of the form `Add <Name> to <Section>`.
- In the description, say why the project meets the criteria above, and link to evidence of recent activity (for example a recent commit or release).
- If a section does not fit your entry, explain in the pull request; new sections need at least three entries.

## Disclose affiliation

If you maintain, work for, or are otherwise affiliated with the project you are adding, say so in the pull request. Affiliated entries are welcome and are judged by the same criteria. The list maintainers mark their own projects with "(maintained by the list authors)" and projects from organisations they are affiliated with with "(maintained by the list authors' affiliates)".

## AI-assisted contributions

Pull requests written with the help of AI tools are fine. The human opening the pull request is responsible for it and must have opened every link and checked that each description is accurate.

## Link check

Every pull request runs an automated link check (`.github/workflows/links.yml`). It must pass before a pull request can be merged. The same check also runs weekly, and dead links found there are fixed or removed.

## License

By contributing, you agree that your contribution is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
