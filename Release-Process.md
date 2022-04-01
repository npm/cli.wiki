### Overview

* The release cadence is optimized for _consistency_ – new releases happen weekly, on the same day of the week (Thursday)
* Out-of-band releases can & do happen to address critical security bugs or patch a broken release & we sometimes elect to skip weeks where there is competing priorities or vacation/OOO
* There is **only one officially supported release branch**: [`npm@8` (`"latest"`)](https://github.com/npm/cli) (ie. the latest/stable version of npm)
  * Our team does not support any LTS releases - you can read more about the versions of `npm` we support [here](https://github.com/npm/cli/wiki/Support-Policy).

> **Note:** we're currently [shipping weekly releases](https://www.npmjs.com/package/npm?activeTab=versions) of `npm@8` every Thursday (& sometimes even more than once a week).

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

    - [ ] List all pending releases

        ```sh
        gh pr list -l "autorelease: pending"
        ```

    > ⚠️ There is a bug with `release-please` where CI is not creating proper releases. For now you can use the `release-please` cli to create these pull requests manually for workspaces that you know have changes:

    - [ ] **This is just for keeping the repo tidy.** Close any `autorelease: pending` PRs that are incorrect and delete the associated branch. You'll see that they have the wrong version number. 

    - [ ] Look at all the latest commits for a workspace and see if it needs a release. It should be released if it has any non-`chore:` commits since the last tag.

        ```sh
        git log --format=%s "$(git describe --tags --abbrev=0 --match="<ws-name>*")"..HEAD workspaces/<ws-dir>
        ```

    - [ ] Run the `release-please` cli to generate a release PR. This operation needs a GitHub token which you can grab from your local copy of `gh` or [create a PAT with `repo: write` permissions](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

        ```sh
        GH_TOKEN=$(npx js-yaml $HOME/.config/gh/hosts.yml | jq -r '.["github.com"].oauth_token')
        npx release-please release-pr \
            --token=$GH_TOKEN \
            --release-type=node \
            --repo-url=npm/cli \
            --monorepo-tags \
            --path="workspaces/<ws-dir>" \
            --package-name="<ws-name>"
            --component="<ws-name>"
            --trace
        ```

    - [ ] Repeat for each workspace as necessary. When you're done, return to view all the releases in step `2`.

- [ ] **3. Review the release PRs**

    - [ ] Choose which one to tackle, note the PR number. It's the first item in the output of `gh pr list` minus the `#` (e.g: `#4500 chore: ...`).

        ```sh
        gh pr view <pr-num>
        ```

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

    > ⚠️ ⏳ Temporary workaround until `release-please` is [workspace aware](https://github.com/npm/template-oss/issues/59) since CI will fail if git status is not clean. This is mostly a reordering of the later steps to commit the `package*.json` before merging the PR.

    - [ ] Checkout, install and commit the `package*.json` files

        ```sh
        gh pr checkout <pr-num>
        node . install <ws-name>
        git add package.json package-lock.json && git commit -m 'deps: <workspace name>@<new version>'
        git push -u origin HEAD
        ```

    - [ ] Verify that CI passes now. If everything passes then continue on, but **skip the install and commit step in section 4**.

        ```sh
        gh pr checks --watch
        ```

    - [ ] Switch back to latest branch

        ```sh
        git checkout latest
        ```

- [ ] **4. Merge release PRs**

     - [ ] Merge the PR if everything looks OK

        ```sh
        gh pr merge -s <pr-num>
        ```

     - [ ] Update your local copy with the merged changes

        ```sh
        git pull origin latest
        ```

    - [ ] Publish the workspace, you may want to use `--dry-run` to validate first

        ```sh
        node . publish -w <ws-name>
        ```

    > ⚠️ Skip these steps if you already completed them in the last section:

    - [ ] Update root `package.json` and `package-lock.json` and commit them. You can use `npm pkg get version -w <ws-name>` in case you forgot the version.

        ```sh
        node . install <ws-name>
        git add package.json package-lock.json && git commit -m 'deps: <ws-name>@<new-version>'
        ```

- [ ] **5. Update remote**

    ```sh
    git push origin latest
    ```

<hr>

### Publishing the `cli`

- [ ] **1. Checkout the latest branch and reset deps**

    ```sh
    git checkout latest && git pull
    node . run resetdeps
    ```

- [ ] **2. Pull in PRs**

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

    > ⚠️ This is an optional step, the way we are handling the dependencies now is to open then via Pull Requests so ideally any dependencies update that needs to go out in a release should have been merged already at this point. Refer to these steps in case there are important last-minute dependencies updates that needs to go out along with the current release.

    - [ ] Check all deps

        ```sh
        node . outdated
        ```

    - [ ] Check production deps

        ```sh
        node . outdated -a --omit=dev
        ```
    
    - [ ] Install and commit each dep

        ```sh
        node . install <pkg>@<version>
        node ./scripts/bundle-and-gitignore-deps.js
        git add -A && git commit -m 'deps: <pkg>@<version>'
        git push origin latest
        ```

- [ ] **4. Make sure tests/lint pass**

    ```sh
    node . run test-all
    node . run smoke-tests
    node . run lint-all
    ```

- [ ] **5. Generate Changelog**

    - [ ] Push commits needed to generate the changelog

        ```sh
        git push origin latest
        ```

    - [ ] Write release notes to `CHANGELOG.md`

        ```sh
        node ./scripts/changelog.js -w
        ```

    - [ ] Open `CHANGELOG.md` and manually reformat to match style of historical updates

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
        gh pr create -H release/vX.Y.Z -t "Release/vX.Y.Z" -b "$(node ./scripts/changelog.js -r)"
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
        gh pr view releases/vX.Y.Z --json body --jq .body | gh release create vX.Y.Z --title "vX.Y.Z" --notes-file -
        ```

- [ ] **11. ⏳ Temporary: Merge the release branch into `release-next`**

    ```sh
    git checkout release-next
    git fetch && git pull
    git merge --ff-only latest
    git push origin release-next
    ```

- [ ] **12. [Post on Twitter](https://twitter.com/home)**

    ```text
    New @npmjs release!
        
    <LINK_TO_CHANGELOG>
        
    <DETAILS_ABOUT_THE_RELEASE>

    latest: X.X.X
    ```

- [ ] **13. Update Node.js**

    - [ ] Trigger the [**Create CLI Deps PR** action](https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml) (use the default input of `latest`)

        ```sh
        gh workflow run create-cli-deps-pr.yml
        ```
