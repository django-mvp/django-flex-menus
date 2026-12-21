# Contributing

## Recording a change

Record each change as a file in `changelog.d/` instead of editing `CHANGELOG.md`. Run `scriv create` (it needs the `[tool.scriv]` settings from `templates/scriv.toml` in the shared CI repository, django-mvp/shared, pasted into `pyproject.toml`), or add the file by hand: a Markdown file with a `### Added`, `### Changed`, `### Deprecated`, `### Removed`, `### Fixed` or `### Security` heading and one bullet for the change. The release collects the files into `CHANGELOG.md`.
