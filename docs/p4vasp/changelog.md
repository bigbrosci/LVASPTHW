# 最新更新内容

本节主要记录 p4vasp 的更新历史。

## 2026-12-14 更新内容：

1） 1.1.0 界面语言：Settings › General › Language 支持 11 种语言（English、简体中文、繁體中文、Español、हिन्दी、العربية、Français、Português、Русский、日本語、Deutsch），重启后生效；P4VASP_LANGUAGE 环境变量可覆盖，阿拉伯语自右向左；原生 FLTK 窗口、坐标轴标签、每日一句不翻译。

2） 1.1.1 修复读取多个 vasprun.xml 后崩溃（SWIG 对象所有权引用计数问题），纯 Python 修复，无需重新编译。

3） 1.2.0 功函数：Analysis › Local potential 给出真空能级、E_F 和功函数 Φ＝真空能级−E_F，图上可开关两条水平线。

4） 1.2.0 k 点能带路径：View k-points 在有 line mode KPOINTS 时画出能带路径并标点名，右键可开关。

5） 1.3.0 收敛图可看选中原子受力（周期像只算一次）。

6） 1.3.0 重读文件保留视角与帧：F5 刷新、报告新增帧、未保存编辑先确认。

7） 1.3.0 Models 新增 AI pre-relax（机器学习力场预优化进界面）。

8） 1.3.0 AI chat 新增 AI assistant（可接 Claude / Ollama，真实对话未实测）。

## 2026-12-13 更新内容：

1） 官网 https://p4vasp.github.io 首版已推送到 p4vasp/p4vasp.github.io 仓库（中英切换），GitHub Pages 待在仓库设置里启用。

2） 1.0.7 Windows 命令行程序改名：p4vasp-console.exe 改为 p4v.exe（图形界面仍为 p4vasp.exe）；旧版本导出的重放脚本需改名或重新导出；README 加可选的 PATH 步骤。

3） 1.0.8 启动界面名言下方新增公众号、QQ群、大师兄科研群-VI 二维码，点击放大；菜单栏 QQ群 改为三个群。

4） 1.0.9 修复二面角：Measure、Edit sub-Z-matrix、Show (old) 改为带符号的常用二面角（反式 180°、顺式 0°），Show (old) 输出由弧度改角度。

## 2026-12-12 更新内容：

1） 1.0.2 菜单栏 About 右侧新增公众号、QQ群、微信群，点击弹出二维码。

2） 1.0.3 菜单栏 QQ群 同时显示两个群，并排卡片带复制群号按钮。

3） 1.0.4 菜单栏新增使用教程，链接 www.bigbrosci.com 与 www.bigbrosci.cn。

4） 1.0.5 主页改为 https://p4vasp.github.io，About 显示 Homepage 与 Source code 两行。

5） 1.0.6 源码迁往独立仓库 github.com/p4vasp/p4vasp（About、Help、Windows 更新器同步；旧 checkout 需 git remote set-url 更新 origin）。

## 2026-12-11 更新内容：

1） 发布 1.0.0（2026-12-11）：语义化版本从 1.0.0 开始，版本号见 About 和 p4v --version，CHANGELOG 记录；VASP 命令行工具接入 Windows EXE（p4vasp-console.exe energy 等，待 Windows 打包验证）。

2） 修复 Analysis 收敛图问题：Forces/Selected forces 图不画曲线、先看其他页面后 Energy/Forces 图空白、VAC/Dielectric 左侧控制栏被截。

3） Analysis 菜单统一：Electronic、Convergence、Mechanics 三个菜单取消，并入一个分组的 Analysis 菜单（电子结构｜收敛｜振动与动力学｜STM｜独立窗口）；DOS + bands、Energy/Forces convergence 加入 Analysis；移除旧 STM Window 菜单项。

4） 修复图 x 轴标题在矮窗口被裁的问题。

5） Ubuntu 安装脚本增加 freeglut3-dev（k 点查看器需要）。

6） 图的刻度数字小数位统一（按刻度间隔定小数位，如 -10.10）。

7） Step 轴只用整数刻度（收敛图 x 轴显示 1、2、3……）。

8） Y 轴刻度加大间隔（约 45 像素一个）。

9） 左侧新增 Analysis 按钮页（分组卡片+文件提示），DOS+bands、Vibrations、STM 三个按钮收进其中。

