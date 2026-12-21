# B737 Baseline N1 Calculator — B737 基准 N1 计算器

**Version 1.21 · Live app:** [b737n1.879546.xyz:49173](https://b737n1.879546.xyz:49173/)

> [!CAUTION]
> This is a planning and educational tool, not approved performance data. Always follow the current QRH, FCOM, approved performance data and company SOP. Independently verify every operational value before use.
>
> 本工具仅供飞行计划和学习参考，不能替代 QRH、FCOM、批准的性能资料及公司 SOP。使用前请独立核实每一个运行数值。

The app computes the B737 final-approach baseline N1 from the QRH sea-level table with linear interpolation by landing weight, then applies corrections for airport elevation, temperature, QNH, ground wind, wind shear, glide slope angle, RNP APCH, anti-ice/contamination and plain-hot conditions. It also looks up VREF from gross weight and computes the manual-thrust target speed with the wind additive, capped at placard −5. It is a pure static web app — a single HTML file, no backend, no database, no API key — and it works offline after adding it to the home screen.

本工具按 QRH 海平面最终进近基准 N1 表、依落地重量线性插值，再逐项修正机场标高、温度、修正海压、地面风、风切变、下滑角、RNP APCH、防冰/污染和平原高温，得到修正后基准 N1；同时按全重查 VREF，算人工油门目标速度（风修正值），并自动卡在标牌速度 −5。它是一个纯静态网页应用——单一 HTML 文件，无后端、无数据库、无需 API 密钥，添加到主屏幕后断网也能用。

---

## 中文

### 简介

- 机型三档：**800W / 800W.1**（CDU IDENT 标识，800W.1 为 SFP）与 **MAX**（737-8）。800W.1 与 800W 共用 N1 基准表和标高修正，只 VREF 不同。
- 输入：着陆襟翼（15/30/40）、落地重量（CDU 显示 ×1000 lb，可切 klb/t，最多一位小数）、机场标高（正整数，默认 100 ft 平原代表值）、温度（−/+ 左右切换，整数）、修正海压（hPa/inHg 切换）、地面风夹角/风速/阵风与 1500 ft 风（整数，阵风和 1500 ft 风可不填）、下滑角（−/+ 步进 0.1°），以及防冰、中到大雨/雪、RNP APCH、平原高温四个是否开关。
- 机场标高预设：单行滑动选择，中文版单字（渝 1364、陕 1584、太 2586、乌 2126、贵 3737、兰 6394、昆 6901、银 3744、呼 3407 盛乐、包 3321、西 7166 ft），英文版三字码；点选自动填入标高并居中。
- 输出：修正后基准 N1（对应 VREF+10）、顶风/侧风分量、目标速度（VREF + 风修正值，卡标牌 −5）、逐项修正明细和告警（标高超 10000 ft、地面风 ≥40 kt、风切变 |修正| ≥5、结果超出 30–90、输入超出合理范围）。
- 风切变量由页面自动算出：填地面风和 1500 ft 风即可；1500 ft 风速不填时切变为 0，只填风速不填夹角时夹角默认同地面风。
- 机型、襟翼、重量单位、QNH 单位记在本地，重载恢复偏好加默认值；中英文、日/夜模式也记本地，首次打开按浏览器语言。

### 计算说明（中文）

**基准表**：QRH 海平面最终进近基准 N1 表，按落地重量在 40–80 t 之间线性插值；超出表范围按端值计算并提示。查表基于 VREF+10 kt；日常飞 VREF+5 时实际所需 N1 略低于本页结果。数据对应 24K NG / 25K MAX。

**修正**：

- 机场标高：800W/800W.1 每高 1000 英尺 +1 N1；MAX 每高 2000 英尺 +1 N1（按 QRH 标高表核实）。
- 温度相对 15℃每 10℃：+1 N1。
- QNH 相对 1013.25 hPa 每低 10 hPa：+1 N1。
- 地面风顶/顺风分量每 10 kt：±1 N1。
- 风切变量 = 1500 ft 顶风分量 − 地面顶风分量：失去顶风每 10 节 +1 N1，失去顺风每 5 节 −1 N1。
- 下滑角：3.2°–3.4° −1 N1，≥3.5° −2 N1；2.6°–2.8° +1 N1，≤2.5° +2 N1（浅下滑角一侧为对称外推，资料无原话）。
- RNP APCH 温度每 10℃反向：−1 N1。
- 防冰或中到大雨/雪：+1 N1（不重复叠加）。
- 平原高温修正：−1 N1（仅夏季高温平原机场）。

**VREF 与目标速度**：VREF 按全重查 QRH 表（襟翼 15/30/40，机型分档），线性插值取整。风修正值按手册 1.23.4 人工油门：VREF + 1/2 顶风分量 +（阵风 − 稳定风），限 +5~+15，顺风不修正；目标速度自动卡在襟翼标牌 −5（襟翼 15 标牌 200、30 标牌 175、40 标牌 NG 162 / MAX 166）。

**数据来源**：NG：737-86N 检查单 R75 · PI-QRH.40.22；MAX：737 MAX 检查单 R19 · PI-QRH.30.21。

### 离线与手机版式

- 单一 HTML 文件，无外部资源。在线打开过一次后被 service worker 缓存，断网也能打开；有新版时页面提示「有新版本，点这里更新」，切回前台也会主动查更新。页面顶部有「添加到主屏幕」横幅，按浏览器（iOS Safari / iOS Chrome / Android / 桌面）给出对应步骤；添加到主屏幕后全屏打开。
- 页面打开时发一个只带设备类别（iPad/iPhone/Android/桌面）的匿名统计请求，不带任何输入内容，断网时不发。
- iPad 横屏或竖屏多栏排布，一屏显示；手机单栏。
- 输入框过滤非法字符，超出合理范围标红并告警，结果仍计算但标注不可信。

### 本地运行

无需构建或依赖，应用就是 `dist/` 中的单一 HTML 文件。

```sh
python3 -m http.server 4173 --directory dist
```

然后打开 <http://127.0.0.1:4173/>。

---

## English

### Overview

- Three models: **800W / 800W.1** (CDU IDENT labels; 800W.1 is the SFP) and **MAX** (737-8). 800W.1 shares the 800W N1 baseline table and elevation correction; only VREF differs.
- Inputs: landing flap (15/30/40), landing weight (CDU display ×1000 lb, klb/t toggle, one decimal max), airport elevation (positive integer, default 100 ft as a plain-airport value), temperature (−/+ toggle, integer), QNH (hPa/inHg toggle), ground wind angle/speed/gust and 1500 ft wind (integers; gust and 1500 ft wind optional), glide slope angle (−/+ stepper, 0.1°), plus anti-ice, moderate-to-heavy rain/snow, RNP APCH and plain-hot toggles.
- Airport elevation presets in a swipeable row: IATA codes in English (CKG 1364, XIY 1584, TYN 2586, URC 2126, KWE 3737, LHW 6394, KMG 6901, INC 3744, HET 3407, BAV 3321, XNN 7166 ft), single characters in Chinese; tapping fills the elevation and centers the chip.
- Outputs: corrected baseline N1 (for VREF+10), headwind/crosswind components, target speed (VREF + wind additive, capped at placard −5), itemized correction breakdown and alerts (elevation above 10000 ft, ground wind ≥40 kt, |shear correction| ≥5, result outside 30–90, inputs out of range).
- Wind shear is computed automatically from ground and 1500 ft wind; leaving the 1500 ft speed blank means zero shear, and a blank 1500 ft angle defaults to the ground wind angle.
- Model, flap, weight unit and QNH unit are remembered locally; reset restores preferences plus defaults. Language and theme are also stored; first visit follows the browser language.

### Calculation notes (English)

**Baseline table**: QRH sea-level final-approach baseline N1 table, linearly interpolated by landing weight between 40–80 t; outside the range the end value is used with a note. The table is based on VREF+10 kt; flying VREF+5 in normal operations needs slightly less N1 than shown. Data corresponds to 24K NG / 25K MAX.

**Corrections**:

- Airport elevation: 800W/800W.1 +1 N1 per 1000 ft; MAX +1 N1 per 2000 ft (verified against the QRH elevation tables).
- Temperature: +1 N1 per 10°C above 15°C.
- QNH: +1 N1 per 10 hPa below 1013.25 hPa.
- Ground wind head/tailwind component: ±1 N1 per 10 kt.
- Wind shear = 1500 ft headwind component − ground headwind component: +1 N1 per 10 kt of lost headwind, −1 N1 per 5 kt of lost tailwind.
- Glide slope: 3.2°–3.4° −1 N1, ≥3.5° −2 N1; 2.6°–2.8° +1 N1, ≤2.5° +2 N1 (shallow side is a symmetric extrapolation; no source text).
- RNP APCH temperature: −1 N1 per 10°C, reversed.
- Anti-ice or moderate-to-heavy rain/snow: +1 N1 (not stacked).
- Plain-hot correction: −1 N1 (summer plain airports only).

**VREF and target speed**: VREF from the QRH gross-weight tables (flap 15/30/40, per model), interpolated and rounded. Wind additive per manual 1.23.4 manual thrust: VREF + 1/2 headwind component + (gust − steady), +5 to +15, none for tailwind; target speed is capped at flap placard −5 (flap 15: 200, flap 30: 175, flap 40: NG 162 / MAX 166).

**Data sources**: NG: 737-86N checklist R75 · PI-QRH.40.22; MAX: 737 MAX checklist R19 · PI-QRH.30.21.

### Offline and mobile layout

- Single HTML file, no external resources. After one online visit it is cached by a service worker and opens offline; when a new version is ready the page shows an update prompt and also checks on returning to the foreground. An "Add to Home Screen" banner gives per-browser steps (iOS Safari / iOS Chrome / Android / desktop); installed, it opens full-screen.
- On load the page sends one anonymous device-class ping (iPad/iPhone/Android/desktop) for visit statistics; it carries no input data and is skipped offline.
- iPad landscape or portrait fits on one screen in multiple columns; phones use a single column.
- Inputs filter illegal characters; out-of-range values are flagged red with an alert, and the result is marked untrusted.

### Local run

No build step or dependencies; the app is the single HTML file in `dist/`.

```sh
python3 -m http.server 4173 --directory dist
```

Then open <http://127.0.0.1:4173/>.

---

## 部署 Deploy

见 `deploy/`：`nginx.conf` 为本应用的 nginx 配置（b737n1.879546.xyz:49173，Let's Encrypt 证书，含扫描器 UA 拦截、搜索引擎放行），`reload-nginx.sh` 用于配置检查与重载。
