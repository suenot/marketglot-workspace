# marketglot-workspace: notes for agents

- Meta-repo with submodules `marketglot` (public, research) and `marketglot-web` (site, private: the owner decided on 2026-12-24 not to open it). Commit inside the submodule first, push, then the pointer here.
- The research repo stays one repo: its projects import each other (projects 3, 5 and 6 use the code of 1 and 2). It is one Python package: install and run `pytest` in its root.
- Datasets, checkpoints and runs live only on disk inside `marketglot` and are ignored by git. Never run `git clean -x` there and never re-clone over it.
- When a project's status or a result changes in `marketglot`, the site needs the same change: `marketglot-web/src/lib/projects.ts` for statuses, `scripts/export_data.py` for numbers.
