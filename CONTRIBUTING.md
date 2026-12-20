# Contributing to Molt

Thanks for helping. Molt is small, so the process is light.

## Report a bug or ask for something

Open an issue on the GitHub repository. Say what you asked Claude to do, what
happened, and what you expected. Mention whether you were in a Claude Code on the web session, the
Claude desktop app or the terminal.

## Change a skill

1. Fork the repo and make a branch.
2. Edit the skill under `skills/`. Keep `SKILL.md` frontmatter free of `<` and `>`, because
   claude.ai strips them from descriptions. Add only Markdown, text or JSON files: no scripts,
   programs, images or fonts. Images go on the `gh-pages` branch and are linked by address.
   Keep install steps, commands, command options and variables out of every file, and web
   addresses out of every file except the top-level README and the link fields in `plugin.json`:
   the Claude plugin directory refuses updates that add them.
3. Run the evals for the skill you changed.
4. If you fix a bug, add an eval that fails before the fix and passes after it.
5. Update the docs to match, and bump `version` in `.claude-plugin/plugin.json` for anything users
   will notice.
6. Open a pull request against `main` and describe what changed and why.

The website lives on the `gh-pages` branch. If your change shows up on the site, a second pull
request against `gh-pages` is welcome, or say so and the maintainer will update it.

## License

By contributing you agree that your work is released under the [MIT license](LICENSE).
