### Overview

* The release cadence is optimized for _consistency_ – new releases happen weekly, on the same day of the week (Wednesday)
* Out-of-band releases can & do happen to address critical security bugs or patch a broken release & we sometimes elect to skip weeks where there is competing priorities or vacation/OOO
* There is **only one officially supported release branch**: [`npm@8` (`"latest"`)](https://github.com/npm/cli) (ie. the latest/stable version of npm)
  * Our team does not support any LTS releases - you can read more about the versions of `npm` we support [here](https://github.com/npm/cli/wiki/Support-Policy).

> **Note:** we're currently [shipping weekly releases](https://www.npmjs.com/package/npm?activeTab=versions) of `npm@8` every Wednesday (& occasionally even more than once a week).

<hr>

### Roles

Each release has a _release manager_, who is responsible for landing that release's pull requests and dependency upgrades, ensuring that the tests pass for the release branch, writing the release notes, and running through the actual release process (see below). The current release managers are the npm CLI team:

* Darcy Clarke / [@darcyclarke](https://github.com/darcyclarke)
* Ruy Adorno / [@ruyadorno](https://github.com/ruyadorno)
* "nlf" / [@nlf](https://github.com/nlf)
* "gar" / [@wraithgar](https://github.com/wraithgar)
* Luke Karrys / [@lukekarrys](https://github.com/lukekarrys)
* Nathan Fritz / [@fritzy](https://github.com/fritzy)

If you're a new release manager, start by looking at the [release setup notes](https://github.com/npm/cli/wiki/Release-Setup).

<hr>

### Publishing a workspace

Start from your local copy of `npm/cli#latest`.

Note that `<ws-name>` is the full name of the package, including scope.

- [ ] **1. Pull the latest**

  ```sh
  git pull
  ```

- [ ] **2. Check for pending releases**

  ```sh
  gh pr list -l "autorelease: pending"
  ```

- [ ] **3. Review the release PRs**

  - [ ] Choose which one to tackle, note the PR number. It's the first item in the output of `gh pr list` minus the `#` (e.g: `#4500 chore: ...`).

  - [ ] Verify that the PR is made against `latest`

    ```sh
    gh pr view <pr-num> --json baseRefName --jq .baseRefName
    ```

  - [ ] Review the PR for any comments or unexpected changes

    ```sh
    gh pr view <pr-num> --comments
    gh pr diff <pr-num>
    ```

  - [ ] Verify that all PR checks passed

    ```sh
    gh pr checks <pr-num>
    ```

- [ ] **4. Merge release PRs**

  - [ ] Merge the PR if everything looks OK

    ```sh
    gh pr merge -r <pr-num>
    ```

  - [ ] Update your local copy with the merged changes

    ```sh
    git pull origin latest
    ```

  - [ ] Publish the workspace, you may want to use `--dry-run` to validate first

    ```sh
    node . publish -w <ws-name>
    ```

<hr>

### Publishing the `cli`

- [ ] **0. Create `release-manager` issue**

  Follow the rest of the checklist in the [created issue](https://github.com/npm/cli/issues?q=is%3Aopen+is%3Aissue+label%3Arelease-manager+).

  ```sh
  node scripts/release-manager.js
  ```

- [ ] **1. Checkout the latest branch and reset deps**

  ```sh
  git checkout latest && git pull
  node . run resetdeps
  ```

- [ ] **2. Pull in PRs**

  - [ ] Search for PRs to merge. Some helpful `gh` searches:

    ```sh
    gh pr list --draft=false --search "status:pending"
    gh pr list --draft=false --search "status:success"
    gh pr list --draft=false --search "review:required"
    gh pr list --draft=false --search "review:approved"
    ```

  - [ ] Make sure the PR is targeting `latest` and not something else.

  - [ ] Make a judgment call to either squash or rebase the PR. Prefer using squash unless PR has multiple conventional commits.

  - [ ] **Squash**

    ```sh
    gh pr merge -s <pr-num> && git pull
    ```

  - [ ] **Rebase**

    ```sh
    gh pr merge -m <pr-num> && git pull
    ```

- [ ] 3. **❓ Optional: Update Deps**

  <details>
  <summary>Steps</summary>
  
  > ⚠️ This is an optional step, the way we are handling the dependencies now is to open then via Pull Requests so ideally any dependencies update that needs to go out in a release should have been merged already at this point. Refer to these steps in case there are important last-minute dependencies updates that needs to go out along with the current release.

  - [ ] Check all deps

    ```sh
    node . outdated
    ```

  - [ ] Check production deps

    ```sh
    node . outdated -a --omit=dev
    ```

  - [ ] Install and commit each dep to a PR

    ```sh
    git checkout -b deps/updates
    node . install <pkg>@<version>
    node ./scripts/bundle-and-gitignore-deps.js
    git add -A && git commit -m 'deps: <pkg>@<version>'
    git push origin deps/updates
    gh pr create -f
    ```

  - [ ] Rebase-merge the PR if things look ok

  - [ ] Updating template-oss
    ```sh
    node . i @npmcli/template-oss@latest -ws --include-workspace-root --save-exact
    ````
  </details>

- [ ] **4. Make sure tests/lint pass**

  ```sh
  node . run test-all
  node . run lint-all
  ```

- [ ] **5. Generate Changelog**

  - [ ] Push commits needed to generate the changelog

    ```sh
    git push origin latest
    ```

  - [ ] Write release notes to `CHANGELOG.md`

    ```sh
    node ./scripts/changelog.js -w --format=short
    ```

  - [ ] Open `CHANGELOG.md` and check it for any unexpected/malformed entries.

  - [ ] Commit `CHANGELOG.md` updates

    ```sh
    git add CHANGELOG.md && git commit -m 'chore: changelog for vX.Y.Z'
    ```

- [ ] **6. Update Version**

  ```sh
  node . version X.Y.Z
  ```

- [ ] **7. Push to GitHub**

  - [ ] Create a release branch in the remote repo

    ```sh
    git push origin latest:release/vX.Y.Z
    ```

  - [ ] Create a PR with the body set to the manually formatted release notes from `CHANGELOG.md`

    ```sh
    node ./scripts/changelog.js -r --type=gh | gh pr create -H release/vX.Y.Z -t "Release/vX.Y.Z" -F -
    ```

  - [ ] Ensure PR CI checks pass

    ```sh
    gh pr checks release/vX.Y.Z --watch
    ```

- [ ] **8. Publish Package**

  ```sh
  make publish
  ```

- [ ] **9. Update Dist Tag**

  - [ ] **❓ Optional:** install via version to see how it runs locally before tagging

    ```sh
    npm i -g npm@X.Y.Z
    ```

  - [ ] Set version to `latest` dist tag

    ```sh
    node . dist-tag add npm@X.Y.Z latest
    ```

- [ ] **10. Create a GitHub release**

  - [ ] Create a GitHub release with the notes set to the body of the PR

    ```sh
    gh pr view release/vX.Y.Z --json body --jq .body | gh release create vX.Y.Z --title "vX.Y.Z" -F -
    ```

- [ ] **11. ⏳ Temporary: Merge the release branch into `release-next`**

  ```sh
  git checkout release-next
  git fetch && git pull
  git merge --ff-only latest
  git push origin release-next
  git checkout latest
  ```

- [ ] **12. [Post on Twitter](https://twitter.com/home)**

  ```text
  New @npmjs release!

  <link-to-github-release>

  <details-about-release>

  latest: X.Y.Z
  ```

- [ ] **13. Update Node.js**

  - [ ] Sync our `npm/node` fork with the `nodejs/node` upstream

    ```sh
    gh repo sync npm/node --source nodejs/node --force
    ```

  - [ ] Trigger the [**Create CLI Deps PR** action](https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml) (use the default input of `latest`)

    ```sh
    gh workflow run create-cli-deps-pr.yml
    ```
