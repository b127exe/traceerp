# AGENTS.md — traceERP

Rules for AI agents and contributors working in this repository.

## Brand & naming (critical)

- Brand names: **trace** (framework/deployment brand) and **traceERP** (the ERP product).
- **Display-only strings may be changed** for branding: `app_title` in `hooks.py`,
  footer templates, logos/favicons, page titles, site name, email subjects.
- **NEVER rename technical identifiers** — these are load-bearing for the framework
  and upstream updates: python packages `erpnext` and `frappe`, `app_name` in
  `hooks.py` (must stay `"erpnext"`), doctype module paths, bench app names,
  JS namespaces, redis keys, asset URLs containing `/erpnext/`.
- If unsure whether something is branding or an identifier: if it appears in
  `import` statements, `bench list-apps`, or doctype module names → identifier.

## Repository layout

```
~/Documents/Personal/workspace/
├── traceerp/      # this repo — ERPNext source, branch `develop`, v17.0.0-dev
└── trace_docker/  # deployment repo, branch `main`
```

## Git rules

- `origin` points to my personal forks over the `pers` SSH alias — **never push to
  `frappe/*` remotes, never add frappe upstream remotes** unless explicitly asked:
  - traceerp → `pers:b127exe/traceerp.git`
  - trace_docker → `pers:b127exe/trace_docker.git`
- Pairing: `develop` branch here tracks frappe `develop` (`frappe>=17.0.0-dev,<18`).
- Keep the working tree clean before taking a Docker source snapshot.
- Do not commit secrets, SSH passphrases, or `.env` files with credentials.

## Docker workflow (deployment: trace_docker)

- Image: `trace:develop`, built from `images/custom/Containerfile.erpnext-local`.
- Frappe comes from `https://github.com/b127exe/trace.git` (`FRAPPE_BRANCH=develop`);
  ERPNext comes from the local snapshot `local-apps/erpnext` via `apps.json`.
- Sync code into the image:
  ```bash
  rsync -a --exclude='.git' ~/Documents/Personal/workspace/traceerp/ \
    ~/Documents/Personal/workspace/trace_docker/local-apps/erpnext/
  cd ~/Documents/Personal/workspace/trace_docker/local-apps/erpnext
  git add -A && git -c user.email=docker@local -c user.name=docker commit -qm sync
  cd ../../..
  docker build --build-arg=FRAPPE_BRANCH=develop \
    --secret=id=apps_json,src=apps.json \
    --tag=trace:develop --file=images/custom/Containerfile.erpnext-local .
  ```
- Compose project is `trace` (containers/volumes prefixed `trace-`/`trace_`):
  ```bash
  docker compose -p trace -f compose.custom.yaml up -d
  docker compose -p trace -f compose.custom.yaml ps
  docker compose -p trace -f compose.custom.yaml down   # --volumes wipes data
  ```
- Site name: `trace` (host header `FRAPPE_SITE_NAME_HEADER=trace`), local login
  `Administrator` / `admin`. Never reuse these credentials outside local Docker.

## Development mode (live editing)

- Containers: `docker compose -f .devcontainer/docker-compose.yml up -d` (from trace_docker)
  - dev image `trace-dev:develop` (= `trace:develop` + build toolchain: pkg-config, cron, gcc)
  - ports: `127.0.0.1:8000` (web), `9000` (socketio)
- Bench lives at `trace_docker/development/frappe-bench` (host-visible).
  - `apps/erpnext` is a **bind mount of `workspace/traceerp`** — never replace it with a
    symlink: node/vite resolve symlinks and break `../../../sites` relative paths.
  - `apps/frappe` is your `b127exe/trace.git` fork checkout (framework edits go here).
- Enter container: `docker exec -e TERM=xterm-256color -w /workspace/development -it devcontainer-frappe-1 bash`
- Site: `trace.localhost` (default site), developer_mode=1, db root `123`, login `Administrator`/`admin`
- Start/stop server: `bench start` (inside bench dir; run detached) — Python auto-reloads,
  `watch` (vite) rebuilds JS/CSS on save; refresh the browser.
- After Python package installs or app changes: `bench --site trace.localhost migrate`,
  `bench clear-cache`. JSON/doctype changes need `migrate`.
- If you recreate the container, re-point the editable install if imports break:
  `./env/bin/pip install --force-reinstall --no-deps -e apps/erpnext`

## Code conventions

- Match upstream ERPNext style: tabs for Python indentation, no drive-by reformatting,
  keep changes scoped to the task.
- Prefer config/settings changes over code edits for anything user-visible.
- Test changes by rebuilding the image and logging in at `http://localhost:8080`
  before declaring work done (evidence over assertions).
