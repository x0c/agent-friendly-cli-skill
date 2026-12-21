# Go CLI Engineering: Cross-Compilation, Version Injection, and Shared Packages

The main-line specs (output contracts, self-update, closure) are language-agnostic — see [design-principles.md](design-principles.md) and [distribution.md](distribution.md); this file covers Go-language and engineering-structure details.

## Cross-compilation platform matrix

- **Build only the platforms your users actually run**: six is the ceiling (`darwin/amd64`, `darwin/arm64`, `linux/amd64`, `linux/arm64`, `windows/amd64`, `windows/arm64`), not the default — every extra platform multiplies artifact volume, push time and repository growth. A company whose staff machines are Apple Silicon Macs and x64 Windows ships `darwin/arm64` and `windows/amd64` only (real case: cutting six to two removed two thirds of every artifact push); keep a per-project override for server components deployed elsewhere. Name artifacts `<cmd>-<os>-<arch>[.exe]` under `dist/`. Cross-compile with `GOOS`/`GOARCH`, adding `-trimpath` and `-ldflags "-s -w"`.
- **Collapse build commands into the Makefile**: one `make build-all` target produces every platform's artifacts and generates `dist/manifest.json` at the end (per-artifact sha256 + version + build commit); multiple CLIs share one includable build fragment instead of hand-copying a drifting copy per project.
- **Manifest and push gate**: see distribution.md section 1; manifest generation and the check script share one source, and the pre-push hook runs the same script as the manual command.

## Unix-only syscalls must split per platform

Unix-only calls (`syscall.Setpgid`, `syscall.Kill`, …) must be split into `_unix.go` / `_windows.go` files carrying `//go:build` tags (e.g. `//go:build !windows` vs `//go:build windows`); process-detach/signal-control code — exactly the hot zone for self-update child spawning — deserves extra care. Developing and testing on macOS/Linux **never exercises this failure**; only the Windows cross-compilation after push fails and breaks the whole artifact build.

Compiling for Windows is not running on Windows — it never exercises the runtime differences below (none of them surfaced in a full static audit until a real Windows run was planned; none had been run at all). Ship them as a checklist next to the platform split, and get a real Windows machine or VM before claiming Windows support:

- **A worker started with `DETACHED_PROCESS` has no console; every console program it spawns (git, npx, ffmpeg) gets a new *visible* window.** Use `CREATE_NO_WINDOW` (a hidden console that grandchildren inherit) instead.
- **Renaming over a file that another handle has open fails** (Go opens files without `FILE_SHARE_DELETE`): the "write temp + rename" atomic-write pattern needs a short retry on sharing violations when several processes read and write the same file.
- **POSIX permission bits do not exist**: `Chmod` only toggles the read-only attribute, `Stat` reports `0666`/`0777`. Every "must be 0600/0700" check needs a platform guard, or profile deletion, diagnostics and tests all break.
- **Console output is fine**: Go writes to console handles as UTF-16 via `WriteConsoleW`, so non-ASCII text does not depend on the code page (piped output is raw UTF-8).
- **Signals are mostly unavailable**: `Process.Signal` cannot probe or terminate; `NotifyContext(SIGTERM)` is inert; use `taskkill /T` for process trees.
- **Guidance commands must be shell-portable**: an inline `VAR=value cmd` prefix, `export`, `rm`, `ps`, single-quoted arguments and `curl … && …` do not paste into cmd.exe or PowerShell; emit per-shell forms or avoid shell syntax in `next_commands`. Split pattern: each platform file provides the same function name, and the main logic calls the abstraction only.

## Version injection (ldflags)

```make
VERSION := $(shell git describe --tags --always 2>/dev/null || echo dev)
COMMIT  := $(shell git rev-parse --short HEAD)
LDFLAGS := -s -w -X main.version=$(VERSION) -X main.buildCommit=$(COMMIT)
```

- Keep only a `var version = "dev"`-style default in source; **never** rely on a hardcoded `v0.1.0` to decide whether an update exists — the version guard consumes exactly this value.
- **A mistyped injection path fails silently**: one extra character in the package path or variable name after `-X` still compiles cleanly while every artifact carries the default. Run `version --json` after building and verify the injection (real incident: two CLIs' Makefile typos left all artifacts on the default version, discovered only from the dist build).
- The main entry wires in the shared self-update package in the order "update-worker check first, then async worker start, then the main command", passing the injected version; never attach it to a test entry.

## Shared-package reuse red lines

- **Extract the shared package when the second CLI appears**: output envelopes, exit-code constants, read-before-write fingerprints, credential storage, password reading, self-update — anything the second CLI would copy must become a shared module (go.mod `require` + `replace` pointing at the local path); new CLIs **must not copy these implementations**. The real cost of tolerated copying: several CLIs each holding their own envelope implementation drift into dialects (context field present/absent, error-code casing, three incompatible meta formats), duplicated code exceeding a tenth of the repo, and every caller site has to move again during the later cleanup.
- **Integrate legacy projects through a thin wrapper**: old projects adopt the shared package via type aliases + function forwarding under `internal/` with zero caller changes; do not "unify" by rewriting every call site.
- **Migrate only what is truly isomorphic**: extraction and consolidation move only parts whose semantics and error pipelines are both isomorphic. Look-alike-but-different (different error carriers, serialization differences, validation living at different layers) does not migrate — forcing it breaks locked contracts. Text and error-code mappings locked by compatibility tests never get "unified" in passing; differences that must stay are preserved via injected parameters.
- **The fingerprint algorithm is a public contract**: the algorithm (canonical-JSON + sha256 truncation) and the serialization live in the shared package; each object declares only its exclusion list and never hand-rolls canonicalization. Switching algorithms invalidates every historical version credential; migrate only with a cross-test against the old algorithm proving identical values (test pattern: run old and new over the same batch of real objects and assert value-by-value equality).

## Engineering structure conventions

- Three layers — `cmd` (argument parsing / output) → `client` (the sole egress to the platform) → `config` (credential storage) — with `output`/shared packages providing the rendering contract horizontally; comments and human-readable output in the product locale, machine-contract key names in English.
- Unit tests use `httptest` stand-ins and temp directories, never real networks or real user directories; credential tests redirect through environment variables into a throwaway config directory.
- The write-path read-before-write guard (version flag registration + local pre-check + pre-write re-read-and-compare) is a shared writeguard module that commands adopt declaratively, so no command can drop the flag and deadlock (see the matching pitfall).

## Bundled Go reference implementation

The public GitHub repository (`x0c/agent-friendly-cli-skill`) ships a runnable Go implementation of these contracts next to the skill body. **Standalone skill installs may contain only `SKILL.md` and `references/`**; when the directories below are absent locally, treat this section as a pointer to that public repository rather than a dead local reference. Consult the implementation when available, and copy the skeleton rather than a mature CLI:



These directories are an English snapshot derived from a private production monorepo (translated comments and messages, rewritten module paths, generic examples) and are not synchronized in real time. The skill text is the specification: when text and code disagree, the text wins — file an issue.
