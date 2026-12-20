---
name: release
description: Test and publish a Color Your World Hugo theme release with a signed tag on the latest signed change and release notes on GitHub.
---

# Release Color Your World

Use `$release` or `$release 2.4.1`. Follow the user's permissions for commits,
pushes, GitHub access, downloads and publication. Stop if a check fails or a push
is rejected. Ask before rewriting history or moving a tag.

Sites pull the theme in as a Git submodule or a clone. The version comes from
the tag. Tag the last signed change on `master` directly. Never create an
empty commit for a release. There are no build artifacts to upload.

## 1. Before you tag

- Be on `master`. Run `git fetch origin`, and make sure `master` isn't behind or diverged.
- Commit approved changes separately under the user's Git rules. If you're unsure
  whether a change belongs in the release, ask. Keep `AGENTS.md`, secrets, `public/`,
  `resources/`, `dist/` and scratch files out. Leave agent settings and skills
  out unless the user asks to include them.
- Before each commit, check that `git diff --cached --stat` shows the intended
  changes and the message has a Conventional Commits title, a blank line and
  a descriptive body. Skip the commit if nothing is staged.
- Let pre-commit hooks run. If `.git/hooks/pre-commit` is missing, run
  `pre-commit run` on the staged files before committing and suggest
  `pre-commit install`. Follow the user's rules for hook downloads. Review
  and stage any fixes before retrying. Stop and tell the user if a secret
  scanner fires.
- Check `git log --format='%h %G? %s' PREVIOUS_TAG..HEAD` after replacing
  `PREVIOUS_TAG` with the last release tag. Every signature must show `G`.
  Stop and ask if any signature is missing or invalid.
- Check that `hugo version` reports Hugo Extended and meets the minimum
  version in [config.toml](../../../config.toml).
- Run the theme's full test suite.

  ```bash
  go -C tests test -count=1 -v ./...
  ```

  The tests build the English and Ukrainian site in `tests/testdata/site/`
  with giscus for both languages, for Ukrainian only, with `baseURL = "/"`
  and with separate domains for each language. The test site blocks network
  requests so YouTube must use its placeholder. Treat build warnings and
  errors as failures. If Chromium is missing, report that
  `TestRootBaseURL/in_the_browser` was skipped. If a new feature lacks
  coverage, extend the test site and add a test in a separate commit.
- If the tests passed with a newer Hugo, update the tested version in the
  [README](../../../README.md#requirements) and the newer version in the
  [Tests workflow](../../../.github/workflows/tests.yml).
- Check new Hugo functions, methods and settings against the minimum
  supported version. If support is missing or unclear, ask the user about
  testing that version or raising the minimum. Get approval for downloads.
  A higher minimum breaks compatibility. Update `config.toml`, the older
  Hugo in the test matrix, the README badge, Requirements and Upgrading.
- Compare the translation keys in all four languages. Ask the user for any
  missing translations or permission to use English.

  ```bash
  for lang in de pt uk; do
    diff <(grep -o '^\[[^]]*\]' i18n/en.toml | sort) \
         <(grep -o '^\[[^]]*\]' "i18n/$lang.toml" | sort) || exit 1
  done
  ```

- Check the README against the commits since the previous tag. Document new
  features, changed settings and their defaults, front matter, shortcodes
  and files that sites can override. Cover breaking changes in Upgrading.
  Commit documentation changes separately. Only refresh screenshots in
  `images/` when the user asks.

## 2. Version

- The last tag is `git describe --tags --abbrev=0`.
- Use the requested version, or pick one from the commits since the last tag.
  A `!` or `BREAKING CHANGE` means a major bump, any `feat` means minor, and anything else
  means patch. Say in one line which version you picked and why.
- A change breaks sites when it renames or removes a param, raises the minimum Hugo version,
  changes the variables in a file sites override (`variables.scss`, `font-face.scss`,
  `giscus.scss`), or moves a layout or partial sites override. If a commit like that has no
  `!`, say so and ask before you pick the version.
- `git status --porcelain --untracked-files=no` must print nothing.

## 3. Signed tag

Check `git diff --stat PREVIOUS_TAG HEAD` and `git show --stat HEAD`.
If there are no changes since the last release or the tip is an empty
commit, stop before tagging and tell the user.

Confirm that `vX.Y.Z` is unused. Replace `X.Y.Z` with the version and
`SUMMARY` with a short description of the release wrapped at 72 columns.

```bash
git verify-commit HEAD
git tag -s -u 0x5CAFBA6459067347 -m "X.Y.Z" -m "SUMMARY" vX.Y.Z HEAD
git tag -v vX.Y.Z
```

Verify both signatures against primary key `0xC00C0F0D647BD3C6`. If signing
times out, ask the user to run the failed command in their terminal.

## 4. Push

```bash
git push origin master
git push origin vX.Y.Z
```

If either push gets rejected, stop and ask. Never force-push.

Find the [Tests workflow](../../../.github/workflows/tests.yml) run for the
exact commit returned by `git rev-parse HEAD`. If `master` was already up
to date, use the existing run for that commit. Pushing a tag alone won't
start a run. Verify that both Hugo versions passed before publishing.
Replace `RUN_ID` with the matching run's ID.

```bash
gh run list --workflow tests.yml --branch master --event push --commit "$(git rev-parse HEAD)"
gh run watch RUN_ID --exit-status
```

If it fails, stop and report the failing step from `gh run view RUN_ID --log-failed`.

## 5. Release notes

Write them from the commits since the last tag, in plain words. When it isn't obvious why a
change matters, say why. Start with a one-line summary, and only keep the sections that have
something in them. Save them to `dist/vX.Y.Z/RELEASE_NOTES.md`, without the outer fence below.
Leave other files in `dist/` alone, including `dist/config/`.

````markdown
One-line summary of the release.

### Breaking
- What changed, why, and what sites have to change: params, overridden files or Hugo version.

### Features
- New features, the ones site owners notice first.

### Fixes
- What was broken and what happens now.

### Changes
- Other changes site owners may notice, like defaults, styles or translations.

### Removed
- Params, shortcodes or files that are gone.

### Upgrade
```bash
git -C themes/color-your-world fetch --tags
git -C themes/color-your-world tag -v vX.Y.Z
git -C themes/color-your-world checkout vX.Y.Z
```

[Full changelog](https://github.com/sprytnyk/hugo-theme-color-your-world/compare/PREVIOUS_TAG...vX.Y.Z)
````

## 6. GitHub release

Ask whether to publish now, create a draft or leave publication to the user.
If the user will publish, show the notes and skip the GitHub commands.
For a draft, add `--draft` to `gh release create`. GitHub adds the source archives.

```bash
gh release create vX.Y.Z --verify-tag --title "Color Your World vX.Y.Z" \
  --notes-file dist/vX.Y.Z/RELEASE_NOTES.md
gh release view vX.Y.Z --json url,isDraft,name
```

Check the title and draft status against the user's choice.

## 7. Report

Report the version, commits, signature checks, pre-commit results, local
tests, CI results and Hugo versions. Mention skipped checks and unfinished
work. Include the release link or, if the user will publish, the release
notes in a fenced Markdown block.

Finish with the commands for the user to update their site's submodule.

```bash
git -C themes/color-your-world fetch --tags
git -C themes/color-your-world tag -v vX.Y.Z
git -C themes/color-your-world checkout vX.Y.Z
git add themes/color-your-world
git commit -S0x5CAFBA6459067347 -m "chore(theme): update to vX.Y.Z" \
  -m "Pin Color Your World to the verified vX.Y.Z release."
git push
```
