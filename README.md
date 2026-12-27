<div align="center">

# 高频 40 Hz SSVEP 论文交互式精读与术语全解

**40 个字符都用 40 Hz，系统怎么知道你看的是 A？跟着论文，动手试一遍。**

[![在线体验](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C-GitHub_Pages-116275)](https://1656351159.github.io/hf-ssvep-interactive-guide/)
![互动实验台 5 个](https://img.shields.io/badge/%E4%BA%92%E5%8A%A8%E5%AE%9E%E9%AA%8C%E5%8F%B0-5_%E4%B8%AA-207966)
![术语词条 234](https://img.shields.io/badge/%E6%9C%AF%E8%AF%AD%E8%AF%8D%E6%9D%A1-234-b27020)
[![许可证 MIT](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-475569)](LICENSE)

[在线体验](#-在线体验) · [核心亮点](#-核心亮点) · [论文对照](#-论文对照) · [更多说明](#-更多说明)

</div>

<p align="center"><img src="docs/screenshots/01-hero.png" width="860" alt="从字符 A 的六位编码看长码和短码如何共同参与判断"></p>

每个字符都有一串六位码，每一位决定接下来 200 毫秒的波形从哪个方向起步。先改一位看看，再沿着流程图找出解码器用到了哪些线索。

## 🌐 在线体验

**[打开交互式精读教程 ↗](https://1656351159.github.io/hf-ssvep-interactive-guide/)**

想离线看，先[下载 ZIP](https://github.com/1656351159/hf-ssvep-interactive-guide/archive/refs/heads/main.zip)，解压后双击 `index.html`。教程零外部依赖，断网也能操作。页面用静态波形展示刺激原理，无实际高频频闪。

## ✨ 核心亮点

### 实验台 01 · 静态波形

把 A 的最后一位从 1 改成 0，看看最后 200 毫秒的波形怎么翻转。再取消勾选「高斯包络」，比较每段两端的振幅。

<p align="center"><img src="docs/screenshots/02-waveform-lab.png" width="860" alt="字符 A 的六段波形与逐帧亮度"></p>

### 实验台 02 · 5×8 码表与近邻分析

点一下 A，看看哪些字符只和它差一位，再找找屏幕上离它最近的字符。两组名单里，有几个名字重合？

<p align="center"><img src="docs/screenshots/03-codebook-lab.png" width="860" alt="码表中高亮显示与 A 编码相近和位置相邻的字符"></p>

### 234 词条术语全解

读到陌生缩写，点正文里的术语就能查解释。第 6 章还可以按类别筛选，把 SSVEP 和 HF-SSVEP 放在一起看。

<p align="center"><img src="docs/screenshots/04-glossary.png" width="860" alt="可搜索的 234 条术语，包含英文全称、比喻和定义"></p>

### 更多互动实验台与 5 道自测

在头皮图上找电极，沿着滑窗看一条长码怎么切成三段短码，再试试训练轮数怎样影响长短码的权重。读完通道和视觉延迟的讲解，去信息传输率（ITR）计算器里改改每次选择的用时，最后用 5 道题检查理解，每题都有解析。

## 📄 论文对照

- [IEEE JBHI 2026 原论文 · DOI 10.1109/JBHI.2026.3757399](https://doi.org/10.1109/JBHI.2026.3757399)
- [论文作者仓库 · CodeWords-LSTD](https://github.com/BrynhildrW/CodeWords-LSTD)
- [逐节对照文档](docs/PAPER.md)按页码、公式和图表列出论文方法与独立实验程序的差异。文中提到的实验程序和配套文件不随教程发布。

因 IEEE 版权限制，本仓库不直接分发原论文 PDF。

## 📦 更多说明

<details>
<summary>目录结构</summary>

```text
├── index.html          离线教程
├── docs/
│   ├── PAPER.md        论文逐节对照
│   └── screenshots/    教程实图
├── README.md           项目介绍
├── LICENSE             MIT 许可文本
└── .gitignore          Git 忽略规则
```

</details>

<details>
<summary>版权与许可</summary>

[MIT 许可证](LICENSE)仅适用于本教程与文档。原论文版权归原作者与 IEEE 所有。作者仓库中的材料遵循其各自的许可条款。

</details>
