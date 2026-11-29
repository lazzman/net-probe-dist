# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-11-29 17:06:30](https://img.shields.io/badge/updated-2026--11--29_17%3A06%3A30-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11467.3s](https://img.shields.io/badge/elapsed-11467.3s-lightgrey)
![profiles: 1309](https://img.shields.io/badge/profiles-1309-blue)
![live_hits: 1309](https://img.shields.io/badge/live__hits-1309-brightgreen)
![live_fail: 88359](https://img.shields.io/badge/live__fail-88359-orange)
![kept: 989](https://img.shields.io/badge/kept-989-blue)
![new: 320](https://img.shields.io/badge/new-320-success)
![dropped: 439](https://img.shields.io/badge/dropped-439-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-11-29 17:06:30 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11467.3s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `397761` |
| **Live PASS (pool hits)** | `1309` |
| **Live FAIL** | `88359` |
| **History retained** | `989` |
| **New PASS** | `320` |
| **History dropped** | `439` |
| **Previous public** | `1428` |
| **Published profiles (deduped)** | `1309` |
| **Share links (exportable)** | `1124` |
| **YAML proxies (exportable)** | `1124` |
| **Protocol mix** | `{"hysteria2": 65, "shadowsocks": 402, "trojan": 5, "vless": 529, "vmess": 123}` |
| **Country mix** | `{"US": 247, "DE": 65, "IT": 21, "AE": 9, "NL": 116, "HK": 28, "GB": 46, "JP": 110, "FR": 42, "AT": 2, "AL": 3, "CA": 131, "ZA": 3, "IE": 2, "NO": 1, "TR": 32, "ES": 24, "PL": 17, "LT": 10, "KR": 15, "BG": 9, "LV": 7, "RU": 32, "FI": 14, "SE": 13, "SG": 39, "CH": 8, "IN": 8, "CR": 3, "UA": 2, "BY": 8, "KZ": 6, "NZ": 1, "IR": 4, "CZ": 2, "GR": 1, "VN": 2, "ID": 2, "RO": 4, "SA": 2, "BR": 11, "MY": 1, "CN": 1, "TW": 4, "TH": 1, "NG": 1, "SK": 3, "AU": 3, "IL": 1, "EE": 3, "NE": 4, "LY": 1, "LU": 1}` |
| **Line type mix** | `{"home": 111, "proxy": 411, "dc": 574, "mobile": 30}` |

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