10） Settings 新增强调色（Blue/Pink/Purple/Green/Orange/Teal 六色），保存后立即生效。

11） 去掉结构视图的悬停说明框（包括后加的“?”圆标），左侧新增 Help 按钮页（鼠标、键盘、终端打开文件、命令行工具带 Copy、脚本）。

12） 1.0.1 Database 菜单分三项（Databases、Useful tools、Useful links），Community 移到 About → Community 独立窗口。

13） Windows 1.0.0 已在 Windows 电脑打包完成（成品细节未核验）。

## 2026-12-10 更新内容：

1） 现代化外观（布局不变）：3D 结构视图美化（渐变背景、高光球体、两段键、半透明晶胞线、深度雾化、元素图例、选中环光晕）。

2） Settings 新增外观主题：Light（默认）/Dark/Follow system，保存后所有窗口立即切换。

3） 图标统一改线条风格（Cairo 矢量绘制，HiDPI 清晰，随深浅色重绘）；二维图改白底、石板色、无衬线字体、线宽 ×1.3。

4） 主侧栏 9 个按钮改 macOS 风格图标（超椭圆渐变、悬停上浮动画）；3D 视图提速（球体贴图缓存、拖动时画轻量帧）。

5） Settings 菜单直接显示 General 与 Elements 两项（取代“p4vasp data”）；Help 菜单改名 About。

6） 左侧新增 AI chat 按钮（STM 与 Models 之间）：原 Edit → Copy for ChatGPT... 做成侧栏页，文字预览 + Refresh + Copy，不联网、不上传。

## 2026-12-09 更新内容：

1） Databases 新增 NIST CCCBDB 卡片（第 19 个，共 24 张）。

## 2026-12-08 更新内容：

1） 用户决定：p4vasp 今后只修 bug，不再增加 GUI 功能；新的可视化工作放到 qrob_v3。

2） bulk 页新增 Materials Project 导入（按 mp-ID/化学式/化学体系搜索，最多 50 条，按 energy above hull 排序；as stored/primitive/conventional；保存 POSCAR + mp_source.json；API key 存 ~/.p4vasp/mp_api_key）。

3） bulk 页改左右分栏（左上 Build with ASE、左下 Materials Project 导入，右 Structure 嵌入只读视图）。

4） XYZ 旋转按钮改为“− X +”；Sphere 滑条改紧凑“●”按钮（点击弹出滑条，滚动以 0.1× 步进）。

5） 启动空白结构区新增 p4vasp-py3 标志与每日一句（空视图居中显示，读入结构后每日一句回到底栏）。

6） 修复重复晶胞后选中原子的所有周期副本都画蓝圈的问题，现在只标所选副本。

7） 命令行工具加 --json（energy、structure、minforce、extract、supercell、unselect、sortz、pp/potcar、bulk、DOS 分析；标准输出只有一个 p4vasp-cli/1 对象）。

8） 新增 p4v relax 机器学习力场预优化（MACE、UMA/fairchem、EMT；输出 POSCAR_mlip、relax_mlip.traj、relax_mlip.json）。

## 2026-12-07 更新内容：

1） 主窗口支持拖放打开文件和文件夹（文件夹按在该目录启动 p4v 的规则打开；NEB 文件夹逐个打开子文件夹）。

2） 结构球默认 2.0×（启动预览、Show、Sphere 滑块、Control 统一）。

3） Models 新增 NEB 页（第六页：初始/末态、默认 4 个图像、IDPP 或 Linear 插值、查看器播放；保存 00…NN/POSCAR + INCAR + POTCAR）。

4） Settings 分为 General 与 Elements 两页（General：POTCAR 库文件夹、结构视图默认球大小 0.5–5×，默认 2.0×）。

## 2026-12-05 更新内容：

1） 顶层目录整理：install.sh、install.md、diagnostic.py 移入 install/，启动器 p4v.sh、p4v-windows.cmd 移入新建的 bin/，memory.md 和 update_history/ 移入新建的 agent/；其他设备拉取后需重跑 bash install/install.sh --build-only 重写 p4v 别名。

2） 删除三个科学环境转发脚本（install-ase.sh、install-pymatgen.sh、install-rdkit.sh），只留 install/install-science.sh；删了本机未用的旧环境 .venv-ase 和 .venv-smiles。

