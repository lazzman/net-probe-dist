# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-12-05 17:33:55](https://img.shields.io/badge/updated-2026--12--05_17%3A33%3A55-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11677.1s](https://img.shields.io/badge/elapsed-11677.1s-lightgrey)
![profiles: 1531](https://img.shields.io/badge/profiles-1531-blue)
![live_hits: 1531](https://img.shields.io/badge/live__hits-1531-brightgreen)
![live_fail: 89556](https://img.shields.io/badge/live__fail-89556-orange)
![kept: 899](https://img.shields.io/badge/kept-899-blue)
![new: 632](https://img.shields.io/badge/new-632-success)
![dropped: 170](https://img.shields.io/badge/dropped-170-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-12-05 17:33:55 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11677.1s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `399357` |
| **Live PASS (pool hits)** | `1531` |
| **Live FAIL** | `89556` |
| **History retained** | `899` |
| **New PASS** | `632` |
| **History dropped** | `170` |
| **Previous public** | `1069` |
| **Published profiles (deduped)** | `1531` |
| **Share links (exportable)** | `1193` |
| **YAML proxies (exportable)** | `1193` |
| **Protocol mix** | `{"vmess": 147, "shadowsocks": 421, "vless": 534, "hysteria2": 84, "trojan": 7}` |
| **Country mix** | `{"DE": 93, "AT": 3, "US": 247, "CH": 17, "FI": 17, "NL": 107, "EE": 4, "BY": 8, "CA": 164, "GB": 50, "RU": 22, "RO": 5, "SE": 18, "FR": 44, "SG": 40, "HK": 24, "AL": 3, "ZA": 4, "IR": 4, "ES": 18, "JP": 109, "KR": 17, "LT": 11, "PL": 20, "LV": 10, "BG": 12, "MY": 3, "IT": 24, "IN": 5, "AE": 13, "TR": 24, "NG": 1, "CY": 1, "IE": 2, "BR": 13, "GR": 1, "VN": 2, "SA": 1, "TW": 6, "CO": 1, "NO": 1, "DK": 1, "KZ": 6, "CZ": 2, "ZZ": 1, "AU": 4, "IL": 2, "PH": 1, "UA": 1, "AM": 2, "NE": 2, "SK": 3, "CN": 1}` |
| **Line type mix** | `{"dc": 635, "proxy": 413, "mobile": 37, "home": 109, "unknown": 1}` |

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
