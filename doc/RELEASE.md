Release notes
===============

All releases are made from the `stable` branch, while the `dev` branch is
used for continuous development. Release artifacts and testing are handled by
GitHub Actions.

# Major/Minor release
Handled by making the `stable` branch content the same as the content on
`dev`. It could (and usually does) break API/ABI compatibility with
previous versions.

    git checkout dev
    git checkout -b stable-merge
    git merge stable -s ours
    git checkout stable
    git merge stable-merge --no-ff -m "Merge 'dev' branch into stable"
    git diff dev      # no difference
    git log           # commit history from dev is included
    git branch -D stable-merge

# Patch release
Patches need to first land in the `dev` branch, and only then can they be
cherry-picked to `stable`.

    git cherry-pick <commit-in-dev>

This release is used for smaller patches that do not break the API/ABI.

# Submit PR
Submit a new PR of your `stable` branch against `origin/stable`. If you have
push access to `origin`, you should create another branch with a different
name and submit a PR anyway for others to review.

# Prepare release notes
Write useful release notes for the new release. They should not be too
detailed, but not too high-level either. Finding the right balance is
hard. When done, attach them to the draft release in the GitHub UI.
