---
name: arxiv-latex-translator
description: "Downloads arXiv papers, extracts LaTeX source, and translates the full text into another language (default: Chinese). Use when the user wants to translate an arXiv paper, read a paper in another language, or understand a specific arXiv article."
---

# arXiv LaTeX 翻译器

将 arXiv 论文从 LaTeX 源码翻译为另一种语言，同时保留数学公式和文档结构。

## 工作流

### 步骤 1：获取 arXiv ID

向用户询问 arXiv 论文 ID（如 `2401.12345` 或 `arXiv:2401.12345`）。同时询问**目标语言**（默认为中文）。

### 步骤 2：下载 LaTeX 源码

在当前工作目录下创建 `arXiv_<paper_id>` 文件夹及子目录（PowerShell 需要逐个创建）：

```powershell
# PowerShell: 逐个创建目录（不支持 mkdir -p 多参数）
mkdir arXiv_<paper_id>\source
mkdir arXiv_<paper_id>\chunks
mkdir arXiv_<paper_id>\scripts
mkdir arXiv_<paper_id>\build

# 下载到 source/
cd arXiv_<paper_id>
curl -L -o source\source.tar.gz "https://arxiv.org/e-print/<paper_id>"
```

如果下载失败，尝试备选地址：
```powershell
curl -L -o source\source.tar.gz "https://arxiv.org/src/<paper_id>"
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

```powershell
cd arXiv_<paper_id>\source
tar -xzf source.tar.gz
cd ..
ls source\
```

如果不是 tar.gz 格式：
```powershell
cd source
gunzip source.tar.gz
cd ..
```

### 步骤 4：定位主 .tex 文件

```powershell
Select-String -Path "source\*.tex" -Pattern "\\documentclass"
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

```powershell
cd arXiv_<paper_id>
python scripts\split_chunks.py
```

### 步骤 6：通过 Subagent 并行翻译各块

为每个 chunk **同时启动一个通用 subagent**。所有 subagent 并发启动，无需等待。

#### Subagent 提示词模板

```
读取文件 <ARXIV_DIR>/chunks/chunk_NN.tex

你正在翻译一篇 LaTeX 学术论文的一个块。目标语言：<target_language>（默认：中文）

核心规则：
1. 绝对不要将任何中文字符（汉字、中文标点）放入 $...$ 或 $$...$$ 数学模式内部
   - 错误示例：$A \in \mathbb{Z}^{n\times m}$，其中 $m>n$  ← 中文在 $ 内
   - 正确示例：$A \in \mathbb{Z}^{n\times m}$，其中 $m>n$  ← 中文在 $ 外
   - \text{} 内部的中文允许：$\text{设 } x > 0$
2. 绝对不要翻译数学环境内的内容（$...$、$$...$$、equation、align、\[...\] 等）
3. 绝对不要翻译 LaTeX 命令名称（\command{...} 结构不变）
4. 绝对不要翻译：\cite{...}、\ref{...}、\label{...}、\eqref{...}
5. 绝对不要翻译 verbatim、lstlisting、minted、algorithmic 环境中的内容
   - **算法环境**：仅翻译 \caption{...}、\REQUIRE、\ENSURE、\STATE 等命令后的文本，保持命令和格式不变
6. 保持不变：\textbf、\textit、\emph、\underline 等格式化命令
7. 翻译以下命令中的文本：\section{...}、\subsection{...}、\caption{...}、
   \footnote{...}、\begin{abstract}...\end{abstract}
8. 保持不变：\author{...}、\affiliation{...}、\date{...}、\institute{...}
9. 保持图表/算法排版命令不变（\begin{figure}、\begin{table}、\begin{algorithm} 等）
   - **算法环境特殊要求**：\begin{algorithm}...\end{algorithm} 及 \begin{algorithmic}...\end{algorithmic} 的格式必须完全保持不变
   - 仅翻译 \caption{...}、\REQUIRE、\ENSURE、\STATE 等命令后的文本内容
   - 保持 \label{...}、\ref{...} 等引用命令不变
10. 保持注释（% ...）不变
11. 保持学术语气，保留专业术语（括号内附英文原文）
12. 仅输出翻译后的 LaTeX——不要解释，不要用 markdown 代码块包裹

结构完整性要求（最高优先级）：
13. **严格保持花括号 {} 配对平衡**——不要添加或删除任何 { 或 }
    - 原文中 `{\bf x}` 必须保持为 `{\bf x}`，不要改为 `\bf x`
    - 原文中 `{{B}}` 必须保持为 `{{B}}`，不要改为 `{B}`
    - 原文中 `{{\bf{0}}}` 必须保持为 `{{\bf{0}}}`，不要简化
14. **严格保持数学定界符 $ 和 $$ 配对平衡**——不要添加或删除任何 $ 或 $$
15. 如果原文中 $...$ 跨越了换行，翻译后必须在同一行内保持 $...$ 完整
16. **\underset、\stackrel 等命令中的中文文本**必须用 `\text{}` 包裹，例如：
    - 正确：`\underset{\text{引理 \ref{lem}}}{=}`
    - 错误：`\underset{\rm{引理 \ref{lem}}}{=}`
17. **\bf 系列命令必须保持花括号**：`\bf x` 必须写成 `{\bf x}`，`\bf y` 必须写成 `{\bf y}`，
    `\bf 0` 必须写成 `{\bf 0}`，`\bf a` 必须写成 `{\bf a}`，等等
18. **逐行翻译策略**：尽量保持与原文相同的行结构，不要合并或拆分行
19. **绝对不要修改 LaTeX 环境名称**——\begin{proposition} 不能改为 \begin{prop}，\begin{theorem} 不能改为 \begin{thm}，\begin{definition} 不能改为 \begin{defn}，等等。环境名称必须与原文完全一致
20. **绝对不要修改 LaTeX 命令的缩写形式**——如果原文使用 \begin{proposition}，翻译后也必须是 \begin{proposition}，不要"优化"为更短的名称

按照以上规则翻译该块的内容。
将翻译后的输出写入 <ARXIV_DIR>/chunks/chunk_NN_translated.tex
仅写入纯 LaTeX——不要用代码块包裹，不要写任何说明文字
```

