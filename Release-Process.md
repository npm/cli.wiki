## Overview

* The release cadence is optimized for _consistency_ – new releases happen weekly, on the same day of the week (Wednesday)
* Out-of-band releases can & do happen to address critical security bugs or patch a broken release & we sometimes elect to skip weeks where there is competing priorities or vacation/OOO
* There is **only one officially supported release branch**: [`npm@8` (`"latest"`)](https://github.com/npm/cli) (ie. the latest/stable version of npm)
  * Our team does not support any LTS releases - you can read more about the versions of `npm` we support [here](https://github.com/npm/cli/wiki/Support-Policy).

> **Note**:
> We're currently [shipping weekly releases](https://www.npmjs.com/package/npm?activeTab=versions) of `npm@latest` every Wednesday (& occasionally even more than once a week).

<hr>

## Roles

Each release has a _release manager_, who is responsible for landing that release's pull requests and dependency upgrades, ensuring that the tests pass for the release branch, writing the release notes, and running through the actual release process (see below). The current release managers are the npm CLI team:

* Darcy Clarke / [@darcyclarke](https://github.com/darcyclarke)
* Ruy Adorno / [@ruyadorno](https://github.com/ruyadorno)
* "nlf" / [@nlf](https://github.com/nlf)
* "gar" / [@wraithgar](https://github.com/wraithgar)
* Luke Karrys / [@lukekarrys](https://github.com/lukekarrys)
* Nathan Fritz / [@fritzy](https://github.com/fritzy)

### Setting up to do releases

If you're a new release manager, you need [a GPG key to sign releases](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work) with. We've been using https://keybase.io/ to store/verify our public keys.

In order to sign the release tags, you will need to set this also: `npm config set sign-git-tag true`

<hr>

## Release Please

Much of the release process is automated using a customized `release-please` script in [`@npmcli/template-oss`](https://github.com/npm/template-oss/blob/main/bin/release-please.js).

The configuration for `release-please` is located in a root repo config file [`release-please-config.json`](https://github.com/npm/cli/blob/latest/release-please-config.json).

### Major Releases and Prereleases

When creating a new major release, first set the `prerelease: true` flag in the `release-please` config, and then use conventional commits to indicate a breaking change and cut a branch for the latest version of the previous major.

1. Cut a `v<CURRENT_MAJOR>` branch

    ```sh
    git checkout latest
    git checkout -b v<CURRENT_MAJOR>
    git push -u origin v<CURRENT_MAJOR>
    git checkout latest
    ```

1. Set `prerelease: true` for all packages in `release-please-config.json`

    ```js
    // ./release-please-config.json
    {
      ...
      "packages": {
        ".": {
          ...
          "prerelease": true
        }
      }
      ...
    }
    ```

1. Commit `prerelease: true` as `fix:`

    > **Warning**:
    > This has to be a `fix:` to trigger `release-please` to run

    ```sh
    git checkout -b prerelease
    git commit -am "chore: set prerelease flag"
    gh pr create -f
    ```

1. Continue to use conventional commits and feature PRs

    Everything is now identical to normal release development. The only difference is that `release-please` will version and tag all releases with a `-pre.<PRE_ID>` suffix.

    The usual [release process](#release-the-CLI-and-workspaces) should be followed, except for the sections marked `NOT FOR PRERELEASE`.

    ```sh
    git checkout latest
    git checkout -b me/my-breaking-feature
    git commit -m 'feat: break stuff

    BREAKING CHANGE: this message gets added to the changelog'
    gh pr create -f
    ```

1. One month later…, remove `prerelease` flag and commit

    > **Warning**:
    > All breaking changes must be merged AND released before this step

    ```sh
    # Remove `prerelease` flag from
    git checkout -b its-go-time
    git commit -am "chore: remove prerelease flag"
    # `release-please` uses the convention of an empty commit
    # to force all packages to be released
    git commit -m "feat: trigger release process" --allow-empty
    gh pr create -f
    ```

    This will trigger a new release without a `-pre.<PRE_ID>` suffix that can be merged and published normally.

<hr>

## Weekly Tasks

### Merging Pull Requests

1. Search for PRs to merge

    Some helpful `gh` searches:

    ```sh
    gh pr list --draft=false --search "status:pending"
    gh pr list --draft=false --search "status:success"
    gh pr list --draft=false --search "review:required"
    gh pr list --draft=false --search "review:approved"
    ```

1. Make sure the PR is targeting `latest` and not something else

    ```sh
    gh pr view --json baseRefName -q '.baseRefName'
    ```

1. Merge the pull request using squash or rebase

    > **Note**:
    > Prefer using rebase if the PR has multiple conventional commits.

    Squash

    ```sh
    gh pr merge -s <pr-num>
    ```

    Rebase

    ```sh
    gh pr merge -r <pr-num>
    ```

### Updating Dependencies

> **Note**:
> Workspace dependencies do not need to be updated, since the automated release process will sync all workspace versions as part of the release pull request.

Dependency updates should all go through pull requests using the `deps:` conventional commit prefix. This section shows how to check for any outdated deps and make pull requests for them.

1. Check all top level deps

    ```sh
    node . outdated
    ```

2.  Check all levels of production deps

    ```sh
    node . outdated -a --omit=dev
    ```

3. Install and commit each dep to a PR

    ```sh
    git checkout -b deps/updates
    node . install <pkg>@<version>
    node . run dependencies
    # Use prefix `chore:` for dev deps
    git commit -am 'deps: <pkg>@<version>'
    git push origin deps/updates
    gh pr create -f
    ```

4. [Merge the PR](#merging-pull-requests) if things look ok

### Updating `@npmcli/template-oss`

> **Note**:
> `@npmcli/template-oss` is a dependency of all workspaces and must be installed with `--save-exact`

1. Update `@npmcli/template-oss` in all workspaces and root

    ```sh
    node . i @npmcli/template-oss@latest -ws -iwr --save-exact
    ```

1. Commit and open PR

    ```sh
    git checkout -b deps/template-oss
    git commit -am 'chore(deps): @npmcli/template-oss@<version>'
    git push origin deps/template-oss
    gh pr create -f
    ```

<hr>

## Release Day Tasks

### Update any last minute deps

See [`Updating Dependencies`](#updating-dependencies) for the process.

### Release the CLI and workspaces

> **Note**:
> A single release pull request is created for the CLI and all dependent workspaces by `release-please`.

The release pull request is created automatically by `release-please` whenever a commit is pushed to the default branch. This PR should be left open until Release Day, when it should be checked to make sure all workflows are passing. You should checkout the branch locally and publish from there. Once everything is published the PR can be merged into `latest`.

1. Checkout the release branch

    Ensure git status is not dirty on this branch after resetting deps. If it is, then something is probably wrong with the automated release process.

    ```sh
    git checkout release-please--branches--latest
    git reset origin/release-please--branches--latest --hard
    node . run resetdeps
    node scripts/git-dirty.js
    ```

1. Run tests locally

    These have also been running in CI continuously each time the release PR was updated, but it is nice to confirm they pass locally since that is where we will be publishing from.

    ```sh
    node . run lint-all
    node . run test-all
    node scripts/git-dirty.js
    ```

1. Check CI status

    > **Note**:
    > TODO: The release check runs are not associated with the pull request yet. For now you have to find the latest `release-please.yml` run and view it.

    ```sh
    # gh pr checks
    gh run view $(gh run list -w "release-please.yml" -L 1 --json databaseId -q ".[0].databaseId")
    ```

1. Publish workspaces

    > **Note**:
    > TODO: Find a more idiomatic way to publish only changed workspaces. See [npm/rfcs#466](https://github.com/npm/rfcs/issues/466).

    Get a list of all updated workspaces from the PR:

    ```sh
    $ gh pr view --json body --jq .body | grep -E "<details><summary>[:alnum:]" | sed -e 's/<details><summary>//g' | cut -d\: -f1 | tr '\n' ' '
    ```

    Publish each workspace

    ```sh
    node . publish -w <ws-pkg-n>
    ```

   **NOTE!** If we are currently publishing prerelease don't forget to publish with the `prerelease` tag

   ```sh
   node . publish -w <ws-pkg-n> --tag prerelease
   ```

1. Publish the CLI

    > **Note**:
    > This will publish with the dist-tag set to `next-<MAJOR>`

    ```sh
    make publish
    ```

1. Set `dist-tag` to published version

    > **Warning**:
    > NOT FOR PRERELEASE: Do not run this step during prereleases

    > **Note**:
    > You can optionally install via the version to see how it runs locally before tagging.

    Optionally install via version

    ```sh
    npm i -g npm@X.Y.Z
    ```

    Set version to `latest` dist tag

    ```sh
    node . dist-tag add npm@X.Y.Z latest
    ```

1. Merge release PR

    ```sh
    gh pr merge --rebase
    git checkout latest
    git pull
    ```

1. [Post on Twitter](https://twitter.com/home)

    ```text
    New @npmjs release!

    <link-to-github-release>

    <details-about-release>

    latest: X.Y.Z
    ```

1. Open `nodejs/node` PR to update `npm` to latest

    > **Warning**:
    > NOT FOR PRERELEASE: Do not run this step during prereleases
    
    > **Note**:
    > TODO: If we want to automate this part, we should try to fork the repo and delete it after the PR is merged so we don't need a PAT to sync the fork first.

    Sync our `npm/node` fork with the `nodejs/node` upstream

    ```sh
    gh repo sync npm/node --source nodejs/node --force
    ```

    Trigger the [**Create CLI Deps PR** action](https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml) (use the default input of `latest`)

    ```sh
    gh workflow run create-cli-deps-pr.yml
    ```
