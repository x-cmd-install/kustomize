# kustomize

[中文版本](./README.cn.md)

Customization of kubernetes YAML configurations

[![x-cmd/install — kustomize Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/kustomize.svg)](https://x-cmd.com/install/kustomize)

## Install

```sh
x install kustomize
```

## Code insight

Total: **193,428** lines of code across **1080** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 141,753 | 13,077 | 12,541 | 793 |
| Json | 44,766 | 0 | 23 | 14 |
| Yaml | 3,742 | 346 | 100 | 211 |
| Sh | 1,912 | 400 | 368 | 35 |
| Makefile | 562 | 128 | 179 | 27 |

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
- **Last commit**: 2026-12-23
- **Assets in release**: 9

## Popularity

- **Stars**: 12,241 · **Forks**: 2,455 · **Open issues**: 2,541 · **Contributors**: 863

## Totals (cumulative)

- **Releases**: 288 · **Merged PRs**: 2966 · **Open PRs**: 66 · **Closed issues**: 2411 · **Open issues**: 130 · **Commits**: 7238

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-25 | 0 | 0 | 14 | 2 | 2 | 1 |
| last60d | 2026-10-26 | 0 | 10 | 32 | 3 | 4 | 13 |
| 90d | 2026-09-26 | 8 | 28 | 38 | 3 | 12 | 32 |
| last180d | 2026-06-28 | 8 | 70 | 55 | 13 | 17 | 78 |
| 360d | 2025-12-30 | 12 | 99 | 62 | 34 | 28 | 112 |
| last720d | 2025-01-04 | 28 | 162 | 65 | 109 | 37 | 346 |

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
| Homebrew | `5.8.3` | ✅ latest |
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

_Snapshot: `data/card/261225.yml` · 2026-12-25T05:59:25Z._
