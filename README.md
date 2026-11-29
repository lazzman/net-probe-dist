# net-probe-dist

[![publish-dist](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml/badge.svg)](https://github.com/lazzman/net-probe-dist/actions/workflows/publish-dist.yml)
[![release](https://img.shields.io/github/v/release/lazzman/net-probe-dist?style=flat-square&label=release)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![release-date](https://img.shields.io/github/release-date/lazzman/net-probe-dist?style=flat-square&label=released)](https://github.com/lazzman/net-probe-dist/releases/latest)
[![downloads](https://img.shields.io/github/downloads/lazzman/net-probe-dist/total?style=flat-square&label=downloads)](https://github.com/lazzman/net-probe-dist/releases/latest)
![updated: 2026-11-30 02:22:31](https://img.shields.io/badge/updated-2026--11--30_02%3A22%3A31-informational?logo=github&logoColor=white)
![result: success](https://img.shields.io/badge/result-success-brightgreen?logo=githubactions&logoColor=white)
![workers: 24](https://img.shields.io/badge/workers-24-blueviolet)
![elapsed: 11466.3s](https://img.shields.io/badge/elapsed-11466.3s-lightgrey)
![profiles: 1145](https://img.shields.io/badge/profiles-1145-blue)
![live_hits: 1145](https://img.shields.io/badge/live__hits-1145-brightgreen)
![live_fail: 88485](https://img.shields.io/badge/live__fail-88485-orange)
![kept: 885](https://img.shields.io/badge/kept-885-blue)
![new: 260](https://img.shields.io/badge/new-260-success)
![dropped: 239](https://img.shields.io/badge/dropped-239-important)


Lab CI utility: periodic **HTTP reachability probes** over public endpoint lists, then publish **encoded profile packages**.

Packages are attached to **GitHub Releases** (not stored in git history).

## Status

| Field | Value |
| --- | --- |
| **Last update** | `2026-11-30 02:22:31 CST` |
| **Timezone** | `Asia/Shanghai (UTC+8)` |
| **Workflow result** | `success` |
| **Workers** | `24` |
| **Elapsed** | `11466.3s` |
| **Probe mode** | `accumulate_full_no_sample` |
| **Candidates (unique)** | `399004` |
| **Live PASS (pool hits)** | `1145` |
| **Live FAIL** | `88485` |
| **History retained** | `885` |
| **New PASS** | `260` |
| **History dropped** | `239` |
| **Previous public** | `1124` |
| **Published profiles (deduped)** | `1145` |
| **Share links (exportable)** | `1038` |
| **YAML proxies (exportable)** | `1038` |
| **Protocol mix** | `{"shadowsocks": 375, "hysteria2": 72, "vless": 465, "vmess": 123, "trojan": 3}` |
| **Country mix** | `{"IT": 23, "NL": 97, "US": 235, "BR": 11, "AE": 10, "DE": 69, "HK": 24, "GB": 44, "FR": 38, "AT": 2, "CA": 106, "NO": 1, "ZA": 3, "RU": 38, "TR": 29, "ES": 16, "JP": 94, "LT": 9, "PL": 18, "KR": 18, "LV": 9, "FI": 13, "SE": 11, "SG": 36, "CH": 11, "BY": 8, "ZZ": 1, "KZ": 7, "NE": 4, "NG": 3, "NZ": 1, "BG": 7, "IN": 5, "CZ": 1, "GR": 1, "SA": 2, "CN": 1, "TW": 4, "IE": 2, "RO": 3, "TH": 1, "IR": 4, "AU": 3, "CY": 2, "LU": 2, "EE": 3, "LY": 1, "AL": 2, "VN": 1, "ID": 2, "SK": 3}` |
| **Line type mix** | `{"proxy": 384, "home": 103, "dc": 519, "mobile": 32, "unknown": 1}` |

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
