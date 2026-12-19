# Huaqiangbei Open Electronics Market Map & Dataset (2026)

Structured, open-licensed JSON data, a free 1-page printable A4 PDF map, and quick-reference tables for the 10 active electronics market buildings in Huaqiangbei (Futian, Shenzhen), plus metro exits and a non-electronics warning for Mingtong Digital City.

- Free 1-page A4 PDF map (direct file): [`huaqiangbei-map-2026-free-1page.pdf`](./huaqiangbei-map-2026-free-1page.pdf) (web mirror: [huaqiangbeimap.com/huaqiangbei-map-2026-free-1page.pdf](https://huaqiangbeimap.com/huaqiangbei-map-2026-free-1page.pdf))
- Interactive browser map (free, no account): [huaqiangbeimap.com](https://huaqiangbeimap.com/)
- Free read-only MCP server and REST API (no API key): [mcp.huaqiangbeimap.com](https://mcp.huaqiangbeimap.com/)
- Plain-Markdown full reference (`/llms-full.txt`): [huaqiangbeimap.com/llms-full.txt](https://huaqiangbeimap.com/llms-full.txt)

Repository updated: 2026-12-19 (JSON market records checked: 2026-12-17). License: CC-BY-4.0.

## Editorial boundaries

Every building entry, floor summary, Chinese Amap search name, and metro exit in this repository comes from published sources verified on [huaqiangbeimap.com](https://huaqiangbeimap.com/). Rows that have not been verified on foot are marked "Not confirmed" or "confirm on site" instead of guessed.

This dataset omits live stall stock, shop-level quotes, and unverified door opening times because counter inventory and pricing change daily. Huaqiangbei Map is an independent, hand-built, non-AI reference that takes no commissions, referral fees, or kickbacks from shops or suppliers.

## Building and floor directory (10 active markets)

Paste the exact Chinese name from the third column into AMap Global (高德地图) when walking or taking a taxi inside Shenzhen. Google Maps uses stale mainland POI data and suffers from the WGS-84 to GCJ-02 street offset.

| # | Building (English) | Chinese name (paste into Amap) | Main floors and what it sells | Typical window | Guide |
| --- | --- | --- | --- | --- | --- |
| 1 | SEG Electronics Market (SEG Plaza) | 赛格广场 / 赛格电子市场 | Podium 1F-10F (Huaqiang N Rd 1002). 1F-2F passive parts, ICs, dev boards, sensors, tools, LEDs; 3F spot DDR4/DDR5 RAM, SSDs, PC DIY; 4F branded tech and AI hardware; 5F-6F PC DIY and peripherals; 7F-10F networking, CCTV, AV. | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [SEG guide](https://huaqiangbeimap.com/seg-electronics-market) |
| 2 | Huaqiang Electronics World | 华强电子世界 | Main Store Bldgs 1-3 (Huaqiang N Rd 1001-1015): 1F-2F components (2F adds storage/memory/flash ICs), 3F PCs, 4F used laptops and parts, 5F LCD panels (6F storage). Store 2 (further north): 1F B2B components, 2F AI glasses, companion robots, maker modules, 3F drone training and PCs. | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [HQEW guide](https://huaqiangbeimap.com/huaqiang-electronics-world) |
| 3 | Yuanwang Digital Mall | 远望数码城 | Huaqiang N Rd 2006. 1F phone cases, screen protectors, chargers, cables, quick repairs (retail front, wholesale back); 2F shifting accessory/device counters (confirm on site); 3F factory-sealed new Chinese-brand and mainstream phone wholesale benchmark. | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [Yuanwang guide](https://huaqiangbeimap.com/yuanwang-digital-mall) |
| 4 | Manha Commercial Plaza | 曼哈商业广场 | Huaqiang N Rd 2022. 1F Global AI showroom (humanoid and quadruped robot displays); 2F Global Robot Selection Center (succeeding SEG 5F's former robot strip) and Low-Altitude Drone Selection Center; 2F-5F smart digital and mobile accessories. | Daytime (best 10:30-18:00 CST weekdays; confirm showroom walk-in rules on site) | [Map card](https://huaqiangbeimap.com/#b-manha) |
| 5 | Modern Window Digital Plaza & 5F HQB Museum | 现代之窗大厦 | Huaqiang N Rd 1058. 2F-3F second-hand DSLR, mirrorless, film cameras, lenses, retro CCD compacts, repair and trade-in counters; 5F free public Huaqiangbei Museum (listed Tue-Sun 10:00-18:00, last entry 17:30, closed Mondays; check latest notice before going). | Daytime (cameras 10:30-18:00 CST; Museum Tue-Sun) | [Map card](https://huaqiangbeimap.com/#b-modernwindow) |
| 6 | Longsheng Accessories City | 龙胜配件城 | Huafa N Rd 1-5 (east of Huaqiang N pedestrian street). Multi-wing wholesale floors (CD Wing 1F and upper floors) for factory-direct phone cases, tempered glass, MagSafe/GaN chargers, cables, watch bands, and white-label TWS earbuds. | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [Map card](https://huaqiangbeimap.com/#b-longsheng) |
| 7 | Baohua Building (SEG Phase 2 & SEG Comm) | 宝华大厦 | Huaqiang N Rd 1016 (directly north of SEG Plaza). 1F-4F retail and wholesale stalls for mobile accessories, 3C digital gear, wearables, and PC peripherals; 5F+ offices and brand service centers. | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [SEG area guide](https://huaqiangbeimap.com/seg-electronics-market) |
| 8 | Feiyang Times Building | 飞扬时代大厦 | Huafa S Rd (south of Shennan Middle Rd). 1F-2F phone parts, accessories, repairs; 3F domestic and mixed used iPhones; 4F Western/HK spec used iPhones and Androids (confirm current 4F casual walk-in access on arrival). | Afternoon market (stalls open after 14:00 CST, peak around 15:00 CST; avoid 09:00-10:00) | [Used iPhone guide](https://huaqiangbeimap.com/huaqiangbei-second-hand-iphone) |
| 9 | New Asia Electronics Mall | 新亚洲电子商城 | Phase 1 (Zhonghang Rd 8) and Phase 2 (Zhonghang Rd 18), 1F-4F podium. B2B IC chips, passive components, connectors, and full-BOM kitting counters, plus Futian's planned Robot Parts Trading Center (confirm 2F-4F sub-zone signage on site). | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [Map card](https://huaqiangbeimap.com/#b-newasia) |
| 10 | Duhui Electronics City | 都会电子城 | Duhui 100 podium, Zhonghang Rd 2 (south of New Asia). 1F-4F podium with 1A/1C spot IC and connector counters, multimeters, oscilloscopes, and bench power supplies (confirm current 2F-4F board in the lobby). | Daytime (best 10:30-18:00 CST weekdays; confirm on site) | [Map card](https://huaqiangbeimap.com/#b-duhui) |

## 2026 correction: Mingtong Digital City is now cosmetics

Many older English maps and 2016 to 2019 blog posts still label Mingtong Digital City (明通数码城) as a phone parts and accessories hub. Mingtong pivoted to imported cosmetics and skincare wholesale in 2017 to 2018 (now operating as 明通化妆品市场, with imported snacks on B-wing 3F).

In `buildings.json`, Mingtong sits under `non_electronics_warnings` (`conf: "pivoted"`) so automated queries for electronics do not send visitors there. For phone cases, screen protectors, cables, and earbuds, go to Longsheng Accessories City (龙胜配件城), Yuanwang Digital Mall 1F (远望数码城), or Baohua Building (宝华大厦).

## Shenzhen Metro exits by building

Three Shenzhen Metro stations serve the district: Huaqiang Road (华强路, Line 1), Huaqiang North (华强北, Lines 2 and 7), and Huaqiang South (华强南, Lines 7 and 11). Station exit boards list nearby buildings in Chinese characters, so match the characters in the table below.

| Building | Metro station | Lines | Verified exit | Notes |
| --- | --- | --- | --- | --- |
| SEG Electronics Market / SEG Plaza (赛格广场) | Huaqiang Road (华强路) | Line 1 | Exit A | South end of Huaqiang North Rd under Shennan Rd (~1-2 min walk into SEG podium). |
| Baohua Building (宝华大厦) | Huaqiang Road / Huaqiang North | Line 1 / Lines 2, 7 | Line 1 Exit A or Lines 2 & 7 Exit D1 | Directly north of SEG Plaza on the east side (~2-3 min walk). |
| Huaqiang Electronics World (华强电子世界) | Huaqiang North (华强北) | Lines 2, 7 | Exit D1 or E2 | West side of Huaqiang North Rd, directly across the pedestrian street from SEG Plaza. |
| Modern Window Digital Plaza & 5F Museum (现代之窗大厦) | Huaqiang North (华强北) | Lines 2, 7 | Exit E2 | East side at #1058, directly outside Exit E2. |
| Longsheng Accessories City (龙胜配件城) | Huaqiang North (华强北) | Lines 2, 7 | Exit E1 or E2 | Walk ~2-3 min east onto Huafa North Rd (#1-5). |
| Yuanwang Digital Mall (远望数码城) | Huaqiang North (华强北) | Lines 2, 7 | Exit B | North of Zhenhua Rd along Huaqiang North Rd (#2006). |
| Manha Commercial Plaza (曼哈商业广场) | Huaqiang North (华强北) | Lines 2, 7 | Exit B | Northern pedestrian stretch, ~2-3 min north past Yuanwang (#2022). |
| Feiyang Times Building (飞扬时代大厦) | Huaqiang South (华强南) | Lines 7, 11 | Exit F | Direct Huaqiang South approach (~200 m walk; Line 1 Exit A is ~600 m across Shennan Rd). |
| New Asia Electronics Mall (新亚洲电子商城) | Huaqiang North / Huaqiang Road | Lines 1, 2, 7 | Not confirmed | Zhonghang Rd 8 & 18, one block west of Huaqiang North Rd; paste 新亚洲电子商城 into Amap. |
| Duhui Electronics City (都会电子城) | Huaqiang Road / Huaqiang North | Lines 1, 2, 7 | Not confirmed | Zhonghang Rd 2, immediately south of New Asia; paste 都会电子城 into Amap. |
| Mingtong Digital City (明通数码城, cosmetics warning) | Huaqiang North (华强北) | Lines 2, 7 | Not confirmed | Pivoted to cosmetics; skip if looking for electronics. |

Full metro walkthrough: [huaqiangbeimap.com/huaqiangbei-metro-exits](https://huaqiangbeimap.com/huaqiangbei-metro-exits)

## Files in this repository

- `huaqiangbei-map-2026-free-1page.pdf`: One-page A4 printable bilingual district map and building summary (267 KB, free download, CC-BY-4.0).
- `buildings.json`: 10 active electronics market entries in `markets` plus Mingtong Digital City in `non_electronics_warnings`, including Chinese Amap search strings, floor notes, caution checklists, category tags, and `last_checked` dates.
- `metro-exits.json`: Station-level and building-level exit mappings for Huaqiang Road, Huaqiang North, and Huaqiang South, with explicit `exit_confirmed` booleans (`true` or `false`).
- `LICENSE`: Creative Commons Attribution 4.0 International (CC-BY-4.0) license summary.

### Quick query examples

List active buildings and their Amap copy-paste names with `jq`:

```bash
jq -r '.markets[] | "\(.order). \(.en) | Amap: \(.amap_zh) | Metro: \(.metro.station_en) (\(.metro.exit))"' buildings.json
```

Filter markets that carry electronic components or ICs:

```bash
jq -r '.markets[] | select(.cats | index("components")) | "\(.en) (\(.zh)): \(.floors)"' buildings.json
```

Query the same public dataset live over REST (no API key):

```bash
curl -sS https://mcp.huaqiangbeimap.com/api/v1/buildings | jq '.count'
curl -sS https://mcp.huaqiangbeimap.com/api/v1/metro-exits | jq '.stations[].station_en'
```

Connect an MCP client (Claude Desktop, Claude Code, Cursor, Windsurf) to the free read-only Streamable HTTP server at `https://mcp.huaqiangbeimap.com/mcp` (`list_markets`, `find_market_by_product`, `get_metro_exit`, `plan_sourcing_route`). OpenAPI 3.1 schema: [mcp.huaqiangbeimap.com/openapi.json](https://mcp.huaqiangbeimap.com/openapi.json).

## Related web resources

- Free interactive building finder and Amap name copy tool: [huaqiangbeimap.com](https://huaqiangbeimap.com/)
- Printable map page and direct 1-page PDF download: [huaqiangbeimap.com/printable-huaqiangbei-map](https://huaqiangbeimap.com/printable-huaqiangbei-map)
- Amap English setup and Chinese building names: [huaqiangbeimap.com/amap-huaqiangbei](https://huaqiangbeimap.com/amap-huaqiangbei)
- Opening hours by building (morning component floors vs 14:00 Feiyang Times): [huaqiangbeimap.com/huaqiangbei-opening-hours](https://huaqiangbeimap.com/huaqiangbei-opening-hours)
- Buying 1 sample unit, MOQ tiers, and Alipay/WeChat Pay foreign card rules: [huaqiangbeimap.com/huaqiangbei-payment-and-moq-guide](https://huaqiangbeimap.com/huaqiangbei-payment-and-moq-guide)
- Scams and counterfeit checks (AirPods, SSDs, used phones): [huaqiangbeimap.com/huaqiangbei-scams-and-fake-check](https://huaqiangbeimap.com/huaqiangbei-scams-and-fake-check)
- Used iPhone inspection checks at Feiyang Times: [huaqiangbeimap.com/huaqiangbei-second-hand-iphone](https://huaqiangbeimap.com/huaqiangbei-second-hand-iphone)
- Optional paid offline bundle ($9.90 one-time digital download, zero login, 14-day refund): [huaqiangbeimap.com/sourcing-kit](https://huaqiangbeimap.com/sourcing-kit) (single-file zero-signal phone HTML app + 12-page printable bilingual PDF with 16 show-to-vendor counter cards; none of the paid bundle content is included in this repository).

## Corrections and license

All data files (`buildings.json`, `metro-exits.json`), tables, and `huaqiangbei-map-2026-free-1page.pdf` in this repository are released under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/).

Attribution format: `Data from Huaqiangbei Map (https://huaqiangbeimap.com), licensed under CC-BY-4.0.`

Found a relocated floor, closed metro exit, or newly shifted building? Open a GitHub issue or email `contact@huaqiangbeimap.com` with the date you checked it.
