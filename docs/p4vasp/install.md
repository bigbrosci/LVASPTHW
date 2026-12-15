# 最新版 p4vasp 的获取方式

上一节说了 p4vasp 是干什么的，这一节就讲怎么拿到最新版的p4vasp。

## 官网与 GitHub 链接

p4vasp 官网：https://p4vasp.github.io（功能介绍、安装说明、最新版本都在那里）

GitHub：https://github.com/p4vasp/p4vasp/tree/p4vasp-py3

## 安装方式

在终端里，复制粘贴下面三行命令，然后运行：

```bash
git clone -b p4vasp-py3 https://github.com/p4vasp/p4vasp.git
cd p4vasp
bash install/install.sh
```

注意 `-b p4vasp-py3` 这个分支不能省。直接 `git clone` 不加分支，拉下来的是默认分支，不是你要的这个版本。

`install/install.sh` 会自动识别 Mac、Ubuntu 以及其他 Linux 系统。装完之后，会弹出来界面以及后面的简单设置说明。

需要注意的有 2 点：

1） 看最后的输出提示，按它给的 source 命令加载一下。Mac 默认是 zsh，跑 `source ~/.zshrc`；用 Bash 的跑 `source ~/.bashrc`。新开终端会自动加载，不用每次都手动跑。

2） Mac 可能会有些慢，放哪里让它自己慢慢跑即可。

别干这种傻事：装的时候用 `source install/install.sh`。安装脚本只用 `bash install/install.sh` 跑，`source` 那个入口已经撤掉了。

## 老用户更新 p4vasp 的步骤

如果你以前已经装过 p4vasp，不用重新下载，直接在你原来那个文件夹里更新。先说一件要紧的：仓库搬家了，从 bigbrosci/p4vasp 换到了 p4vasp/p4vasp。老用户先把 origin 换过来，换一次就行；不换的话，pull 的还是旧仓库，拉不到新版本。

```bash
cd XXX/p4vasp
git remote set-url origin https://github.com/p4vasp/p4vasp.git
git pull
bash install/install.sh --build-only
```

这里的 `XXX` 是你自己放 p4vasp 的那个目录，换成你自己的路径。比如下面的是我的安装目录：`/Users/bigbrosci/opt/p4vasp`

先 `git pull` 把最新的代码拉下来，再跑一遍 `install/install.sh`，就更新完了。只更新源码、不想打开界面的时候，用 `bash install/install.sh --build-only`，只重新编译，不启动。

注意两件事：

1） `git pull` 只拉代码，不会更新本地已经编译好的原生扩展。只 pull 不重新编译，新功能（比如 Shift 框选）还是用不上。更新完源码一定要重新编译一遍。

2） 本地要是有没提交的改动，`git pull` 会直接罢工，让你先提交或者暂存。先 `git add` + `git commit`（或者 `git stash`），再 pull。本地改动如果只是重新生成出来的文件（比如 `odpdom/cODP.py`），直接拿上游版本覆盖就行，不用心疼。

别干这种傻事：明明已经装过一次了，还重新 `git clone` 一份新的，两个版本放在两个地方，到时候 `p4v` 打开的是哪个你自己都不知道。

## 科学计算环境（可选）

上面装完，p4vasp 本身就能用了。但有些功能要另外装一个科学环境：用 ASE 读 XYZ/CIF 这些非 VASP 格式、Models 里建 Bulk/Surface、SMILES 生成分子、DOS 的 pymatgen 分析，都要它。

在 p4vasp 目录里跑：

```bash
bash install/install-science.sh
```

它会把 ASE、RDKit、pymatgen 装进独立的 `.venv-science`，不碰 p4vasp 界面用的 Python。装一次就行。

## Windows 下载的百度网盘链接

https://pan.baidu.com/s/5z-Fkh0Z4Qinjs2Zheznvew

Windows 用户直接去这个网盘链接下载就行。最新版的 Windows EXE 里能直接调用 ASE 建 Bulk、调用 RDKIT 建分子模型，还带了 pymatgen 的 DOS 分析，这部分在「最新更新内容」里会说。

## 总结

- 新用户：`git clone -b p4vasp-py3`，再 `bash install/install.sh`，按最后输出提示加载（Mac 上一般是 `source ~/.zshrc`）。
- 老用户：先 `git remote set-url origin https://github.com/p4vasp/p4vasp.git` 换仓库（换一次就行），再 `git pull` + `bash install/install.sh --build-only`；本地有改动先提交或暂存再 pull。
- 想用 ASE、SMILES、DOS 分析这些功能：再跑一遍 `bash install/install-science.sh`。
- Windows 用户：去上面的百度网盘链接下载。
