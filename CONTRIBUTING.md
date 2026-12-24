# Contributing

These rules apply to this repository, to each service repository and to
`home-server-template`.

Work on `dev`. `main` takes a merge from `dev` with `--no-ff`.

Write conventional commits. The commitizen hook rejects a message that does not
follow the format.

Install the hooks in each repository:

```bash
pre-commit install --install-hooks
```

CI runs the pre-commit stage hooks on a push and on a pull request to `main` or
`dev`.

A commit SHA pins every GitHub action, except where a `.pinact.yaml` names an
exception. Dependabot updates the actions and the hook revisions weekly against
`dev`, 7 days after their release. `pinact run -u` updates and re-pins the
actions by hand. Nothing updates the version of `pre-commit` in
`.github/workflows/pre-commit.yaml`.

## Releases

A release is a merge of `dev` into `main`, then an annotated tag on the merge
and `git push --follow-tags`. The `release` workflow turns every pushed tag into
a GitHub release. GitHub writes its notes: the pull requests merged since the
previous release and a link that compares the two tags.

Tags are `vX.Y`, and a fix release adds `.Z`, such as `v1.0` and `v1.0.1`. A
repository with another scheme says so in its own `CONTRIBUTING.md`.

## Services and their pins

Each service repository is a submodule under `services/<name>`. Work on a
service inside its submodule:

```bash
git -C services/<name> switch dev          # a submodule checks out a commit
# edit, then commit and push in services/<name> on dev
git add services/<name>                    # move the pin here
git commit -m "chore: pin home-server-<name> to <short sha>"
```

A release of this repository pins released services. Tag the service
repository first, check that tag out in `services/<name>`, commit the pin
here, and then release this repository as in "Releases".

## House style

Code carries no comments. Shebangs, tool directives such as `shellcheck` or
`noqa`, and the example files that a user copies keep theirs. The README of the
repository that owns the code holds what an operator needs. Write the prose in
Simplified Technical English: short sentences, one meaning per word, and the
condition before the command.

## Checks in this repository

- Role variables are `<role>_*`.
- `.github/renovate-image-tags.json` is the Renovate preset that the service
  repositories and this one extend. It waits until a release is 7 days old. Here
  it also bumps, without that wait, the digests of the `coreos-installer` and
  `butane` images that `ignition/build.sh` and the download step in `README.md`
  pin.
- A local hook runs `test/test_btrfs_backup.sh` when `btrfs-backup.sh`,
  `btrfs-snapshot.sh` or the test changes. `test/` also holds the VM harness.
