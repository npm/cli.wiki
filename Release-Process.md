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

Start from your local copy of `npm/cli#latest`

1. `git pull` 
1. `gh pr list -l "autorelease: pending"`
    - _to check for open/pending `release-please` PRs_
1. Choose which one to tackle, note the PR number
    - _it's the first item in the line minus the `#` (e.g: `#4500 chore: ...`)_
1. `gh pr view <pr-num>`
    - _verify the commit targets `latest` (e.g: `wants to merge 1 commit into latest`)_
    - _also check for user comments with `--comments`_
1. `gh pr diff <pr-num>`
    - _look for any unexpected changes_
1. `gh pr checks <pr-num>`
    - _verify that all the checks passed_
    - **⚠️ temporary workaround if the checks did not pass due to dirty git status**:
        - `gh pr checkout <pr-num>`
        - `node . install <ws-name>`
        - `git add package.json package-lock.json && git commit -m 'deps: <workspace name>@<new version>'`
        - `git push -u origin HEAD`
        - `gh pr checks --watch`
        - _if everything passes then you can continue and skip steps `10` and `11`_
1. `gh pr merge -s <pr-num>`
    - _merge if everything looks OK_
1. `git pull origin latest`
    - _update your local repo with merged changes_
1. `node . publish -w <ws-name>`
    - _publish that workspace version. you may want to use `--dry-run` to validate first_
1. `node . install <ws-name>`
    - _this will update the root `package.json` and `package-lock.json`_
1. `git add package.json package-lock.json && git commit -m 'deps: <workspace name>@<new version>'`
    - _`npm pkg get version -w <ws-name>` in case you forgot the version_
1. `git push origin latest`
    - _keep the remote branch up-to-date_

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
    ```
    gh pr merge -s <pr-num> && git pull
    ```

    > **Rebase**
    ```
    gh pr merge -m <pr-num> && git pull
    ```

- [ ] 3. **Update Deps** (optional)

    <details>
    <summary>Steps</summary>

    > ⚠️ This is an optional step, the way we are handling the dependencies now is to open then via Pull Requests so ideally any dependencies update that needs to go out in a release should have been merged already at this point. Refer to these steps in case there are important last-minute dependencies updates that needs to go out along with the current release.

    - Check outdated:
        - All: `node . outdated`
        - Production: `node . outdated -a --omit=dev`
    - `node . install <pkg>@<version>`
    - `node ./scripts/bundle-and-gitignore-deps.js`
    - `git add -A && git commit -m 'deps: <pkg>@<version>'`
    </details>

- [ ] **4. Make sure tests/lint pass**

    ```sh
    node . run test-all
    node . run smoke-tests
    node . run lint-all
    ```

- [ ] **5. Generate Changelog**

    > _commits need to be pushed to generate the changelog_
    ```
    git push origin latest
    ```
    
    > writes release notes to `CHANGELOG.md`
    ```
    node ./scripts/changelog.js -w
    ```
    
        
    Open `CHANGELOG.md` and manually reformat to match style of historical updates

    ```
    git add CHANGELOG.md && git commit -m 'chore: changelog for vX.Y.Z'
    ```

- [ ] **6. Update Version**
	* `node . version X.Y.Z`
        - _this updates and commits `AUTHORS` if necessary_

- [ ] **7. Push to GitHub**
    - `git push origin latest:release/vX.Y.Z`
        - _creates a release branch in the remote repo_
    - `gh pr create -H release/vX.Y.Z -t "Release/vX.Y.Z" -b "$(node ./scripts/changelog.js -r)"`
        - _creates a PR with the body set to the manually formatted relase notes from `CHANGELOG.md`_
    - `gh pr checks release/vX.Y.Z --watch`
        - _watch the pending checks and ensure PR CI tests pass_

- [ ] **8. Publish Package**

	```
    make publish
    ```

- [ ] **9. Update Dist Tag**
    - _**⚠️ optional**: `npm i -g npm@X.Y.Z` to see how it runs locally before tagging_
    ```
    node . dist-tag add npm@X.Y.Z latest
    ```

- [ ] **10. Create a GitHub release**

    ```sh
    gh pr view releases/vX.Y.Z --json body --jq .body | gh release create vX.Y.Z --title "vX.Y.Z" --notes-file -
    ```

- [ ] **11. Merge the release branch into `release-next`** (temporary)
    ```sh
    git checkout release-next
    git fetch && git pull
    git merge --ff-only latest
    git push origin release-next
    ```

- [ ] **12. [Post on Twitter](https://twitter.com/home)**
    ```
    New @npmjs release!
        
    <LINK_TO_CHANGELOG>
        
    <DETAILS_ABOUT_THE_RELEASE>

    latest: X.X.X
    ```

- [ ] **13. Update Node.js**
    - `gh workflow run create-cli-deps-pr.yml`
        - _This will create trigger the [**Create CLI Deps PR** action](https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml)_