**完成后验证：** 检查每个 `chunk_NN_translated.tex` 存在且非空。如有失败，单独重试该 chunk。

**翻译后预检（关键）：** 在合并之前，对每个翻译后的 chunk 运行快速花括号平衡检查：

```python
# scripts/check_braces.py
import os, glob

CHUNKS_DIR = "chunks"
for f in sorted(glob.glob(f"{CHUNKS_DIR}/chunk_*_translated.tex")):
    with open(f, "r", encoding="utf-8") as fh:
        content = fh.read()
    # 排除转义美元符 \$ 后再计数
    clean = content.replace('\\$', '')
    opens = clean.count('{')
    closes = clean.count('}')
    dollars = clean.count('$')
    status = "OK" if opens == closes and dollars % 2 == 0 else "FAIL"
    print(f"{os.path.basename(f)}: {status} ({{={opens}, }}={closes}, $={dollars})")
```

如果任何 chunk 检查失败，重新翻译该 chunk。

### 步骤 6.5：准备编译环境

在合并之前，将 source 目录中编译所需的辅助文件复制到 build 目录：

```powershell
# 创建 build 目录（如果不存在）
mkdir arXiv_<paper_id>\build -ErrorAction SilentlyContinue

# 复制所有编译所需的辅助文件
# 1. 自定义样式文件（.sty）
Copy-Item -Force "arXiv_<paper_id>\source\*.sty" "arXiv_<paper_id>\build\"

# 2. 参考文献文件（.bib）
Copy-Item -Force "arXiv_<paper_id>\source\*.bib" "arXiv_<paper_id>\build\"

# 3. 图片文件（如果有）
Copy-Item -Force "arXiv_<paper_id>\source\*.png" "arXiv_<paper_id>\build\" -ErrorAction SilentlyContinue
Copy-Item -Force "arXiv_<paper_id>\source\*.jpg" "arXiv_<paper_id>\build\" -ErrorAction SilentlyContinue
Copy-Item -Force "arXiv_<paper_id>\source\*.pdf" "arXiv_<paper_id>\build\" -ErrorAction SilentlyContinue
Copy-Item -Force "arXiv_<paper_id>\source\*.eps" "arXiv_<paper_id>\build\" -ErrorAction SilentlyContinue

# 4. 其他可能需要的文件（.bst, .cls 等）
Copy-Item -Force "arXiv_<paper_id>\source\*.bst" "arXiv_<paper_id>\build\" -ErrorAction SilentlyContinue
Copy-Item -Force "arXiv_<paper_id>\source\*.cls" "arXiv_<paper_id>\build\" -ErrorAction SilentlyContinue

# 列出 build 目录内容确认
ls arXiv_<paper_id>\build\
```

