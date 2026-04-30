---
name: arxiv-latex-translator
description: Downloads arXiv papers, extracts LaTeX source, and translates the full text into another language (default: Chinese). Use when the user wants to translate an arXiv paper, read a paper in another language, or understand a specific arXiv article.
---

# arXiv LaTeX 翻译器

将 arXiv 论文从 LaTeX 源码翻译为另一种语言，同时保留数学公式和文档结构。

## 工作流

### 步骤 1：获取 arXiv ID

向用户询问 arXiv 论文 ID（如 `2401.12345` 或 `arXiv:2401.12345`）。同时询问**目标语言**（默认为中文）。

### 步骤 2：下载 LaTeX 源码

在当前工作目录下创建 `arXiv_<paper_id>` 文件夹及子目录：

```bash
# 创建工作目录结构
mkdir -p ./arXiv_<paper_id>/source
mkdir -p ./arXiv_<paper_id>/chunks
mkdir -p ./arXiv_<paper_id>/scripts
mkdir -p ./arXiv_<paper_id>/build
cd ./arXiv_<paper_id>

# 下载到 source/
curl -L -o source/source.tar.gz "https://arxiv.org/e-print/<paper_id>"
```

如果下载失败，尝试备选地址：
```bash
curl -L -o source/source.tar.gz "https://arxiv.org/src/<paper_id>"
```

> **目录约定：**
> ```
> arXiv_<paper_id>/
> ├── <paper>_zh.pdf      ← 最终 PDF（唯一保留在根目录的文件）
> ├── source/             ← 原始源码（.tar.gz + 解压文件）
> ├── chunks/             ← 翻译块（原始 + 翻译后）
> ├── scripts/            ← 修复/验证脚本
> └── build/              ← 编译文件（.tex + .pdf + .log）
> ```

### 步骤 3：解压源码

```bash
cd source
tar -xzf source.tar.gz
cd ..
ls source/
```

如果不是 tar.gz 格式：
```bash
cd source
gunzip source.tar.gz
cd ..
```

### 步骤 4：定位主 .tex 文件

```bash
grep -rl "\\documentclass" source/*.tex
```

### 步骤 5：按 section 拆分为块

将拆分脚本保存为 `scripts/split_chunks.py`（所有 Python 脚本必须先写入文件再执行，避免 PowerShell 转义问题）：

```python
import re, os

SOURCE_FILE = "source/<main.tex>"  # 例如 source/sis.tex
CHUNKS_DIR = "chunks"

with open(SOURCE_FILE, "r", encoding="utf-8") as f:
    content = f.read()

doc_start = content.find(r"\begin{document}")
doc_end = content.rfind(r"\end{document}")
if doc_start == -1 or doc_end == -1:
    print("ERROR: 未找到 document 环境")
    exit(1)

preamble = content[:doc_start]
body = content[doc_start:doc_end + len(r"\end{document}")]

os.makedirs(CHUNKS_DIR, exist_ok=True)
with open(f"{CHUNKS_DIR}/preamble.tex", "w", encoding="utf-8") as f:
    f.write(preamble)

sections = re.split(r'(?=\\section\{)', body)
chunks = [s for s in sections if s.strip()]
for i, chunk in enumerate(chunks, 1):
    fname = f"{CHUNKS_DIR}/chunk_{i:02d}.tex"
    with open(fname, "w", encoding="utf-8") as f:
        f.write(chunk)
    print(f"已写入: {fname} ({len(chunk)} 字符)")

print(f"总块数: {len(chunks)}")
```

```bash
python scripts/split_chunks.py
```

### 步骤 6：通过 Subagent 并行翻译各块

为每个 chunk **同时启动一个通用 subagent**。所有 subagent 并发启动，无需等待。

#### Subagent 提示词模板

```
读取文件 <ARXIV_DIR>/chunks/chunk_NN.tex

你正在翻译一篇 LaTeX 学术论文的一个块。目标语言：<target_language>（默认：中文）

⚠️ 核心规则：
1. 绝对不要将任何中文字符（汉字、中文标点）放入 $...$ 或 $$...$$ 数学模式内部
   - 错误示例：$A \in \mathbb{Z}^{n\times m}$，其中 $m>n$  ← 中文在 $ 内
   - 正确示例：$A \in \mathbb{Z}^{n\times m}$，其中 $m>n$  ← 中文在 $ 外
   - \text{} 内部的中文允许：$\text{设 } x > 0$
2. 绝对不要翻译数学环境内的内容（$...$、$$...$$、equation、align 等）
3. 绝对不要翻译 LaTeX 命令名称（\command{...} 结构不变）
4. 绝对不要翻译：\cite{...}、\ref{...}、\label{...}、\eqref{...}
5. 绝对不要翻译 verbatim、lstlisting、minted 环境中的内容
6. 保持不变：\textbf、\textit、\emph、\underline 等格式化命令
7. 翻译以下命令中的文本：\section{...}、\subsection{...}、\caption{...}、
   \footnote{...}、\begin{abstract}...\end{abstract}
8. 保持不变：\author{...}、\affiliation{...}、\date{...}、\institute{...}
9. 保持图表/算法排版命令不变
10. 保持注释（% ...）不变
11. 保持学术语气，保留专业术语（括号内附英文原文）
12. 仅输出翻译后的 LaTeX——不要解释，不要用 markdown 代码块包裹

按照以上规则翻译该块的内容。
将翻译后的输出写入 <ARXIV_DIR>/chunks/chunk_NN_translated.tex
仅写入纯 LaTeX——不要用代码块包裹，不要写任何说明文字
```

