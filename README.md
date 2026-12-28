# Python 笔记

这份仓库收录了我在北京大学 **Python 程序设计与数据科学导论** 课程中的学习笔记，以及 PyTorch 和 Transformer 专题笔记。课程由 **胡俊峰** 老师讲授，修读时间为 2023 年春季学期。

主要内容保存在 [笔记.ipynb](笔记.ipynb)、[PyTorch笔记.ipynb](PyTorch笔记.ipynb) 和 [Transformer笔记.ipynb](Transformer笔记.ipynb)。可以直接在 GitHub 上预览，也可以下载后使用 Jupyter Notebook 或 JupyterLab 阅读和运行代码。

## 笔记内容

1. **Python 基础**：基础数据类型、循环与分支、序列类型。
2. **函数与函数式编程**：函数、闭包、装饰器、高阶函数。
3. **文件、模块与面向对象编程**：文件操作、模块、类与继承；另涉及对象拷贝、引用及设计模式。
4. **文本处理**：正则表达式与中文分词。
5. **并发与网络编程**：进程、线程、协程、Socket。
6. **pandas 数据分析**：Series、DataFrame、MultiIndex、merge、groupby，以及索引与数据聚合。
7. **NumPy 数组计算**：ndarray、数组运算与广播、通用函数（ufunc）、矩阵和向量乘法、索引与切片、线性代数、聚合函数，以及数组文件的保存与读取。
8. **PyTorch 基础**：Tensor 运算与广播、自动求导（autograd）、nn.Module、数据加载与训练流程、混合精度训练以及性能分析。
9. **从零实现 Transformer**，用 PyTorch 搭建 Encoder–Decoder 和 Decoder-only 两种模型，在同一组中英文短句上比较训练、逐词生成和泛化表现。

## 阅读方式

点击上方的笔记链接即可在线浏览。若要运行示例，请从仓库根目录启动 Jupyter，并根据所运行的章节安装依赖。

### Transformer 笔记导读

建议先熟悉 PyTorch 的张量广播、自动求导和 `nn.Module`，再按顺序运行 [Transformer笔记.ipynb](Transformer笔记.ipynb)。两种模型共用基础模块和 10 对中英文短句，后半篇会直接调用前面定义的类和函数。

| 章节 | 内容 |
|---|---|
| 1～6 | 从词表和错位标签出发，手写缩放点积注意力、多头注意力、填充与因果掩码、正弦位置编码和前馈网络。 |
| 7～12 | 组装采用 Post-Norm 的 Encoder–Decoder，训练翻译模型，逐词解码并解读交叉注意力权重。 |
| 13～18 | 将中文提示和英文译文拼成一条序列，搭建采用 Pre-Norm 的 Decoder-only 模型，验证因果性，并用损失掩码只监督译文和结束标记。 |
| 19 | 对照 Teacher Forcing 与自回归生成，比较贪心解码、温度采样、Top-K 和 Top-P。 |
| 20 | 轮流留出一个主谓宾组合，再增加一条「你」作宾语的样本，比较两种模型如何翻译未见过的句子。 |

## 环境

- Python 3.11
- Jupyter Notebook（`notebook`）或 JupyterLab（`jupyterlab`）
- 主要依赖：
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `jieba`
  - `wordcloud`
  - `xlrd` / `xlwt`
  - `beautifulsoup4`
  - `requests`
  - `tqdm`
  - `Pillow`
  - `torch`（PyTorch）
  - `torchvision`

### 安装依赖

在准备运行笔记的 Python 环境中，安装 Jupyter Notebook 和基础依赖。如果使用 JupyterLab，可将命令中的 `notebook` 换成 `jupyterlab`。

```bash
python -m pip install notebook numpy pandas matplotlib jieba wordcloud xlrd xlwt beautifulsoup4 requests tqdm Pillow
```

如果只运行 **Transformer 笔记**，安装 Jupyter 和 `torch` 即可。所有示例都能在 CPU 上运行，训练数据在笔记中生成，无需下载数据集或预训练权重。

```bash
python -m pip install notebook torch
```

运行 **PyTorch 笔记**还需要 `torchvision` 来加载 MNIST 数据集。只使用 CPU 时可执行下面的命令。需要使用 NVIDIA GPU 时，请跳过这条命令，按下方的 GPU 环境说明安装。

```bash
python -m pip install torch torchvision
```

安装完成后，在仓库根目录运行 `jupyter notebook` 或 `jupyter lab`，打开笔记并选择安装了上述依赖的 Python 内核。

### GPU 环境

[PyTorch笔记.ipynb](PyTorch笔记.ipynb) 中的 GPU 设备管理、混合精度显存对比和 CUDA 性能分析示例需要支持 CUDA 的 NVIDIA 显卡及兼容的驱动。请在 [PyTorch 官方安装页面](https://pytorch.org/get-started/locally/) 选择操作系统、Pip、Python 和适合本机驱动的 CUDA 版本，按页面生成的命令安装配套的 `torch` 和 `torchvision`。

在笔记中运行以下代码，确认当前内核能否使用 GPU。

```python
import torch

print(torch.cuda.is_available())  # True 表示 CUDA 可用
```

如果输出为 `False`，可跳过直接调用 CUDA 的单元。MNIST 训练示例会自动使用 CPU。

### 中文词云字体

[笔记.ipynb](笔记.ipynb) 中的词云示例默认使用 Windows 黑体（`C:/Windows/Fonts/simhei.ttf`）。如果该文件不存在，或使用 macOS、Linux，请将 `generate_word_cloud()` 中的 `font_path` 改为本机支持中文的字体文件路径。

## 致谢

感谢北京大学胡俊峰老师在本课程中的精彩讲授。
PyTorch 笔记参考了 [AIInfraGuide：PyTorch 框架快速入门篇](https://caomaolufei.github.io/AIInfraGuide/guides/模块一-前置知识/pyroch/pytorch框架入门/)。
Transformer 笔记参考了 AIInfraGuide 的 [Transformer 全貌及代码实现](https://caomaolufei.github.io/AIInfraGuide/guides/模块一-前置知识/transformer/32-transformer全貌及代码实现/) 。

## License

本仓库是个人课程学习笔记，采用 [MIT License](LICENSE) 开源协议，供学习交流使用；如有疏漏，欢迎提出建议。如需转载请注明出处。