3） 新增 VASP 命令行工具（bin/vasp_tools.py，经 p4v 调用）：p4v energy、structure、minforce、extract、supercell、unselect、sortz，p4v tools 列出全部；旧的 10 个 utils 脚本删除。

4） VTST NEB 映像的 fmax 改用 OUTCAR 的 FORCES: max atom（vasprun.xml 存的力不对），表中注明。

5） 打包了新的 Windows 便携版（2026-12-05，源 eed68c07，ZIP 190.4 MiB）：GUI Python 3.14.9/GTK 3.24.52，worker CPython 3.13.17，内置 ASE 3.29.0、RDKit 2026.09.1、pymatgen 2026.10.24。

## 2026-12-04 更新内容：

1） 打开多个结构时，左侧工具栏右边新增 Structures 列表，按打开顺序列文件，单击切换，与 System 下拉框双向同步；只有一个结构时不显示。

## 2026-12-01 更新内容：

1） 删除 File → Save Settings 菜单项（避免与新 Settings 混淆）。

2） 顶部菜单新增 Settings（Help 左侧），子项 p4vasp data 打开独立周期表窗口；Models 移除资料页，只剩五个建模页。

3） 共享结构工具栏的 POTCAR 移到最后（图片导出之后）。

4） 结构工具栏改按控件宽度自动分行（单行/两行/三行，取消箭头溢出菜单）。

5） 结构视图 X/Y/Z 旋转组旁新增 POTCAR 一键生成按钮（按保存的库和元素偏好，在载入结构文件目录直接生成）；File 菜单的 Generate POTCAR 移除。

6） 生成后弹出紧凑信息表（元素/原子数/种类/ENMAX/ZVAL/价电子数，可单独复制；显示版本/库标签、保存路径、最大 ENMAX、中性价电子总数）。

7） 本地赝势库目录改名：database/potcars/ → database/6.4/ → database/potpaw_PBE.64/（用户最终指定），同步默认查找和空库提示；旧保存路径和元素偏好兼容。

8） p4vasp data 元素属性的 POTCAR defaults 改按钮选择（Cu、Cu_pv 等互斥高亮），选择更新只读 ZVAL/ENMAX，底部 Save 才保存。

9） 新增最短命令 p4v pp（= p4v potcar），按 POSCAR 物种顺序生成 POTCAR；p4v pp Cu O H 手动给顺序，Cu_pv 指定变体；默认保护已有输出，--force 才替换。

10） File 和 INCAR 页新增 Generate POTCAR 窗口（当前初始结构或单独打开 POSCAR、选库和种类、看 ZVAL/ENMAX、保存默认并生成）。

11） data/resources/potcar.json 保存官方来源和日期的标准 DFT 推荐（VASP Wiki 2026-10 起，2026-12-01 核对）；个人默认按库保存在用户目录，重启和更新后保留。

12） Control/Build 右栏改紧凑布局（按钮随宽度换行，取消底部横向滚动条；Build 坐标显示六位有效数字，编辑时恢复完整值）。

## 2026-11-30 更新内容：

1） 修复 INCAR → Build 工具栏切换段错误（第二次进 Build 崩溃，改先分离共享 Cairo 模型再拆分栏）。

2） 新增 Ctrl + 左键拖动选中原子（沿屏幕平面平移，拖动时预览，松开提交一次可撤销编辑，Esc 取消；无选中时仍旋转视角）。

3） Show／Measure／Build 共用同一结构视图（Measure 直接用 Show 的 Cairo 模型和工具栏，复用帧/旋转/缩放/平移/投影/显示/选区；Back to model 回全宽 Show）。

4） X／Y／Z 视角旋转改双向按钮（每轴两侧 +15°/−15°，绕质量中心）。

## 2026-11-29 更新内容：

1） Structure → Measure 新增：主窗口左结构右 Z-matrix/距离表，选择带入、实时更新，Back to model 保留选择返回。

2） Show 工具栏改主窗口全宽显示，Measure 带回帧/视角/选择；Control、Build 改左右分栏。

3） Build、Measure、主选择框、Local DOS、DOS 分析统一零基索引，Build 新原子物种编号也零基。

4） Show、Control、Build 共用模型上方工具栏（视角/投影/缩放/晶胞/背景/图片导出），窄时自动换行或进溢出菜单。

5） Cairo 结构视图首次载入默认放大 2 倍，Home 仍可看完整结构和晶胞。

