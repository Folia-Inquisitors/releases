# Project Releases

Automated build and release management system for GitHub projects. This system builds projects (e.g., forks) via GitHub Actions and hosts a static website with the build history and artifact downloads.

## System Requirements

To run the build system locally or in CI, you need:

- **Docker**: For isolated, reproducible builds.
- **Python 3.12+**: With [`uv`](https://github.com/astral-sh/uv) installed for dependency management.
- **Git**: For repository cloning and management.

## How it Works

1.  **Project Definitions**: Projects are defined in the `projects/` directory as JSON files.
2.  **Automated Builds**: A GitHub Action runs daily (or on push), scanning the `projects/` folder. Each project builds in its own parallel job against a sparse checkout of its prior state; a single publish job then merges all outputs and pushes one atomic commit.
3.  **Docker Isolation**: Each project is built inside a dedicated Docker container (Maven or Node.js) to ensure maximum reproducibility and isolation.
4.  **Stateless Publishing**: Each publish run creates a single fresh root commit on `gh-pages` and force-pushes it, so the branch holds only the current site tree and never accumulates history. Only changed files (`builds/*.json`, new `artifacts/**`, plus `projects.json`/`index.html`) show up in that commit.
5.  **Bounded Artifacts**: Only the newest `keep_last` builds of each project are kept (default 5). Older build entries and their `artifacts/<id>/<commit>/` directories are pruned on every run.
6.  **Release Website**: A clean, structured dashboard (`index.html`) lazy-loads the build history and provides direct download links. The site is branch-based Pages served from `gh-pages`; runs that find no newer upstream commits push nothing.

## Getting Started (Use this for your own projects)

If you want to use this system for your own project releases:

1.  **Fork this repository**.
2.  **Update `config.json`**: Set your GitHub organization/user and repository name.
3.  **Configure Projects**: Delete the example files in `projects/` and add your own JSON configurations.
4.  **Enable GitHub Pages**:
    *   Go to your repository **Settings** > **Pages**.
    *   Set the source to **Deploy from a branch**, branch `gh-pages`, folder `/ (root)`.
    *   The `gh-pages` branch is created by the first workflow run, not by an Action deploy.
5.  **Trigger the first build**: Go to **Actions**, select **Build Project Releases**, and click **Run workflow**.
6.  **Optional - Discord Notifications**: Add a repository secret `DISCORD_URL` with your Discord webhook URL. Whenever a new build is completed and published, a rich embed with the commit details and artifact download link will be posted to Discord.

## Adding a New Project

To add a new project to the build pipeline, create a new JSON file in the `projects/` directory:

```json
{
  "name": "My Plugin",
  "repository": "Owner/Repo",
  "branch": "master",
  "build_command": "mvn clean package -B",
  "artifact_pattern": "target/*.jar",
  "setup": "java",
  "java_version": "17"
}
```

### Configuration Options
- `name`: Display name of the project.
- `repository`: GitHub repository (short form `Owner/Repo` or full URL).
- `branch`: The branch to build.
- `build_command`: The command to run to build the project.
- `artifact_pattern`: Glob pattern to find the resulting artifact (e.g., `target/*.jar`).
- `setup`: `java` or `node` (determines the build environment).
- `java_version` / `node_version`: Specific version required.
- `archived`: Set to `true` to display as archived and skip future builds.
- `keep_last`: How many builds (and their artifacts) to keep for this project. Defaults to 5; set to `0` to inherit the run-wide value.

## Gitfile-based projects

A fork managed with [GitFile](https://github.com/ProjectUnified/GitFile) keeps no sources in its
repository: they are generated from the upstream commit in `upstream.ref` and patched with
`patches/`. Projects like this (a `gitfile.json` at the repository root) need no extra
configuration — `setup`, `build_command` and `artifact_pattern` stay the same:

```json
{
  "name": "PlayerKits2-Folia",
  "repository": "Folia-Inquisitors/PlayerKits2-Folia",
  "branch": "main",
  "build_command": "mvn clean package -B",
  "artifact_pattern": "target/PlayerKits2-*.jar",
  "setup": "java",
  "java_version": "25"
}
```

For those projects the build runs from an image derived from the configured build image
(`releases-gitfile-<image>`) with `git` and the pinned `gitfile.py` source added, and the container
command becomes `gitfile sync && <build_command>`. The tool is not on any package manager, so it is
fetched from the [GitFile repository](https://github.com/ProjectUnified/GitFile) at the commit in
`GITFILE_REF` (`scripts/build.py`); bump that constant to upgrade it. `gitfile sync` clones the
pinned upstream into the work tree inside the container, so no sources are committed or cached.

## Local Development

You can run the build script locally using `uv`:

```bash
uv run scripts/build.py
```

This will:
1.  Prepare a `staging/` directory (the default `--site-dir`).
2.  Clone and build all projects in `.work/` — skipping projects whose upstream branch has no newer commit than the last successful recorded build.
3.  Collect artifacts into `staging/artifacts/`.
4.  Generate `projects.json` and individual build metadata.

For targeted runs, use `--site-dir` to pick the output directory and `--only <id>` (repeatable) to build a single project:

```bash
uv run scripts/build.py --site-dir /tmp/site --only my-project
```

`--keep-last N` sets how many builds per project survive pruning (5 by default, `0` keeps everything). A project's `keep_last` overrides it.

To view the website locally, you can serve the output directory:

```bash
cd staging && python3 -m http.server 8000
```

## Structure

- `projects/`: Project configuration files.
- `scripts/`: Python orchestration scripts.
- `index.html`: The frontend dashboard template.
- `config.json`: General site configuration (Org/Repo info).
- `.github/workflows/`: CI/CD pipeline.
