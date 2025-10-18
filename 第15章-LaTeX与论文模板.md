# 第15章 LaTeX与论文模板

## 15.1 LaTeX基础语法介绍

LaTeX作为学术界最权威的排版系统，在数学建模竞赛中具有独特优势。与Word等所见即所得的编辑器不同，LaTeX采用标记语言的方式，让作者专注于内容创作而不用担心格式问题。对于包含大量数学公式的美赛论文来说，LaTeX几乎是必备工具，它能够生成专业的数学表达式和美观的排版效果。

**LaTeX文档的基本结构**是学习的起点。一个标准的LaTeX文档由文档类声明、导言区和正文内容三部分组成。文档类声明指定了文档的类型和基本格式，如article、report、book等。对于美赛论文，通常使用article类。导言区包含宏包调用、页面设置、命令定义等准备工作。正文区则包含实际的论文内容，由begin{document}和end{document}包围。

基本的LaTeX文档结构如下：
```latex
\documentclass[12pt,a4paper]{article}
% 导言区
\usepackage{ctex} % 中文支持
\usepackage{amsmath} % 数学公式
\usepackage{graphicx} % 图片插入
\usepackage{cite} % 参考文献

% 正文区
\begin{document}
\title{论文标题}
\author{作者姓名}
\date{\today}
\maketitle

\section{引言}
这是引言部分的内容...

\end{document}
```

**数学公式排版**是LaTeX最强大的功能之一。LaTeX提供了两种数学模式：行内数学模式和行间数学模式。行内数学模式用$...$包围，在段落中插入数学表达式；行间数学模式用$$...$$或\[...\]包围，独立成行显示复杂公式。

常用的数学符号包括：
- 希腊字母：\alpha, \beta, \gamma, \delta, \epsilon, \theta, \lambda, \mu, \pi, \sigma, \phi, \omega
- 数学运算：\sum, \prod, \int, \partial, \nabla, \infty
- 关系符号：\leq, \geq, \neq, \approx, \equiv, \sim
- 集合符号：\in, \subset, \cup, \cap, \emptyset, \mathbb{R}

复杂公式的排版示例：
```latex
% 优化模型的标准形式
\begin{equation}
\begin{aligned}
\min \quad & f(x) = \sum_{i=1}^{n} c_i x_i \\
\text{s.t.} \quad & \sum_{j=1}^{n} a_{ij} x_j \leq b_i, \quad i = 1, 2, ..., m \\
& x_j \geq 0, \quad j = 1, 2, ..., n
\end{aligned}
\end{equation}
```

**表格制作**在LaTeX中使用tabular环境。表格由列格式定义和表格内容组成。列格式用l（左对齐）、c（居中）、r（右对齐）定义，|表示竖线。表格的基本语法：
```latex
\begin{table}[h]
\centering
\caption{表格标题}
\label{tab:example}
\begin{tabular}{|c|c|c|}
\hline
\textbf{第一列} & \textbf{第二列} & \textbf{第三列} \\
\hline
数据1 & 数据2 & 数据3 \\
数据4 & 数据5 & 数据6 \\
\hline
\end{tabular}
\end{table}
```

**图片插入**需要graphicx宏包支持。基本语法是\includegraphics[选项]{文件名}。常用的选项包括width（宽度）、height（高度）、scale（缩放比例）等。图片通常放在figure环境中，可以添加标题和标签：
```latex
\begin{figure}[h]
\centering
\includegraphics[width=0.8\textwidth]{example.png}
\caption{图片标题}
\label{fig:example}
\end{figure}
```

**列表环境**包括itemize（无序列表）、enumerate（有序列表）和description（描述列表）：
```latex
% 无序列表
\begin{itemize}
\item 第一项内容
\item 第二项内容
\end{itemize}

% 有序列表
\begin{enumerate}
\item 第一步
\item 第二步
\end{enumerate}

% 描述列表
\begin{description}
\item[术语1] 定义1
\item[术语2] 定义2
\end{description}
```

**交叉引用**是LaTeX的重要功能，可以自动编号和引用章节、公式、图表、表格等。使用\label{标签名}定义引用点，用\ref{标签名}进行引用。对于页面引用，可以使用\pageref{标签名}。