6） 结构 PNG 导出默认 800 px 宽（CLI 800×800），球体优先取元素库共价半径；每次导出同时生成重放脚本、视图预设和几何快照，按钮统一叫 Export PNG+Script。

7） STM 工具栏改分栏：左侧可操作 Cairo 切面和相机工具，右侧原 GTK 参数。

8） 新增结构编辑快捷键：Ctrl+S 打开保存对话框，Ctrl+Z 撤销最近 5 次修改，Ctrl+Shift+Z 重做，各面板共用历史。

9） Build 原子表支持拖动排序（单行/多选，保存 POSCAR 按新顺序写元素组）。

10） Models 新增 adsorption 吸附建模（吸附物/基底/放置参数/结果四格，三视图沿用 Show 的选择、导航和键盘编辑，各自 5 步撤销/重做）。

11） 吸附位点识别：1/2/3/4 个基底原子分别识别顶位/桥位/三重/四重空心位。

12） 吸附双锚点：Single/Dual binding，Get A1/B1、Get A2/B2 捕获，刚性对齐按中点定位，间距不同显示偏差。

13） 共享工具栏新增键线开关（默认显示）、X/Y/Z 视角旋转（每次 15°，绕质量中心）、Sphere 滑块（1×–3×，与 Control 同步）。

14） Perspective 与 Orthographic 在同一 Cairo 视图内切换，保留相机和选择；结构 PNG 支持相同焦距与平移。

15） 结构工具栏和 Control 移除 Back、Left、Right、Top、Side 视角图标，仅保留 Front 和 Bottom。

16） 背景改单个 Background color 图标（默认白色，色块网格+自定义色），晶胞线按对比度切换。

17） Databases 新增 VTST Tools、ASE 文档、Pymatgen GitHub、RDKit 官网，共 23 条。

## 2026-11-28 更新内容：

1） Bulk 保存时也生成独立重建脚本（ASE Python 脚本 + 可编辑的 `p4v bulk …` Bash 命令，默认输出 POSCAR.rebuilt，不覆盖）。

2） 固定原子在预览和 Show 里显示 X 标记（含任一 F 的 selective flags）。

3） Cairo 视图的键线改细到原来的 70%。

4） Show 和启动预览底栏按元素列出选中原子的索引（零基、升序、周期副本去重）。

## 2026-11-27 更新内容：

1） Bulk → Preview 3D 现在显式显示晶胞边框，按原子及完整晶胞共同取景。

2） DOS → Graph → Export 新增 PNG 导出（共八种格式，白底，支持中文路径）。

## 2026-11-26 更新内容：

1） 启动时的内嵌结构预览现在可以直接编辑（空格选、Shift 框选、方向键移动、Shift 方向键旋转、Delete 删除，改的是初始结构，File → Save 保存）。

2） 普通 Show 改用与主界面共用的 Cairo 渲染（等值面和透视仍走 OpenGL）。

3） 气相 Build 3D 的 Charge 默认 0、Multiplicity 默认 1，留空就按默认值。

4） 打包了新的 Windows 便携版（2026-11-26，源 b448be94）。

## 2026-11-25 更新内容：

1） 每日一句改按日期排期（SQLite 1000 条，2026-11-25 至 2029-08-20，悬停看日期/来源/思考问题）。

2） 元素资料表改成 118 元素彩色周期表，点击元素弹窗编辑质量/半径/颜色/Magmom/U/J；周期表和单原子页都自适应窗口大小。

3） 单原子弹窗新增参考与计算设置（NIST 原子数据、电荷/自旋/盒子、INCAR 预览）及常温常压固相参考。

4） 磁矩来源说明：Use reference 改名 Use atomic 2S（Fe 的 2S 估计 4 μB 与预设 3 μB 并列显示）。

5） Databases 新增第 19 张卡片 periodic table（periodictable.com）。

6） 修复 Wayland 下 k 点查看器关闭问题（标题栏关闭或 Esc 只关查看器，主程序继续运行）。

7） `p4v POSCAR` 启动后主区域直接显示只读结构预览（取代默认 Info 空白页）。

## 2026-11-24 更新内容：

1） Surface 来源下拉框改成一排三个按钮（Metal preset、Use bulk result、Open POSCAR/CIF），当前来源高亮。

2） 修复 Use bulk result 后晶格参数仍显示旧预设值的问题，改显示导入 Bulk 的实际 name/a/c。

