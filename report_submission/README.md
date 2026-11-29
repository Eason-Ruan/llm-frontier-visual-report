# COMP7507 Group 3 — Report Deliverables & LaTeX Sources

本目录存放 HKU COMP7507（2026–27 Sem 1）Group 3 最终报告的 **LaTeX 源码**、**编译后 PDF** 与 **Overleaf 源码打包**（已由 HTML 版本全面迁移至 LaTeX 学术排版，源自 PR #12 并补齐了课程评分标准要求的 `Highlights of work` 三要点、未实现计划与工具权衡讨论）。

> **提交截止日期（Moodle）：2026 年 11 月 30 日**

## 一、目录结构

```text
report_submission/
├── README.md                              # 本说明文档
├── COMP7507_Group3_Final_Report.pdf       # 最终报告 PDF（17 页：Part I 13 页 + References 1 页 + Part II 3 页）
├── COMP7507_Group3_AI_Usage_Report.pdf    # AI 使用披露报告 PDF（3 页）
├── COMP7507_Group3_LaTeX_Source.zip       # 可直接上传 Overleaf 编译的干净 LaTeX 源码压缩包
└── latex_source/                          # 展开的可编辑 LaTeX 源码（支持 GitHub PR 逐行协作）
    ├── final_report.tex                   # 最终报告主文件（含封面信息、Abstract、Introduction 与 3 条 Highlights）
    ├── ai_usage_report.tex                # AI 使用报告主文件
    ├── reportstyle.sty                    # 统一样式表（pdfLaTeX + newtxtext/newtxmath + booktabs）
    ├── references.tex                     # 13 条参考文献与数据源链接
    ├── sections/                          # chapter1.tex – chapter5.tex, discussion.tex, contributions.tex
    └── figures/                           # 全部矢量 PDF 图表与实机截图
```

## 二、当前全员完成进度

| 成员 | 学号 | Final Report（Part I & Part II） | AI Usage Report |
| --- | --- | --- | --- |
| **Ruan Lixin** | 3036838453 | ✅ Ch1 故事线/交互说明与 Part II 已入稿（可按需补充个人图） | ⏳ 待在 `latex_source/ai_usage_report.tex` §2.2 补充个人 AI 工具与提示词（如未使用可注明） |
| **Qi Yingying** | 3036791019 | ✅ 已通过 PR #12 完成 Ch2 全文、矢量图及 Part II | ✅ 已通过 PR #12 完成 §2.3（GitHub Copilot / `gpt-6-luna`） |
| **Wong Yan Yuet** | 3036656879 | ✅ Ch3 故事线/交互说明与 Part II 已入稿（学号已统一修正） | ⏳ 待在 `latex_source/ai_usage_report.tex` §2.4 补充个人 AI 工具与提示词（如未使用可注明） |
| **Wang Ling** | 3036839055 | ✅ Ch4 故事线/交互说明与 Part II 已入稿 | ✅ 已完成 §2.5（OpenAI Codex，含 4 条代表性提示词） |
| **Huang Shan** | 3036807507 | ✅ Ch5 实机交互截图对比、Discussion 补全与 Part II 已入稿 | ✅ Proposal 阶段（19 条中精选 3 条代表性指令）、网站整合与报告阶段均已入稿 |

## 三、如何编辑与重新编译 PDF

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
