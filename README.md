# tm-template-go-26-simple

A **Wails v2 project template** for building desktop apps with Go on the backend and a modern React frontend.

Use it as a starting point: clone or scaffold a new project, rename it, install the frontend, build `frontend/dist`, then develop and ship with Wails.

## Table of contents

- [Stack](#stack)
- [Prerequisites](#prerequisites)
- [Create a project from this template](#create-a-project-from-this-template)
  - [Option A — Wails init](#option-a--wails-init)
  - [Option B — Clone and rename](#option-b--clone-and-rename)
- [First-time setup (required)](#first-time-setup-required)
- [Development](#development)
- [Production build](#production-build)
- [Project layout](#project-layout)
- [Notes for template users](#notes-for-template-users)
- [License](#license)

## Stack

| Layer | Technology |
|-------|------------|
| Desktop shell | [Wails](https://wails.io/) v2 |
| Backend | Go 1.22+ (`backend/`) |
| Frontend | React 19, TypeScript, Vite 8 |
| Styling | Tailwind CSS v4, shadcn/ui |
| State | Jotai, Valtio |
| Package manager | pnpm (frontend) |

## Prerequisites

Install these before working with the template:

- [Go](https://go.dev/dl/) 1.22 or newer
- [Node.js](https://nodejs.org/) (LTS recommended)
- [pnpm](https://pnpm.io/installation)
- [Wails CLI](https://wails.io/docs/gettingstarted/installation) v2.12+

Verify your setup:

```shell
go version
node --version
pnpm --version
wails doctor
```

## Create a project from this template

### Option A — Wails init

```shell
wails init -n "Your Project Name" -t https://github.com/maxzz/tm-template-go-26-simple
cd your-project-name
```

### Option B — Clone and rename

```shell
git clone https://github.com/maxzz/tm-template-go-26-simple.git my-app
cd my-app
```

After scaffolding, update the project name everywhere it appears (`go.mod`, `main.go`, `wails.json`, `package.json`, `frontend/package.json`, `.gitignore`, and related paths).

## First-time setup (required)

The Go app embeds the built frontend via `//go:embed all:frontend/dist` in `main.go`. That directory is produced by Vite and is **not** checked into git (except a small `placeholder.txt` so tooling stays happy).

**After installing the template, install frontend dependencies and build the frontend before running or compiling the Go app:**

```shell
pnpm frontend:install
pnpm frontend:build
```

Or run the equivalent commands directly:

```shell
pnpm --prefix frontend install
pnpm --prefix frontend run build
```

This creates `frontend/dist/` with `index.html` and bundled assets. Without that step, `go build` and IDE checks against `//go:embed` will fail.

## Development

Start the full Wails dev workflow from the project root:

```shell
pnpm dev
```

Wails will install frontend deps if needed, start the Vite dev server, compile the Go backend, and open the desktop window. The frontend dev server runs on `http://localhost:3000/`; Wails proxies assets during development.

Useful root scripts:

| Script | Description |
|--------|-------------|
| `pnpm dev` | Wails development mode |
| `pnpm frontend:install` | Install frontend dependencies |
| `pnpm frontend:build` | Production frontend build → `frontend/dist` |
| `pnpm frontend:dev` | Vite dev server only |
| `pnpm go:fmt` | Format Go code |
| `pnpm go:vet` | Run `go vet` |
| `pnpm go:test` | Run Go tests |
| `pnpm wails:doctor` | Check Wails environment |

## Production build

Build a distributable desktop binary:

```shell
pnpm build
```

Platform-specific builds:

```shell
pnpm build:all          # current platform
pnpm build:macos        # macOS Intel
pnpm build:macos-arm    # macOS Apple Silicon
```

Output binaries land in `build/bin/`. Shell helpers for other platforms live in [`scripts/`](scripts/).

## Project layout

```
.
├── main.go              # Wails entry point; embeds frontend/dist
├── backend/             # Go app logic exposed to the frontend
├── frontend/            # React + Vite UI
│   ├── src/
│   └── dist/            # Built assets (generated; required for go build)
├── build/               # Wails build assets (icons, platform manifests)
├── wails.json           # Wails project config
└── package.json         # Root scripts (pnpm)
```

## Notes for template users

- **Rename early.** Replace `tm-template-go-26-simple` with your app name across the repo before publishing.
- **Build frontend first.** Any time you clone on a new machine or clean `frontend/dist`, run `pnpm frontend:install` and `pnpm frontend:build` before `go build` or packaging.
- **IDE embed warnings.** If your editor flags `//go:embed` even after a build, restart the Go language server (`Go: Restart Language Server`). Built files in `frontend/dist` are gitignored; `frontend/dist/placeholder.txt` is tracked so fresh checkouts still satisfy the embed directive for tooling.

## In conclusion

Happy coding!