3） 打包了新的 Windows 便携版（2026-11-24，源 42b9802a），含 Surface 来源按钮和 Bulk 晶格显示修复。

## 2026-11-23 更新内容：

1） DOS 轨道选择改多选组合（d 与分量互斥，分量可多选），Export scripts 同时生成 .py/.sh，新增无界面 DOS 分析命令。

2） Surface 保存时自动生成 rebuild_surface.py/.sh 重建脚本。

3） 移除 Surface 初始说明；d-band filling 单位统一标 a.u.；DOS 结果数值固定三位小数。

4） DOS 分析扩展到 s/p/d/f 全壳层，三排轨道按钮，按钮改名 Analyze DOS。

5） Windows 科学 worker 加入 pymatgen。

6） 打包了新的 Windows 便携版（2026-11-23，源 5ca60f29），含 Surface 重建、s/p/d/f 分析和无界面重放。

## 2026-11-22 更新内容：

1） Models 新增 ASE Surface 表面建模首版（fcc/bcc/hcp 模板、晶面指数、层数、真空、底部固定，存 POSCAR + surface.json）。

2） Slab 新增 Center/Bottom 摆放按钮（居中或底部留 0.1 Å）。

3） 个人元素资料改存 ~/.p4vasp/resources/（periodic.json、incar.json），git 更新不丢改动。

4） 新增可选 pymatgen 安装入口（install/install-pymatgen.sh，独立 .venv-pymatgen）。

5） ASE/RDKit/pymatgen 统一进 .venv-science 科学环境。

6） DOS 新增 pymatgen 分析（元素/原子、d 轨道、自旋、E−EF 窗口，输出 center/width/filling/Hilbert 上沿/D_d(EF)，可导 CSV），左右分栏默认显示。

7） 修复最大化/切换选项后 DOS 重绘不同步；Hilbert 输入支持舍入网格插值。

8） 分析摘要精简（标题带 pymatgen 版本），Cancel 改成 Export Python script，可导出独立重跑脚本。

9） 删除费米能级处 d-DOS（D_d(EF)）结果项，只留四项。

10） 能量范围改单行显示，自旋选择改 Both/Up/Down 三按钮。

## 2026-11-21 更新内容：

1） Control/Show 实时绘制细节降到约 70%（原生分段 32 改 22），交互更流畅，导出画质不变。

2） OUTCAR-* 文件名支持补齐（OUTCAR-freq、OUTCAR-frequency 及混合大小写走频率读取）。

3） 打包了新的 Windows 便携版（2026-11-21，源 f5de130e）。

## 2026-11-17 更新内容：

1） 振动预览鼠标导航对齐 Show（中键平移、右键缩放、Ctrl 左键旋转，播放/切换模式保留相机）。

2） 氢原子显示球半径放大 1.5 倍（只作用于 H）。

3） OUTCAR_freq 等频率文件名现在能直接打开（OUTCAR_* 不区分大小写走频率读取）。

## 2026-11-14 更新内容：

1） 做了 Python2 旧代码和依赖全盘审计（只出文档不删代码），新增依赖清单和版本快照工具。

2） 打了可运行基线检查点（标签 checkpoint/2026-11-14-before-legacy-interface-fixes），开始分批修旧接口：线程状态、VAC 计时、FFT/滤波、绘图值比较、PS/EPS/PDF、FIG/SVG 导出。

3） Resources 与旧 SQL 解耦（延迟加载），历史构建入口加保护，删了退役的三个旧 Makefile 和 44 个旧 Glade 1 资源文件。

4） Models 标签改按需加载，构造时间约少 61%。

5） 新增 Edit → Copy for ChatGPT…，可复制结构摘要（默认不含坐标），完整 POSCAR/INCAR 可选。

6） 打包了新的 Windows 便携版（2026-11-14，源 58e353dc），含 EXE、ZIP 及校验文件。

## 2026-11-13 更新内容：

1） XDATCAR 现在能在 Control 里按完整轨迹播放（以前只读单个结构），支持 Direct/Cartesian、VASP4/5 文件头及变胞，坏帧明确拒绝。

2） Linux 实测通过 71 原子、1000 帧的用户 XDATCAR。

## 2026-11-12 更新内容：

1） 整理了 10 月 29 日至 11 月 12 日的半月更新总结（28 项），保存到 Windows 桌面，不纳入 Git。

