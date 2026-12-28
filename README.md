# PreEEG v2.0.0

> 面向科研与学习场景的 **Windows 桌面端脑电批处理、可视化与质控软件**  
> 底层严格调用学术界权威 **MATLAB + EEGLAB** 引擎 · 零 Python 环境依赖 · 解压即用  
> **使用声明**：**仅限非临床科研与学习（非医疗器械），禁止商用或倒卖**。

**PreEEG** 融合了现代化浅色极简交互与 EEGLAB 权威信号处理内核，提供**11 种主流脑电格式导入、14 套内置标准电极定位帽、10 环节可视化可配置处理流程（每步支持独立 `.set` 导出）、多进程常驻并行批处理队列、对齐 EEGLAB `eegplot`/`spectopo` 的全局波形与功率谱查看器，以及免 MATLAB 秒开的 ICA 2D 脑地形图与 ICLabel 质控中心**。

---

## 界面实拍预览

| 10 环节可视化处理流程（每步独立 `.set` 导出） | EEGLAB `eegplot` 风格多导联脑电波形 |
| :---: | :---: |
| ![处理流程](docs/screenshots/01_pipeline_workflow.png) | ![脑电波形](docs/screenshots/02_waveform_eegplot.png) |
| **EEGLAB `spectopo` 功率谱与频段脑地形图** | **ICA 2D 脑地形图与 ICLabel 科研质控中心** |
| ![功率谱与频段地形图](docs/screenshots/03_psd_spectopo.png) | ![ICA 质控中心](docs/screenshots/04_qc_ica_topomaps.png) |

---

## 获取方式与访问口令