**完成后验证：** 检查每个 `chunk_NN_translated.tex` 存在且非空。如有失败，单独重试该 chunk。

### 步骤 7：合并翻译后的块

将合并脚本保存为 `scripts/merge_chunks.py`：

```python
import os, glob

CHUNKS_DIR = "chunks"
BUILD_DIR = "build"
OUTPUT_TEX = f"{BUILD_DIR}/<main_name>_zh.tex"  # 例如 build/sis_zh.tex

with open(os.path.join(CHUNKS_DIR, "preamble.tex"), "r", encoding="utf-8") as f:
    preamble = f.read()

translated_chunks = sorted(glob.glob(os.path.join(CHUNKS_DIR, "chunk_*_translated.tex")))
if not translated_chunks:
    print("ERROR: 未找到翻译后的块文件！")
    exit(1)

body_parts = []
for chunk_path in translated_chunks:
    with open(chunk_path, "r", encoding="utf-8") as f:
        body_parts.append(f.read().strip())
    print(f"已合并: {os.path.basename(chunk_path)}")

full_document = preamble + "\n" + "\n".join(body_parts) + "\n"

# 添加中文支持（在 \documentclass 之后插入）
if "ctex" not in full_document:
    for docclass in ["{amsart}", "{article}", "{report}", "{book}"]:
        idx = full_document.find(docclass)
        if idx != -1:
            insert_pos = idx + len(docclass)
            full_document = (full_document[:insert_pos]
                            + "\n\\usepackage[fontset=none]{ctex}"
                            + "\n\\setCJKmainfont{LXGW WenKai GB Lite}"
                            + full_document[insert_pos:])
            print("已添加 ctex 中文支持")
            break

os.makedirs(BUILD_DIR, exist_ok=True)
with open(OUTPUT_TEX, "w", encoding="utf-8") as f:
    f.write(full_document)

print(f"输出: {OUTPUT_TEX} ({len(full_document)} 字符)")
```

```bash
python scripts/merge_chunks.py
```

### 步骤 8：验证输出

将验证脚本保存为 `scripts/validate.py` 并执行：

```python
TEX_FILE = "build/<main_name>_zh.tex"  # 例如 build/sis_zh.tex

def is_cjk(c):
    cp = ord(c)
    return (0x4e00 <= cp <= 0x9fff) or (0x3000 <= cp <= 0x303f) or (0xff00 <= cp <= 0xffef)

with open(TEX_FILE, "r", encoding="utf-8") as f:
    lines = f.readlines()

issues = []
for lineno, line in enumerate(lines, 1):
    in_math = False
    brace_depth = 0  # 追踪 \text{...} 嵌套
    i = 0
    while i < len(line):
        ch = line[i]
        # 跳过转义美元符 \$
        if ch == '\\' and i + 1 < len(line) and line[i + 1] == '$':
            i += 2
            continue
        # 检测 \text{ 开始（仅在数学模式内）
        if in_math and line[i:i + 6] == '\\text{':
            brace_depth += 1
            i += 6
            continue
        # 追踪 \text{...} 的闭合括号
        if in_math and brace_depth > 0:
            if ch == '}':
                brace_depth -= 1
            i += 1
            continue
        if ch == '$':
            if i + 1 < len(line) and line[i + 1] == '$':
                in_math = not in_math
                i += 2
                continue
            in_math = not in_math
            i += 1
            continue
        if in_math and brace_depth == 0 and is_cjk(ch):
            context = line[max(0, i - 15):i + 15].strip()
            issues.append(f"Line {lineno}: CJK '{ch}' in math: ...{context}...")
            break
        i += 1

if issues:
    print(f"[WARN] Found {len(issues)} issues:")
    for issue in issues:
        print(f"  {issue}")
else:
    print("[OK] No CJK characters found inside math mode")
```

```bash
python scripts/validate.py
```

**如果发现问题**，直接编辑 `build/<main_name>_zh.tex`，将中文字符移到 `$...$` 外面。常见问题模式：

| 问题模式 | 修复方法 |
|----------|---------|
| `$math$ $中文$`（碎片） | 合并为 `$math$ 中文` |
| `$math$，中文`（中文逗号在 `$` 内） | 将逗号移到 `$` 外 |
| `\text{中文}` 在 `$$...$$` 内 | 合法，验证脚本会跳过 |