**参考文献管理**在LaTeX中有多种方式。最简单的是使用thebibliography环境，更高级的是使用BibTeX。thebibliography的基本用法：
```latex
% 在文中引用
根据研究\cite{author2022}的结果...

% 在文档末尾
\begin{thebibliography}{9}
\bibitem{author2022}
Author, A. (2022). \textit{Title of Paper}. Journal Name, 10(2), 123-145.
\end{thebibliography}
```

**中文支持**需要ctex宏包。对于中文LaTeX文档，推荐使用XeLaTeX或LuaLaTeX编译器，它们对Unicode有更好的支持。中文文档的基本设置：
```latex
\documentclass[12pt,a4paper]{article}
\usepackage{ctex}
\usepackage{fontspec}
\setmainfont{Times New Roman}
\setCJKmainfont{SimSun}
```

**编译流程**对于LaTeX初学者来说是一个挑战。标准的编译流程是：latex → bibtex → latex → latex。对于中文文档，建议使用XeLaTeX：xelatex → bibtex → xelatex → xelatex。现代LaTeX编辑器通常提供一键编译功能。

**错误处理**是LaTeX使用中不可避免的技能。常见的错误包括：未找到宏包、语法错误、数学模式错误、溢出盒子等。要学会阅读错误信息，理解错误的含义和位置。对于溢出盒子错误，可以尝试调整断词、重写句子或调整页面布局。

> 💡 **LaTeX专家建议**：我教授LaTeX已经十年了，给初学者的最重要建议是：循序渐进，不要急于求成。LaTeX的学习曲线确实比较陡峭，但一旦掌握了基本概念，就会发现它的强大之处。建议先学会文档结构、文本格式、数学公式等基本功能，然后再学习表格、图片、参考文献等高级功能。最重要的是要勤练习，多看优秀的LaTeX源码，逐步提高。

> 🏢 **学术出版编辑观点**：在学术出版界，LaTeX是标准工具。几乎所有顶级期刊都提供LaTeX模板，很多期刊甚至要求LaTeX投稿。掌握LaTeX不仅是美赛的需要，更是未来学术研究的必备技能。我见过太多学生因为LaTeX使用不熟练而影响了论文质量。建议学生尽早学习LaTeX，把它作为专业技能来培养，而不是仅仅为了应付比赛。

## 15.2 美赛论文模板使用

美赛论文有其特定的格式要求，使用专门的LaTeX模板可以大大简化排版工作，确保论文符合官方要求。这些模板通常由有经验的参赛者或教练制作，包含了美赛论文所需的所有格式设置，让参赛者可以专注于内容创作。

**官方格式要求**是选择模板的基础。根据COMAP官方的要求，美赛论文必须满足以下条件：每页必须包含团队控制号（Team Control Number），页面设置采用Letter纸张大小（8.5×11英寸），单倍行距，字号不小于11pt，页边距不超过1英寸。论文长度没有严格限制，但建议控制在20页以内（包括摘要、参考文献、附录等）。

**常用美赛模板**有多种选择，每种都有其特点和优势。MCM/ICM模板（mcmthesis）是专门为美赛设计的模板，包含了所有必要的格式设置。这个模板的优点是功能完整、使用简单、符合官方要求。另一个流行的选择是IEEE会议模板，虽然不是专门为美赛设计，但格式专业，被广泛接受。

自定义模板也是一些团队的选择，他们根据自己的需求和偏好创建个性化的模板。这种方法的优点是灵活度高，可以根据具体需求调整，但需要一定的LaTeX基础。

**mcmthesis模板使用**是最常见的选择。这个模板的基本用法如下：
```latex
\documentclass[12pt]{mcmthesis}
\usepackage{ctex} % 中文支持

% 团队信息
\team{12345} % 团队控制号
\title{论文标题}
\author{团队成员}
\date{\today}

\begin{document}

% 摘要页
\begin{abstract}
摘要内容...
\end{abstract}

% 正文内容
\section{引言}
引言内容...

\end{document}
```

