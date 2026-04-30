# README verification checklist

Use this before finalizing a README edit.

## Local facts

- `LICENSE`, `COPYING`, or package metadata confirms the license line.
- Every relative Markdown link points to an existing file.
- Every image path exists.
- Every command in Quick start has required setup shown before it.
- Source build commands live in Development unless source build is the only install path.

## Install facts

Check the source that owns each install path:

- Homebrew: tap repo, site metadata, release docs, or formula files.
- Debian package: release artifact names, packaging workflow, site metadata, or documented package examples.
- Language install: module path, package name, crate name, Python package name, or npm package name.

When versions or architectures vary, use placeholders consistently:

```bash
curl -fsSLO https://example.invalid/releases/download/v<VERSION>/tool_<VERSION>-1_<ARCH>.deb
sudo dpkg -i ./tool_<VERSION>-1_<ARCH>.deb
```

## Claims to distrust

- "Works on every platform" without CI or code support.
- "MIT" or "Apache" without reading the license file.
- "Run make check" without reading the Makefile.
- "Install with brew" without a tap or formula source.
- "Full docs live here" without checking the link.

## Final checks

Run:

```bash
git diff --check -- README.md
```

If the repo has a Markdown formatter or full check command, run it when the user asked you to commit or the repo rules require it.
