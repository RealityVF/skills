# arXiv LaTeX 翻译器

在windows环境中，将 arXiv 论文从 LaTeX 源码翻译为另一种语言（默认为中文），同时保留数学公式和文档结构。

## 工作流程

```
1. 获取 arXiv ID                                           
2. 下载 LaTeX 源码                                         
3. 解压并定位主 .tex 文件                                  
4. 按 section 拆分为块                                     
5. 并行翻译各块（通过 subagent）                           
6. 合并翻译后的块                                          
7. 批量修复常见问题                                        
8. 验证输出（花括号/美元符平衡、数学模式内中文检查）        
9. 通过 Docker 编译为 PDF                                  
10. 交付最终翻译后的 PDF                                    
```

## 使用方法

### 快速开始

```bash
npx skills add RealityVF/skills
```

### 前置要求

- **Docker Desktop**：用于编译 LaTeX 为 PDF（使用`texlive/texlive:latest`）
- **Python 3.6+**：用于运行拆分、合并、验证脚本
- **curl**：用于下载 arXiv 源码

### 示例

```
/arxiv-latex-translator 翻译arXiv：2401.12345
```

## 目录结构

翻译过程中会创建以下目录结构：

```
arXiv_<paper_id>/
├── <paper>_zh.pdf      ← 最终 PDF（根目录只保留此文件）
├── source/             ← 原始源码（.tar.gz + 解压文件）
├── chunks/             ← 翻译块（原始 + 翻译后）
├── scripts/            ← 修复/验证脚本
└── build/              ← 编译文件（.tex + .pdf + .log）
```



## 参考资料

 [I Create an Agent Skills to Translate arXiv Paper](https://yrom.net/blog/2026/02/05/i-create-an-agent-skills-to-translate-arxiv-paper/)
