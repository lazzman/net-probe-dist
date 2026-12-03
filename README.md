# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-12-03 17:40:42](https://img.shields.io/badge/updated-2026--12--03_17%3A40%3A42-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11560.6s](https://img.shields.io/badge/elapsed-11560.6s-lightgrey)
![profiles: 1838](https://img.shields.io/badge/profiles-1838-blue)
![live_hits: 1838](https://img.shields.io/badge/live__hits-1838-brightgreen)
![live_fail: 88993](https://img.shields.io/badge/live__fail-88993-orange)
![kept: 1051](https://img.shields.io/badge/kept-1051-blue)
![new: 787](https://img.shields.io/badge/new-787-success)
![dropped: 597](https://img.shields.io/badge/dropped-597-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-12-03 17:40:42 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11560.6s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `399814` |
| **Live PASS (pool hits)** | `1838` |
| **Live FAIL** | `88993` |
| **History retained** | `1051` |
| **New PASS** | `787` |
| **History dropped** | `597` |
| **Previous public** | `1648` |
| **Published profiles (deduped)** | `1838` |
| **Share links (exportable)** | `1271` |
| **YAML proxies (exportable)** | `1271` |
| **Protocol mix** | `{"shadowsocks": 430, "vless": 620, "vmess": 142, "hysteria2": 69, "trojan": 10}` |
| **Country mix** | `{"GB": 46, "CH": 19, "IT": 24, "CA": 191, "DE": 87, "US": 247, "AT": 3, "HK": 32, "NL": 128, "FR": 46, "JP": 111, "ZA": 2, "ES": 26, "LT": 9, "LV": 11, "BG": 10, "PL": 24, "KR": 13, "FI": 18, "SE": 19, "SG": 40, "CR": 2, "BY": 7, "IN": 5, "KZ": 5, "RU": 30, "RO": 7, "TR": 25, "BR": 14, "EE": 4, "IE": 3, "GR": 1, "AE": 14, "VN": 2, "NE": 5, "AL": 3, "MY": 3, "TW": 4, "IL": 3, "CO": 1, "CL": 1, "LU": 1, "NG": 1, "CZ": 2, "MD": 3, "MX": 1, "CN": 2, "UA": 1, "ID": 1, "CY": 3, "EG": 1, "AU": 3, "SK": 3, "SA": 1, "ZZ": 5, "PH": 1}` |
| **Line type mix** | `{"proxy": 434, "mobile": 31, "dc": 680, "home": 124, "unknown": 5}` |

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
