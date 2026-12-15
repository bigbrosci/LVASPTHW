# p4v 的输入

软件装好了，第一个问题就来了：你手头那个文件，怎么把它弄进 p4vasp？这一节讲打开文件：两种办法，能打开什么文件。改完了怎么存出来，下一节「p4v 的输出」讲。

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
