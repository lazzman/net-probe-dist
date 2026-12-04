# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-12-04 18:50:29](https://img.shields.io/badge/updated-2026--12--04_18%3A50%3A29-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11616.3s](https://img.shields.io/badge/elapsed-11616.3s-lightgrey)
![profiles: 1423](https://img.shields.io/badge/profiles-1423-blue)
![live_hits: 1423](https://img.shields.io/badge/live__hits-1423-brightgreen)
![live_fail: 89467](https://img.shields.io/badge/live__fail-89467-orange)
![kept: 878](https://img.shields.io/badge/kept-878-blue)
![new: 545](https://img.shields.io/badge/new-545-success)
![dropped: 393](https://img.shields.io/badge/dropped-393-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-12-04 18:50:29 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11616.3s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `400438` |
| **Live PASS (pool hits)** | `1423` |
| **Live FAIL** | `89467` |
| **History retained** | `878` |
| **New PASS** | `545` |
| **History dropped** | `393` |
| **Previous public** | `1271` |
| **Published profiles (deduped)** | `1423` |
| **Share links (exportable)** | `1078` |
| **YAML proxies (exportable)** | `1078` |
| **Protocol mix** | `{"vmess": 150, "vless": 461, "shadowsocks": 416, "hysteria2": 45, "trojan": 6}` |
| **Country mix** | `{"US": 225, "SE": 17, "DE": 90, "RU": 33, "CA": 135, "AT": 2, "FI": 13, "CH": 14, "HK": 21, "NL": 102, "BY": 8, "GB": 46, "RO": 4, "TR": 21, "FR": 41, "AL": 3, "ZA": 2, "ES": 19, "JP": 101, "PL": 13, "LV": 11, "LT": 9, "IN": 8, "SG": 35, "IT": 24, "EG": 1, "KR": 11, "CR": 1, "KZ": 5, "NG": 1, "AM": 2, "BG": 10, "AE": 10, "VN": 2, "NE": 4, "BR": 13, "AU": 3, "IE": 1, "CO": 1, "CZ": 2, "MY": 1, "MX": 1, "ZZ": 1, "PH": 1, "CY": 2, "UA": 1, "IL": 1, "SK": 3, "SA": 1, "CN": 1, "IR": 1}` |
| **Line type mix** | `{"proxy": 403, "dc": 552, "mobile": 30, "home": 92, "unknown": 1}` |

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