### 步骤 9：通过 Docker 编译为 PDF

#### 9.1：检查 Docker

```bash
docker --version
```

#### 9.2：拉取镜像

```bash
docker pull texlive/texlive:latest
```

#### 9.3：编译（挂载 build/ 目录）

```bash
# Windows PowerShell
$BUILD_DIR = "C:\Users\user\papers\arXiv_<paper_id>\build"

# 第一轮编译
docker run --rm `
  -v "${BUILD_DIR}:/workspace" `
  -w /workspace `
  texlive/texlive:latest `
  xelatex -interaction=nonstopmode -file-line-error <main_name>_zh.tex

# 第二轮编译（解析交叉引用）
docker run --rm `
  -v "${BUILD_DIR}:/workspace" `
  -w /workspace `
  texlive/texlive:latest `
  xelatex -interaction=nonstopmode <main_name>_zh.tex

# 将 PDF 复制到根目录
Copy-Item -Force "${BUILD_DIR}\<main_name>_zh.pdf" "C:\Users\user\papers\arXiv_<paper_id>\"
```

> **注意：** 使用 `xelatex -interaction=nonstopmode` 而非 `latexmk`，避免字体警告导致编译中断。

#### 9.4：处理编译错误

| 错误 | 修复 |
|------|-----|
| `Missing character in font` | 中文字符在 `$...$` 内——运行 validate.py 检测并修复 |
| `! Undefined control sequence` | LaTeX 命令被破坏——检查报错行 |
| `! Missing $ inserted` | 数学定界符不配对——检查 `$`、`$$` 配对 |
| `! Font ... not found` | 确保已添加 ctex + setCJKmainfont |
| `! File xxx not found` | 确保源文件在 source/ 中 |

### 步骤 10：交付结果

1. 根目录下的 `.pdf` 文件路径
2. 汇总翻译内容（节数、页数等）

## 经验总结

### 已遇到的问题及解决方案

| # | 问题 | 原因 | 解决方案 |
|---|------|------|---------|
| 1 | **中文字符在 `$...$` 数学模式内** | subagent 翻译时将中文标点/汉字放入数学环境 | 验证脚本检测 + 手动修复碎片 |
| 2 | **`\xleftarrow{\$}` 中的 `\$` 被误识别** | `\$` 是转义美元符，不是数学定界符 | 验证脚本跳过 `\$` |
| 3 | **`\text{}` 内的中文被误报** | `\text{}` 内允许中文 | 验证脚本追踪 brace_depth 跳过 `\text{}` |
| 4 | **修复脚本产生 `$中文$` 碎片** | 简单拆分策略将中文拆成独立 `$...$` | 合并脚本 + 手动修复残留碎片 |
| 5 | **Fandol 字体缺少汉字** | 默认 Fandol 字符集不完整 | 改用 `LXGW WenKai GB Lite`（霞鹜文楷） |
| 6 | **`latexmk` 因字体警告中断** | `latexmk` 将字体缺失视为错误 | 改用 `xelatex -interaction=nonstopmode` |
| 7 | **PowerShell heredoc 转义失败** | PowerShell 不支持 `<<'EOF'` 语法 | 所有 Python 脚本先写 `.py` 文件再执行 |
| 8 | **花括号不匹配** | subagent 意外添加/删除 `{}` | 合并后检查 |
| 9 | **目录结构混乱** | 所有文件放在根目录 | 按 `source/`、`chunks/`、`scripts/`、`build/` 分类 |

### 关键最佳实践

1. **脚本文件化**：所有 Python 脚本（拆分、合并、验证、修复）都先写入 `.py` 文件再执行
2. **挂载 `build/` 目录**：Docker 只挂载 `build/`，保持容器工作目录干净
3. **编译后复制 PDF**：`build/*.pdf` → 根目录，根目录只保留最终 PDF
4. **验证脚本智能化**：跳过 `\$` 和 `\text{}` 内的中文，减少误报
5. **两轮编译**：第一轮生成 PDF，第二轮解析交叉引用和目录

## 错误处理

| 问题 | 解决方案 |
|------|---------|
| 下载失败 | 尝试 `/e-print/` 和 `/src/` 两种 URL |
| 非 tar/gz 格式 | 用 `gunzip` 而非 `tar` |
| 多个 .tex 文件 | 找包含 `\documentclass` 的最大文件 |
| `Missing character in font` | 中文字符在 `$...$` 内——运行 validate.py |
| `! Font ... not found` | 确保已添加 ctex + setCJKmainfont |
| 编译中断 | 使用 `-interaction=nonstopmode` 强制继续 |
| Docker 不可用 | 安装 Docker Desktop |
| 镜像拉取失败 | 检查网络，手动 pull |
| 图片/文件缺失 | 确保所有源文件在 `source/` 中 |