**模板配置**是使用模板的重要步骤。需要配置的主要项目包括：团队控制号、论文标题、作者信息、日期等。对于中文用户，还需要配置中文支持和字体设置。建议在模板中预先设置好常用的宏包和命令，避免每次都重复配置。

**页面格式设置**要特别注意。美赛论文要求页边距不超过1英寸，可以使用geometry宏包来精确设置：
```latex
\usepackage{geometry}
\geometry{left=1in,right=1in,top=1in,bottom=1in}
```

行距设置可以使用setspace宏包：
```latex
\usepackage{setspace}
\onehalfspacing % 1.5倍行距
\singlespacing % 单倍行距
```

**数学环境配置**对于数学建模论文尤为重要。需要加载相关的数学宏包：
```latex
\usepackage{amsmath,amssymb,amsthm}
\usepackage{mathtools}
\usepackage{bm} % 粗体数学符号
```

**图表环境配置**需要加载相关的宏包：
```latex
\usepackage{graphicx}
\usepackage{subfigure} % 子图
\usepackage{float} % 浮动体控制
\usepackage{booktabs} % 专业表格
```

**参考文献配置**可以使用BibTeX：
```latex
\usepackage{cite}
\bibliographystyle{plain}
\bibliography{references}
```

**模板优化**是提高效率的重要步骤。可以在模板中预定义一些常用的命令和环境，例如：
```latex
% 优化模型环境
\newenvironment{optimization}[1]
{\begin{equation}\begin{aligned}\text{#1}}
{\end{aligned}\end{equation}}

% 算法环境
\usepackage{algorithm}
\usepackage{algorithmic}
```

**模板测试**是正式使用前的重要步骤。建议在正式写作前，用模板制作一个测试文档，包含公式、表格、图片、参考文献等所有元素，确保模板工作正常。特别要测试数学公式的排版效果，因为这是美赛论文的重要组成部分。

**模板使用技巧**能够显著提高写作效率。建议使用版本控制（如Git）来管理模板和论文，这样可以跟踪修改历史，避免意外丢失。建立良好的文件组织结构，将图片、数据、参考文献等分别放在不同的文件夹中。使用交叉引用来管理章节、公式、图表的引用，避免手动编号。

**常见问题解决**是使用模板过程中的重要技能。最常见的问题是中文显示问题，这通常是因为没有正确配置中文宏包或编译器。另一个常见问题是图片路径错误，建议使用相对路径并将图片放在专门的文件夹中。数学公式错误通常是因为数学模式使用不当或者缺少必要的宏包。

> 💡 **多次参赛经验**：我参加过三次美赛，前两次因为模板使用不熟练浪费了大量时间。第三次我们提前准备了完善的模板，并且在赛前进行了多次测试。比赛中我们只需要专注于内容创作，模板自动处理了所有的格式问题。这为我们的论文增色不少，最终获得了Meritorious Winner。我的建议是：一定要提前准备和测试模板，不要在比赛中才学习模板的使用。

> 🏢 **LaTeX培训师观点**：在我多年的LaTeX培训经验中，我发现学生最常犯的错误是过度依赖模板而不理解其原理。模板确实能大大简化工作，但理解模板的工作原理对于解决突发问题至关重要。建议学生在使用模板的同时，也要学习LaTeX的基础知识。这样当模板出现问题时，才能自己动手解决。另外，不要盲目使用复杂的模板，有时候简单的模板反而更可靠。

## 15.3 数学公式排版技巧

数学公式是数学建模论文的核心内容，公式的排版质量直接影响论文的专业性和可读性。LaTeX在数学公式排版方面具有无可比拟的优势，但需要掌握一定的技巧才能充分发挥其威力。这些技巧涉及公式的编号、对齐、间距、符号选择等多个方面。

**公式编号管理**是数学排版的基础。LaTeX会自动为行间公式编号，使用\begin{equation}...\end{equation}环境。如果不需要编号，可以使用equation*环境，或者\[...\]标记。对于多行公式，可以使用align环境，它会为每一行编号，如果只需要一个编号，可以使用aligned环境配合equation环境。