> **为什么提前复制：** 避免编译时出现 `! LaTeX Error: File xxx not found` 错误。所有编译依赖都应放在 `build/` 目录中。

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

```powershell
python scripts\merge_chunks.py
```

### 步骤 7.5：合并后批量修复

合并后、验证前，运行批量修复脚本处理已知的常见问题：

```python
# scripts/post_merge_fix.py
import re

TEX_FILE = "build/<main_name>_zh.tex"

with open(TEX_FILE, "r", encoding="utf-8") as f:
    content = f.read()

# 1. 修复 \bf x -> {\bf x}（所有字母和数字）
for letter in 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789':
    content = re.sub(rf'(?<!{{)\\bf {letter}(?!}})', rf'{{\\bf {letter}}}', content)

# 2. 修复 \bf x) -> {\bf x}) 等带标点的情况
for letter in 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789':
    content = re.sub(rf'(?<!{{)\\bf {letter}([,;)])', rf'{{\\bf {letter}}}\1', content)

# 3. 修复被错误缩写的环境名称（\begin{prop} -> \begin{proposition} 等）
ENV_FIXES = {
    r'\begin{prop}': r'\begin{proposition}',
    r'\end{prop}': r'\end{proposition}',
    r'\begin{thm}': r'\begin{theorem}',
    r'\end{thm}': r'\end{theorem}',
    r'\begin{lem}': r'\begin{lemma}',
    r'\end{lem}': r'\end{lemma}',
    r'\begin{cor}': r'\begin{corollary}',
    r'\end{cor}': r'\end{corollary}',
    r'\begin{defn}': r'\begin{definition}',
    r'\end{defn}': r'\end{definition}',
    r'\begin{rem}': r'\begin{remark}',
    r'\end{rem}': r'\end{remark}',
}
for old, new in ENV_FIXES.items():
    content = content.replace(old, new)

with open(TEX_FILE, "w", encoding="utf-8") as f:
    f.write(content)

print("批量修复完成")
```

```powershell
python scripts\post_merge_fix.py
```

### 步骤 8：验证输出

#### 8.1 花括号/美元符平衡检查

将检查脚本保存为 `scripts/check_balance.py` 并执行：

```python
import os

TEX_FILE = "build/<main_name>_zh.tex"  # 例如 build/sis_zh.tex

with open(TEX_FILE, "r", encoding="utf-8") as f:
    content = f.read()

# 排除转义美元符 \$ 后再计数（\$ 不是数学定界符）
clean = content.replace('\\$', '')
opens = clean.count('{')
closes = clean.count('}')
dollars = clean.count('$')

print(f"Braces: {{ = {opens}, }} = {closes}, balanced = {opens == closes}")
print(f"Dollars: {dollars}, even = {dollars % 2 == 0}")
if opens != closes:
    print(f"[WARN] Brace mismatch: difference = {opens - closes}")
if dollars % 2 != 0:
    print(f"[WARN] Odd number of $ signs: {dollars}")
```

#### 8.2 数学模式内中文检查

将验证脚本保存为 `scripts/validate.py` 并执行：

> **注意：** 验证脚本可能会误报算法环境中的 `\REQUIRE`、`\ENSURE`、`\STATE` 等命令后的中文文本。这些是合法的翻译内容，可以忽略误报。

