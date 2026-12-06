# 📄 EasierPS & EasierSoP

[English](README.md) | 简体中文

这套 LaTeX 模板适合同时申请多所研究生院校的学生。写个人陈述（PS）或目的陈述（SoP）时，可以把通用段落放在一个文件里，再给每所学校单独写一节。修改通用段落后，各校版本重新编译即可。

![模板预览](docs/example.png)

## 选择模板

这两份模板都基于 EasyPS。

| 模板 | 文书类型 | 如何切换学校 |
| --- | --- | --- |
| [EasyPS](https://github.com/salfaris/EasyPS#usage) | 个人陈述（Personal Statement） | 在 `main.tex` 中选择学校，加载与校名匹配的文书文件。 |
| [EasierPS](easier_ps/main.tex) | 个人陈述（Personal Statement） | 保留通用段落，用 `\SetUniContentPath` 指定下一所学校的段落文件。 |
| [EasierSoP](easier_sop/main.tex) | 目的陈述（Statement of Purpose），附参考文献 | 同样分别指定通用段落和学校段落，参考文献用 `ref.bib` 管理。 |

## 使用方法

可以直接[在 Overleaf 中打开模板](https://www.overleaf.com/latex/templates/easierps-and-easiersop-personal-statement-and-statement-of-purpose-framework/fnxgsvqgpkgk)，也可以下载 ZIP 或克隆到本地。

```bash
git clone https://github.com/DaizeDong/Easier-PS-and-SoP.git
```

1. 打开 `easier_ps` 或 `easier_sop` 目录下的 `main.tex`，填写姓名、申请项目、学校名称和简称。
2. 编辑 `content/example_base.tex`，写下各校申请都要用的内容，例如研究经历。在 `content/example_uni.tex` 中写针对这所学校的内容，例如想合作的导师。申请下一所学校时，在 `main.tex` 里更新学校信息和 `\SetUniContentPath` 指向的文件，继续沿用 `\SetBaseContentPath` 指向的通用段落。
3. 如果要在 SoP 中引用论文，把 BibTeX 条目加入 `easier_sop/ref.bib`。在 Overleaf 中编译所选模板的 `main.tex`，或在本地模板目录运行 `latexmk -pdf main.tex` 生成 `main.pdf`。

两个模板目录里各有一份 `example.tex`。可以直接查看 [EasierSoP 示例 PDF](docs/example.pdf)。

## 致谢与许可

感谢 [AndyWeasley2004](https://github.com/AndyWeasley2004) 和 [atharv0goel](https://github.com/atharv0goel) 修复标题被截断的问题。项目采用 [BSD 3-Clause 许可证](LICENSE.md)。