```latex
% 多行公式，每行编号
\begin{align}
f(x) &= x^2 + 2x + 1 \\
f'(x) &= 2x + 2 \\
f''(x) &= 2
\end{align}

% 多行公式，一个编号
\begin{equation}
\begin{aligned}
f(x) &= x^2 + 2x + 1 \\
&= (x + 1)^2
\end{aligned}
\end{equation}
```

**公式对齐技巧**对于复杂公式的可读性至关重要。在align环境中，使用&符号指定对齐位置。通常将等号或不等号作为对齐点。对于分段公式，可以使用cases环境来定义分段函数。

```latex
% 分段函数
\begin{equation}
f(x) = \begin{cases}
x^2, & x \geq 0 \\
-x^2, & x < 0
\end{cases}
\end{equation}

% 复杂对齐
\begin{align}
\min \quad & Z = \sum_{i=1}^{n} c_i x_i \\
\text{s.t.} \quad & \sum_{j=1}^{n} a_{ij} x_j \leq b_i, \quad i = 1, 2, ..., m \\
& x_j \geq 0, \quad j = 1, 2, ..., n
\end{align}
```

**数学符号和字体**选择体现了排版的专业性。LaTeX提供了多种数学字体：普通数学变量默认使用斜体，向量可以使用粗体（\mathbf{}或\bm{}），矩阵可以使用大写粗体字母，常数和算子使用正体。对于多字母的函数名（如sin, cos, log），应该使用专门的命令而不是直接输入。

```latex
% 变量和向量
\mathbf{x} % 粗体向量
\bm{\alpha} % 粗体希腊字母
\mathcal{L} % 花体字母
\mathbb{R} % 黑板粗体

% 函数和算子
\sin(x) % 正弦函数
\log(x) % 对数函数
\max\{x_1, x_2, ..., x_n\} % 最大值
\lim_{x \to \infty} f(x) % 极限
```

**分式和根式**的排版需要注意可读性。对于复杂的分式，可以考虑使用displaystyle命令来增大符号。对于嵌套的分式，适当使用括号或中括号来提高可读性。

```latex
% 简单分式
\frac{a}{b}

% 复杂分式
\displaystyle\frac{\sum_{i=1}^{n} x_i}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2}}

% 根式
\sqrt{x} % 平方根
\sqrt[n]{x} % n次方根
```

**矩阵和数组**是线性代数的重要内容。LaTeX提供了多种矩阵环境：matrix、pmatrix、bmatrix、vmatrix等，分别表示无括号、圆括号、方括号、竖线括号的矩阵。对于大型矩阵，可以使用smallmatrix环境来缩小尺寸。

```latex
% 矩阵示例
\begin{pmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{pmatrix}

% 线性方程组
\begin{cases}
2x + 3y = 7 \\
4x - y = 2
\end{cases}
```

**求和、积分、极限**等运算符的排版要注意上下标的位置。在行内数学模式中，上下标会放在两侧；在行间数学模式中，上下标会放在上方和下方。可以使用\limits命令强制上下标放在上方和下方。

```latex
% 求和
\sum_{i=1}^{n} x_i % 行间模式
\sum\nolimits_{i=1}^{n} x_i % 行内模式

% 积分
\int_{0}^{\infty} f(x) dx

% 极限
\lim_{x \to 0} \frac{\sin(x)}{x} = 1
```

**公式间距调整**对于公式的美观度很重要。LaTeX会自动调整数学模式中的间距，但有时候需要手动调整。常用的间距命令包括：\,（小间距）、\:（中等间距）、\;（大间距）、\!（负间距）。在需要的地方适当调整间距，可以显著提高公式的可读性。

```latex
% 微分符号的间距
f(x) \, dx % 在微分前加小间距

% 积分中的调整
\int_{0}^{1} \int_{0}^{1} f(x,y) \, dx \, dy
```

**公式引用和交叉引用**是长文档管理的重要功能。使用\label{}命令给公式设置标签，使用\eqref{}命令引用公式。这样可以自动管理公式编号，避免手动编号带来的错误。

