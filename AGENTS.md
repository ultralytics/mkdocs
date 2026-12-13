# AGENTS.md

`mkdocs-ultralytics-plugin`: the MkDocs plugin and standalone postprocessor behind [docs.ultralytics.com](https://docs.ultralytics.com).

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
pip install -e .                                          # the `dev` extra only adds pytest; there are no tests
uvx --from ultralytics-actions ultralytics-actions-format # format.yml's exact Ruff, docstring, Prettier (needs npm) and codespell pass
uv build                                                  # sdist + wheel, as publish.yml does
```

No test suite and no test CI. `requires-python >=3.8`; every module except `plugin/__init__.py` has `from __future__ import annotations`, so `X | Y` and `dict[...]` are fine in annotations but not in runtime expressions.

## Where to look

- `plugin/processor.py`: `process_html()` performs every HTML mutation (meta/Open Graph/Twitter tags, JSON-LD, share buttons, git footer, CSS, Copy for LLM button); `build_git_map()` collects dates and author emails in one `git log` pass.
- `plugin/main.py`: `MetaPlugin` (entry point `ultralytics` in pyproject.toml): options in `config_scheme`; `on_config` builds the git map once, `on_post_page` calls `process_html()`, `on_post_build` writes `llms.txt`.
- `plugin/postprocess.py`: `postprocess_site()` runs the same `process_html()` over any built `site/` with a process or thread pool; `generate_llms_txt()` is shared by both modes.
- `plugin/utils.py`: email → GitHub username/avatar (noreply parsing → commits API → user search), cached in `mkdocs_github_authors.yaml` (`docs/` if it exists, else cwd).

## Conventions

- Release: bump `__version__` in `plugin/__init__.py`; merging to `main` auto-publishes to PyPI when `publish.yml`'s `check_pypi_version()` sees a valid increment over PyPI (patch +1–2, or a new minor/major ending in `.0`). No manual tags.
- License headers are added by the Ultralytics Actions bot; don't add, revert or flag them.
- Keep `requests>=2.28.1` unraised (pyproject.toml comment: conflicts with Ultralytics deps). `ultralytics` is optional (`TQDM` progress bars only).

## Pitfalls

- A processing option is threaded by hand through `MetaPlugin.config_scheme`, the `process_html()` call in `on_post_page`, `postprocess_site()`, `task_kwargs`, `process_html_file()` and `_process_file()` (process-pool workers read explicit keys from `_WORKER_STATE`), plus the README options table. Missing one silently drops the option in that mode.
- Authors are resolved once in the main process before workers start (avoids cache-file races); pool tasks get `log=None` to stay pickle-safe.
- `on_post_page` returns the unmodified page on any exception, so a processing bug shows up as missing tags, not a failed build.
- `add_authors`/`add_json_ld` hit the live GitHub API (unauthenticated) at build time.
