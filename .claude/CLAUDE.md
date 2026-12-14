# Instructions

## Git

- On a feature branch, commit and push finished work on your own.
- On the default branches (`main`, and `develop` in submodules that use it), only commit or push when explicitly asked.
- Never force-push, rewrite pushed history, merge or open pull requests unless explicitly asked.
- Use the conventional commit message format. Allowed types: `chore`, `ci`, `fix`, `feat`, `test`.
- Do not add a commit message body
- Use the github cli `gh` when possible
- When creating new branches note that there exist submodules: `db`, `scraper`, `shared`, `relay` and `ui`.
  Create branches within the right submodules instead of the root git project when working on their code.

## Tooling

- Prefer the scripts provided by `package.json` (linting, testing, building, etc.) over invoking tools directly.

## Docs

- Only add docs if explicitly asked for
- Do not add code comments by default, only if explicitly asks for or if it is absolutely necessary because the code is really really really weird
