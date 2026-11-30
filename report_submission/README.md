# COMP7507 Group 3 — Report Deliverables & LaTeX Sources

本目录存放 HKU COMP7507（2026–27 Sem 1）Group 3 最终报告的 **LaTeX 源码**、**编译后 PDF** 与 **Overleaf 源码打包**（已由 HTML 版本全面迁移至 LaTeX 学术排版，源自 PR #12 并补齐了课程评分标准要求的 `Highlights of work` 三要点、未实现计划与工具权衡讨论）。本版依照新的 Ch2 可行性材料与开发记录扩写 Qi Yingying 的个人贡献，并将正文各组子图改为 LaTeX 编号与图注。

> **提交截止日期（Moodle）：2026 年 11 月 30 日**

## 一、目录结构

```text
report_submission/
├── README.md                              # 本说明文档
├── COMP7507_Group3_Final_Report.pdf       # 最终报告 PDF（共 28 页：Part I 第 1–15 页，References 第 16 页，Part II 第 17–28 页）
├── COMP7507_Group3_AI_Usage_Report.pdf    # AI 使用披露报告 PDF（4 页）
├── COMP7507_Group3_LaTeX_Source.zip       # 可直接上传 Overleaf 编译的干净 LaTeX 源码压缩包
└── latex_source/                          # 展开的可编辑 LaTeX 源码（支持 GitHub PR 逐行协作）
    ├── final_report.tex                   # 最终报告主文件（含封面信息、Abstract、Introduction、五章导读与 3 条 Highlights）
    ├── ai_usage_report.tex                # AI 使用报告主文件
    ├── reportstyle.sty                    # 统一样式表（pdfLaTeX + newtxtext/newtxmath + booktabs）
    ├── references.tex                     # 14 条参考文献与数据源链接
    ├── sections/                          # chapter1.tex – chapter5.tex, discussion.tex, contributions.tex
    └── figures/                           # 正文与个人贡献使用的原网站截图及图例
```

## 二、最新助教要求：全员扩充 Part II（Individual Contributions）

根据课程论坛助教 Irene 的最新回复，Part II（个人贡献，位于 References 之后、与 Part I 合订在同一份 PDF 内）需满足以下要求：
- **篇幅与配图**：每人上限 5 页，**助教明确提示通常每人写 2–3 页并配图（typically 2–3 pages with images）**；每位成员必须独立完成，缺写会扣分。
- **内容定位（Self-reflection）**：不要只复述 Part I 结论，而应作为**过程记录与自我反思**，详细写出主报告未展开的思考路径、数据处理与可视化试错、方案迭代/砍功能的取舍、排障调试过程以及个人复盘。
- **统一格式规范（请直接参照 `latex_source/sections/contributions.tex` 中已扩写完成的 `Huang Shan` 段落，共 3 页 + 3 张实机图）**：
  1. 每位成员前使用 `\clearpage` 独立起页，标题格式保持 `\subsection*{Name (Student ID)}`；
  2. 段首统一使用 `\paragraph{小标题.}`（顶格粗体行内标题，切勿用裸 `\textbf{...}` 以免产生首行缩进错位）；
  3. 个人截图统一放入 `latex_source/figures/`（建议命名 `contrib_<缩写>_<主题>.png`），使用 `\begin{figure}[H]`、`width=\linewidth`，图注统一采用「首句概述标题. 具体面板/状态说明.」格式；
  4. 正文通过 `Section~\ref{...}`、`Table~\ref{...}`、`Figures~\ref{...}` 与 Part I 保持交叉引用，全文统一使用 `U.S.` 与 LaTeX 破折号 `---` / `--`。
- **各成员建议补充方向**：
  - **Ruan Lixin（Ch1 & 全站重构）**：展开 53.2% 许可证字符串映射排障、长按改横向拖拽交互迭代、Figma 落地与嵌入式/全屏状态保持机制，配 Ch1 交互状态截图与全站重构/Figma 对比图；
  - **Qi Yingying（Ch2）**：第 21–23 页已说明公司与模型名的匹配、可行性分析、Dashboard 2 的图表及交互迭代，以及报告整合工作，并配有完整仪表盘与筛选状态截图。
  - **Wong Yan Yuet（Ch3）**：第 24–27 页已完成扩写，涵盖训练成本对数分析、生态 vs. 前沿增速辨析、GPT-4.5 基准压力测试、“Triple Moat” 三维扩展与反思，并配有 3 张 Ch3 实机/迭代截图（Figures 17–19）。
  - **Wang Ling（Ch4）**：展开放弃双轴改用对齐双面板的试错、构造 `Fixed 61` 固定队列排查名单扩张偏差、处理 140K 战报首尾残缺周与 BTOS 18.4% 抑制格子的取舍，配 Ch4 完整仪表盘与联动刷选/90% 置信区间截图。

## 三、当前全员完成进度

| 成员 | 学号 | Part I（主体章节） | Part II（个人反思，目标 2–3 页 + 配图） | AI Usage Report |
| --- | --- | --- | --- | --- |
| **Ruan Lixin** | 3036838453 | ✅ Ch1 故事线与实机图已整理 | ⏳ 当前 ~0.4 页/0 图，待扩写至 2–3 页并配图提交 PR | ✅ 已完成 §2.1 & §2.2 |
| **Qi Yingying** | 3036791019 | ✅ 第 4–8 页，含完整 dashboard、两组八联图与机构对比 | ✅ 第 21–23 页，含可行性表、完整 dashboard 与筛选状态对照 | ✅ 已完成 §2.3 |
| **Wong Yan Yuet** | 3036656879 | ✅ Ch3 故事线与实机图已整理（学号已修正） | ✅ 第 24–27 页，含训练成本、融资基准与 Triple Moat 反思及 3 张实机图（Figures 17–19） | ✅ 已完成 §2.4（PR #14） |
| **Wang Ling** | 3036839055 | ✅ Ch4 故事线与实机图已整理 | ⏳ 当前 ~0.4 页/0 图，待扩写至 2–3 页并配图提交 PR | ✅ 已完成 §2.5 |
| **Huang Shan** | 3036807507 | ✅ Ch5 实机截图对比、Discussion 与 Conclusion 已定稿 | ✅ **已完成扩写（3 页 + 3 张实机图：Figures 12–14，可作全员模板）** | ✅ 已完成 Proposal、整合与报告阶段 |

## 四、如何编辑与重新编译 PDF

### 方式 A：本地编译（TeX Live / TinyTeX）
直接修改 `report_submission/latex_source/` 中的 `.tex` 文件，然后运行：
```bash
cd report_submission/latex_source
pdflatex -interaction=nonstopmode final_report.tex && pdflatex -interaction=nonstopmode final_report.tex
pdflatex -interaction=nonstopmode ai_usage_report.tex && pdflatex -interaction=nonstopmode ai_usage_report.tex
cp final_report.pdf ../COMP7507_Group3_Final_Report.pdf
cp ai_usage_report.pdf ../COMP7507_Group3_AI_Usage_Report.pdf
```
（或使用 `latexmk -pdf final_report.tex` / `latexmk -pdf ai_usage_report.tex`。）

### 方式 B：Overleaf 在线编译
将 `COMP7507_Group3_LaTeX_Source.zip` 上传为 Overleaf 新项目，在 Menu 中切换主文件为 `final_report.tex` 或 `ai_usage_report.tex`（编译器选择 `pdfLaTeX`）即可一键出稿。