```python
TEX_FILE = "build/<main_name>_zh.tex"

def is_cjk(c):
    cp = ord(c)
    return (0x4e00 <= cp <= 0x9fff) or (0x3000 <= cp <= 0x303f) or (0xff00 <= cp <= 0xffef)

with open(TEX_FILE, "r", encoding="utf-8") as f:
    lines = f.readlines()

issues = []
in_display_math = False
for lineno, line in enumerate(lines, 1):
    in_math = in_display_math
    brace_depth = 0
    i = 0
    while i < len(line):
        ch = line[i]
        # Skip escaped dollar sign \$
        if ch == '\\' and i + 1 < len(line) and line[i + 1] == '$':
            i += 2
            continue
        # Track \text{...} nesting
        if in_math and line[i:i + 6] == '\\text{':
            brace_depth += 1
            i += 6
            continue
        if in_math and brace_depth > 0:
            if ch == '}':
                brace_depth -= 1
            i += 1
            continue
        if ch == '$':
            if i + 1 < len(line) and line[i + 1] == '$':
                in_math = not in_math
                in_display_math = not in_display_math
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

```powershell
python scripts\check_balance.py
python scripts\validate.py
```

**如果发现问题**，直接编辑 `build/<main_name>_zh.tex`。常见问题模式：

| 问题模式 | 修复方法 |
|----------|---------|
| `$math$ $中文$`（碎片） | 合并为 `$math$ 中文` |
| `$math$，中文`（中文逗号在 `$` 内） | 将逗号移到 `$` 外 |
| `\text{中文}` 在 `$$...$$` 内 | 合法，验证脚本会跳过 |
| `$...` 跨行被切断 | 合并为一行 |
| `D_{\mathcal{L}+{\bf y}},\sigma}` 括号不匹配 | 检查原始源码的括号结构 |

### 步骤 9：通过 Docker 编译为 PDF

#### 9.1：检查 Docker

```powershell
docker --version
```

#### 9.2：拉取镜像

```powershell
docker pull texlive/texlive:latest
```

#### 9.3：确认编译环境

确认 `build/` 目录包含所有编译所需的文件（步骤 6.5 已复制）：

```powershell
# 检查 build 目录内容
ls arXiv_<paper_id>\build\

# 确认以下文件存在：
# - *.tex（翻译后的主文件）
# - *.sty（自定义样式文件）
# - *.bib（参考文献文件）
# - *.bst（参考文献样式，如果有）
# - 图片文件（如果有）
```

#### 9.4：编译（挂载 build/ 目录）

```powershell
$BUILD_DIR = "C:\Users\user\papers\arXiv_<paper_id>\build"

# 如果有参考文献，使用 BibTeX 处理：
# xelatex -> bibtex -> xelatex -> xelatex
docker run --rm `
  -v "${BUILD_DIR}:/workspace" `
  -w /workspace `
  texlive/texlive:latest `
  bash -c "xelatex -interaction=nonstopmode <main_name>_zh.tex && bibtex <main_name>_zh && xelatex -interaction=nonstopmode <main_name>_zh.tex && xelatex -interaction=nonstopmode <main_name>_zh.tex"

