# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-12-01 12:30:40](https://img.shields.io/badge/updated-2026--12--01_12%3A30%3A40-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11495.4s](https://img.shields.io/badge/elapsed-11495.4s-lightgrey)
![profiles: 2482](https://img.shields.io/badge/profiles-2482-blue)
![live_hits: 2482](https://img.shields.io/badge/live__hits-2482-brightgreen)
![live_fail: 87433](https://img.shields.io/badge/live__fail-87433-orange)
![kept: 981](https://img.shields.io/badge/kept-981-blue)
![new: 1501](https://img.shields.io/badge/new-1501-success)
![dropped: 194](https://img.shields.io/badge/dropped-194-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-12-01 12:30:40 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11495.4s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `398017` |
| **Live PASS (pool hits)** | `2482` |
| **Live FAIL** | `87433` |
| **History retained** | `981` |
| **New PASS** | `1501` |
| **History dropped** | `194` |
| **Previous public** | `1175` |
| **Published profiles (deduped)** | `2482` |
| **Share links (exportable)** | `1697` |
| **YAML proxies (exportable)** | `1697` |
| **Protocol mix** | `{"vless": 1036, "hysteria2": 81, "shadowsocks": 433, "vmess": 138, "trojan": 9}` |
| **Country mix** | `{"US": 320, "DE": 115, "NL": 147, "AT": 3, "HK": 43, "FR": 56, "AL": 4, "CA": 366, "ZA": 3, "TR": 35, "ES": 22, "GB": 50, "JP": 125, "PL": 25, "LT": 10, "LV": 12, "BG": 12, "KR": 18, "RU": 55, "FI": 21, "IN": 10, "SE": 20, "SG": 49, "CH": 17, "IT": 24, "CR": 4, "UA": 1, "BY": 8, "KZ": 11, "AE": 14, "NE": 6, "NG": 2, "IE": 4, "GR": 1, "VN": 2, "AU": 6, "SK": 3, "RO": 7, "ID": 3, "MY": 2, "TW": 8, "BR": 13, "CN": 2, "EG": 1, "CO": 1, "CL": 1, "TH": 3, "IR": 3, "CZ": 6, "CY": 3, "LU": 1, "IL": 4, "SA": 2, "MX": 1, "EE": 5, "LY": 1, "MT": 1, "GE": 1, "SC": 1, "PH": 1, "AM": 1, "MD": 2, "BE": 1, "DK": 1, "AR": 1}` |
| **Line type mix** | `{"proxy": 493, "home": 165, "dc": 1006, "mobile": 37}` |

### Number funnel

These fields are **not** the same quantity:

1. **Candidates (unique)** — 本轮公开订阅去重候选  
2. **Pool** — 候选 ∪ 历史 public（累积）；历史节点**每轮复测**  
3. **Live PASS / FAIL** — 对本轮 pool 的测活结果  
4. **History retained / New PASS / History dropped** — 累积账本：留下的老节点 / 新通过 / 被淘汰的老节点  
5. **Published profiles** — 指纹去重后的最终 outbound（`fslsb` / `outbounds.json`）  
6. **Share links / YAML** — 可导出分享链的节点（vless/ss/trojan/vmess/hysteria2）

Mode: **accumulate**（默认）= 累积 + 历史复测；`--fresh` = 仅本轮、不累积。

## Latest packages

| Code | Package | Latest link |
| --- | --- | --- |
| `fsl64` | encoded blob | https://github.com/lazzman/net-probe-dist/releases/latest/download/fsl64 |
| `fslyaml` | YAML pack | https://github.com/lazzman/net-probe-dist/releases/latest/download/fslyaml |
| `fslsb` | JSON runtime pack | https://github.com/lazzman/net-probe-dist/releases/latest/download/fslsb |
| `fslyamlcomp` | legacy YAML pack | https://github.com/lazzman/net-probe-dist/releases/latest/download/fslyamlcomp |
| manifest | build metadata | https://github.com/lazzman/net-probe-dist/releases/latest/download/manifest.json |

Release page: https://github.com/lazzman/net-probe-dist/releases/latest

Swap the filename (`fsl64` → other code) to switch format.

### Split packages (geo / line type)

IP enrichment classifies each live node, then emits extra packs:

| Kind | Example asset | Meaning |
| --- | --- | --- |
| all | `fsl64` | everything |
| by country | `geo-US-fsl64` | countryCode=US |
| by type | `type-dc-fsl64` | datacenter/机房 |
| by type | `type-home-fsl64` | residential/家宽 |
| by type | `type-mobile-fsl64` | mobile |
| by type | `type-proxy-fsl64` | proxy |
| index | `splits.json` / `SPLITS.md` | full list + counts |

Same swap rule: `geo-US-fsl64` → `geo-US-fslyaml` / `geo-US-fslsb`.


## Automation

- Workflow: `publish-dist` (every 6 hours + manual)
- Uploads/clobbers assets on release tag `dist`
- Each run refreshes **Last update** + **Workers** badges/table on this README
- Git tree keeps code + status pointers only (no large blobs)

## Local

```bash
python3 scripts/ci_public_sub_pipeline.py --workspace . --workers 24
python3 scripts/render_readme.py --workspace .
# outputs under ./dist ; publish with:
#   gh release upload dist dist/fsl64 dist/fslyaml dist/fslsb dist/fslyamlcomp dist/manifest.json --clobber
```

## Safety

- No WireGuard private key files in releases
- Lab/CI artifacts only; may go stale
