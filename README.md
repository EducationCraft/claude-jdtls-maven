# claude-jdtls-maven

A Claude Code plugin that runs [Eclipse JDT.LS](https://github.com/eclipse-jdtls/eclipse.jdt.ls)
(`jdtls`) as the Java language server — through a small launcher that makes it
usable in **Maven monorepos** and with **several Claude Code sessions in parallel**.

It is a drop-in replacement for the official `jdtls-lsp` plugin.

## Why

With the plain `jdtls` command we saw, in a monorepo of independent Maven
projects plus their git worktrees:

| Problem | Cause | Effect |
|---|---|---|
| ~80 % of the Java diagnostics pushed into Claude's context were false (`The import org.junit cannot be resolved`, ...) | jdtls imports every `pom.xml` under the session root, including the copies in `.claude/worktrees/` and other clones. Same artifactIds → `backend-public (2)`, `(3)` ...; the open file lands in a copy whose Maven classpath never resolves | Claude reads hundreds of fake compile errors after edits |
| `Language server "plugin:jdtls-lsp:jdtls" couldn't start` | All sessions share one Eclipse workspace (`-data`) per root; parallel sessions corrupt it (`ObjectNotFoundException: Tree element ... not found`) and jdtls exits 13 on every start from then on | No Java code intelligence until the cache is deleted by hand |

Measured on that monorepo (38 Maven modules + 99 worktree copies), opening one
main and one test class:

| | plain `jdtls` | `jdtls-maven` |
|---|---|---|
| Imported projects | 23 (with duplicates) | 11 |
| False errors (main / test class) | 59 / 100 | 0 / 0 |
| Real type error injected into the file | — | reported (1 error) |

## What the launcher does

`plugins/jdtls-maven/bin/jdtls-maven` (one Python file, stdlib only) sits between
Claude Code and `jdtls`:

1. **Excludes hidden directories below the workspace root** from the Maven/Gradle
   import (`.claude/worktrees/`, `.wt-*`, ...) by adding
   `java.import.exclusions` to the `initialize` request. The globs are anchored
   below the root, so a session started *inside* a worktree still imports itself.
   Extra excludes: `JDTLS_MAVEN_EXCLUDE="legacy:sandbox/*"` (colon-separated,
   relative to the root).
2. **One workspace per running session.** Workspaces live in
   `~/.cache/jdtls-maven/<root-hash>/ws<N>`, each guarded by a `flock`; a second
   parallel session takes `ws1`, and so on. Slots are reused, so the index stays
   warm between sessions.
3. **Self-heals a corrupted workspace.** If jdtls exits with code 13, the slot is
   wiped; Claude Code restarts the server (`restartOnCrash`) on a clean index.

Only the first LSP message is parsed; everything after it is copied byte for byte,
and jdtls writes directly to Claude Code.

## Install

Requirements: `jdtls` on `PATH` (or `JDTLS_BIN=/path/to/jdtls`), Java 21+, Python 3.8+, Linux or macOS.

```bash
claude plugin marketplace add EducationCraft/claude-jdtls-maven
claude plugin install jdtls-maven@claude-jdtls-maven
claude plugin disable jdtls-lsp@claude-plugins-official   # both claim .java
```

Restart Claude Code. The first start in a large repo indexes for a minute or two.

## Check

```bash
plugins/jdtls-maven/bin/jdtls-maven --self-check   # prints "ok"
```

## Limits

- A Maven module that really lives in a hidden directory is not imported —
  start the session in that directory instead.
- Linux/macOS only (`fcntl`).
- Every parallel session still runs its own JVM (~1.5 GB RSS for a mid-size repo).
  That is inherent to jdtls.

## License

MIT