# 将 PDF 复制到根目录
Copy-Item -Force "${BUILD_DIR}\<main_name>_zh.pdf" "C:\Users\user\papers\arXiv_<paper_id>\"
```

> **注意：**
> - 使用 `xelatex -interaction=nonstopmode` 而非 `latexmk`，避免字体警告导致编译中断
> - 如果论文有参考文献（`ref.bib`），必须运行 `bibtex` 处理，否则参考文献会缺失
> - 如果没有参考文献，可以省略 `bibtex` 步骤，使用三次 `xelatex` 编译

#### 9.5：处理编译错误

| 错误 | 修复 |
|------|-----|
| `Missing character in font` | 中文字符在 `$...$` 内——运行 validate.py 检测并修复 |
| `! Undefined control sequence` | LaTeX 命令被破坏——检查报错行 |
| `! Missing $ inserted` | 数学定界符不配对——检查 `$`、`$$` 配对 |
| `! Extra }, or forgotten $` | 花括号不配对——用 check_balance.py 定位 |
| `! Font ... not found` | 确保已添加 ctex + setCJKmainfont |
| `! File xxx not found` | 确保源文件在 source/ 中 |
| `Display math should end with $$` | 某行以 `$$` 开头但以 `$` 结尾 |
| `\textfont 6 is undefined` | CJK 字体在数学模式中的已知警告，通常不影响输出 |
| `Environment prop undefined` | 翻译器将 `\begin{proposition}` 错误缩写为 `\begin{prop}`——运行 post_merge_fix.py 修复环境名称 |
| `Label(s) may have changed` | 交叉引用未完全解析——增加 xelatex 编译次数至 3 次 |
| `Missing character in font [lmroman]` | 中文字符渲染到非 CJK 字体——检查 ctex 配置，确保 `\setCJKmainfont` 正确 |

### 步骤 10：交付结果

1. 根目录下的 `.pdf` 文件路径
2. 汇总翻译内容（节数、页数等）

## 经验总结

### 已遇到的问题及解决方案

| # | 问题 | 原因 | 解决方案 |
|---|------|------|---------|
| 1 | **中文字符在 `$...$` 数学模式内** | subagent 翻译时将中文标点/汉字放入数学环境 | 验证脚本检测 + 手动修复碎片 |
| 2 | **`\xleftarrow{\$}` 中的 `\$` 被误识别** | `\$` 是转义美元符，不是数学定界符 | 验证脚本跳过 `\$`；编译器的 `\$` 警告通常不影响输出 |
| 3 | **`\text{}` 内的中文被误报** | `\text{}` 内允许中文 | 验证脚本追踪 brace_depth 跳过 `\text{}` |
| 4 | **修复脚本产生 `$中文$` 碎片** | 简单拆分策略将中文拆成独立 `$...$` | 合并脚本 + 手动修复残留碎片 |
| 5 | **Fandol 字体缺少汉字** | 默认 Fandol 字符集不完整 | 改用 `LXGW WenKai GB Lite`（霞鹜文楷） |
| 6 | **`latexmk` 因字体警告中断** | `latexmk` 将字体缺失视为错误 | 改用 `xelatex -interaction=nonstopmode` |
| 7 | **PowerShell heredoc 转义失败** | PowerShell 不支持 `<<'EOF'` 语法 | 所有 Python 脚本先写 `.py` 文件再执行 |
| 8 | **花括号不匹配** | subagent 意外添加/删除 `{}` | 合并后检查 + check_balance.py |
| 9 | **目录结构混乱** | 所有文件放在根目录 | 按 `source/`、`chunks/`、`scripts/`、`build/` 分类 |
| 10 | **`$...$` 表达式被换行切断** | subagent 输出时在 `$...$` 内部插入换行 | 合并后检查并修复为单行 |
| 11 | **`$$` display math 未正确闭合** | subagent 将 `$$...$$` 输出为 `$$...$` | 编译后会报错 `Display math should end with $$`，检查并修复 |
| 12 | **下标括号丢失（如 `D_{\mathcal{L}+{\bf y}},\sigma}`）** | subagent 丢失外层 `{}`，导致括号不匹配 | 与原始源码对比修复；check_balance.py 可检测 |
| 13 | **PowerShell 中 `$` 变量与 LaTeX `$` 冲突** | PowerShell 将 `$BUILD_DIR` 等变量展开 | 使用 `${BUILD_DIR}` 语法；Python 脚本中用 `chr(36)` 代替 `$` 字面量 |
| 14 | **`mkdir -p` 在 PowerShell 中不支持多参数** | PowerShell 的 `mkdir` 行为不同 | 逐个创建目录 |
| 15 | **验证脚本跨行 display math 状态丢失** | `$$` 可能跨行，导致后续行 math 状态错误 | validate.py 已修复：用 `in_display_math` 变量追踪跨行状态 |
| 16 | **`check_braces.py` 误计 `\$`** | `\$` 是转义美元符而非数学定界符，被误计为 `$` 导致奇数误报 | 在计数前用 `content.replace('\\$', '')` 排除转义美元符 |
| 17 | **翻译后行数变化导致逐行对比失效** | subagent 合并/拆分了行，行号无法一一对应 | 不依赖逐行对比，改为对比总花括号数和关键结构 |
| 18 | **`\bf x` 缺少花括号** | subagent 输出 `\bf x` 而非 `{\bf x}`，每处少 1 个 `{`，累积导致严重不平衡 | 在 subagent 提示词中明确要求 `{\bf x}`；合并后用正则 `re.sub(r'(?<!{)\\bf ([a-zA-Z0-9])(?!})', r'{\\bf \1}', content)` 批量修复 |
| 19 | **`{{B}}` 双花括号被简化** | 翻译后 `{{B}}` 变成 `{B}`，丢失 1 对花括号 | 提示词中强调双花括号结构必须保持；合并后对比原始 preamble 修复 |
| 20 | **`\underset` 内部中文在 `$` 内** | `\underset{\rm{...}}` 中的中文被放入数学模式 | 提示词中明确要求 `\underset` 中文本用 `\text{}` 包裹或放在 `$` 外 |
| 21 | **跨行 `$...$` 修复引入额外 `}`** | 手动合并跨行数学表达式时，原行的 `}` 残留产生不合并修复前先删除原行的残留 `}` |
| 22 | **算法环境格式被意外修改** | subagent 可能修改 `\begin{algorithm}...\end{algorithm}` 的结构 | 在提示词中明确要求仅翻译内容，保持算法环境格式不变；检查 `\REQUIRE`、`\ENSURE`、`\STATE` 等命令后的文本 |
| 23 | **环境名称被错误缩写（`\begin{prop}`）** | subagent 将 `\begin{proposition}` 缩写为 `\begin{prop}`，导致编译报错 `Environment prop undefined` | 在提示词中明确要求不修改环境名称；post_merge_fix.py 添加环境名称修复正则 |
| 24 | **交叉引用未完全解析** | 只运行了 2 次 xelatex，某些引用需要第 3 次编译 | 将编译次数从 2 次增加到 3 次 |
| 25 | **中文字符渲染到 lmroman 字体** | ctex 字体配置未完全覆盖所有上下文 | 确保 `\setCJKmainfont` 正确；部分场景（如 abstract）可能需要额外字体配置 |
| 26 | **`\pdfoutput=1` 导致 XeTeX 编译失败** | `\pdfoutput` 是 pdfTeX 专用命令，XeTeX 不支持 | 在翻译后的 tex 文件中注释掉或删除 `\pdfoutput=1` |
| 27 | **缺少自定义 `.sty` 文件** | 源码包含作者自定义的样式文件（如 `odonnell.sty`），编译时找不到 | 将 `source/` 目录中的 `.sty` 文件复制到 `build/` 目录 |
| 28 | **chunk 翻译不完整导致花括号严重不平衡** | subagent 可能因文件过大而截断翻译，导致大量花括号丢失 | 检查翻译后文件大小是否与原始文件相当；若差异过大则重新翻译 |
| 29 | **`\Cref{...}$中文` 中文字符被错误放入数学模式** | subagent 在 `\Cref` 命令后错误放置 `$`，导致后续中文被当作数学内容 | 手动修复：将 `$` 移到中文字符之后，如 `\Cref{...}中文` 而非 `\Cref{...}$中文$` |
| 30 | **参考文献缺失** | 未将 `ref.bib` 复制到 build 目录，或未运行 BibTeX | 编译前将 `source/ref.bib` 复制到 `build/`；使用 `bibtex` 命令处理参考文献 |

### 关键最佳实践

1. **脚本文件化**：所有 Python 脚本（拆分、合并、验证、修复）都先写入 `.py` 文件再执行
2. **挂载 `build/` 目录**：Docker 只挂载 `build/`，保持容器工作目录干净
3. **编译后复制 PDF**：`build/*.pdf` → 根目录，根目录只保留最终 PDF
4. **验证脚本智能化**：跳过 `\$` 和 `\text{}` 内的中文，减少误报
5. **三轮编译合并**：第一轮生成 PDF，第二轮解析交叉引用和目录，第三轮确保稳定，合并为一次 Docker 运行减少开销
6. **翻译后预检**：合并前对每个 chunk 做花括号/美元符平衡检查
7. **编译错误定位**：用 `-file-line-error` 获取精确行号，用 Python 脚本按行号修复
8. **PowerShell 转义规则**：避免在 bash 命令中嵌入 Python 代码；始终写 `.py` 文件再执行
9. **与原始源码对比**：遇到括号不匹配时，先查原始源码确认正确结构再修复
10. **合并后统一修复**：chunk 级别的花括号差异可能在合并后抵消，优先在合并后的完整文件上修复
11. **`\bf` 系列命令批量修复**：合并后用正则批量修复所有 `\bf x` → `{\bf x}` 模式
12. **重试仍不平衡时的策略**：若同一 chunk 重试 2 次仍不平衡，直接在合并后的文件上用 Python 脚本统一修复，避免无限重试
13. **环境名称不可修改**：`\begin{proposition}` 不能改为 `\begin{prop}`，提示词中必须明确强调；post_merge_fix.py 提供兜底修复
14. **编译前准备辅助文件**：将 `source/` 中的 `.sty` 和 `.bib` 文件复制到 `build/`，确保编译能找到所有依赖
15. **参考文献处理**：如果有 `ref.bib`，必须在编译流程中加入 `bibtex` 步骤，否则参考文献会缺失
16. **`\pdfoutput` 兼容性**：arXiv 源码可能包含 `\pdfoutput=1`，XeTeX 不支持——翻译后需注释掉

## 错误处理

| 问题 | 解决方案 |
|------|---------|
| 下载失败 | 尝试 `/e-print/` 和 `/src/` 两种 URL |
| 非 tar/gz 格式 | 用 `gunzip` 而非 `tar` |
| 多个 .tex 文件 | 找包含 `\documentclass` 的最大文件 |
| `Missing character in font` | 中文字符在 `$...$` 内——运行 validate.py |
| `! Font ... not found` | 确保已添加 ctex + setCJKmainfont |
| `! Extra }, or forgotten $` | 花括号不配对——运行 check_balance.py |
| 编译中断 | 使用 `-interaction=nonstopmode` 强制继续 |
| Docker 不可用 | 安装 Docker Desktop |
| 镜像拉取失败 | 检查网络，手动 pull |
| 图片/文件缺失 | 确保所有源文件在 `source/` 中 |
| subagent 翻译失败 | 单独重试该 chunk，检查文件是否非空 |
| 花括号/美元符不平衡 | 运行 check_balance.py 定位，与原始源码对比修复 |
| `\bf x` 缺少花括号 | 用正则批量修复：`re.sub(r'(?<!{)\\bf ([a-zA-Z0-9])(?!})', r'{\\bf \1}', content)` |
| `\underset` 内部中文在 `$` 内 | 将中文部分用 `\text{}` 包裹，确保在数学模式中合法 |
| 翻译后行数变化 | 不依赖逐行对比，改为对比总数和关键结构；在合并后统一修复 |
| chunk 重试 2 次仍不平衡 | 放弃重试，在合并后的完整文件上用 Python 脚本统一修复 |
| 算法环境格式被修改 | 检查 `\begin{algorithm}...\end{algorithm}` 和 `\begin{algorithmic}...\end{algorithmic}` 是否完整；与原始源码对比修复 |
| `Environment xxx undefined` | 翻译器将环境名称错误缩写（如 `\begin{prop}`）——运行 post_merge_fix.py 修复，或手动还原为原始环境名 |
| 交叉引用未解析 | 增加 xelatex 编译次数至 3 次；检查 `.aux` 文件是否正确生成 |
| 中文字符渲染到 lmroman | ctex 字体配置问题——确保 `\setCJKmainfont` 正确；检查是否有字体 fallback 配置 |
| `! Undefined control sequence \pdfoutput` | `\pdfoutput` 是 pdfTeX 命令，XeTeX 不支持——注释掉或删除该行 |
| `! LaTeX Error: File xxx.sty not found` | 源码包含自定义样式文件——将 `source/*.sty` 复制到 `build/` |
| 参考文献显示为 `[?]` | 未运行 BibTeX——将 `ref.bib` 复制到 `build/` 并运行 `bibtex` |
| chunk 翻译后文件过小 | subagent 翻译不完整——检查文件大小，必要时重新翻译 |
