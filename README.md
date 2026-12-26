# 中国天气查询与多维对比分析仪 (China Weather Lab)
<img width="1920" height="941" alt="image" src="https://github.com/user-attachments/assets/4dfcc665-834c-4b86-9422-1948bd4893d9" />
<img width="1920" height="941" alt="image" src="https://github.com/user-attachments/assets/43f2cc72-434b-45e4-8229-3c40d77426ba" />
<img width="1920" height="941" alt="image" src="https://github.com/user-attachments/assets/54c75c17-cc5f-4a1e-94fe-e22d809f5b18" />


一款面向中国全境的**单文件离线可用天气与历史气候多维对比分析工具**，配套**本地 SQLite 历史数据库**与**零第三方依赖的 Python 增量更新脚本**。

网页采用 **Local-First（本地库优先）** 架构：内嵌 SQLite WebAssembly 引擎（sql.js）直接读写本地 `.sqlite` 数据库文件，并叠加浏览器 IndexedDB 持久缓存。本地已有的历史数据毫秒级直出、零联网请求；联网时只补齐本地缺失的日期缺口与近期数据。

![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue)
![Single HTML](https://img.shields.io/badge/HTML-单文件离线可用-brightgreen)
![Local SQLite](https://img.shields.io/badge/Storage-SQLite%20%2B%20IndexedDB-orange)
![Coverage](https://img.shields.io/badge/范围-中国全部34个省级行政区-red)

---

## 目录

- [核心特性](#核心特性)
- [文件清单](#文件清单)
- [快速上手](#快速上手)
  - [一、网页端使用](#一网页端使用)
  - [二、Python 本地库构建与自动更新](#二python-本地库构建与自动更新)
- [发布到 GitHub（重要：238 MB 数据库的处理方式）](#发布到-github重要238-mb-数据库的处理方式)
- [数据口径与来源说明](#数据口径与来源说明)
- [SQLite 数据库结构](#sqlite-数据库结构)
- [常见问题 FAQ](#常见问题-faq)
- [技术实现要点](#技术实现要点)

---

## 核心特性

### 1. 全国覆盖与极速本地检索
- **仅保留中国**：覆盖全部 **34 个省级行政区**（23 个省、5 个自治区、4 个直辖市、香港特别行政区、澳门特别行政区及台湾省）。
- **完整的省、市、县三级联动**：
  - **475 个城市/地区下拉选项**：包含全部地级市、自治州、地区、盟及省直辖县级市/县；北京、天津、上海、重庆四个直辖市的市辖区直接平铺可选；台湾省含全部 20 个市县，香港、澳门配齐下辖各区/堂区。
  - **2,940 个区/县选项**：选择普通地级市后，可在第三级下拉精确到具体区县。
  - **23 个景区地标**：黄山、九寨沟、喀纳斯、日月潭、阿里山、垦丁、鼓浪屿等热门景区一键加入。
- **本地拼音与中文搜索**：内置全部区县及景区坐标与拼音索引（中文名、全拼、拼音首字母如 `heb`、`haerbin`、景区名均可搜），支持上下键选择与回车加入，**断网也能正常搜索下拉**。

### 2. 丰富的矢量气象图标
- 内置纯手绘多色渐变 SVG 天气图标库（覆盖 WMO 0–99 天气码，区分昼夜版本：太阳光晕、月亮星辰、小雨/中雨/大雨、阵雨、雷电冰雹、雾凇浓雾、雪花等）。
- 配套湿度、雨伞、风向罗盘、气压计、紫外线、日出日落、穿衣、AQI 等气象指标彩色图标。
- 图标贯穿：城市标签实时天气、实时卡片大图、7 日矩阵、未来 24 小时逐时图标带、KPI 卡片、生活指数与图表悬浮提示框。

### 3. 直观的多维对比视图
- **实时天气卡片**：自动颁发「当前最热 / 当前最冷 / 最潮湿 / 风最大」角标，展示当前温湿度、体感、风速风向（带旋转方向箭头）、气压、云量、紫外线、AQI（美标 US AQI）及穿衣/带伞建议。
- **7 日预报横向对比矩阵**：每格含天气图标、高低温、降水概率，下方渐变温度条采用**全池统一温度标尺**，冷暖位置差异一目了然。
- **历史 KPI 卡片**：显示焦点城市「较他城均值差值」与「池内排名」（如池内最暖、第 N 低、池内最湿润）。
- **气温走势 4 种模式**：多城市同期对比（可开关 7 日平滑）、月度气候曲线、极值区间带（真实上下包络填充）、多年同期叠加。
- **可排序综合对比表**：点击表头排序，带数据条、排名角标、自动气候标签与 1–12 月迷你季节曲线（统一纵轴）。
- **其他专业气象图表**：月降水与风速对比、多城市气候画像雷达图、主导风向玫瑰图、气象特征日数对比（年均日数按实际覆盖的年/季节周期数准确折算）、城市×月份均温/降水热力矩阵。
- **细节体验**：温度单位 `℃ / ℉` 一键切换、深浅色主题切换与记忆、UTF-8 BOM CSV 导出（Excel 直接打开不乱码）、支持 11 月–次年 2 月跨冬月份区间筛选。

### 4. Local-First 本地数据库与离线可用
- **双层本地存储**：
  - **SQLite 磁盘文件**：通过内嵌的 sql.js（WebAssembly）直接在浏览器中读取、查询和写入，无需本地服务器。
  - **浏览器 IndexedDB 缓存**：所有联网补齐过的城市、区县和年份按月自动持久化保存在本机浏览器中，关闭网页再打开也不会重复下载。
- **按天精确补缺口**：本地已有日期绝不重复请求（`merge_gap=0` 不跨过已有日期）；只选夏季时也只下载 6–8 月的数据；近 7 天近期刷新支持 6 小时节流与手动强制刷新。
- **可控与防卡死**：
  - 同步横幅自带「**取消同步**」按钮（约 30ms 立即关闭）；移除城市自动取消旧同步任务，绝不残留旧进度。
  - 单次请求等待总时长硬性封顶，遇到上游小时配额耗尽会快速回退并提示，绝不无限循环倒计时。
  - 「**仅读本地**」开关：开启后不发起任何历史数据联网请求，只读本地库。
- **完全离线的历史分析**：ECharts 5.5.0、Tailwind 预编译样式、sql.js 1.10.3（含 WASM）、全国行政区划数据和 SVG 图标库全部内嵌进单个 HTML（约 2.4 MB），断网状态下加载本地 SQLite 即可完整浏览历史图表。

---

## 文件清单

| 文件 | 大小参考 | 说明 |
| --- | --- | --- |
| `china-weather.html` | 约 2.4 MB | 主程序，单文件网页（原始文件若名为 `code_artifact (2).html`，重命名为 `china-weather.html` 即可） |
| `china_weather.sqlite` | 约 238 MB | 本地历史数据库，预置全国 498 个点位（475 个城市/地区点位 + 23 个景区）1991 年至今的逐日数据 |
| `sync_weather_sqlite.py` | 约 40 KB | Python 构建与自动更新脚本（纯标准库，无需 `pip install` 任何依赖） |
| `README.md` | 本文件 | 项目说明文档 |

---

## 快速上手

### 一、网页端使用

1. 使用现代浏览器（推荐 **Chrome / Edge**）直接双击打开 `china-weather.html`。
2. 在「**本地历史数据库（Local-First 查询）**」卡片中点击：
   - **「加载 SQLite 底库」**：用文件选择器选中 `china_weather.sqlite`（推荐，兼容所有浏览器）。
   - **「读写连接磁盘库」**（Chrome/Edge 支持）：以读写方式挂载磁盘上的 `.sqlite` 文件，后续点「保存 SQLite」可**直接写回原文件而不弹下载框**。
3. 加载完成后（约 1–3 秒），即可离线秒查库内所有城市的历史数据。
4. 常用操作提示：
   - **省市县三级下拉**选好后点击「加入对比」（或双击下拉框加入）；最多同时对比 **8 个城市**。
   - 点击城市标签、实时卡片或表格行即可切换**焦点城市**（主 KPI 和极值包络图等以焦点城市为核心）。
   - **新增区县点位**（不在预置 498 个城市点位中的具体区县）：首次查询会快速联网补齐，随后自动写入浏览器本地缓存和内存 SQLite；点「**保存 SQLite**」即可永久保存进 `.sqlite` 文件，下次直接离线读。
   - **「仅读本地」**：勾选后只读本地库，不发起任何历史数据联网请求。
   - **「仅用 ERA5 精确源」**：勾选后历史数据也只使用 Open-Meteo ERA5（缺失处按需在线补齐并缓存）。

> 为什么第一次要手动选一次 `.sqlite` 文件？
> 出于浏览器安全限制，`file://` 本地网页以及单文件静态预览服务器都不能静默读取磁盘上的大文件。手动选择一次后即可正常使用；使用「读写连接磁盘库」打开后，文件句柄还会保存在浏览器中供下次快速重连。

### 二、Python 本地库构建与自动更新

环境要求：**Python 3.8 及以上**（仅使用标准库 `sqlite3`、`urllib` 等，无需安装第三方包）。

#### 1. 最简用法：直接运行（双击或裸跑）

- 直接双击 `sync_weather_sqlite.py`，或在命令行执行：
  ```bash
  python sync_weather_sqlite.py
  ```
- **默认行为（`auto` 自动模式）**：自动操作**脚本所在目录**下的 `china_weather.sqlite`（不受 CMD 当前目录影响）：
  - 库已存在：自动补齐本地历史缺口并更新**最近 16 天直到今天**的数据。
  - 库不存在或为空：自动先建立全国 498 个点位 1991–2025 底库，再补齐到今天。
- 不带任何参数运行时，结束后窗口会停住并提示“按回车键关闭窗口”，双击运行不会一闪而过。

#### 2. 常用命令示例

```bash
# 1) 把库内全部点位自动更新到今天（默认 auto 模式的效果）
python sync_weather_sqlite.py --mode sync-recent

# 2) 指定更新某一个 SQLite 文件路径
python sync_weather_sqlite.py --db "F:\Downloads\china_weather.sqlite" --mode sync-recent

# 3) 用 ERA5 精确源补齐指定年份区间（只下载本地缺失的日期）
python sync_weather_sqlite.py --mode era5-fill --start 2020-01-01 --end 2025-12-31

# 4) 用快速 NASA 源补齐任意年份区间的缺口（不占 ERA5 配额，自动从 1984 年起计算）
python sync_weather_sqlite.py --mode nasa-fill --start 1985-01-01 --end 2020-12-31

# 5) 从网页提取区县坐标，单独预置某个区县的 NASA 历史底库（快且不耗 ERA5 配额）
# 脚本会自动在同目录查找 china-weather.html 或 code_artifact (2).html
python sync_weather_sqlite.py --mode build-nasa --districts-only --filter 花溪区 --start 1991-01-01 --end 2025-12-31

# 6) 为自定义坐标点位补齐 ERA5 数据（格式："名称,纬度,经度"，可多次传 --place）
python sync_weather_sqlite.py --mode era5-fill --place "花溪区,26.4134,106.6666" --start 2023-01-01 --end 2026-12-31

# 7) 只筛选处理特定关键词的城市（用于分批处理大任务）
python sync_weather_sqlite.py --filter 贵州 --mode sync-recent
```

#### 3. 参数速查表

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--db` | 脚本同目录 `china_weather.sqlite` | SQLite 文件路径 |
| `--mode` | `auto` | `auto` / `sync-recent` / `build-nasa` / `era5-fill` / `nasa-fill` |
| `--start` | `1991-01-01` | 起始日期 `YYYY-MM-DD`（NASA 相关模式早于 1984-01-01 时自动截断到 1984 年） |
| `--end` | `2025-12-31` | 结束日期 `YYYY-MM-DD` |
| `--workers` | `6` | 并发下载线程数（ERA5 自动限制在 4 以内并受配额预检控制） |
| `--filter` | 空 | 只处理名称或所属区域包含关键词的点位 |
| `--place` | 无 | 自定义点位 `"名称,纬度,经度"`，可多次指定 |
| `--include-districts` | 关 | 从网页 `CHINA_DATA` 提取全部 2,940 个区县加入候选 |
| `--districts-only` | 关 | 候选点位仅使用网页提取的区县 |
| `--html` | 自动查找 | 指定包含 `CHINA_DATA` 的网页路径 |

#### 4. 退出码约定（便于接入定时任务）
- `0`：全部任务成功完成。
- `2`：部分点位或区间失败（已成功下载的数据已保存入库，控制台会打印失败明细）。
- `1`：参数错误、文件读写异常等初始化失败。

---

## 发布到 GitHub（重要：238 MB 数据库的处理方式）

GitHub **普通仓库通过 git 提交的单文件硬上限为 100 MB**（网页上传单文件上限仅 25 MB，且 GitHub 建议单文件尽量小于 50 MB）。本项目的 `china_weather.sqlite` 约 **238 MB**，**不能直接普通 `git push` 或网页拖到代码目录**，否则会被拒绝或触发大文件警告。

推荐的标准做法是：**代码文件进仓库，`china_weather.sqlite` 上传到 GitHub Releases 附件（单个附件上限 2 GB，完全放得下且下载速度快）**。

### 推荐仓库结构

```text
your-repo/
├── china-weather.html      # 主程序（单文件离线网页）
├── sync_weather_sqlite.py  # 历史库构建/更新脚本
├── README.md               # 本说明文档
└── .gitignore              # 可选：忽略 *.sqlite-wal / *.sqlite-shm / __pycache__
```

建议附上一个 `.gitignore`：

```gitignore
__pycache__/
*.pyc
*.sqlite-wal
*.sqlite-shm
*.sqlite-journal
# 数据库本体走 Releases，不进 git 仓库
china_weather.sqlite
```

### 发布步骤

1. 在 GitHub 网页上新建一个空仓库（例如 `china-weather-lab`）。
2. 本地初始化并推送代码（在存放这三个文件的干净目录下执行）：
   ```bash
   git init
   git add china-weather.html sync_weather_sqlite.py README.md .gitignore
   git commit -m "Initial release: China weather comparison dashboard with local SQLite"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
3. 发布 `china_weather.sqlite` 到 Releases：
   - **方式一（网页操作，最简单）**：进入仓库页面 → 右侧 **Releases** → **Draft a new release** → 填写 Tag（如 `v1.0.0`）和标题 → 把 `china_weather.sqlite` 拖进附件区上传 → 点击 **Publish release**。
   - **方式二（如果本机已安装并登录 GitHub CLI `gh`）**：
     ```bash
     gh release create v1.0.0 china_weather.sqlite --title "v1.0.0 本地历史数据库与离线版" --notes "内含 1991-01-01 至今全国 498 个城市/景区逐日数据，下载后放到 china-weather.html 同目录即可使用。"
     ```
4. 在 README 的「快速上手」开头给读者补一句：
   > 使用前请先从本项目的 [Releases](../../releases) 页面下载 `china_weather.sqlite`，放到 `china-weather.html` 同目录（或任意位置，在网页里手动选中即可）。

> 为什么不建议用 Git LFS？
> 238 MB 的单个二进制数据库放进 Git LFS，免费账户每月只有约 1 GB 下载流量，大约 4 人下载就会耗尽免费流量导致后续用户拉取失败。放在 Releases 附件下载不限这类流量配额，更适合分发离线数据集。

---

## 数据口径与来源说明

为保证数据来源透明、结果可解释，本项目的数据口径如下：

| 数据范围 | 来源 | 存储标识 | 口径与特点 |
| --- | --- | --- | --- |
| 实时天气、7 日预报 | Open-Meteo Forecast API | 内存实时展示 | 逐小时更新；空气质量指数来自 Open-Meteo Air Quality API（**US AQI 美标**，接口暂不提供中国国标 AQI） |
| 预置底库 1991–2025、1984 起历史缺口补齐 | NASA POWER / MERRA-2 再分析 | `src = 2` | 分辨率约 `0.5° × 0.625°`；日界线为**当地太阳时 LST**；风速统一为日均风速；**体感温度按 BoM 公式推算，天气现象码按温湿度推算用于图标展示** |
| 最近 16 天（含今天）近期增量 | Open-Meteo Forecast API（过去日期） | `src = 1` | 配额池与历史归档分离，无 ERA5 约 5 天的更新延迟；使用官方 WMO 天气码与体感温度；日均风速由逐小时风速求均值得到 |
| 可选「仅用 ERA5 精确源」及 1940–1983 早年数据 | Open-Meteo ERA5 / ERA5T Archive API | `src = 1` | 分辨率约 `0.25°`，支持 1940 年至今；ERA5 归档通常有约 5 天延迟；风向采用日主导风向 |

其他统一约定：
- **风速口径统一为日均风速**（`km/h`），避免不同数据源之间「日最大风速」与「日均风速」拼接造成跳变。
- **合并优先级**：当同一日期同时存在 `src = 1`（Open-Meteo 精确源）和 `src = 2`（NASA 底库）时，**始终优先采用 `src = 1`**；NASA 补缺永远不会覆盖已有的 ERA5 数据。
- 数据适用于气候对比研究、出行与教学参考；MERRA-2 与 ERA5 的网格分辨率、时间标准（LST 与北京时间）存在细微差异，跨源拼接处在图表上有来源区分。

---

## SQLite 数据库结构

数据库为标准的 **SQLite 3** 格式，兼容 Python `sqlite3`、DB Browser for SQLite 以及网页内嵌的 sql.js 互相读写。

<details>
<summary>点击展开查看完整表结构、字段缩放规则与 SQL 示例</summary>

### `places`（点位元数据表）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `place_id` | INTEGER | 自增主键 |
| `pkey` | TEXT | 唯一坐标键，格式为 `"纬度,经度"`（保留 4 位小数，如 `"39.9028,116.4011"`） |
| `name` | TEXT | 点位名称（如 `北京`、`花溪区`） |
| `crumb` | TEXT | 所属省市区路径（如 `贵州 · 贵阳`） |
| `lat` / `lon` | REAL | 纬度 / 经度（十进制度数，WGS-84 近似） |

### `daily`（逐日气象数据表，`WITHOUT ROWID` 聚簇存储）

主键为 `PRIMARY KEY (place_id, d)`。为大幅压缩体积，浮点气象值统一放大 **10 倍存为整数**：

| 字段 | 存储格式 | 实际含义与换算 |
| --- | --- | --- |
| `place_id` | INTEGER | 关联 `places.place_id` |
| `d` | INTEGER | **Unix 天数**（自 `1970-01-01` 起的天数；换算日期：`1970-01-01 + d 天`） |
| `tmax` | INTEGER ×10 | 日最高气温（℃）：读取后 `值 / 10.0` |
| `tmin` | INTEGER ×10 | 日最低气温（℃）：读取后 `值 / 10.0` |
| `tmean` | INTEGER ×10 | 日均气温（℃）：读取后 `值 / 10.0` |
| `feels` | INTEGER ×10 | 体感均温（℃）：读取后 `值 / 10.0` |
| `precip` | INTEGER ×10 | 日降水量（mm）：读取后 `值 / 10.0` |
| `snow` | INTEGER ×10 | 降雪量（cm，NASA 按水当量约 10:1 折算）：读取后 `值 / 10.0` |
| `wind` | INTEGER ×10 | **日均风速**（km/h）：读取后 `值 / 10.0` |
| `wdir` | INTEGER | 风向角度（`0–360` 度整数） |
| `rh` | INTEGER | 平均相对湿度（`0–100` 整数百分比） |
| `wcode` | INTEGER | WMO 天气现象码（`0–99`；`src=2` 时由温湿度推算供图标用） |
| `src` | INTEGER | `1` = Open-Meteo 精确源，`2` = NASA POWER 底库源 |

### 常用查询示例（Python / SQLite SQL）

```python
import sqlite3, datetime as dt

conn = sqlite3.connect("china_weather.sqlite")
epoch_ord = dt.date(1970, 1, 1).toordinal()
d0 = dt.date(2023, 1, 1).toordinal() - epoch_ord
d1 = dt.date(2023, 12, 31).toordinal() - epoch_ord

# 查询北京市 2023 年逐日均温与降水
rows = conn.execute("""
    SELECT d, tmean / 10.0, precip / 10.0, rh, wcode
    FROM daily
    WHERE place_id = (SELECT place_id FROM places WHERE name = '北京' ORDER BY place_id LIMIT 1)
      AND d BETWEEN ? AND ?
    ORDER BY d
""", (d0, d1)).fetchall()

for dnum, tmean, precip, rh, code in rows[:5]:
    date_str = dt.date.fromordinal(dnum + epoch_ord).isoformat()
    print(date_str, tmean, precip, rh, code)
```

</details>

---

## 常见问题 FAQ

**Q1：我已经加载过 SQLite 了，为什么查某个区县的早年数据还会提示在同步？**
A：预置底库覆盖的是下拉框中全部 **475 个城市/地区选项及 23 个景区（共 498 个点位）**，以及 1991–2025 和已更新的近期部分。如果选择的是更细一级的具体区县（如 `高密市`、`花溪区`）或本地尚未覆盖的年份段，第一次需要从在线源快速补齐。补齐过程只针对缺失区间，完成后会自动写入本地浏览器缓存和内存 SQLite，之后同区间再查就是毫秒级 0 联网。

**Q2：想更新 `china_weather.sqlite` 到今天，怎么做最简单？**
A：直接双击 `sync_weather_sqlite.py`（或在命令行运行 `python sync_weather_sqlite.py`）即可自动更新到当天。更新后在网页里重新点一次「加载 SQLite 底库」选择它就能生效。

**Q3：断网状态下能用哪些功能？**
A：省市县下拉选择、拼音搜索、图标、加载本地 SQLite 进行历史图表分析、CSV 导出全部可用（ECharts、Tailwind、sql.js/WASM 已内嵌）。实时天气卡片和未缓存的新增缺口因需要在线气象源会无法获取，页面会给出提示而不会卡死。

**Q4：页面提示「ERA5 历史接口小时配额已满」怎么办？**
A：这只会出现在查询 1984 年以前年份、或勾选了「仅用 ERA5 精确源」且本地尚无对应 ERA5 数据时。页面会自动停止排队并立即展示本地已有数据。取消勾选「仅用 ERA5 精确源」（默认模式用快速源补 1984 年后历史）或等提示的时间窗口过去后再试即可。

**Q5：`.gitignore` 或拷贝数据库时，旁边的 `.sqlite-wal` 和 `.sqlite-shm` 是什么？**
A：那是 SQLite 在 WAL（预写日志）模式运行期间产生的临时事务文件。脚本结束和网页导出时会自动执行检查点合并；正常关闭状态下这两个文件为空或已被清理。分享或上传 `.sqlite` 时只需拷贝主文件 `china_weather.sqlite` 本身（建议先用 `PRAGMA wal_checkpoint(TRUNCATE);` 或正常关闭所有连接后再复制）。

---

## 技术实现要点

- **前端栈**：原生 HTML5 + CSS（预编译 Tailwind 样式）+ 原生 JavaScript（零框架依赖、零构建步骤直接打开）+ Apache ECharts 5.5。
- **内嵌 SQLite 运行时**：sql.js 1.10.3（SQLite 编译为 WebAssembly），WASM 二进制以 Base64 内嵌于 HTML，运行时不请求外部 `.wasm` 文件，`file://` 与离线环境均可直接实例化。
- **高性能存储设计**：
  - `daily` 表使用 `WITHOUT ROWID` + 联合主键 `(place_id, d)`，同一城市不同日期的数据在磁盘上物理连续存放，范围扫描无需回表。
  - 温湿风降水等全部以 `×10` 整数落盘，利用 SQLite 变长整数序列化将单行压缩到约 30–35 字节，500 个点位 35 年共约 650 万行仅约 238 MB，浏览器加载 238 MB 库耗时仅几十到几百毫秒。
- **并发与配额调度**：
  - Python 端采用**单写者模式**（工作线程只下载、主线程统一提交 SQLite 事务），杜绝 `database is locked`。
  - 针对 Open-Meteo 按 `locations × days/14 × vars/10` 计费及 `X-RateLimit-Remaining` / `X-RateLimit-Reset` 响应头实现主动配额预检与原子预留；ERA5 单请求限制在成本约 100–240 单位以内，彻底规避单请求超过分钟配额导致的无限 429 重试。

---

## 版权与协议

本项目仅供学习、气象研究与个人出行参考使用。气象原始数据分别来自 NASA POWER（NASA 公开数据）与 Open-Meteo（CC BY 4.0，使用时请保留来源标注）。如需开源分发，可在仓库根目录自行添加 `LICENSE` 文件（如 MIT License）。
