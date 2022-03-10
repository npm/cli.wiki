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

### Publishing a new version of a workspace

<details>
<summary><i>Previous workspace release workflow for reference</i></summary>
⚠️ Keeping it around until we iron out any potential issues with the new **release-please** based workflow.

1. OLD: Merge the relevant pull request
1. OLD: `git pull` the `release-next` branch to update your local repo
1. OLD: Run `npm version <major|minor|patch> -w workspaces/<workspace name>`, this will bump the version in the workspace and publish the new version, but it will _not_ commit the change to the workspace's `package.json` nor will it create a git tag
1. OLD: Hand edit the root `package.json` and make the dependency range for the workspace dependency reflect the new version, i.e. if you publish `@npmcli/arborist@4.2.0` the dependencies in the root package.json should have `"@npmcli/arborist": "^4.2.0"`
1. OLD: `git tag -a <workspace name>@<workspace version> -m <workspace name>@<workspace version>`
1. OLD: `git push origin release-next --follow-tags`

---
</details>

1. `gh pr -R npm/cli list -l "autorelease: pending"` to check for open/pending `release-please` PRs.
1. Choose which one to tackle, note the PR number (we'll refer to it as `<pr-num>`) - it's the first item in the line, e.g: `#4500 chore: release...` (minus the `#` prefix)
1. `gh pr view <pr-num> -R npm/cli && gh pr diff <pr-num> -R npm/cli` to review the content of each PR.
1. Review: check what branch it wants to land into, e.g: `wants to merge 1 commit into latest`. Look for any user comment or unexpected diff
1. `gh pr merge -s <pr-num>` to merge in case everything looks OK. 
1. `git pull origin latest` branch to update your local repo
1. `node . publish -w <workspace name>` to publish that workspace version. You may want to use `--dry-run` to validate first.
1. `node . pkg set dependencies.<workspace name>=^<new version>` to hand edit the root `package.json` and make the dependency range for the workspace dependency reflect the new version. **Note:** Make sure that the semver prefix character is not changed.
1. `node . run resetdeps` to ensure the `package-lock.json` is up to date as well
1. `git add package.json package-lock.json`
1. `git commit -m 'deps: <workspace name>@<new version>'` (run `git diff --staged` in case you forgot name/version at this point)
1. `git push origin latest` to keep the remote branch up-to-date.

### Quick Checklist
<details>
<summary><i>Previous checklist for using release-next branch</i></summary>
⚠️ Keeping it around as a reference of how it used to work.

- [ ] **1. Start a new release branch**.
    1. Run: `git checkout release-next && git pull`
    1. Run: `node . run resetdeps`
- [ ] **2. Pull in PRs**
    1. Make sure the PR is against `release-next` and not `latest`
    1. Merge it using the GitHub UI, prefer using the "Squash and Merge" option
    1. Run: `git pull` to update your local branch
- [ ] **3. Update Deps** 
> ⚠️ This is an optional step, the way we are handling the dependencies now is to open then via Pull Requests so ideally any dependencies update that needs to go out in a release should have been merged already at this point. Refer to these steps in case there are important last-minute dependencies updates that needs to go out along with the current release.

    1. Check outdated: `node . outdated` & `node . outdated -a --omit=dev`
    1. Run: `node . install <pkg>@<version>`
    1. Run: `node ./scripts/bundle-and-gitignore-deps.js`
    1. Run: `git add -A && git commit -m 'deps: <pkg>@<version>'`
- [ ] **4. Make sure tests pass** ✅
    1. `node . run test-all`
    1. `node . run smoke-tests`
- [ ] **5. Generate Changelog**
    * Run: `git push origin release-next` (the changelog script will need to read commit data from GitHub, so any local changes should be pushed to the remote before running the next script).
    * Run: `node ./scripts/changelog.js <commitish>` (ex. `<commitish>` should be a tag or SHA reference to the previous release)  
    * Copy output into `CHANGELOG.md`
    * Manually reformat & match style of historical updates
    * Run: `git add CHANGELOG.md && git commit -m 'docs: changelog for vX.Y.Z'`
- [ ] **6. Update Version**
	* Run: `node . version <exact version number>|major|minor|patch`
- [ ] **7. Push to GitHub**
    * Run: `git push origin latest:release/vX.Y.Z` (creates a release branch in the remote repo).
    * Make a PR from this branch to `latest`, with the body being just the changelog for this version, with every entry on one line.
    * Ensure PR CI tests pass.
- [ ] **8. Publish Package**
	* Run: `make publish`
- [ ] **9. Update Dist Tags**
    1. Run: `node . dist-tag add npm@<version> latest`
- [ ] **10. Create a GitHub release**
    1. Go to [the new release page](https://github.com/npm/cli/releases)
    1. Choose the `vX.Y.Z` tag
    1. Make the title `vX.Y.Z`
    1. Paste the contents of the PR into the body
    1. **Or Run This**: `gh pr view releases/vX.Y.Z --json body --jq .body | gh release create vX.Y.Z  --title "vX.Y.Z" --notes-file -`
- [ ] [**11. Merge the release branch into `latest`**](#merge-the-release) (this automatically closes the PR)
```bash
git checkout latest
git fetch && git pull
git merge --ff-only origin/release/vX.Y.Z
git push origin latest --follow-tags
```
- [ ] **12. Merge `latest` into `release-next`** (temporary, should retire along with the `release-next` branch)
```bash
git checkout release-next
git fetch && git pull
git merge --ff-only latest
git push origin release-next
```
- [ ] **13. Post on Twitter** w/ ref to GitHub tag/changleog- ref: [new **post**](https://twitter.com/home)
Twitter template
```text
New @npmjs release! DETAILS_ABOUT_THE_RELEASE

latest: X.X.X
next: X.X.X
```
- [ ] [**14. Update Node.js**](#submitting-to-nodejs)
    1. Open the **Create CLI Deps PR** action: https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml
    2. Click `Run workflow` > `Run workflow` green confirmation button

---
</details>

- [ ] **1. Checkout the latest branch and reset deps**.
    1. Run: `git checkout latest && git pull`
    1. Run: `node . run resetdeps`
- [ ] **2. Pull in PRs**
    1. Make sure the PR is targeting `latest` and not something else.
    1. `gh pr merge -s <pr-num>` OR merge it using the GitHub UI, prefer using the "Squash and Merge" option
    1. Run: `git pull` to update your local branch

<details>
<summary> <strong>3. Update Deps</strong> (optional step)</summary>

> ⚠️ This is an optional step, the way we are handling the dependencies now is to open then via Pull Requests so ideally any dependencies update that needs to go out in a release should have been merged already at this point. Refer to these steps in case there are important last-minute dependencies updates that needs to go out along with the current release.

    1. Check outdated: `node . outdated` & `node . outdated -a --omit=dev`
    1. Run: `node . install <pkg>@<version>`
    1. Run: `node ./scripts/bundle-and-gitignore-deps.js`
    1. Run: `git add -A && git commit -m 'deps: <pkg>@<version>'`
</details>

- [ ] **4. Make sure tests pass** ✅
    1. `node . run test-all`
    1. `node . run smoke-tests`
- [ ] **5. Generate Changelog**
    * Run: `git push origin latest` (the changelog script will need to read commit data from GitHub, so any local changes should be pushed to the remote before running the next script).
    * Run: `node ./scripts/changelog.js <commitish>` (ex. `<commitish>` should be a tag or SHA reference to the previous release)  
    * Copy output into `CHANGELOG.md`
    * Manually reformat & match style of historical updates
    * Run: `git add CHANGELOG.md && git commit -m 'docs: changelog for vX.Y.Z'`
- [ ] **6. Update Version**
	* Run: `node . version <exact version number>|major|minor|patch`
- [ ] **7. Push to GitHub**
    * Run: `git push origin release-next:release/vX.Y.Z` (creates a release branch in the remote repo).
    * Make a PR from this branch to `latest`, with the body being just the changelog for this version, with every entry on one line.
    * Ensure PR CI tests pass.
- [ ] **8. Publish Package**
	* Run: `make publish`
- [ ] **9. Update Dist Tags**
    1. Run: `node . dist-tag add npm@<version> latest`
- [ ] **10. Create a GitHub release**
    1. Go to [the new release page](https://github.com/npm/cli/releases)
    1. Choose the `vX.Y.Z` tag
    1. Make the title `vX.Y.Z`
    1. Paste the contents of the PR into the body
    1. **Or Run This**: `gh pr view releases/vX.Y.Z --json body --jq .body | gh release create vX.Y.Z  --title "vX.Y.Z" --notes-file -`
- [ ] [**11. Merge the release branch into `latest`**](#merge-the-release) (this automatically closes the PR)
```bash
git checkout latest
git fetch && git pull
git merge --ff-only origin/release/vx.y.z
git push origin latest --follow-tags
```
- [ ] **12. Post on Twitter** w/ ref to GitHub tag/changleog- ref: [new **post**](https://twitter.com/home)
Twitter template
```text
New @npmjs release! DETAILS_ABOUT_THE_RELEASE

latest: X.X.X
next: X.X.X
```
- [ ] [**13. Update Node.js**](#submitting-to-nodejs)
    1. Open the **Create CLI Deps PR** action: https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml
    2. Click `Run workflow` > `Run workflow` green confirmation button

<hr>

### Submitting to Node.js

<details>
<summary>Here's just a ref to the previous, manual way of handling the update</summary>
Before starting, make sure that you're working from a clone of Node.js where:

* a remote named `downstream` points at `https://github.com/nodejs/node.git`
* a remote named `npm` points at `git@github.com:npm/node.git`

1. Checkout a new branch for the release: `git checkout -b npm-x.y.z`
2. Run through the steps in the [**Maintaining npm in Node.js**](https://github.com/nodejs/node/blob/master/doc/guides/maintaining-npm.md) doc.
3. Once complete, go to [the npm fork of node](https://github.com/npm/node) & create a pull request, ensuring that the base of the PR is `node/master`.
4. In the body of the PR, link to the release notes for that version.
</details>
