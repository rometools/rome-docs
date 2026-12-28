# ROME documentation

Source of the documentation for [ROME](https://github.com/rometools/rome), a Java library for RSS
and Atom feeds. The site is built with [Zensical](https://zensical.org/) and published at
<https://rometools.github.io/rome-docs/>.

## Local preview

You need [Docker](https://docs.docker.com/get-started/get-docker/) with Docker Compose. Start the
preview in the root of the repository:

```sh
docker compose up -d
```

Then open <http://localhost:8000/>. The site is rebuilt when you change a file.

| Task | Command |
| --- | --- |
| Show the build output | `docker compose logs -f` |
| Stop the preview | `docker compose down` |

## Check the build

Pull requests are built in strict mode. Run the same check locally before you open one:

```sh
docker compose run --rm docs build --strict
```

This also works while the preview is running.

## Structure

| Path | Content |
| --- | --- |
| [`docs/`](docs) | Pages and assets |
| [`includes/`](includes) | Snippets shared by several pages |
| [`zensical.toml`](zensical.toml) | Site configuration, navigation and variables |

- **New pages** must be added to `nav` in `zensical.toml`.
- **The ROME version** shown on the pages is set once, as `rome_version` in `zensical.toml`. Use
  `{{ rome_version }}` in pages.
- **The Zensical version** is set in both `compose.yml` and `requirements.txt`. Keep them in sync.

## Deployment

The site is deployed to GitHub Pages manually, by running the
[Release workflow](https://github.com/rometools/rome-docs/actions/workflows/release.yml).
