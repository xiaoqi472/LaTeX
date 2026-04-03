# LaTeX Skill

帮助用户编写、修复和编译 LaTeX 文档的智能助手技能。

## 功能

- **错误诊断**：解读 `.log` 文件，定位编译错误根因
- **中文支持**：配置 xeCJK / CJKutf8，处理编码和字体问题
- **编译器选择**：指导在 pdfLaTeX / XeLaTeX / LuaLaTeX 之间做出正确选择
- **模板生成**：基于 ElegantLaTeX 系列生成可直接编译的完整 `.tex` 文件
- **VSCode 配置**：设置 LaTeX Workshop 的编译器、魔法注释等
- **常用包**：listings（代码块）、longtable/booktabs（表格）、hyperref 等

## 触发条件

以下情况会自动触发本技能：

- 提到 `.tex` 文件或 LaTeX 语法错误
- 提到 `pdflatex`、`xelatex`、`\documentclass`
- 中文 LaTeX 排版问题
- 要求创建或修复任何 LaTeX 文档

## 注意事项

### 编译器匹配

| 编译器 | 中文包 | 禁止搭配 |
|--------|--------|----------|
| pdfLaTeX | `CJKutf8` | `xeCJK`、`luatexja` |
| XeLaTeX | `xeCJK` | `inputenc`、`fontenc` |
| LuaLaTeX | `luatexja` | `inputenc`、`fontenc` |

**最常见的错误** 是用 pdfLaTeX 编译含 `xeCJK` 的文档。修复方法是在文件第一行加魔法注释：

```latex
% !TEX program = xelatex
```

### ElegantLaTeX 模板前置条件

本技能推荐使用 ElegantNote / ElegantPaper 模板。使用前需将 `.cls` 文件复制到项目目录：

```bash
cp ~/ElegantLaTeX/elegantnote.cls /path/to/project/
# 或
cp ~/ElegantLaTeX/elegantpaper.cls /path/to/project/
```

若 `.cls` 文件不存在，编译会报 `File 'elegantnote.cls' not found`。

### 中文字体

推荐使用系统自带的 Noto CJK 字体。Linux 下确认可用字体：

```bash
fc-list :lang=zh
```

`Noto Serif CJK SC` 无真正斜体，必须加 `AutoFakeSlant=0.2` 避免警告：

```latex
\setCJKmainfont[AutoFakeSlant=0.2]{Noto Serif CJK SC}
```

### 正常警告（不是错误）

以下警告**无需处理**，再次编译后会消失：

- `Rerun to get /PageLabels entry`
- `Table widths have changed. Rerun LaTeX`
- `File ... has changed. Rerun to get outlines right`

### listings 包的中文限制

`lstlisting` 环境内部**不能直接写中文**，注释和说明应放在代码块外的段落中。

## 评测用例

`evals/evals.json` 包含 3 个测试场景，覆盖编译器错误诊断、中文模板生成、VSCode 配置等核心功能，可通过 `skill-creator` 工具运行评测。
