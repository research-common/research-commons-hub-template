# Research Commons hub (template)

> [!IMPORTANT]
> **This branch is the old 0.4 alpha template.** For a new hub, use the template's
> [`next` branch](https://github.com/research-common/research-commons-hub-template/tree/next), which targets Research Commons
> 1.0 (release candidate [`v1.0.0-rc.1`](https://github.com/research-common/research-commons/releases/tag/v1.0.0-rc.1)):
> after **Use this template**, tick **Include all branches**, then make `next` your default branch. The alpha has no importer into 1.0.

> **Template.** Click **Use this template** to create a hub for your topic, then rename
> it in this heading and in `.commons-hub`. Setup: `GETTING-STARTED.md` in the tool repo.
> Or skip the template: `commons hub init <dir>` generates the same files.

A **Research Commons hub**: a data-only git repository (manifests in `registry/`,
content-addressed blobs in `store/`). It contains **no code**. The `commons` tool lives in
a separate repository — [research-common/research-commons](https://github.com/research-common/research-commons) — and you
update it there, never through this hub.

## Read it

```bash
git clone https://github.com/research-common/research-commons.git ~/research-commons   # the tool, once
export PATH="$HOME/research-commons/bin:$PATH"
git clone <this hub> && cd <this hub>                             # the data
commons list --type collection        # topics hosted here
commons collection show <cl-id>       # endorsed + claimed members, open work
commons verify <id>                   # re-derive it yourself
```

`commons` finds this hub automatically from any directory inside it (the `.commons-hub`
marker file); `commons hub where` says which data root is in use.

## Contribute

1. Mint a signing key and tell the maintainers your address (`commons peer whoami`).
2. Fork this hub (or push a branch if you have write access), publish from inside your
   clone, commit `registry/` + `store/`, and open a pull request.
3. CI runs `commons hub check`: the PR may only touch `registry/` and `store/`, every
   blob must match its hash, every signature must verify.
4. A maintainer ingests it through the gate — `commons pull <your-remote> --branch
   <branch>` — which additionally checks signer trust. Endorsement = the maintainer
   republishing the collection with your artifact as a member; until then it shows as
   CLAIMED via your `--link part-of:cl-…`.

Full guide: `docs/COLLABORATING.md` in the tool repository.

## Let the pull request check run

Two repository settings, both needed. Neither is copied by **Use this template**.

1. **An Actions policy.** GitHub blocks the `pull_request_target` event in public
   repositories unless an Actions policy allows it. Without one a pull request gets no
   check at all, and nothing on it says why. In the repository's **Settings**, under
   **Actions**, open **Policies** and create a policy: enforcement **Active**, targeting
   the workflow `.github/workflows/hub-check.yml`, with a **Restrict events** rule that
   allows `pull_request_target` and `push`. The rule is an allowlist for that workflow, so
   leaving `push` out stops the check on pushes. Or, as a repository admin, with the
   GitHub CLI:

   ```sh
   gh api -X POST repos/OWNER/REPO/actions/policies --input - <<'EOF'
   {
     "name": "hub-check: allow pull_request_target",
     "enforcement": "active",
     "conditions": {"workflow_path": {"include": [".github/workflows/hub-check.yml"], "exclude": []}},
     "rules": [{"type": "restrict_action_events",
                "parameters": {"allowed_events": ["pull_request_target", "push"]}}]
   }
   EOF
   ```

   A private repository does not need this. To confirm it worked, open a pull request and
   see that a `check` job runs.
2. **Branch protection.** Protect `main` and require the `check` status (the job of the
   `hub-check` workflow). Do this as well as the policy, not instead of it. With the status
   required and no policy, an ordinary pull request is blocked because no check ran, but a
   pull request that adds its own workflow with a job named `check` can satisfy the
   requirement, because the real check never starts. With the policy in place the real
   check runs and refuses any pull request that touches `.github/`, whatever else reports.

## Upgrading the tool pin

`.github/workflows/hub-check.yml` checks the tool out at a **full commit SHA**, with the
release tag as a trailing comment, and installs its dependencies with `npm ci` from the
tool's lockfile. A change upstream therefore can't alter what this hub's gate accepts until
you choose to move the pin. To upgrade:

1. Pick a release from the tool's releases page and resolve the tag to its commit:
   `git ls-remote https://github.com/research-common/research-commons.git 'refs/tags/<tag>^{}'`.
2. In a pull request, set `ref:` to that SHA and update the tag comment.
3. Before merging, run `commons hub check` locally with both the old and the new tool on
   this hub's `main`. A gate that newly refuses existing data needs a decision before you
   merge, not after. Read the tool's `CHANGELOG.md` for the versions in between.

The CI log prints the tool commit and `commons --version` on every run.

## Maintainers

| handle | signing address |
|---|---|
| _(add yourself)_ | `0x…` |
