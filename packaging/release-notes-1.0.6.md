## supfast 1.0.6

把 ASS / SSA 字幕按「画面是否变化」切成段落，只为必要的帧渲染，输出可直接混流的 PGS `.sup` 与 BDN `.xml`。

界面与 1.0.5 完全一致，GUI 设置、命令参数、输出目录规则一律未动，直接覆盖升级即可。这一版做三件事：**随包换上支持新特效写法的 VSFilterMod**、**修复 Rust 原生 PGS 在密集逐帧动画上对象缓冲溢出**、**加转换前的 DLL 兼容性预检**。

### 下载

`supfast-1.0.6-win64.zip` — 绿色免安装，解压后双击 `supfast.exe`。
从 1.0.5 升级直接覆盖即可，`%APPDATA%\supfast-desktop\state.json` 里的设置与历史会保留。

- Windows 10 1803 以上 / Windows 11（64 位）
- 需要 WebView2 运行时：Win11 与新版 Win10 已自带；缺失时双击无窗口，装一次即可
- `mod\` 目录是字幕渲染引擎（avs2bdnxml + VSFilterMod + AviSynth+ 核心），不能删
- 本版 zip 约 7.3 MB（1.0.5 是 3.3 MB），因为随包附带了 AviSynth+ 3.7.6 的 32 位核心（约 10.8 MB 未压缩），换来的是**不必另装 AviSynth**、开箱即用

### 这一版改了什么

**1. 换上 VSFilterMod r5.3.1 vmod（32 位）+ AviSynth+ 3.7.6（32 位）核心**

- `mod\csri\VSFilterMod.dll` 换成 r5.3.1 vmod 的 **x86** 版，支持 `\1img` 挂图等新特效写法；`mod\AviSynth.dll` 是随包附带的 AviSynth+ 3.7.6 x86 核心，与 `avs2bdnxml.exe` 同目录会被优先加载，**不动系统里那份 AviSynth 2.5.8**。
- 为什么必须两个一起换：新版滤镜只导出 `AvisynthPluginInit3`，而系统 AviSynth 2.5.8 的 `LoadPlugin` 只认 `AvisynthPluginInit2`；`avs2bdnxml.exe` 又是 32 位，装 x64 版滤镜根本加载不了。之前「换了新版 DLL 后全部渲染失败」正是这两层不匹配叠加。
- `\1img` 用**绝对路径**贴图最稳：1.0.5 起会把 ASS 复制成临时目录里的 `seg.ass` 再渲染，相对路径的资源不会跟过去。

**2. 修复 Rust 原生 PGS 的对象缓冲溢出（版本复用）**

- 现象：`S02E12` 这类「逐帧动画 + 双语双行、每帧位图都不同」的素材，勾「Rust 原生 PGS」后自检报 `OBJ_OVERFLOW`（4.08 MiB > 4 MiB）与 `OBJ_COUNT`（67 > 64），默认 `.sup` 却完全正常。
- 原因：`group_epochs` 按 3 MiB / 60 对象切 epoch，但新 epoch 要求 `gap > lead`（≈2.55 帧）；密集逐帧段事件只隔 1 帧，切不开，对象只能一直累加。该素材里累计 90 次「已超预算但切不了」。
- 修法：预算吃紧时回收「本显示集不引用、最久未用」的 `object_id`，`object_version` 递增 1，用同 id 的新 ODS **替换**解码器里的旧位图——PGS 对象缓冲按 id 索引、不累加。配套把这类 `tight` epoch 的 Acquisition Point 禁掉，保证编码器与解码器缓冲状态一一对应；软解码器的 `over_obj` 统计也从「累计 ODS 像素」改成按 id 覆盖，避免误报。
- 实测（同一份 S02E12.xml + 467 PNG）：verify 从 2 个错误变成 **0 错 0 警**，超标 epoch 唯一 id 67→54，`object_versions=27`、`tight_epochs=2`；**ODS / PCS / PDS / epoch 数量与 PTS/DTS/comp_no 序列完全不变**，75 个 epoch 里只有 2 个 tight epoch 有字节差异；以修复前流对拍画面 409/409 逐帧 identical、时序 identical、PTS 偏移 0。

**3. 转换前 DLL 兼容性预检**

- 现在开转之前会读 `avs2bdnxml.exe` 与 `VSFilterMod.dll` 的 PE 头与导出表：位数不匹配、或「新版滤镜 + 只有旧接口的 AviSynth」时**直接报明确原因**并给出修法，不再让几百段各自重试 3 次才显示「全部渲染失败」。PE 解析不了时一律放行，不会因为预检本身误伤可用环境。

**其它**

- 1.0.5 的中文路径修复、1.0.4 的段边界闪烁修复与 PNG 尺寸错位修复均保留。
- `cargo test` 42/42 通过（新增 3 个 PE 预检单测、2 个对象版本复用单测、2 个软解码器缓冲单测）。

### 已知限制

- 没有安装包，是绿色目录；升级直接覆盖
- 默认拼段流仍存在 `composition_number` 回退（`build_segments` 每段独立编号）、残余约 3 帧 PTS 偏移与 cast 差 1 帧；需要完全对齐参考流可勾「Rust 原生 PGS」
- 默认拼段流在 `test2` 这类「相邻段区间偶有重叠」的素材上仍会有 `WDS_CHANGED` 结构性警告；要 0 错 0 警请勾「Rust 原生 PGS」
- 真机 / 硬解实拍录屏对照尚未完成，软基准结论不能替代真机验证
- 双击标题栏不会最大化（右上角按钮正常）；右键菜单被关闭，输入框里请用 `Ctrl+V` 粘贴