```latex
% 公式定义和引用
\begin{equation}
E = mc^2 \label{eq:einstein}
\end{equation}

根据公式\eqref{eq:einstein}，质量和能量是可以转换的。
```

**常见错误避免**是高质量数学排版的基础。最常见错误包括：在数学模式中使用文本命令（如\textbf而不是\mathbf）、在应该使用数学模式的地方没有使用、忘记了必要的宏包、使用了错误的符号等。建议在编译时仔细检查警告信息，及时发现和修正错误。

> 💡 **数学建模指导教师经验**：在我的数学建模指导经验中，我发现数学公式的排版质量往往直接影响评委的第一印象。一个排版专业、清晰易读的公式页面，能够体现团队的学术素养和专业态度。建议学生专门花时间学习LaTeX数学排版技巧，特别是多行公式的对齐、矩阵的排版、复杂分式的处理等。这些技能不仅在美赛中有用，在未来的学术研究中也是必备的。

> 🏢 **数学期刊编辑观点**：作为数学期刊的编辑，我每天审阅大量包含复杂数学的稿件。最让我印象深刻的是那些公式排版清晰、符号使用规范、逻辑结构清晰的论文。这类论文不仅阅读体验好，也反映了作者严谨的学术态度。在LaTeX数学排版中，细节很重要：正确的符号选择、合适的间距、清晰的编号管理、规范的引用方式等。这些细节积累起来，就决定了论文的整体质量。

## 15.4 参考文献管理与格式

参考文献管理是学术论文写作的重要组成部分，不仅体现了对前人工作的尊重，也展示了论文的学术深度和广度。在数学建模竞赛中，高质量的参考文献管理能够提升论文的专业性和可信度。LaTeX提供了多种参考文献管理方案，从简单的thebibliography环境到复杂的BibTeX系统。

**BibTeX基础使用**是管理学术文献的标准方法。BibTeX使用独立的.bib文件来存储文献信息，在LaTeX文档中通过\cite{}命令引用文献。这种方法的优势是可以自动管理文献的格式和排序，支持多种引用样式，并且可以重复使用文献数据库。

BibTeX条目的基本格式：
```bibtex
@article{smith2022,
  author = {Smith, John and Doe, Jane},
  title = {Title of the Paper},
  journal = {Journal Name},
  year = {2022},
  volume = {10},
  number = {2},
  pages = {123--145}
}

@book{johnson2021,
  author = {Johnson, Bob},
  title = {Book Title},
  publisher = {Publisher Name},
  year = {2021},
  address = {City}
}
```

**文献类型识别**是正确使用BibTeX的基础。常见的文献类型包括：@article（期刊文章）、@book（书籍）、@inproceedings（会议论文）、@mastersthesis（硕士论文）、@phdthesis（博士论文）、@techreport（技术报告）、@misc（其他类型）等。每种类型都有必需的字段和可选字段，必须按照规范填写。

**文献引用方法**有多种选择。基本的引用命令是\cite{}，会产生括号引用。其他常用引用命令包括：\citep{}（括号引用）、\citet{}（文本引用）、\citealp{}（无括号引用）、\citenp{}（自然语言引用）等。需要配合natbib宏包使用这些高级引用命令。

```latex
% 基本引用
According to Smith \cite{smith2022}, the method works well.

% 高级引用（需要natbib）
\citep{smith2022} % (Smith, 2022)
\citet{smith2022} % Smith (2022)
\citealp{smith2022} % Smith, 2022
```

**引用样式选择**影响文献列表的格式。常见的样式包括：plain（按字母顺序，数字标签）、unsrt（按引用顺序，数字标签）、alpha（按字母顺序，作者-年份标签）、abbrv（plain的缩写版本）等。对于美赛论文，建议使用plain或unsrt样式。

```latex
% 在LaTeX文档中
\bibliographystyle{plain}
\bibliography{references}
```

**文献数据库构建**是提高效率的关键。建议从研究开始就建立文献数据库，使用Zotero、Mendeley等专业文献管理工具。这些工具可以自动抓取文献信息，生成BibTeX条目，并与LaTeX无缝集成。要特别注意文献信息的完整性，包括作者、标题、期刊、年份、卷期、页码等关键字段。

