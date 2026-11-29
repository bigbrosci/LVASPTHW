# Ex5.4 p4v 的输入输出

前面三节，p4vasp 是什么、去哪拿、最近更新了什么，都说完了。但软件装好了，第一个问题就来了：你手头那个文件，怎么把它弄进 p4vasp？改完了，又怎么把它存出来？

这一节就讲这两件事：打开文件，保存文件。还有一个 p4vasp 挺贴心的地方：有些保存操作会顺带给你生成脚本，把刚才的操作原样写成命令。先会用界面，再打开脚本对照着看，慢慢就知道每个按钮到底干了什么。

## 打开文件：两种办法

最直接的是命令行。在文件所在目录里：

```bash
p4v                 # 打开主界面
p4v POSCAR          # 查看 VASP 结构
p4v XDATCAR         # 打开轨迹，点击 Control 播放或逐帧查看
p4v OUTCAR          # 打开频率计算 OUTCAR，再点击 Vibrations
p4v OUTCAR_freq     # 支持 OUTCAR_* 文件名（不区分大小写）
p4v OUTCAR-freq     # 同样支持 OUTCAR-*，如 OUTCAR-frequency
p4v test.xyz        # 通过 ASE 读取 XYZ 结构
p4v crystal.cif     # 通过 ASE 读取 CIF 结构
```

不想敲命令也行，点界面上的 **Open**（File → Load system），进文件所在目录选文件。打开之后先看一眼顶部 System，核对打开的是不是你要的那个系统，再点 **Show** 看三维结构。

## 能打开什么文件

VASP 自己的文件当然都能开：POSCAR、CONTCAR、vasprun.xml、XDATCAR、OUTCAR、DOSCAR。

但 p4vasp 能打开的远不止 VASP 的文件。因为它读非 VASP 结构时调的是 ASE，所以 ASE 支持的格式，p4vasp 也支持：`.xyz`、`.extxyz`、`.cif`、`.pdb`、`.mol`、`.sdf`、`.xsf`、`.traj`。

有几点要知道，都是实际用的时候会碰到的：

- 读进来的是几何结构。键级、电荷、速度这些，原文件里有的也不一定带得过来，正式计算前自己核对。
- 文件里没有晶胞，p4vasp 会按坐标跨度各方向加一个盒子，每边留 10 Å；单个原子就给 20×20×20 Å 的盒子。这只是显示和建模的起点，算之前核对参数。
- 多帧的文件（比如 XYZ、trajectory）只读最后一帧，不是一整条轨迹都导进来。想看轨迹用 XDATCAR。
- 读非 VASP 文件需要 ASE 环境。没有的话，在 p4vasp 目录里跑 `bash install/install-science.sh` 装一个。

轨迹单独说一句：`p4v XDATCAR` 打开后点 Control 就能播放，File/Open 选 XDATCAR 也一样，而且看轨迹不需要 ASE。文件要留在原位置，播放的时候不要替换或者往里面追加帧，加了帧请重新打开。

DOS 和能带也一样：`p4v DOSCAR`、`p4v vasprun.xml`，或者 Open 之后点 DOS+bands。只有一个 DOSCAR 也能看总态密度，但能带还得有 vasprun.xml 里的本征值和 k 点数据。

## 保存文件：存的是哪个结构，先想清楚

改完结构要保存，点 **File → Save system as**：先确认顶部的当前 System 没错，再进目标目录核对路径，填文件名，点 OK。存完检查一下文件内容和修改时间，必要时重新打开确认一遍。

这里有个最容易踩的坑：保存写的是系统的初始结构（INITIAL_STRUCTURE），也就是你在 Build 里改的那个结构，不是模型窗口当前显示的那一帧。看轨迹的时候切到某一帧，保存并不会把那一帧存出来。同样，Control 里的晶胞复制只是显示上多复制了几份，保存之后原子数不会变。

还有一点：如果保存时给的是目录路径，程序还可能顺带写 INCAR、KPOINTS 这些系统文件。只想存结构，就把完整的文件路径写清楚。

INCAR 是另一套保存：在 INCAR 面板里按预设和自定义参数选好，点 **Save INCAR…**，填 Filename 和 Folder。注意 Refresh 会清空预设和自定义参数，不是只刷新预览，别手滑。

不想一个一个文件攒输入文件，也可以用 Models：single atom、gas phase、bulk、surface 都能 Generate inputs，一次生成 INCAR、KPOINTS、POSCAR 三个文件，放到一个新文件夹里。同名文件夹已经存在不会覆盖，换个名字就行。

## 保存时附带的脚本：边用边学

有些保存操作，p4vasp 会顺带给你生成脚本。这不是多余的东西，是学 p4vasp 最快的一条路：界面上点的每一步，脚本里都写得明明白白。

**切面（Surface）保存。** 在 Models 里建好面、点 Save POSCAR，文件夹里除了 POSCAR 和 surface.json，还会自动生成两个脚本：

```bash
python rebuild_surface.py --output rebuilt_python
bash rebuild_surface.sh rebuilt_bash
p4v --surface-replay surface.json rebuilt_cli
```

脚本里记着最终切面、层数、超胞、真空、固定层和摆放参数。Python 那个只需要 ASE，脱离 p4vasp 和原来的体相文件也能跑。打开脚本看看，这个面是怎么切出来的，一目了然。

**DOS 分析导出。** 分析面板里的 Export scripts 会同时生成 .py 和 .sh 两个脚本：Python 里嵌着你当时选中的数据快照和计算代码，Bash 会重新读源文件再算一遍。连界面都不用开也能跑：

```bash
p4v DOSCAR 1-3 dxy,dyz both -6 0 result.csv
```

参数顺序是：文件、原子编号、轨道、自旋、Emin、Emax、输出 CSV。多个原子或轨道用逗号隔开。

**图片导出。** 在结构窗口调好角度，打开 Control 点 Export PNG。导出面板默认勾选 Save reusable command，图片旁边会存一个 `.POSCAR` 几何快照、一个 `.view.json` 配置和一个 `command_for_图片名.sh` 命令脚本。点 Copy command，下次在终端直接运行，就能复现同一视角和渲染设置，不用重新打开界面慢慢调。想批量出图，改命令里的输入结构和输出图片名就行。

**气相热力学。** 算完热力学矫正，点 Save result + Python script，会导出一份 JSON 报告和一个独立的重跑脚本。脚本只要 ASE 和 NumPy，不依赖 p4vasp 和原来的 OUTCAR，照样能把结果重算一遍。

所以我的建议是：先在界面里把操作走通，再把保存时附带的脚本打开，对照着看。脚本不会说谎，按钮到底干了什么、参数到底怎么传进去的，全在里面。这也是 p4vasp 当教练车的意思：它不替你开车，但它把每一步都摊开给你看。
