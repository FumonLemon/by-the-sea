+++
title = "conda激活bug"
date = 2026-11-10T13:35:55+08:00
slug = "conda-activation-bug"
+++

## 描述现象
这一天我在VS Code的终端中设置了漂亮的starship，希望在今天**人工智能软件开发**的演示中试一试这个效果。就像著名的契诃夫法则所言，第一幕中出现的手枪，一定会在第五幕中发射。由此看来，我们生活的行为和俄国小说，似乎也有一定的相似之处。而正是这个行为，让我遭遇了一件有趣的bug遭遇战。让我们把这个过程记录下来，或许可以视作对于计算机编程的相关理论知识的一次典型应用。

事情是这样，我演示一个机器学习的项目，一如既往地激活机器学习的专用包ml：
```
conda activate ml
```
在此我需要讲解starship细节的显示机制，starship在显示时除了平平无奇地显示当前所在目录之外，还会显示当前所用的编程环境，在此处，activate ml之后，其右侧便出现了ml的标识。
然后，正当我继续执行一个程序时，出现如下内容：
```
ModuleNotFoundError: No module named 'numpy'
```
这怎么可能，我的ml库无所不包，怎么可能最基础numpy都没有。一定是环境有问题，我们执行：
```
which python
/opt/homebrew/opt/python@3.13/libexec/bin/python
```
解释器在brew里面？！这怎么可能，我们不是激活了ml吗？而且，既然真实的环境并不是ml，为什么starship仍然反应ml?
为了让读者，同时也可能是在另一个时间的我更好理解这种荒谬现象出现的缘由，有必要阐述一些前置的内容。
## 前置知识
### 环境变量
什么是进程？一个常见的误解是终端窗口是一个进程。如果非要用这种方式来映射进程这个概念：我们在终端中每敲一条命令，shell 就会**创建一个新进程**去执行它。每个进程除了自己的代码和数据，还随身带一张**环境表**——一堆 `名字=值` 的键值，这些键值对就是**环境变量**。
常见的环境变量有：
```
PATH=/usr/bin:/bin
HOME=/Users/lemonfumo
LANG=zh_CN.UTF-8
```
对于父进程和子进程，环境变量有如下规则：
- **子进程会继承父进程的环境表**（复制一份，之后各改各的，互不影响）。
- shell 里的普通变量默认**不会**传给子进程；只有用 `export` 标记过的才会进环境表。
举例来说：
```bash
FOO=1            # 只是 shell 变量，子进程看不到
export FOO=1     # 进环境表，子进程能看到
```
本次调试需要使用与环境变量有关的命令：

| 命令                 | 作用                    |
| ------------------ | --------------------- |
| `echo $PATH`       | 打印某个变量的值（`$` 是“取值”符号） |
| `env` 或 `printenv` | 列出当前进程**全部**环境变量      |
| `printenv PATH`    | 只打印 PATH              |
| `export -p`        | 列出所有已导出的变量            |

### PATH
当我们打出`python`，shell 不会魔法般知道 python 在哪。它按照如下流程寻找使用的python环境：

1. 如果 `python` 里有 `/`（比如 `./python`），直接按路径执行；
2. 否则，**把 `PATH` 按冒号切开，从左到右逐个目录找**，找第一个存在的 `python` 就执行，后面的不管。

我们打印出终端环境的PATH变量，显示如下：
```
PATH=/opt/homebrew/opt/python@3.13/libexec/bin:/Users/x/miniconda/envs/ml/bin:/usr/bin:/bin
```
根据以上信息，我们发现PATH中有两个 `python` 解释器，因为 brew 的解释器在前，赢的是 brew。这就是原文全部矛盾的根源。
### conda和brew
什么是Homebrew？
macOS 上的通用包管理器，装的是“系统级”软件：`git`、`wget`、`python@3.13`、`ffmpeg`……装在 `/opt/homebrew/`（Apple Silicon）或 `/usr/local/`（Intel）下，对所有用户、所有项目**全局可见**。
它装的 python 在：

```
/opt/homebrew/opt/python@3.13/libexec/bin/python
```

上文 `which python` 指向的就是这个。

什么是conda?
**包管理器 + 环境管理器**，主打 Python 和数据科学。核心能力是**隔离**：你可以有 `ml`、`web`、`torch2` 多个环境，每个环境有自己的 python 和一堆包，互不污染。

每个环境是一个目录：

```
/Users/x/miniconda/envs/ml/bin/python
/Users/x/miniconda/envs/web/bin/python
```

`conda activate ml` 就是把 `.../envs/ml/bin` 弄进 PATH，让你敲 `python` 时优先找到它。
### conda的变量
conda 激活环境时，会设置/修改这几个环境变量。调试时需要靠读它们判断状态。
#### `CONDA_PREFIX` —— 当前激活环境的“根目录”
```
CONDA_PREFIX=/Users/x/miniconda/envs/ml
```

