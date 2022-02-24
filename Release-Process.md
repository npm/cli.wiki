### Overview

* The release cadence is optimized for _consistency_ – new releases happen every two-to-four weeks, on the same day of the week (Thursday)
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

Until we have our processes ironed out, there are some manual steps when publishing a new release of a package in a workspace.

1. Merge the relevant pull request
1. `git pull` the `release-next` branch to update your local repo
1. Run `npm version <major|minor|patch> -w workspaces/<workspace name>`, this will bump the version in the workspace and publish the new version, but it will _not_ commit the change to the workspace's `package.json` nor will it create a git tag
1. Hand edit the root `package.json` and make the dependency range for the workspace dependency reflect the new version, i.e. if you publish `@npmcli/arborist@4.2.0` the dependencies in the root package.json should have `"@npmcli/arborist": "^4.2.0"`
1. `node . run resetdeps` to ensure the `package-lock.json` is up to date as well
1. `git add package.json package-lock.json workspaces/<workspace name>/package.json`
1. `git commit -m 'deps: <workspace name>@<new version>'`
1. `git tag -a <workspace name>@<workspace version> -m <workspace name>@<workspace version>`
1. `git push origin release-next --follow-tags`

### Quick Checklist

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
    * Run: `git add CHANGELOG.md && git commit -m 'docs: changelog for v<MAJOR>.<MINOR>.<PATCH>'`
- [ ] **6. Update Version**
	* Run: `node . version <exact version number>|major|minor|patch`
- [ ] **7. Push to GitHub**
    * Run: `git push origin release-next:release/v<MAJOR>.<MINOR>.<PATCH>` (creates a release branch in the remote repo).
    * Make a PR from this branch to `latest`, with the body being just the changelog for this version, with every entry on one line.
    * Ensure PR CI tests pass.
- [ ] **8. Publish Package**
	* Run: `make publish`
- [ ] **9. Update Dist Tags**
    1. Run: `node . dist-tag add npm@<version> latest`
- [ ] **10. Create a GitHub release**
    1. Go to [the new release page](https://github.com/npm/cli/releases)
    1. Choose the `v<MAJOR>.<MINOR>.<PATCH>` tag
    1. Make the title `v<MAJOR>.<MINOR>.<PATCH>`
    1. Paste the contents of the PR into the body (pro tip: you can get that using the gh cli `gh pr view release/v<MAJOR>.<MINOR>.<PATCH> --json body | jq -r .body | pbcopy`)
- [ ] [**11. Merge the release branch into `latest`**](#merge-the-release) (this automatically closes the PR)
```bash
git checkout latest
git fetch && git pull
git merge --ff-only origin/release/vx.y.z
git push origin latest --follow-tags
```
- [ ] **12. Post on Twitter** w/ ref to GitHub tag/changleog- ref: [new **post**](https://twitter.com/home)
- [ ] [**13. Update Node.js**](#submitting-to-nodejs)
    1. Open the **Create CLI Deps PR** action: https://github.com/npm/cli/actions/workflows/create-cli-deps-pr.yml
    2. Click `Run workflow` > `Run workflow` green confirmation button

<hr>

### Planning

The team meets weekly to determine what to include in that week's release, and typically covers the following outline:

1. How many of the CLI team's [in-progress pull requests](https://github.com/npm/cli/pulls) will be ready to ship this week?
1. Are there too many GitHub issues or pull requests assigned to team members?
1. Review available dependency upgrades (`npm outdated -l` against [each supported release series](https://github.com/npm/cli/wiki/LTS).
1. Review [outstanding community pull requests](https://github.com/npm/cli/pulls) against `npm/cli` & label accordingly.
	1. ex. GitHub PR search filter: `is:pr is:open sort:updated-desc -label:"semver:major" -label:Backlog -label:"Needs Tests" -label:"Needs Discussion"` 
1. Review [outstanding pull requests against npm dependencies managed by the CLI team](https://github.com/npm/cli/wiki/npm-maintained-dependencies) & label accordingly.
1. Does the team need to release a new `npm@6` (LTS) this week?
1. What's going into this week's release?
1. What does the team want to land in next week's release?
1. Is there anything marketable in upcoming releases?
1. Update release milestones & the road map weekly focus.

<hr>

### Preparing

Create a `release/x.y.z` branch on which to land all changes before finally releasing it to the respective target branch, so you can rebase / rewrite the branch's commits freely. Be aware that rebasing after you've started work on the release notes will mean you'll have to fix up _and check_ all the commitishes that are on the rebased branch.

All pull requests _must be reviewed_ by a member of the CLI team before being merged into the release branch. The review process is pretty flexible and straightforward, but it _must_ be followed, and if the team decides that a change isn't ready to ship, it'll be punted to the next release. A week isn't too much longer to wait (although in some rare cases, tricky patches have taken up to a few months to be included).

* Dependency upgrades should be landed as commits on the release branch `release-next`
* Look for outdated dependencies with `npm outdated -l`
* Each module updated should be done as a single commit with a commit subject of `package@version` (run `scripts/dep-update <package> <version>` to handle this for you)

<hr>

### Cutting the release

Each branch's release manager follows this procedure:

1. The release manager ensures that all tests are passing for the release branch (usually `release-next` or `release-next-<n>`).
1. The release manager updates the [changelog](https://github.com/npm/cli/blob/latest/CHANGELOG.md) with salient changes for that release, calling out any breaking changes. You can get a head start on the changelog by running `scripts/gen-changelog`, which will do its machine best to generate a changelog for you and stick it at the top of `CHANGELOG.md`. It's not a very smart script though, so you'll still need to edit the result.
1. The release manager gets a CLI team member to review the release notes for content and style.
1. The release manager runs [`npm version <version>`](https://www.npmjs.org/doc/cli/npm-version.html) on the branch. If it's a new patch or minor version, it should be `X.Y.Z-next.0`. If it's a patch to an existing prerelease, increment the number. The git release tags are **[always signed](http://git-scm.com/book/en/v1/Git-Basics-Tagging#Signed-Tags) with GnuPG** by a npm core team member. (More on [setting up GPG](https://help.github.com/articles/managing-commit-signature-verification/) with Git.)
1. The release manager runs [`make publish`](https://github.com/npm/cli/blob/b6bb7461824d4dc1c0936f46bd7929b5cd597986/Makefile#L178-L183) on the branch. This:
    1. Ensures that the docs have been built correctly.
    1. Ensures that all changes and tags have been pushed to the appropriate branch on GitHub.
    1. Publishes `npm` to the registry, setting the [release tag](https://www.npmjs.org/doc/cli/npm-tag.html) to `vX.Y-next` (**not** `latest`, for reasons described above).
    1. NOTE: make sure you have github and npm write permissions!
1. The release manager runs `npm dist-tag set npm@<new-version> next` in order to update the `next` tag and repeat the command in order to update the other appropriate tags (or, `next-<n>` if doing a prerelease for a different major version line)
1. The release manager cleans up the `vX.Y-next` that was generated as part of the publish process, using `npm dist-tag rm npm vX.Y-next`.
1. Post the release notes to [Github Releases](https://github.com/npm/cli/releases). Make sure to remove extra newlines from the original, to preserve text flow in browsers.
1. The release manager tweets about the new release!

Twitter template
```text
New @npmjs release! DETAILS_ABOUT_THE_RELEASE

latest: X.X.X
next: X.X.X
```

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
