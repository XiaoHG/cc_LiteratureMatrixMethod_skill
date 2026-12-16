# cc_LiteratureMatrixMethod_skill

文献矩阵法 Agent 技能：用文献矩阵的方式精读文献，并在需要时生成带核心图表截图的文献矩阵 Excel 表。

本仓库采用通用的技能目录约定（`skills/<技能名>/SKILL.md` + 参考文档 + 脚本），不绑定任何特定 Agent，可复制或链接到支持 `SKILL.md` 技能机制的各类 Agent 中使用。

## 两种能力

| 模式 | 触发条件 | 流程 | 交付物 |
|---|---|---|---|
| **模式 A：文献矩阵法精读** | 用户只给出 **一篇文献**，并提示“用文献矩阵法进行论文阅读”“文献矩阵法”“文献矩阵表”等 | [文献矩阵法](skills/literature-matrix/references/matrix-reading.md) | 保存到用户工作目录的 Markdown 文献矩阵表（7 个维度） |
| **模式 B：带核心图表截图的文献矩阵 Excel 表** | 用户给出 **多篇文献**，并明确要求“生成文献矩阵 Excel”“带核心图表截图的文献矩阵 Excel 表”等 | [带核心图表截图的文献矩阵 Excel 表](skills/literature-matrix/references/matrix-excel.md) | 嵌入核心图表截图的 `.xlsx` + 所有截图的 `.zip` |

- 模式 A 的 7 个维度：基本信息｜研究问题/目标｜理论框架/核心概念｜研究方法与样本数据｜核心发现/结论｜研究局限与不足｜与本课题的关联。单元格控制在 30~80 字，原文未提及填写“原文未明确提及”，第 5、6 列标注原文依据位置。
- 模式 B 的 5 个步骤：提取矩阵字段 → 挑选核心图表 → 用 PyMuPDF 裁剪图表（200 dpi）→ 用 openpyxl 生成 Excel（截图嵌入单元格，宽约 300 像素，自动行高）→ 交付 Excel 与截图 zip、逐张展示缩略图并列出失败项。

## 安装与加载

技能目录位于 `skills/literature-matrix/`，入口文件是 `SKILL.md`。将整个目录复制或软链接到所用 Agent 的技能目录即可，例如：

```bash
ln -s /path/to/cc_LiteratureMatrixMethod_skill/skills/literature-matrix <Agent 技能目录>/literature-matrix
```

- 支持 `SKILL.md` 技能规范的 Agent 可直接加载该目录；
- 也可以让 Agent 直接读取 `skills/literature-matrix/SKILL.md` 并按其中的指令执行；
- 不同 Agent 的技能目录位置、加载与刷新方式以其官方文档为准；加载后新开一个会话或刷新技能即可生效。

<details>
<summary>Claude Code 插件方式（可选兼容）</summary>

仓库附带 `.claude-plugin/marketplace.json`，在 Claude Code 中也可以通过插件市场安装：

```bash
/plugin install literature-matrix --marketplace XiaoHG/cc_LiteratureMatrixMethod_skill
```

如果 `/plugin` 不可用，使用等价的 CLI 命令：

```bash
claude plugin install literature-matrix --marketplace XiaoHG/cc_LiteratureMatrixMethod_skill -y
```

其他 Agent 无需此步骤，直接使用 `skills/literature-matrix/` 目录即可。

</details>

## 使用说明

### 模式 A：单篇文献矩阵精读

提供一篇文献（PDF 路径、DOI 或链接），并说明研究课题，例如：

```text
我的研究课题是【……】。请用文献矩阵法阅读这篇论文：/path/to/paper.pdf
```

技能会通读全文，按 7 个维度提取信息并输出 Markdown 表格，默认保存到当前工作目录（命名如 `文献矩阵_Zhang-2024-attention-bias.md`），完成后在对话中给出保存目录与文件名。

### 模式 B：带核心图表截图的文献矩阵 Excel 表

提供多篇论文 PDF 并明确要求生成文献矩阵 Excel 表，例如：

```text
我上传了 3 篇论文 PDF，我的课题是【……】。请生成带核心图表截图的文献矩阵 Excel 表。
```

技能会：

1. 逐篇通读论文，提取矩阵字段（未报告的内容填“未报告”）；
2. 列出每篇论文的图、表清单，选出 1–3 个核心图表并说明理由；
3. 用 PyMuPDF 按 200 dpi 渲染并裁剪图表区域（包含完整图注），保存为 `作者年份_Fig3.png` 等；无法准确定位时截取整页并标注“需人工裁剪”；
4. 用 openpyxl 生成 Excel：每篇论文一行，截图嵌入单元格（宽约 300 像素、自动调整行高、多图纵向排列或拆分为图1/图2/图3列），文字列自动换行；
5. 交付 Excel 与截图 zip，在对话中逐张展示裁剪结果缩略图，并列出处理失败或不确定的论文。

默认输出目录为 `./literature-matrix-output/`（可通过参数指定）。

### Python 依赖

模式 B 的脚本需要：

```bash
python3 -m pip install pymupdf openpyxl pillow
```

## 仓库结构

```text
cc_LiteratureMatrixMethod_skill/
├── .claude-plugin/
│   └── marketplace.json                          # 可选：Claude Code 插件市场配置
├── README.md
└── skills/
    └── literature-matrix/
        ├── SKILL.md                              # 技能入口与模式路由
        ├── references/
        │   ├── matrix-reading.md                 # 文献矩阵法（模式 A，7 维度）
        │   └── matrix-excel.md                   # 带核心图表截图的文献矩阵 Excel 表（模式 B，5 步）
        └── scripts/
            ├── extract_figures.py                # 图表清单列举 + PyMuPDF 图表裁剪
            └── build_matrix_excel.py             # openpyxl 生成嵌入截图的矩阵 Excel + 截图 zip
```
