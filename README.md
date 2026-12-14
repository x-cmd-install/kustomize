# kustomize

[中文版本](./README.cn.md)

Customization of kubernetes YAML configurations

[![x-cmd/install — kustomize Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/kustomize.svg)](https://x-cmd.com/install/kustomize)

## Install

```sh
x install kustomize
```

## Code insight

Total: **172,562** lines of code across **1073** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 139,548 | 13,034 | 12,403 | 787 |
| Json | 26,112 | 0 | 23 | 13 |
| Yaml | 3,742 | 346 | 100 | 211 |
| Sh | 1,912 | 400 | 368 | 35 |
| Makefile | 555 | 128 | 178 | 27 |

## OpenSSF Scorecard

Overall score: **5.6 / 10**

Lowest-scoring checks:

- **Packaging** (-1/10) — packaging workflow not detected
- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected

## Source

- **Upstream**: <https://github.com/kubernetes-sigs/kustomize>
- **License**: Apache-2.0

## Release

- **Latest**: `kustomize/v5.8.3` (2026-10-08)
- **Last commit**: 2026-11-25
- **Assets in release**: 9

## Popularity

- **Stars**: 12,235 · **Forks**: 2,450 · **Open issues**: 2,539 · **Contributors**: 860

## Totals (cumulative)

- **Releases**: 288 · **Merged PRs**: 2964 · **Open PRs**: 78 · **Closed issues**: 2405 · **Open issues**: 134 · **Commits**: 7235

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-14 | 0 | 4 | 20 | 2 | 2 | 3 |
| last60d | 2026-10-15 | 0 | 13 | 30 | 2 | 4 | 12 |
| 90d | 2026-09-15 | 8 | 30 | 42 | 3 | 13 | 34 |
| last180d | 2026-06-17 | 8 | 70 | 57 | 13 | 16 | 77 |
| 360d | 2025-12-19 | 12 | 98 | 71 | 32 | 28 | 110 |
| last720d | 2024-12-24 | 28 | 162 | 77 | 107 | 38 | 343 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [checksums.txt](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/checksums.txt) | 818 B | `other` |
| [kustomize_v5.8.3_darwin_amd64.tar.gz](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_darwin_amd64.tar.gz) | 4.9 MiB | `native/darwin/x64` |
| [kustomize_v5.8.3_darwin_arm64.tar.gz](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_darwin_arm64.tar.gz) | 4.5 MiB | `native/darwin/arm64` |
| [kustomize_v5.8.3_linux_amd64.tar.gz](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_linux_amd64.tar.gz) | 4.8 MiB | `native/linux/x64` |
| [kustomize_v5.8.3_linux_arm64.tar.gz](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_linux_arm64.tar.gz) | 4.3 MiB | `native/linux/arm64` |
| [kustomize_v5.8.3_linux_ppc64le.tar.gz](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_linux_ppc64le.tar.gz) | 4.4 MiB | `native/unknown` |
| [kustomize_v5.8.3_linux_s390x.tar.gz](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_linux_s390x.tar.gz) | 4.7 MiB | `native/unknown` |
| [kustomize_v5.8.3_windows_amd64.zip](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_windows_amd64.zip) | 5.0 MiB | `native/win/x64` |
| [kustomize_v5.8.3_windows_arm64.zip](https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize/v5.8.3/kustomize_v5.8.3_windows_arm64.zip) | 4.4 MiB | `native/win/arm64` |

## Distribution status

Reported by **130** distros on [repology.org](https://repology.org/project/kustomize). **24** are ✅ on the latest upstream release, **61** are ⚠️ on an older version.

| Distro | Version | Status |
|--------|---------|--------|
| Debian unstable | `5.8.1` | ⚠️ outdated |
| Debian 14 | `5.8.1` | ⚠️ outdated |
| Debian 13 | `5.6.0` | ⚠️ outdated |
| Ubuntu 26.04 LTS | `5.8.0` | ⚠️ outdated |
| Arch | `5.8.3` | ✅ latest |
| Homebrew | `HEAD` | 🔄 rolling |
| Fedora rawhide | `5.8.1` | ⚠️ outdated |
| Nix unstable | `5.8.3` | ✅ latest |
| Void | `5.8.3` | ✅ latest |
| Alpine edge | `5.8.3` | ✅ latest |
| openSUSE Tumbleweed | `5.8.3` | ✅ latest |

## Improve this data

Install metadata for kustomize lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `kustomize` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/kustomize.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261214.yml` · 2026-12-14T14:13:53Z._
