# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-12-05 07:39:19](https://img.shields.io/badge/updated-2026--12--05_07%3A39%3A19-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11657.7s](https://img.shields.io/badge/elapsed-11657.7s-lightgrey)
![profiles: 1357](https://img.shields.io/badge/profiles-1357-blue)
![live_hits: 1357](https://img.shields.io/badge/live__hits-1357-brightgreen)
![live_fail: 89573](https://img.shields.io/badge/live__fail-89573-orange)
![kept: 865](https://img.shields.io/badge/kept-865-blue)
![new: 492](https://img.shields.io/badge/new-492-success)
![dropped: 213](https://img.shields.io/badge/dropped-213-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-12-05 07:39:19 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11657.7s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `400071` |
| **Live PASS (pool hits)** | `1357` |
| **Live FAIL** | `89573` |
| **History retained** | `865` |
| **New PASS** | `492` |
| **History dropped** | `213` |
| **Previous public** | `1078` |
| **Published profiles (deduped)** | `1357` |
| **Share links (exportable)** | `1069` |
| **YAML proxies (exportable)** | `1069` |
| **Protocol mix** | `{"vmess": 150, "shadowsocks": 425, "vless": 437, "hysteria2": 52, "trojan": 5}` |
| **Country mix** | `{"DE": 106, "US": 218, "CA": 102, "RU": 17, "CH": 16, "AT": 2, "NL": 107, "RO": 4, "GB": 53, "SE": 20, "BY": 8, "BG": 9, "FI": 15, "FR": 38, "HK": 32, "ZA": 3, "ES": 19, "JP": 99, "LV": 11, "LT": 9, "PL": 22, "SG": 33, "IT": 22, "EG": 1, "KR": 12, "KZ": 5, "AE": 8, "TR": 23, "NG": 1, "IN": 6, "BR": 14, "VN": 2, "AL": 3, "CN": 2, "MY": 2, "AU": 3, "CO": 1, "NE": 2, "CL": 1, "AM": 1, "EE": 4, "CZ": 2, "ZZ": 1, "PH": 1, "DK": 2, "CY": 1, "NO": 1, "IL": 1, "SK": 3, "SA": 1, "IE": 1}` |
| **Line type mix** | `{"mobile": 36, "dc": 527, "proxy": 395, "home": 111, "unknown": 1}` |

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
