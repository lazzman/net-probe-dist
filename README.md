# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-11-29 10:39:43](https://img.shields.io/badge/updated-2026--11--29_10%3A39%3A43-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11418.1s](https://img.shields.io/badge/elapsed-11418.1s-lightgrey)
![profiles: 1686](https://img.shields.io/badge/profiles-1686-blue)
![live_hits: 1687](https://img.shields.io/badge/live__hits-1687-brightgreen)
![live_fail: 88086](https://img.shields.io/badge/live__fail-88086-orange)
![kept: 902](https://img.shields.io/badge/kept-902-blue)
![new: 785](https://img.shields.io/badge/new-785-success)
![dropped: 99](https://img.shields.io/badge/dropped-99-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-11-29 10:39:43 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11418.1s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `401431` |
| **Live PASS (pool hits)** | `1687` |
| **Live FAIL** | `88086` |
| **History retained** | `902` |
| **New PASS** | `785` |
| **History dropped** | `99` |
| **Previous public** | `1001` |
| **Published profiles (deduped)** | `1686` |
| **Share links (exportable)** | `1428` |
| **YAML proxies (exportable)** | `1428` |
| **Protocol mix** | `{"hysteria2": 69, "shadowsocks": 429, "vless": 799, "vmess": 127, "trojan": 4}` |
| **Country mix** | `{"US": 278, "AE": 10, "IT": 23, "NL": 127, "DE": 97, "HK": 38, "GB": 50, "FR": 43, "AL": 3, "NO": 1, "AT": 3, "CA": 284, "SG": 59, "ZA": 5, "TR": 41, "ES": 28, "JP": 116, "LT": 11, "PL": 17, "KR": 17, "LV": 11, "BG": 9, "RU": 25, "FI": 17, "SE": 15, "CH": 8, "IN": 7, "BY": 8, "NZ": 1, "CZ": 4, "GR": 1, "VN": 2, "ID": 2, "SA": 2, "RO": 5, "KZ": 4, "IR": 6, "MY": 2, "BR": 10, "TW": 4, "IE": 2, "TH": 3, "AU": 4, "IL": 1, "CY": 1, "EE": 3, "NG": 3, "NE": 5, "LY": 1, "SK": 3, "SC": 1, "BZ": 1, "UA": 2, "AM": 1, "MD": 2, "DK": 1, "AR": 1}` |
| **Line type mix** | `{"home": 125, "dc": 834, "proxy": 439, "mobile": 31}` |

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
