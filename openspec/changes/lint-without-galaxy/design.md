## Context

The workflow points at `ansible/ansible-lint-action@v6`, which is gone, and runs on `ubuntu-latest`.
The playbook uses `community.general` (7.0.1) and `ansible.posix` (1.5.1), pinned in
`ansible/requirements.yml` and installed by `up` into `ansible/collections`. The cluster runners use
GitHub's stock runner image: git, curl and sudo, no python3, no Docker daemon (so no Docker action).

## Goals / Non-Goals

**Goals:** a green check means ansible-lint ran and passed at profile `production`; Galaxy outages
don't turn it red; CI and local runs use one command; the job runs on `yakir`.

**Non-Goals:** modernising the playbook beyond what the lint requires; bumping `community.general`;
caching or vendoring collections.

## Decisions

- **Run the tools directly.** `pip install -r requirements.txt` on a pinned `actions/setup-python`
  gives the same ansible-core/ansible-lint pair as a local venv; `cd ansible && ansible-lint --offline`
  reads `ansible/.ansible-lint` and `ansible.cfg` like a local run.
- **Galaxy first, GitHub fallback by commit SHA** (same script as yakir). Galaxy keeps a 30 s timeout;
  the fallback installs `git+https://github.com/ansible-collections/<name>.git,<sha>` with
  `--no-deps`. Every run compares the fallback table with `requirements.yml` before installing, and
  the version in each installed `MANIFEST.json` with the pin afterwards.
- **`ansible.posix` 1.5.4 instead of 1.5.1.** The 1.5.1 tag's commit carries `galaxy.yml` version
  1.5.0, so a git install reports 1.5.0 and the version check would fail on every fallback. 1.5.4 is
  the last 1.5.x patch release and its tag matches; the playbook uses only `mount`, `synchronize`
  and `sysctl`. Alternative kept out: an exception list in the script (more code for one bad tag).
- **`collections_path`.** ansible-core 2.22 no longer reads the plural `collections_paths` key; the
  singular key works since 2.10, so older local installs keep working.
- **Prefix renames, not `noqa`.** The two `var-naming[no-role-prefix]` hits are renamed with every
  reference (defaults, tasks, group_vars); nothing else sets them.

## Risks / Trade-offs

- [A user overrides a renamed variable] → the override is silently ignored; called out in the
  proposal and PR. The repository's own `up` passes neither.
- [GitHub down as well] → the job fails red, which is right: nothing was linted.
- [Old `community.general` on a new ansible-core] → only lint parsing is involved; the lint passes.

## Follow-ups

- **Tag commits checked on every run.** The version column alone does not prove the commit; `git ls-remote --tags` of `refs/tags/<version>` (and its peeled `^{}` line) must equal the fallback commit, so a mistyped commit fails on every run instead of at the next Galaxy outage. It costs one request per collection to GitHub, which the fallback needs anyway.
- **Dependabot.** Weekly updates for GitHub Actions, the pip-pinned lint tools and every other supported manifest; Galaxy collections have no Dependabot ecosystem, so they stay manual (with their fallback line).
- **Unreachable GitHub is reported as such.** The tag lookup retries twice (5 s, 10 s); when GitHub still cannot be reached, the error says so instead of reporting the tag as missing.
