## 1. Collections without Galaxy

- [x] 1.1 Add `.github/scripts/install-collections.sh` (Galaxy with a timeout, fallback to the release-tag commit per collection, fallback-table and installed-version checks) with the `community.general` and `ansible.posix` pins
- [x] 1.2 Pin `ansible.posix` 1.5.4 (the 1.5.1 tag's `galaxy.yml` says 1.5.0); check locally: the fallback path alone installs both pinned versions, a changed pin makes the script fail naming both versions, shellcheck clean

## 2. Lint at profile production

- [x] 2.1 `ansible/ansible.cfg`: `collections_paths` → `collections_path`
- [x] 2.2 Rename `k8s_deploy` → `k8s_deploy_enabled` and `network_is_openstack_route_needed` → `network_config_is_openstack_route_needed` in defaults, tasks and group_vars
- [x] 2.3 `ansible-lint --offline` from `ansible/` with `requirements.txt` (ansible-core 2.22.1, ansible-lint 26.11.1) passes profile `production`

## 3. Workflow on yakir

- [x] 3.1 Rewrite `.github/workflows/ansible-lint.yml` (job `build`, name `Ansible Lint`): `runs-on: yakir`, timeout, read-only token, pinned checkout and setup-python, `pip install -r requirements.txt`, the install script, `ansible-lint --offline` from `ansible/`
- [x] 3.2 Add `.github/actionlint.yaml` declaring `yakir`; add the verbatim `openspec-archive.yml`; actionlint clean

## 4. Live check

- [x] 4.1 Once the `yakir-mos` scale set exists: `Ansible Lint` runs on a `yakir-mos` runner pod and passes Done: on PR #1, both runs passed on `yakir-mos` runner pods (e.g. `yakir-mos-runner-gt7c9`); the log shows Galaxy failing, the GitHub fallback and profile `production` passing.

## 5. Follow-ups asked during review

- [x] 5.1 Check on every run that each fallback commit is the commit its release tag points to (`git ls-remote`, annotated tags peeled); a mistyped commit fails at once. Verified locally: the real table passes, a commit with one changed character fails naming both commits
- [x] 5.2 Add `.github/dependabot.yml` (weekly, minor/patch grouped per ecosystem) for every manifest Dependabot supports; list the uncovered pins in its header. Validated with `check-jsonschema --builtin-schema vendor.dependabot`
- [x] 5.3 Retry the tag lookup twice and report an unreachable GitHub separately from a wrong tag. Verified: with github.com redirected to an invalid host, every collection fails with "could not reach GitHub"; the real table passes