- **有值**：说明当前有一个 conda 环境处于激活状态，值就是那个环境的根目录。
- **为空/未设置**：说明当前没有激活任何 conda 环境（或者被清掉了）。
它是**最重要的状态变量**。conda 改 PATH、找 activate 脚本、决定 deactivate 时删哪些目录，依靠其进行识别。
#### `CONDA_DEFAULT_ENV` —— 环境名
```
CONDA_DEFAULT_ENV=ml
```
就是环境的名字。starship 这类提示符工具只读它来画 `(ml)`。它不参与任何路径计算。可以想象，这样粗糙的判断机制正是starship错误显示的原因。
#### `CONDA_SHLVL` —— 激活了几层（stack level）

```
CONDA_SHLVL=0   # 没激活
CONDA_SHLVL=1   # 激活了一层（base 或某个环境）
CONDA_SHLVL=2   # 在已激活的基础上又激活了另一个（嵌套/stack）
```
conda 支持“套娃”：在 `ml` 里再 `conda activate other`，会叠一层，`deactivate` 一次退一层。这个变量记录当前叠了几层。

它和 `CONDA_PREFIX` 本应配对：`SHLVL≥1` 时 `PREFIX` 必须有值。后面调试过程中出现的一个bug是与此机制有关。

#### `CONDA_PROMPT_MODIFIER` —— 提示符前缀字符串

```
CONDA_PROMPT_MODIFIER=(ml)
```

就是 conda 自己准备的那个 `(ml)` 字符串，供 shell 提示符使用。starship 不用它。

事实上，当你仔细研究这些环境变量，会发现其中太多冗余的设计，比如prompt_modifier和default_env,它们的内容完全是相似或者同样的，可是却使用不同的环境变量名。我们依赖的编程基础设施并非完美无缺（或许它们在诞生时的所有内容都对发明人和他们所处的时代具有合理性，但应该知道，这种合理性会随着时代的进步和个体的迁移而衰减），怀有批判精神，就是要深究原理，不要害怕改变。

## 调试过程
### 揪出根因
读源码
`.../site-packages/conda/activate.py`：
```
369   old_conda_prefix = os.getenv("CONDA_PREFIX")
372   if old_conda_prefix == prefix and old_conda_shlvl > 0:
373       return self.build_reactivate()          # 同环境重激活：直接返回
428   self._replace_prefix_in_path(old_conda_prefix, prefix)
430   CONDA_PREFIX=prefix,
431   CONDA_SHLVL=conda_shlvl,
439   deactivate_scripts = self._get_deactivate_scripts(old_conda_prefix)
```
`_replace_prefix_in_path` —— **replace**，替换。它的语义是「在 PATH 里找到旧环境的目录，把那个位置换成新环境的目录」，**不包含「把新环境移到最前面」这一步**。

这一句源码就解释了全部现象：新环境继承旧环境在 PATH 里的**位置**。旧环境排第几，新环境就排第几。如此看来，我们的问题来自于一个坏的顺序，那么这个坏顺序是怎么来的呢？

读`.zprofile` 第 9 行：

```bash
export PATH="/opt/homebrew/opt/python@3.13/libexec/bin:$PATH"
```

无条件前插 brew 的 python shim 目录。于是两种启动路径：

| shell 启动时 | 结果 |
|---|---|
| 干净的登录 shell（Dock 启动 Ghostty） | `.zprofile` 先插 brew → `.zshrc` 的 conda hook 激活 base 时**前插** base/bin → base 在前，一切正常 |
| 从**已激活**的窗口分屏 / 从终端里启动的应用（继承 `CONDA_*` 和排好的 PATH） | 继承来的 PATH 里 base/bin 已在最前 → `.zprofile` 再前插 brew → **brew 压到 base 头上** → 之后每次 activate 只在下半部分换名字 |
### 进行修正
既然如此，我们就可以据此设计一个对于使用影响最小的修正方法。我们希望，在执行conda activate ml时，能够自动将解释器的PATH插入环境变量的最前方，不让它被前面的homebrew覆盖掉。
`envs/ml/etc/conda/activate.d`是conda激活ml操作的脚本所在位置。如果我们想要「在激活后要额外做点什么」，脚本应该写入这个位置。我们写 `envs/ml/etc/conda/activate.d/00-front.sh`：

```bash
# 激活本环境时把它的 bin 强制放到 PATH 最前。
_ml_bin="$CONDA_PREFIX/bin"
PATH=":$PATH:"
PATH="${PATH//:${_ml_bin}:/:}"     # 先摘掉所有已有副本
PATH="${_ml_bin}${PATH}"           # 再前插一次
PATH="${PATH#:}"; PATH="${PATH%:}"
unset _ml_bin
```
这样我们就能够正常conda activate ml进行使用了。

当然这个修改方法有一个明显的问题，那就是钩子是按环境放的，由于我日常通常只是用ml这个环境，所以没有问题，但是如果要激活其他环境，这个脚本是不被执行的，关于这个问题，由于本人对此了解不是很深，可以先挖一个坑，未来有机会看能不能填上。

今天讲解就到这里，拜拜👋！