1. **下载 PreEEG**：前往本仓库右侧 [**Releases**](https://github.com/babynopeace/PreEEG/releases) 页面下载最新绿色便携包 `PreEEG_v2.0.0_Win64_Portable.zip`；
2. **准备 EEGLAB（如尚未安装）**：本软件需调用本机 MATLAB（R2021a+）与 EEGLAB（2021.0+），可前往以下官方渠道免费下载 EEGLAB：
   - **EEGLAB 官方下载页**：https://sccn.ucsd.edu/eeglab/download.php
   - **EEGLAB GitHub 官方发布页（推荐直下）**：https://github.com/sccn/eeglab/releases
3. **解压并解锁启动**：解压至任意无特殊符号的目录（如 `D:\PreEEG\`），双击 **`PreEEG.exe`** 启动；
4. **获取访问口令**：首次在本机启动需输入群公告中的访问口令（验证通过后本机自动记住授权状态，无需每次重复输入）：
   - **口令获取方式**：关注小红书账号 **「阿健想要脑子」**（小红书号：`4293995995`）并加入 **「大脑俱乐部」** 群聊，在群公告中查看最新访问口令；
   - **内含真实示例数据**：解压目录 `examples\` 中已附带 5 被试批量数据、7 种主流格式示例及已含 ICA 的 `.set` 文件，解锁后即可立即体验。

<p align="center">
  <img src="docs/screenshots/xiaohongshu_card.jpg" alt="小红书名片 - 阿健想要脑子" width="280" />
</p>

---

## 目录

1. [运行环境与最低版本要求](#1-运行环境与最低版本要求)
2. [安装与启动方式](#2-安装与启动方式)
3. [详细使用指南](#3-详细使用指南)
   - [3.1 环境与预检](#31-页面一环境与预检)
   - [3.2 处理流程（10 个独立环节）](#32-页面二处理流程10-个独立环节)
   - [3.3 并行批处理队列](#33-页面三并行批处理队列)
   - [3.4 QC 质控中心与 `.set` 直读](#34-页面四qc-质控中心与-set-直读)
4. [支持的脑电格式与内置电极定位库](#4-支持的脑电格式与内置电极定位库)
5. [示例数据集目录结构与快速演练](#5-示例数据集目录结构与快速演练)
6. [所有示例数据集出处、许可与学术引用](#6-所有示例数据集出处许可与学术引用)
7. [软件内自动更新](#7-软件内自动更新)
8. [常见问题排查（FAQ）](#8-常见问题排查faq)
9. [版权与专有软件声明](#9-版权与专有软件声明)

---

## 1. 运行环境与最低版本要求

| 组件 | 最低要求 | 推荐配置 | 说明 |
| :--- | :--- | :--- | :--- |
| **操作系统** | Windows 10 (64 位) | Windows 10 / 11 (64 位) | 仅支持 64 位系统 |
| **MATLAB** | **R2021a** | R2022b – R2025a | 需支持 `-batch` 命令行模式与 `jsonencode(..., 'PrettyPrint', true)` |
| **EEGLAB** | **2021.0** | 2024.0 / 2025.0 | [官网下载](https://sccn.ucsd.edu/eeglab/download.php) · [GitHub Releases](https://github.com/sccn/eeglab/releases)（解压至英文路径即可） |
| **EEGLAB 核心插件** | `biosig`、`firfilt`、`clean_rawdata`、`ICLabel` | EEGLAB Plugin Manager 安装最新版 | 覆盖导入、滤波、ASR 坏道修复与 ICA 自动分类 |
| **EEGLAB 可选插件** | `bva-io` / `neuroscanio` / `xdfimport` | 按实际数据格式按需安装 | 分别用于 BrainVision `.vhdr`、Neuroscan `.cnt`、LSL `.xdf` |
| **硬件建议** | 8 GB RAM / 4 核 CPU | 16–32 GB RAM / 8 核及以上 CPU | 并行批处理时建议按每 Worker 4–6 GB 内存分配 |

> **零 Python 依赖说明**：软件已将全部图形界面、科学计算库与 Microsoft VC++ 运行库打包至 `_internal` 目录，用户**无需安装 Python、Anaconda 或任何外部依赖**。若仅使用「QC 质控中心 → 导入 `.set` 查看 ICA」，甚至无需启动 MATLAB。

---

## 2. 安装与启动方式

本软件为**绿色便携免安装版**，解压即用：

1. 将交付压缩包 `PreEEG_v2.0.0_Win64_Portable.zip` 解压至任意无特殊符号的目录（如 `D:\PreEEG\`）；
2. 双击目录内的 **`PreEEG.exe`** 启动软件；
3. 配套真实示例数据集位于同级目录的 **`examples\`** 文件夹中，可直接用于快速体验。

### 配置文件存储机制
- 在可写目录下运行时，用户上次配置与自定义预设会保存在程序同级的 `.preeeg_state\` 与 `presets\` 目录；
- 若程序被放置在只读目录（如 `C:\Program Files\PreEEG`），软件会自动将配置与预设回退保存至 `%LOCALAPPDATA%\PreEEG\`，避免权限报错。

---

## 3. 详细使用指南

软件左侧导航栏按科研数据处理顺序分为四个主工作区。为防止误操作，**所有数字框、下拉菜单和滑块均已禁用鼠标滚轮修改参数**，滚动滚轮仅用于平滑翻页。

- **全局随处可看脑电波形与功率谱（对齐 EEGLAB `eegplot` / `spectopo`）**：
  - 左侧导航栏常驻 **「波形与功率谱」** 快捷入口，同时在「1 · 环境与预检」预检表、「2 · 处理流程」全部 10 个独立环节卡片、「3 · 并行批处理队列」任务表及「4 · QC 质控中心」顶部工具栏均提供一键入口；
  - 支持免 MATLAB 直接毫秒级打开 `.set`（含 v5/v7 与 v7.3 HDF5）、`.edf`、`.bdf`、`.vhdr` 文件，顶部下拉框一键切换原始数据与任意中间环节导出的 `.set`；
  - 支持同时打开多个独立查看器窗口并排对比不同处理环节；
  - 波形视图遵循 EEGLAB `eegplot` 规范（正向朝上、Remove DC 去直流偏移、右侧 µV 校准标尺、`boundary` 红色虚线边界、鼠标实时读取时间/通道/幅值）；
  - 功率谱视图严格复刻 EEGLAB `spectopo()` 算法（对称 Hamming 窗、`detrend=False`、`NFFT = winlength × freqfac`、自动在 `boundary` 事件处分段加权以避免拼接频谱伪影、全通道 `10*log10(µV²/Hz)` 曲线与均值，含电极坐标时自动绘制 `6 Hz / 10 Hz / 22 Hz` 频段脑地形图并支持点击谱线更新频率）。

### 3.1 页面一：环境与预检

#### ① MATLAB / EEGLAB 引擎配置
1. 软件启动时会自动尝试探测本机已安装的 MATLAB 与 EEGLAB 路径；
2. 如未自动识别，可手动点击「浏览」分别选择 `matlab.exe`（例如 `D:\matlab\bin\matlab.exe`）与 EEGLAB 根目录（包含 `eeglab.m` 的文件夹）；
3. 顶部标注最低版本要求（`MATLAB R2021a+ · EEGLAB 2021.0+`），状态标签悬停可查看各核心与格式插件的就绪详情；
4. 点击 **「验证 MATLAB 启动」**，软件会启动后台 MATLAB 执行一次轻量自检，验证 EEGLAB 与核心插件是否能真实加载。

#### ② 数据集输入与电极定位设置
- **添加脑电文件**：支持多选单个或多个不同格式的脑电文件；
- **扫描目录**：选择一个包含多名被试数据的目录（支持勾选递归扫描子目录），一键批量发现所有受支持的脑电文件；
- **电极定位帽**：下拉框内置 **14 套国际通用标准定位文件**（默认 `标准 10-5 国际系统 BESA 385 导`，涵盖绝大多数 10-20 / 10-10 / 10-5 脑电帽）；如使用自定义电极帽，可在下拉框末尾选择「自定义外部定位文件」并浏览加载 `.elp / .ced / .sfp / .loc / .xyz`；
- **输出目录与重名策略**：指定批处理结果存放目录，支持「跳过已存在 / 覆盖重写 / 报错停止」三种防误覆盖策略。

#### ③ 前置预检
点击 **「扫描并执行前置预检」** 后，软件会在启动 MATLAB 之前用纯 Python 快速解析文件头，列出每个文件的：
- 数据格式、采样率、通道数、时长、电极标签匹配率；
- 若在步骤 05 启用了外部事件表/区间表，还会预检对应 `.tsv/.csv` 文件的匹配与时间合法性；
- 所有被试均显示「就绪」后，即可进入处理流程或直接开始批处理。

---

### 3.2 页面二：处理流程（10 个独立环节）

本页将完整科研预处理拆分为 **10 个视觉独立、可单独开关、可独立输入输出的模块**：

| 序号 | 环节名称 | 底层 EEGLAB 函数 | 核心参数与科研建议 |
| :---: | :--- | :--- | :--- |
| **01** | **数据导入与通道校验** | `pop_loadset` / `pop_biosig` / `pop_loadbv` / `pop_loadcnt` / `pop_loadxdf` / `pop_readegi` | 自动根据扩展名调用对应加载器；可选是否读取文件内嵌事件；可选强制校验通道数与末通道名称（适用于固定采集规范的临床队列）。 |
| **02** | **重采样（内置抗混叠滤波）** | `pop_resample(EEG, sr, fc, df)` | 直接采用 EEGLAB 原生零相位 Kaiser FIR 抗混叠滤波重采样（默认目标采样率 `256 Hz`，截止比例 `fc = 0.9`，过渡带宽 `df = 0.2`），无需额外前置低通滤波。 |
| **03** | **电极通道定位与同步** | `pop_chanedit(..., 'lookup', elp)` | 自动规范化常见异构通道名（如去除 `EEG ` 前缀、PhysioNet 末尾 `.`、`-REF/-LE/-AVG` 参考后缀）；可选保留 `.set/.cnt` 原有坐标或强制重新查表。 |
| **04** | **连续数据带通滤波** | `pop_eegfiltnew` | 在切分/拼接前对连续数据执行零相位 FIR 带通滤波（默认 `0.5 – 45.0 Hz`），有效消除基线漂移与高频肌电/工频干扰，避免边界振铃。 |
| **05** | **事件标记与时间区间处理** | `pop_importevent` / `pop_select` | 通用 4 模式事件与时间戳引擎（详见下方说明）。 |
| **06** | **ASR 坏道检测与突发伪迹修复** | `pop_clean_rawdata` | 默认：平坦通道 `5 s`、相关系数阈值 `0.8`、线路噪声 `4 SD`、突发伪迹阈值 `BurstCriterion = 20`（采用修复而非直接丢弃窗口，保持时间连续性）。 |
| **07** | **球形样条插值补全坏道** | `pop_interp(..., 'spherical')` | 基于步骤 03 完整通道模板，对步骤 06 被 ASR 剔除的坏道执行球形样条插值，确保跨被试通道维度一致。 |
| **08** | **全局平均重参考 (CAR)** | `pop_reref(EEG, [])` | 执行全脑电极平均重参考，消除单一参考电极偏置。 |
| **09** | **ICA 分解与 ICLabel 自动剔除** | `pop_runica` + `pop_iclabel` + `pop_subcomp` | 自动依据插值坏道与 CAR 重参考后的实际数据秩计算 `PCA rank` 避免降秩奇异；采用扩展 `runica` 分解，再调用 `ICLabel` 按阈值（默认肌电/眼电/心电/工频/通道噪声均 `>= 0.8`）自动剔除伪迹成分，并完整保留 2D 脑地形图权重与 7 类概率。 |
| **10** | **最终结果导出与 QC 溯源** | `pop_saveset` + Welch PSD | 导出最终 `.set/.fdt`、清洗前后全通道平均 PSD 功率谱、`*_qc.json` 完整质控元数据（记录 MATLAB/EEGLAB 版本与每步参数溯源）。 |

#### 步骤 05 的 4 种通用事件/时间模式
1. **保留数据内嵌事件（`native`，默认）**：直接保留 `.edf / .vmrk / .bdf / .set / .cnt` 自带的打标事件，不做外部覆盖；
2. **外部事件表导入（`table`，兼容 BIDS `*_events.tsv` 与 EEGLAB `pop_importevent`）**：指定分隔符、跳过表头行数、时间单位（秒 / 毫秒 / 采样点 / 时钟时间 `HH:MM:SS`）及 `type / latency / duration` 列号，支持替换或追加事件，亦支持按事件 `duration` 自动截取拼接；
3. **起止区间提取与拼接（`intervals`）**：从 CSV/TSV 读取多个实验阶段的起止时间（支持「同行起止列」与「交替行起止」两种版式），自动提取感兴趣区段并在拼接处插入标准 EEGLAB `boundary` 边界事件；
4. **不处理事件（纯连续静息态，`none`）**：清空/忽略外部事件逻辑，直接对整段连续脑电执行后续清洗。

#### 每个环节的独立输入与 `.set` 导出
- **独立输入**：除步骤 01 默认从原始数据导入外，任意步骤均可切换为「从指定 `.set` 文件或目录加载」，方便从流水线中间断点接续处理（例如只单独重跑步骤 09 ICA）；
- **独立输出**：勾选任意环节的「本步导出 `.set` 文件」，即可自定义导出目录与文件名后缀，在流水线执行到该步时自动保存该环节的中间 `.set` 数据；
- **预设与代码导出**：页面顶部支持将整套参数保存为 JSON 预设或重新载入，并可一键 **「导出独立 MATLAB 脚本 (.m)」**，生成脱离本软件也可独立复现的规范 `.m` 代码用于论文开源附件。

---

### 3.3 页面三：并行批处理队列

1. **多 Worker 常驻进程池**：可自由设定并行 Worker 数量（如 2 或 4）。每个 Worker 启动后仅初始化一次 `eeglab nogui`，随后连续复用处理队列中的所有被试，避免每名被试重复冷启动 MATLAB 的时间开销；
2. **内存保护自动回收**：每处理满设定数量任务（默认 12 个）自动重启回收 MATLAB Worker 释放内存碎片；
3. **实时监控与容错**：
   - 每个 Worker 卡片实时显示当前被试、正在执行的步骤编号（`01/10` ~ `10/10`）与耗时；
   - 支持 **暂停派发 / 继续 / 终止全部 / 仅重试失败任务**；
   - 下方实时输出完整 MATLAB/EEGLAB 执行日志，便于科研核查与排错。

---

### 3.4 页面四：QC 质控中心与 `.set` 直读

质控中心支持两种独立入口：

#### 入口 A：加载批处理输出目录（完整群体 QC 报告）
批处理完成后自动加载（或点击「选择其他输出目录」手动加载），可查看：
- **顶部统计 KPI**：已汇总被试数、质控通过数、建议复核数、超阈值/失败数、平均坏道数与平均剔除 IC 数；
- **评级规则自定义**：点击 **「评级规则」** 按钮可打开弹窗，按本课题组标准修改「坏道数」与「IC 剔除比例」的复核/超阈值边界，修改后全表评级立即刷新；
- **清洗前后 PSD 功率谱对比图（0.5–60 Hz）**：直观对比滤波后（清洗前）与 ASR+CAR+ICA 清洗后的全通道平均功率谱密度变化（如 50/60 Hz 工频与低频眼电漂移抑制效果）；
- **ICA 2D 脑地形图与 ICLabel 7 类成分概率**：以 EEGLAB 风格 4 列网格卡片展示每个独立成分的 2D 头皮地形图、主类别与保留/剔除标记；支持按「全部 / 仅保留 / 仅剔除」筛选；**点击任意 IC 卡片可弹出高清放大详情窗口**（带电极标签位置与 7 类精确概率条）；
- **一键导出论文/汇报报告**：点击「导出 CSV」生成 UTF-8-SIG 编码的 `QC_Summary.csv`（Excel 直接双击不乱码），点击「导出 HTML」生成可离线分享的 `QC_Report.html`。

#### 入口 B：点击「导入 `.set` 查看 ICA」（无需启动 MATLAB）
点击左上角蓝色主按钮 **「导入 `.set` 查看 ICA」**，可选择任意电脑上的 EEGLAB `.set` 文件（同时兼容 **MATLAB v5/v7** 与 **EEGLAB 2024/2025 默认的 MATLAB v7.3 HDF5** 格式）：
- 纯 Python 毫秒级解析 `.set` 内的 `icawinv / icaweights / icasphere`、`chanlocs`、`ICLabel` 概率以及关联 `.fdt` 波形；
- 自动计算并绘制该 `.set` 文件当前的平均功率谱密度曲线（**单文件导入模式下仅展示当前 `.set` 功率谱，不会显示不存在的「清洗前」对比曲线**）；
- 完整渲染 2D ICA 脑地形图网格与点击放大详情，方便日常快速人工复核任意历史 `.set` 数据的 ICA 质量。

---

## 4. 支持的脑电格式与内置电极定位库

### 4.1 支持的 11 种脑电输入格式

| 格式名称 | 扩展名 | 底层 EEGLAB 加载函数 | 依赖插件 |
| :--- | :--- | :--- | :--- |
| EEGLAB Dataset | `.set` (+ `.fdt`) | `pop_loadset` | EEGLAB 内置 |
| European Data Format | `.edf` (EDF / EDF+) | `pop_biosig` | `biosig` |
| BioSemi 24-bit | `.bdf` (BDF / BDF+) | `pop_biosig` | `biosig` |
| General Data Format | `.gdf` | `pop_biosig` | `biosig` |
| BrainVision | `.vhdr` (+ `.vmrk` + `.eeg`) | `pop_loadbv` | `bva-io` |
| Neuroscan Continuous | `.cnt` | `pop_loadcnt` | `neuroscanio` |
| Lab Streaming Layer | `.xdf` / `.xdfz` | `pop_loadxdf` | `xdfimport` |
| EGI / Philips Neuro | `.raw` | `pop_readegi` | EEGLAB 内置 |
| Micromed Clinical EEG | `.trc` | `pop_biosig` | `biosig` |
| Graz BCI Format | `.bkr` | `pop_biosig` | `biosig` |

### 4.2 内置 14 套标准电极定位库（随软件打包交付）

软件内置 `channel_locs/` 标准电极坐标库，无需客户自行寻找 `.elp` 文件：

1. `standard-10-5-cap385.elp` — 标准 10-5 国际系统（BESA 385 导 · 通用推荐）
2. `standard_1005.ced` — 标准 10-5 国际系统（MNI BEM 385 导 · 源定位推荐）
3. `Standard-10-5-Cap385_witheog.elp` — 标准 10-5 含眼电 EOG（389 导）
4. `Standard-10-20-Cap81.ced` — 标准 10-20 / 10-10 扩展系统（81 导）
5. `Standard-10-10-Cap47.ced` — 标准 10-10 系统（47 导）
6. `Standard-10-10-Cap33.ced` — 标准 10-10 系统（33 导）
7. `Standard-10-20-Cap25.ced` — 临床标准 10-20 系统（25 导）
8. `Standard-10-20-Cap19.ced` — 临床经典 10-20 系统（19 导）
9. `GSN-HydroCel-32.sfp` — EGI / Philips Neuro HydroCel GSN（32 导）
10. `GSN-HydroCel-64_1.0.sfp` — EGI / Philips Neuro HydroCel GSN（64 导）
11. `GSN-HydroCel-128.sfp` — EGI / Philips Neuro HydroCel GSN（128 导）
12. `GSN-HydroCel-256.sfp` — EGI / Philips Neuro HydroCel GSN（256 导）
13. `32ch_quikcap.sfp` — Neuroscan Quik-Cap（32 导）
14. `easycap_montage11_layout.loc` — EasyCap 标准布局（61/64 导）

---

## 5. 示例数据集目录结构与快速演练

所有示例文件统一整理在 **`examples/`** 文件夹下（总计约 16 MB，全部来源于公开权威科研数据集，无任何私有数据）：

```text
examples/
├── 01_batch_physionet_5subjects/            # 真实 5 被试批量示例数据集（64 导人脑静息态 EEG）
│   ├── S001R01.edf                          # 被试 001（64 导, 160 Hz, 61.0 s）
│   ├── S002R01.edf                          # 被试 002（64 导, 160 Hz, 61.0 s）
│   ├── S003R01.edf                          # 被试 003（64 导, 160 Hz, 61.0 s）
│   ├── S004R01.edf                          # 被试 004（64 导, 160 Hz, 61.0 s）
│   └── S005R01.edf                          # 被试 005（64 导, 160 Hz, 61.0 s）
├── 02_multiformat_samples/                  # 7 种主流脑电格式真实示例集
│   ├── 01_edf_physionet/S001R01.edf         # EDF+ 格式（64 导, 160 Hz, 61.0 s）
│   ├── 02_vhdr_brainvision/                 # BrainVision 格式（test.vhdr + test.vmrk + test.eeg）
│   ├── 03_bdf_biosemi/test.bdf              # BioSemi 24-bit BDF 格式
│   ├── 04_set_eeglab/                       # EEGLAB 官方示例（eeglab_data.set + eeglab_data.fdt）
│   ├── 05_cnt_neuroscan/                    # Neuroscan 连续数据（test_CNT_events_mne_JWoess_clipped.cnt）
│   ├── 06_gdf_biosig/test_gdf_1.99.gdf      # BioSig GDF 格式
│   └── 07_raw_egi/test_egi.raw              # EGI Simple Binary 格式
├── 03_event_and_interval_tables/            # 步骤 05 外部事件/区间对齐示例（配套 S001R01.edf）
│   ├── S001R01_events.tsv                   # 标准 BIDS events.tsv 格式示例
│   └── S001R01_intervals.csv                # 起止区间提取与拼接 CSV 示例
└── 04_ica_preview_set/                      # 已含完整 ICA 与 ICLabel 的 .set 示例（免 MATLAB 秒开）
    ├── S001R01_preprocessed.set             # 64 导, 59 个 IC 脑地形图 + ICLabel 7 类概率
    └── S001R01_preprocessed.fdt
```

### 三个 1 分钟快速上手演练

- **演练 A：体验 5 被试多进程并行批处理**
  1. 进入「1 · 环境与预检」，目录扫描选择 `examples/01_batch_physionet_5subjects/`；
  2. 电极定位帽保持默认的 `标准 10-5 国际系统 (BESA 385 导)`，设置输出目录并点击「扫描并执行前置预检」；
  3. 进入「2 · 处理流程」，将步骤 02 目标采样率设为 `128 Hz`（因原数据为 160 Hz），其余保持默认；
  4. 进入「3 · 并行批处理队列」，设置并行 Worker 数为 `2`，点击「启动并行批处理」；
  5. 运行完成后自动进入「4 · QC 质控中心」，查看 5 名被试的群体质控表、PSD 对比与 ICA 脑地形图，并导出 CSV/HTML 报告。

- **演练 B：体验 7 种脑电格式混合导入**
  1. 在「1 · 环境与预检」中将扫描目录指向 `examples/02_multiformat_samples/` 并勾选递归扫描；
  2. 点击预检即可一次识别 `.edf / .vhdr / .bdf / .set / .cnt / .gdf / .raw` 全部 7 种格式。

- **演练 C：不启动 MATLAB，秒看 ICA 2D 脑地形图**
  1. 直接切换到「4 · QC 质控中心」；
  2. 点击左上角 **「导入 `.set` 查看 ICA」**，选择 `examples/04_ica_preview_set/S001R01_preprocessed.set`；
  3. 界面会立刻呈现 59 个独立成分的 2D 脑地形图、ICLabel 7 类概率与当前信号功率谱，点击任意卡片可查看带电极标签的高清放大图。

---

## 6. 所有示例数据集出处、许可与学术引用

本项目 `examples/` 目录中的所有真实脑电数据均来自国际公认的开源科研数据库与权威工具箱官方示例，**严禁用于违反原始许可协议的用途**。各数据集详细出处如下：

### 6.1 批量示例数据集 & EDF 示例：`PhysioNet EEG Motor Movement/Imagery Dataset (EEGMMIDB v1.0.0)`
- **包含文件**：
  - `examples/01_batch_physionet_5subjects/S001R01.edf` ~ `S005R01.edf`（5 名健康受试者睁眼静息态基线，64 导国际 10-10 系统，160 Hz，每人 61.0 s）
  - `examples/02_multiformat_samples/01_edf_physionet/S001R01.edf`
- **官方主页与 DOI**：
  - 数据库页面：https://physionet.org/content/eegmmidb/1.0.0/
  - DOI：`https://doi.org/10.13026/C28G6P`
  - 原始文件直链：`https://physionet.org/files/eegmmidb/1.0.0/S001/S001R01.edf` 至 `S005/S005R01.edf`
- **许可协议**：Open Data Commons Attribution License v1.0（ODC-By 1.0）
- **标准学术引用**：
  - Schalk, G., McFarland, D. J., Hinterberger, T., Birbaumer, N., & Wolpaw, J. R. (2004). *BCI2000: A General-Purpose Brain-Computer Interface (BCI) System*. IEEE Transactions on Biomedical Engineering, 51(6), 1034–1043.
  - Goldberger, A., Amaral, L., Glass, L., Hausdorff, J., Ivanov, P. C., Mark, R., ... & Stanley, H. E. (2000). *PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals*. Circulation, 101(23), e215–e220.

### 6.2 EEGLAB 官方示例数据集（`.set` + `.fdt`）
- **包含文件**：`examples/02_multiformat_samples/04_set_eeglab/eeglab_data.set` 与 `eeglab_data.fdt`（32 导视觉空间选择性注意实验人脑 EEG，128 Hz，约 238 s）
- **官方出处**：
  - Swartz Center for Computational Neuroscience (SCCN), University of California San Diego — EEGLAB 官方发行包 `sample_data/`
  - 项目主页：https://sccn.ucsd.edu/eeglab/
  - 官方仓库：https://github.com/sccn/eeglab/tree/develop/sample_data
- **许可协议**：GNU General Public License（随 EEGLAB 公开教学数据发布）
- **标准学术引用**：
  - Delorme, A., & Makeig, S. (2004). *EEGLAB: an open source toolbox for analysis of single-trial EEG dynamics including independent component analysis*. Journal of Neuroscience Methods, 134(1), 9–21.

### 6.3 BrainVision 示例数据集（`.vhdr` + `.vmrk` + `.eeg`）
- **包含文件**：`examples/02_multiformat_samples/02_vhdr_brainvision/test.vhdr`、`test.vmrk`、`test.eeg`
- **官方出处**：
  - MNE-Python 官方仓库测试数据：https://github.com/mne-tools/mne-python/tree/main/mne/io/brainvision/tests/data
- **许可协议**：BSD-3-Clause License
- **标准学术引用**：
  - Gramfort, A., Luessi, M., Larson, E., Engemann, D. A., Strohmeier, D., Brodbeck, C., ... & Hämäläinen, M. (2013). *MEG and EEG data analysis with MNE-Python*. Frontiers in Neuroscience, 7, 267.

### 6.4 BioSemi 24-bit BDF 示例数据集（`.bdf`）
- **包含文件**：`examples/02_multiformat_samples/03_bdf_biosemi/test.bdf`
- **官方出处**：
  - MNE-Python 官方仓库测试数据：https://github.com/mne-tools/mne-python/tree/main/mne/io/edf/tests/data
- **许可协议**：BSD-3-Clause License

### 6.5 Neuroscan Continuous 示例数据集（`.cnt`）
- **包含文件**：`examples/02_multiformat_samples/05_cnt_neuroscan/test_CNT_events_mne_JWoess_clipped.cnt`
- **官方出处**：
  - MNE-Python 官方公开测试数据仓库（`mne-testing-data`）：https://github.com/mne-tools/mne-testing-data/tree/master/CNT
- **许可协议**：BSD-3-Clause License（MNE Testing Data）

### 6.6 BioSig GDF 示例数据集（`.gdf`）
- **包含文件**：`examples/02_multiformat_samples/06_gdf_biosig/test_gdf_1.99.gdf`
- **官方出处**：
  - MNE-Python 官方公开测试数据仓库（`mne-testing-data`）：https://github.com/mne-tools/mne-testing-data/tree/master/GDF
- **许可协议**：BSD-3-Clause License（MNE Testing Data）

### 6.7 EGI / Philips Neuro Simple Binary 示例数据集（`.raw`）
- **包含文件**：`examples/02_multiformat_samples/07_raw_egi/test_egi.raw`
- **官方出处**：
  - MNE-Python 官方仓库测试数据：https://github.com/mne-tools/mne-python/tree/main/mne/io/egi/tests/data
- **许可协议**：BSD-3-Clause License

### 6.8 衍生演示文件与模板说明
- **ICA 质控直读示例**（`examples/04_ica_preview_set/S001R01_preprocessed.set` + `.fdt`）：
  - 出处说明：由上述 PhysioNet EEGMMIDB v1.0.0 公开数据 `S001R01.edf` 经 PreEEG 完整 10 环节流程（128 Hz 重采样 + 0.5–45 Hz 滤波 + ASR + CAR + extended runica + ICLabel）处理衍生生成，供快速演示「导入 `.set` 查看 ICA」功能；原始数据来源与引用同 [6.1](#61-批量示例数据集--edf-示例physionet-eeg-motor-movementimagery-dataset-eegmmidb-v100)。
- **外部事件表与时间区间模板**（`examples/03_event_and_interval_tables/S001R01_events.tsv` 与 `S001R01_intervals.csv`）：
  - 出处说明：PreEEG 项目依据 [BIDS EEG 规范](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/electroencephalography.html) 与常用起止区间表格式编写的演示模板，时间戳对齐 `S001R01.edf`（总长 61.0 s）。
- **内置 14 套标准电极定位文件**（`channel_locs/`）：
  - 出处说明：来源于 EEGLAB 官方发行包 `sample_locs/` 与 `plugins/dipfit/standard_BEM/elec/` 与 `standard_BESA/` 提供的开源标准电极坐标库。

---

## 7. 软件内自动更新

PreEEG 支持应用内一键检查并升级至官方最新正式版：

1. 软件启动 2 秒后会在后台静默检查官方最新版本（离线环境不弹窗打扰）；
2. 若检测到新版本，左侧导航底部按钮会自动高亮显示 **`● 发现新版 vX.X.XX`** 并弹出更新说明；
3. 点击 **「立即下载并更新」** 即可自动下载、完成完整性与 SHA-256 校验、自动替换程序文件（**完整保留你的本地配置与预设**）并重启至新版；
4. 随时可点击左侧底部的 **「检查更新」** 手动检查新版本。

---

## 8. 常见问题排查（FAQ）

1. **软件提示缺少插件（如 `biosig`、`clean_rawdata` 或 `ICLabel`）怎么办？**
   - 直接点击「1 · 环境与预检」环境卡片中的蓝色 **「一键下载全部插件」** 按钮即可自动从 EEGLAB 官方源下载并安装至 `eeglab\plugins\` 目录（必需核心插件强制勾选，选装格式插件默认全选），安装完成后自动刷新为绿色就绪状态，无需手动打开 MATLAB 安装。
2. **为什么只导入 `.set` 文件时，PSD 图没有「清洗前」虚线对比？**
   - 单个 `.set` 文件本身仅包含其保存时刻的信号数据，不包含原始未清洗信号，因此软件只展示该文件当前的真实平均功率谱密度；只有在 PreEEG 内运行完整预处理流程并生成 `*_qc.json` 后，才会同时记录并对比「清洗前（滤波后）」与「清洗后（ASR+CAR+ICA）」两条功率谱曲线。
3. **并行 Worker 应该设多少比较合适？**
   - 每个 MATLAB Worker 在执行 64 导联 ICA 时通常占用 2–5 GB 内存。16 GB 内存电脑建议设为 `2`；32 GB 及以上内存电脑可设为 `3–4`。
4. **导入某些外部格式（如 `.vhdr` 或 `.cnt`）时提示路径报错？**
   - 请确认 BrainVision 的 `.vhdr`、`.vmrk`、`.eeg` 三个同名配套文件位于同一目录；部分早期 EEGLAB 第三方读取插件对深层中文路径兼容性有限，如遇异常建议将数据目录置于简洁英文路径下重试。
5. **如何查看详细报错日志？**
   - 批处理队列页下方实时展示 MATLAB 原始输出；同时程序会在输出目录与 `run_logs/` 中保留每个任务的完整执行记录。

---

## 9. 版权与专有软件声明

Copyright © 2026 **PreEEG**（babynopeace）. All Rights Reserved.

- 本软件为**闭源专有软件**，受著作权法与相关知识产权法律保护；
- **仅限非临床科研与学习（非医疗器械），禁止商用或倒卖**；
- 最终用户仅获授权下载并运行官方发布的二进制可执行程序用于非临床科研与学习用途的脑电数据预处理；
- **未经版权方书面授权，严禁对本软件进行反编译、逆向工程、提取源码、二次开发、修改或商业再分发**；
- 随附公开示例数据集（`examples/`）及第三方基础运行库分别遵循各自原始许可协议（详见第 6 节）。详情请参阅同目录 `LICENSE` 文件。
