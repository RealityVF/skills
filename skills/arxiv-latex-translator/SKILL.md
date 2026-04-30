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
> └── build/              ← 编译中间文件（.log, .aux, .tex 等）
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

### 步骤 5：分析 LaTeX 结构并拆分为块

按顶层 `\section` 边界拆分。将以下脚本保存为 `scripts/split_chunks.py`：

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

为每个 chunk **同时启动一个通用 subagent**。翻译规则：

```
你正在翻译一篇 LaTeX 学术论文的一个块。

目标语言：<target_language>（默认：中文）

⚠️ 核心规则：
1. 绝对不要将任何中文字符（汉字、中文标点）放入 $...$ 或 $$...$$ 数学模式内部
2. 绝对不要翻译数学环境内部的内容
3. 绝对不要翻译 LaTeX 命令名称：保持 \command{...} 结构不变
4. 绝对不要翻译：\cite{...}、\ref{...}、\label{...}、\eqref{...}
5. 绝对不要翻译 verbatim、lstlisting、minted 环境中的内容
6. 保持不变：\textbf、\textit、\emph、\underline 等格式化命令
7. 翻译 \section{...}、\caption{...}、\footnote{...}、abstract 中的文本
8. 保持不变：\author{...}、\affiliation{...}、\date{...}
9. 保持图表排版命令不变
10. 保持注释（% ...）不变
11. 保持学术语气，保留专业术语（括号内附英文原文）
12. 仅输出翻译后的 LaTeX——不要解释，不要用 markdown 代码块包裹
```

对每个 chunk 启动 subagent：

```
读取文件 <ARXIV_DIR>/chunks/chunk_NN.tex

[上述翻译规则]

按照以上规则翻译该块的内容。
⚠️ 特别注意：翻译后的中文文本必须放在 $...$ 数学模式外面！

将翻译后的输出写入 <ARXIV_DIR>/chunks/chunk_NN_translated.tex

输出规则：
- 仅写入纯 LaTeX——不要用代码块包裹，不要写任何说明文字
- 保留原始文件的所有换行和缩进
- 如果块内容很长，按逻辑分段翻译，但输出完整的翻译结果
```

**所有 subagent 同时并发启动**。完成后验证每个 `chunk_NN_translated.tex` 非空。

### 步骤 7：合并翻译后的块

将以下脚本保存为 `scripts/merge_chunks.py`：

```python
import os, glob

CHUNKS_DIR = "chunks"
BUILD_DIR = "build"
OUTPUT_TEX = f"{BUILD_DIR}/<main_name>_zh.tex"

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

# 添加中文支持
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

将以下脚本保存为 `scripts/validate.py` 并执行：

```python
import re

TEX_FILE = "build/<main_name>_zh.tex"

def is_cjk(c):
    cp = ord(c)
    return (0x4e00 <= cp <= 0x9fff) or (0x3000 <= cp <= 0x303f) or (0xff00 <= cp <= 0xffef)

with open(TEX_FILE, "r", encoding="utf-8") as f:
    lines = f.readlines()

issues = []
for lineno, line in enumerate(lines, 1):
    in_math = False
    for ch in line:
        if ch == '$':
            in_math = not in_math
        elif in_math and is_cjk(ch):
            issues.append(f"行 {lineno}: 数学模式内发现中文字符 '{ch}'")
            break

if issues:
    print(f"⚠️ 发现 {len(issues)} 个问题：")
    for issue in issues:
        print(f"  {issue}")
else:
    print("✅ 验证通过")
```

如果发现问题，直接编辑 `build/<main_name>_zh.tex` 将中文字符移到 `$...$` 外面。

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

检查 `build/*.log`：

| 错误 | 修复 |
|------|-----|
| `Missing character in font` | 中文字符在 `$...$` 内——运行 validate.py 检测并修复 |
| `! Undefined control sequence` | LaTeX 命令被破坏——检查报错行 |
| `! Missing $ inserted` | 数学定界符不配对 |
| `! Font ... not found` | 确保已添加 ctex + setCJKmainfont |
| `! File xxx not found` | 确保源文件在 source/ 中 |

### 步骤 10：交付结果

1. 根目录下的 `.pdf` 文件路径
2. 汇总翻译内容（节数、页数等）

## 使用技巧

- **脚本文件化**：所有 Python 脚本先写入 `.py` 文件再执行，避免 PowerShell heredoc 转义问题
- **中文字体**：`LXGW WenKai GB Lite`（霞鹜文楷）在 texlive Docker 镜像中可用
- **编译策略**：`xelatex -interaction=nonstopmode` 强制继续编译
- **两轮编译**：第一轮生成 PDF，第二轮解析交叉引用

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
