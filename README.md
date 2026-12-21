# B737 Baseline N1 Calculator — B737 基准 N1 计算器

**Version 1.11 · Live app:** [b737n1.879546.xyz:49173](https://b737n1.879546.xyz:49173/)

> [!CAUTION]
> This is a planning and educational tool, not approved performance data. Always follow the current QRH, FCOM, approved performance data and company SOP. Independently verify every operational value before use.
>
> 本工具仅供飞行计划和学习参考，不能替代 QRH、FCOM、批准的性能资料及公司 SOP。使用前请独立核实每一个运行数值。

The app computes the B737 final-approach baseline N1 from the QRH sea-level table with linear interpolation by landing weight, then applies corrections for airport elevation, temperature, QNH, ground wind, wind shear, glide slope angle, RNP APCH, anti-ice/contamination and plain-hot conditions. It is a pure static web app — a single HTML file, no backend, no database, no API key — and it works offline after saving it to the phone.

本工具按 QRH 海平面最终进近基准 N1 表、依落地重量线性插值，再逐项修正机场标高、温度、修正海压、地面风、风切变、下滑角、RNP APCH、防冰/污染和平原高温，得到可用的基准 N1。它是一个纯静态网页应用——单一 HTML 文件，无后端、无数据库、无需 API 密钥，保存到手机后断网也能用。

---

## 中文

### 简介

- 输入机型（NG/MAX）、襟翼（15/30/40）、落地重量（CDU 显示 ×1000 lb，可切 klb/t）、机场标高、温度、修正海压（hPa/inHg 切换）、地面风（与跑道航向的夹角、风速和阵风）与 1500 ft 风、下滑角，以及防冰、中到大雨/雪、RNP APCH、平原高温修正。
- 输出修正后基准 N1、顶风/侧风分量、风修正值（人工油门目标速度 VREF+1/2 顶风分量+(阵风−稳定风)，限 +5~+15，顺风不修正）、逐项修正明细和告警（标高超 10000 ft、地面风 ≥40 kt、风切变 |修正| ≥5、结果超出 30–90）。
- 风切变量由页面自动算出：填好地面风和 1500 ft 风即可，不用手填。
- 中英文切换、日/夜模式与重载（恢复默认值）按钮在右上角；语言和主题选择记在本地，下次打开还在。第一次打开按浏览器语言自动选中文或英文。

### 计算说明（中文）

**基准表**：QRH 海平面最终进近基准 N1 表，按落地重量在 40–80 t 之间线性插值；超出表范围按端值计算并提示。查表基于 VREF+10 kt；日常无特殊情况飞 VREF+5 时，实际所需 N1 会略低于本页结果。

**修正**：

- 机场标高：NG 每高 1000 英尺 +1 N1；MAX 每高 2000 英尺 +1 N1（按 QRH 标高表）。
- 温度相对 15℃每 10℃：+1 N1。
- QNH 相对 1013.25 hPa 每低 10 hPa：+1 N1。
- 地面风按跑道航向计算顶/顺风分量，每 10 kt：±1 N1。
- 风切变量 = 1500 ft 顶风分量 − 地面顶风分量：失去顶风每 10 节 +1 N1，失去顺风每 5 节 −1 N1；地面顶风正常 5–15 节时切变小，修正接近 0。
- 3.2°–3.3° 下滑角：−1 N1；3.5°：−2 N1。
- RNP APCH 温度每 10℃反向：−1 N1。
- 防冰或中到大雨/雪：+1 N1（不重复叠加）。
- 平原高温修正：−1 N1（高原不选）。

**数据来源**：NG：737-86N 检查单 R75 · PI-QRH.40.22 · PDF 第784页；MAX：737 MAX 检查单 R19 · PI-QRH.30.21 · PDF 第695页（磅制表换算）。

### 离线与手机版式

- 本页为单一 HTML 文件，无任何外部资源，保存到手机后断网也能打开使用。在 iPhone/iPad 上用 Safari 打开网站，点分享后选择“添加到主屏幕”。在线打开过一次后，页面会被缓存（service worker），之后断网下拉刷新也能直接打开；有网时会在后台自动更新到新版。页面打开时会发一个只带设备类别（iPad/iPhone/Android/桌面）的匿名统计请求，不带任何输入内容，断网时不发。
- iPad 横屏或竖屏打开时，整页以多栏排布，一屏显示全部内容，不用上下滑动；手机上保持原来的单栏版式。
- 中英文切换、日间/夜间切换与重载按钮在右上角；重载是页面内复位回默认值，不重新加载页面。

### 本地运行

无需构建步骤或安装依赖，应用就是 `dist/` 中的单一 HTML 文件。

```sh
python3 -m http.server 4173 --directory dist
```

然后打开 <http://127.0.0.1:4173/>。

---

## English

### Overview

- Enter model (NG/MAX), flap (15/30/40), landing weight (CDU display ×1000 lb, klb/t toggle), airport elevation, temperature, QNH (hPa/inHg toggle), ground wind (angle to runway heading, speed and gust) and 1500 ft wind, glide slope angle, plus anti-ice, moderate-to-heavy rain/snow, RNP APCH and plain-hot correction.
- Outputs corrected baseline N1, headwind/crosswind components, wind additive (manual-thrust target speed VREF + 1/2 headwind component + (gust − steady), +5 to +15, none for tailwind), itemized correction breakdown and alerts (elevation above 10000 ft, ground wind ≥40 kt, |shear correction| ≥5, result outside 30–90).
- Wind shear is computed automatically from the ground wind and the 1500 ft wind — no manual entry.
- Chinese/English toggle, day/night mode and reset-to-defaults buttons are at the top right; language and theme choices are stored locally. On first visit the language follows the browser language.

### Calculation notes (English)

**Baseline table**: QRH sea-level final-approach baseline N1 table, linearly interpolated by landing weight between 40–80 t; outside the table range the end value is used with a note. The table is based on VREF+10 kt; when flying VREF+5 in normal operations the actual N1 required is slightly lower than this page's result.

**Corrections**:

- Airport elevation: NG +1 N1 per 1000 ft; MAX +1 N1 per 2000 ft (per the QRH elevation tables).
- Temperature: +1 N1 per 10°C above 15°C.
- QNH: +1 N1 per 10 hPa below 1013.25 hPa.
- Ground wind head/tailwind component: ±1 N1 per 10 kt.
- Wind shear = 1500 ft headwind component − ground headwind component: +1 N1 per 10 kt of lost headwind, −1 N1 per 5 kt of lost tailwind; with a normal 5–15 kt ground headwind the shear is small and the correction is near 0.
- Glide slope 3.2°–3.3°: −1 N1; 3.5°: −2 N1.
- RNP APCH temperature: −1 N1 per 10°C, reversed.
- Anti-ice or moderate-to-heavy rain/snow: +1 N1 (not stacked).
- Plain-hot correction: −1 N1 (not for high-altitude airports).

**Data sources**: NG: 737-86N checklist R75 · PI-QRH.40.22 · PDF p.784; MAX: 737 MAX checklist R19 · PI-QRH.30.21 · PDF p.695 (lb table converted).

### Offline and mobile layout

- The page is a single HTML file with no external resources; save it to the phone and it works offline. On iPhone/iPad open it in Safari, tap Share and choose "Add to Home Screen". After one online visit the page is cached (service worker), so pull-to-refresh also works offline; when online it updates in the background. On load the page sends one anonymous device-class ping (iPad/iPhone/Android/desktop) for visit statistics; it carries no input data and is skipped offline.
- On iPad, in landscape or portrait, the whole calculator fits on one screen in a multi-column layout — no scrolling needed; phones keep the original single-column layout.
- Chinese/English toggle, day/night toggle and reset buttons are at the top right; reset restores defaults in-page without reloading.

### Local run

No build step or dependencies; the app is the single HTML file in `dist/`.

```sh
python3 -m http.server 4173 --directory dist
```

Then open <http://127.0.0.1:4173/>.

---

## 部署 Deploy

见 `deploy/`：`nginx.conf` 为本应用的 nginx 配置（b737n1.879546.xyz:49173，Let's Encrypt 证书），`reload-nginx.sh` 用于配置检查与重载。
