# garden

An Obsidian vault repository that publishes itself as a static blog with [Quartz 5](https://quartz.jzhao.xyz/), built and deployed on every push by the [Quartz GitHub Action](https://quartz.jzhao.xyz/github-action). The repository holds only notes and configuration — no Quartz source code.

```
.
├── .github/workflows/deploy.yml   # build + deploy on push to main
├── quartz.config.yaml             # site config (extends Quartz defaults)
└── content/
    ├── index.md                   # site home
    ├── posts/                     # blog posts
    └── templates/                 # Obsidian post template (never published)
```

## Setup

1. **Open the folder as an Obsidian vault** (Open folder as vault). The post template is in the `templates/` folder — point Obsidian's *templates* core plugin at it.
2. **Set the site name and URL** in `quartz.config.yaml`: edit `pageTitle` and `baseUrl` (the TODOs are marked).
3. **On GitHub**: repository → *Settings* → *Pages* → set **Source** to **GitHub Actions**.
4. Push to `main` (first push after creating the GitHub repository). The site publishes at `<user>.github.io/<repo-name>/`.

## Publishing a post

1. Create a note in `content/posts/`, from the template in `content/templates/`.
2. Fill in `title`, `date`, `description`, `tags`.
3. Set `draft: false`, commit, push. The site deploys within a couple of minutes.

Notes (and their content) with `draft: true` are excluded from the build entirely — they stay out of the sitemap, RSS feed and search.

## Frontmatter quick reference

Natively supported by Quartz (details in the [`Hello Quartz` post in this vault](content/posts/hello-quartz.md)):

| Field | Meaning |
| --- | --- |
| `title` | Page title; falls back to the filename |
| `date` | Publish date (`YYYY-MM-DD`) |
| `description` | Link preview / meta description |
| `tags` | List; inline `#tags` count too, so they are public |
| `draft` | `false` = published |
| `permalink` | Custom site address for the page |
| `aliases` | Old names that redirect here |
| `cssclasses` | Extra CSS classes for the page |

## Local preview

Requires Node.js ≥ 22.22. From any Quartz 5.4+ checkout:

```sh
git clone --depth 1 --branch v5 https://github.com/jackyzha0/quartz.git /tmp/quartz
cd /tmp/quartz && npm install
npx quartz build --serve --config /absolute/path/to/this/repo/quartz.config.yaml \
  -d /absolute/path/to/this/repo/content
```

## Theme

`quartz.config.yaml` enables `@quartz-themes/core` with `tokyo-night`. Browse alternatives at [quartz-themes.saberzero.one](https://quartz-themes.saberzero.one/) and swap the `theme:` value.

## Lockfile (optional)

Any non-default plugin can be pinned with `quartz.lock.json` so CI always builds with the exact same versions:

```sh
cd /tmp/quartz
npx quartz plugin install --config /absolute/path/to/this/repo/quartz.config.yaml
```

Commit the resulting `quartz.lock.json` in this repo.