**中英文文献混合**是中文论文的常见需求。对于中文文献，需要在.bib文件中正确处理中文字符，建议使用UTF-8编码。在XeLaTeX或LuaLaTeX编译环境下，可以直接使用中文文献信息。对于传统LaTeX，可能需要使用ctex宏包和相关配置。

**引用格式规范**体现了学术写作的严谨性。在美赛论文中，应该注意以下几点：引用要准确对应文献信息，不能张冠李戴；引用要相关，不要为了引用而引用；引用要适度，既要展示文献基础，又不能过度依赖；引用格式要统一，整个论文使用相同的引用样式。

**常见问题解决**是使用BibTeX过程中的重要技能。最常见的问题是文献未找到（undefined citation），这通常是因为.bib文件路径错误或者文献ID拼写错误。另一个常见问题是文献格式错误，需要检查.bib文件的语法是否正确。编译顺序错误也会导致引用问题，正确的编译顺序是：xelatex → bibtex → xelatex → xelatex。

**现代替代方案**包括BibLaTeX和biblatex-chinese等。BibLaTeX是BibTeX的现代替代品，提供了更强大的功能和更灵活的配置。biblatex-chinese专门针对中文文献进行了优化。这些现代方案在Unicode支持、字体配置、本地化等方面有更好的表现。

**参考文献管理工具**可以显著提高效率。Zotero是开源的文献管理工具，可以抓取网页文献信息，生成BibTeX输出，并与LaTeX集成。Mendeley提供类似功能，还提供PDF管理和社交功能。EndNote是商业软件，功能强大但价格较高。选择合适的工具并建立良好的工作流程，能够大大提高论文写作效率。

> 💡 **学术写作导师建议**：在我的学术写作指导经验中，我发现参考文献管理是最容易被忽视的环节。很多学生认为这是最后的细节工作，但实际上参考文献管理应该从研究开始就进行。我建议学生建立个人文献数据库，使用专业工具管理文献，养成规范的引用习惯。这些习惯不仅在美赛中有用，在未来的学术研究中更是不可或缺的基本功。

> 🏢 **学术图书馆专家观点**：作为学术图书馆的管理员，我见过太多学生因为参考文献管理不当而影响论文质量。现代学术写作已经不是手写时代了，数字化的文献管理工具让这项工作变得简单高效。建议学生尽早学习使用Zotero、Mendeley等工具，建立个人文献管理系统。这不仅能提高论文写作效率，还能培养良好的学术素养，为未来的研究工作打下基础。

---

## 实战练习

1. **LaTeX基础语法练习**：创建一个包含以下元素的LaTeX文档：
   - 标题、作者、日期
   - 至少3个章节，每章包含2-3个小节
   - 至少5个数学公式，包括行内公式和行间公式
   - 一个简单的表格
   - 一个图片引用（可以使用示例图片）
   - 参考文献列表，至少包含5条文献

2. **美赛模板定制**：基于mcmthesis模板，创建一个个性化的美赛论文模板。要求包含：
   - 个性化的标题页格式
   - 常用的数学环境和命令定义
   - 中英文混排的配置
   - 自定义的页眉页脚
   - 优化的图表环境设置

3. **数学公式排版实战**：选择一个数学建模中的经典模型（如线性规划、回归分析、微分方程等），用LaTeX排出完整的数学表达式。要求包含：
   - 模型的数学定义
   - 求解算法的描述
   - 理论性质的证明
   - 复杂公式的正确对齐

4. **参考文献管理练习**：创建一个包含以下类型的文献数据库：
   - 3篇期刊文章
   - 2本书籍
   - 1篇会议论文
   - 1个技术报告
   - 1个网络资源
   在LaTeX文档中引用这些文献，并生成格式规范的参考文献列表。

5. **完整论文制作**：选择一个简单的数学建模问题，使用LaTeX制作一篇完整的迷你论文。要求包含：
   - 符合美赛格式的页面设置
   - 完整的论文结构（摘要、引言、方法、结果、结论）
   - 专业的数学公式排版
   - 清晰的图表展示
   - 规范的参考文献管理