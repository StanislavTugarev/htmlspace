# htmlspace

This repository is an [htmldrop](https://github.com/StanislavTugarev/htmldrop) space. It stores the pages published by the Telegram bot [@htmldrop_bot](https://t.me/htmldrop_bot) and serves them on GitHub Pages. The site root, [stanislavtugarev.github.io/htmlspace](https://stanislavtugarev.github.io/htmlspace/), is a navigator with the list of published pages.

> **Warning: GitHub Pages is public.** Anyone who has the link can open a page. Do not publish anything you are not ready to show to strangers.

## What unlisted and deleted pages do not protect from

- **Unlisted is not private.** An unlisted page is not shown in the navigator and has a hard-to-guess address. But this repository is public, so the page is visible in its file list, in the `p/` folder, and in the pull requests.
- **Deleted is not erased.** Deleting a page removes it from the site and from the current files. It stays in the git history and in the merged pull requests.

## How the repository is organized

| In the repository | Address on the site |
|---|---|
| `pages/<slug>/index.html` | `https://stanislavtugarev.github.io/htmlspace/<slug>/` — shown in the navigator |
| `p/<id>/index.html` | `https://stanislavtugarev.github.io/htmlspace/p/<id>/` — unlisted, not in the navigator |
| `site.json` | the navigator's title and subtitle |

Next to every page there is a `meta.json` (title, description, dates). The bot writes it and the navigator generator reads it. It is not copied to the site. The name `p` is reserved and cannot be used for a listed page.

Publishing goes through a pull request: the bot commits the page to a separate branch, opens a PR and merges it right away. Deleting works the same way. Every push to `main` runs the `Deploy Pages` workflow, which downloads the `build-index` generator from the htmldrop releases, builds the site and deploys it.

## Upgrading the generator

The version and checksum of `build-index` are pinned in `.github/workflows/pages.yml`:

```yaml
BUILD_INDEX_VERSION: v0.1.0
BUILD_INDEX_SHA256: …
```

The generator runs with this repository's token, so `latest` is not used. To upgrade it, replace both lines with the values from the notes of the [htmldrop release](https://github.com/StanislavTugarev/htmldrop/releases) you want.

## Your own space

Create a repository from [htmldrop-template](https://github.com/StanislavTugarev/htmldrop-template) and follow its README.