2） 打包了新的 Windows 便携版（2026-11-12，源 4add6800），含 EXE、ZIP 及校验文件。

## 2026-11-11 更新内容：

1） 修复了 macOS 上 Database → Resources 点击崩溃的问题，重启即可生效。

2） Resources 页签改名叫 Help and Support，图片统一放到 figures/ 目录，新增大师兄科研群-V（群号 1012023869）。

3） 每日名言从 12 条中文扩到 16 条，中英文轮换（新增 4 条英文，Emerson、Shakespeare），16 天循环。

## 2026-11-10 更新内容：

1） 打包了新的 Windows 便携版（2026-11-10，源 0ed090d7），包含最新频率布局、单元格复制、离子能量读取修复和 Get Thermochemistry 按钮。

## 2026-11-09 更新内容：

1） 左侧九个按钮和图标统一成同样大小。

2） 频率页面改成三行两列等宽布局。

3） 热化学表格四列共用剩余宽度，表头改单行，点击结果单元格可复制数值。

4） 修正了离子步能量误读未收敛电子迭代值的问题，改读正式离子步的 sigma->0 能量。

5） “Calculate correction”按钮改名叫“Get Thermochemistry”。

## 2026-11-08 更新内容：

1） Show 原生显示更平滑：晶胞线默认 2 像素改 1 像素，抗锯齿和光照调柔。

2） 热化学结果卡片精简：标题带 ASE 版本号，模式/波数移到结构预览左上角。

3） 导出位移 POSCAR 时自动保留固定标记，无来源时直接导出，不再弹窗确认。

4） 频率文件默认自动填第一个离子步的 E，E 右侧可另选 OUTCAR 读最后一步。

5） 能量表改成四列：项目/公式/eV 值/kJ/mol 值，校正行加粗。

## 2026-11-07 更新内容：

1） `p4v test.xyz` 等命令和 File/Open 现在能通过 ASE 导入非 VASP 结构（xyz、cif、pdb 等），无晶胞时两侧各加 10 Å。

2） 新增 Vibrations 振动分析：左侧按钮和 Analysis 菜单，可看频率、播模式动画、沿虚频位移导出 POSCAR，还能算热力学矫正（F/G）。

3） 修复了频率文件窗口（Open frequency OUTCAR 等）按钮看不见的问题，改用紧凑对话框，底部保留 Open/Save/Cancel。

4） 新增 Help → Acknowledgment 致谢表，含日期列，按日期升序排列。

5） 安装器改进：结束提示改英文，自动配置 p4v 别名，支持 `source install.sh` 装完自动加载，末尾附常用命令示例。

6） 安装器改回统一用 `bash install.sh`（撤回了 `source install.sh` 自动加载），用法示例移入 usage_commands.md。

7） 打包了包含 ASE/RDKit 的 Windows EXE（2026-11-07，源 a201929），放进 Downloads，双击即用。

8） 气相热力学改用参数弹窗（可改温度/压力），结果可另存 JSON + 独立重跑脚本。

9） 能读 R25 这类低输出级别的频率 OUTCAR（NWRITE=0 缺质量信息也能读）。

10） 实频下限固定 50 cm⁻¹，虚频一律排除，不再手动设 floor/tolerance。

11） 频率界面自适应布局：删除 Thermo 列，新增 Cell 开关和 X/Y/Z 重复数，Scale 右置，热力学结果卡片默认展开。

## 2026-10-07 更新内容：

1） 修复了 Mac 上通过 `p4v` 命令打开软件时界面藏在其他页面后面的问题。

以前在 Mac 上敲 `p4v`，界面弹出来了，但是藏在别的窗口后面，会让人误以为没打开。修完之后，界面会直接弹到最前面来。

2） 通过引入 ASE，完善了 Models 中 Bulk 的构建。以前 Models 里建 Bulk 不太顺手，现在调了 ASE 来帮忙，建起来更完整了。

3） 在 p4vasp 页面的底部添加了每日的名言警句：每天打开看到一句不一样的话。这个功能就是图个乐子。

4） 修复了 DOSCAR 可视化时，XY 轴数字的小数点问题。以前 DOSCAR 图上 XY 轴的数字小数点显示不对，看着别扭，现在修好了。

5） 制备了最新的 Windows EXE 版本，该版本中可以直接调用 内置的ASE 去实现 Bulk 的构建，以及调用 RDKIT 去实现分子模型的构建(通过SMILES)。
