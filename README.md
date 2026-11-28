# FPS 准星鼠标皮肤 · FPS Crosshair Cursor Pack

**鼠标指针本身就是准星**——不用箭头，空心环 + 四段刻度 + 中心白点，就是 FPS 里那套 HUD 准星。

- **2 种样式**
  - `pure`（默认）：17 个角色全是准星家族，指针=准星，只在右下角用一个小角标区分用途（? / 斜杠 / 圆点 / 齿状）
  - `arrow`：箭头指针 + 准星角标，想保留箭头手感就选这个
- **3 套配色**：Neon Green（青绿）/ Cyber Cyan（冰蓝）/ Tactical Red（战术红）
- **2 种尺寸**：32 px（100% 缩放最锐利）、64 px（HiDPI / 放大指针）
- **204 个 .cur 文件**，32 位带 Alpha，抗锯齿 + 外发光 + 深色描边，白底网页上也看得清
- 一键装、一键还原，装之前自动备份原方案

![预览](preview.png)

---

## 一、安装（当前已装：pure / Neon Green / 32px）

### 1) 双击 `install.bat`
依次问你：样式 → 配色 → 尺寸，回车即可，立刻生效不用重启。

### 2) 命令行
```powershell
# 指针就是准星（默认）
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -Style pure -Theme neon -Size 32

# 换色 / 换尺寸
... -Style pure -Theme cyan -Size 64

# 想要箭头指针 + 准星角标
... -Style arrow -Theme red  -Size 32
```
`-Style`：`pure` / `arrow`　`-Theme`：`neon` / `cyan` / `red`　`-Size`：`32` / `64`

装完会在 **控制面板 → 鼠标 → 指针 → 方案** 里登记成一个方案，名字形如
`FPS Crosshair - Crosshair Pointer Neon Green 32`，可随时切。

### 3) 手动
控制面板 → 鼠标 → 指针 → 逐个角色浏览到 `cursors\<样式>\<配色>\<尺寸>\`：

| 角色 | 文件 | pure 里长什么样 |
|---|---|---|
| 正常选择 | Arrow.cur | **准星本体**（环 + 四刻度 + 中心点） |
| 帮助选择 | Help.cur | 准星 + 右下问号 |
| 后台运行 | AppStarting.cur | 准星 + 外围进度弧 |
| 忙 | Wait.cur | 旋转双弧环 + 中心点 |
| 精确选择 | Cross.cur | 更细更长的裸准星（无环） |
| 文本选择 | IBeam.cur | 准星化 I 形 |
| 手写 | NWPen.cur | 准星 + 斜笔锋 |
| 不可用 | No.cur | 圆环 + 斜杠 |
| 垂直/水平/斜向/移动 | SizeNS / SizeWE / SizeNWSE / SizeNESW / SizeAll.cur | 细线双箭头 |
| 候选 | UpArrow.cur | 上箭头 |
| 链接选择 | Hand.cur | 准星 + 右下白点 |
| 位置 / 个人 | Pin.cur / Person.cur | 准星 + 中心实心环 / 八向刻度 |

---

## 二、还原

双击 `restore-default.bat`（或 `.\uninstall.ps1`）。
优先导入 `backup-cursors.reg`（**首次安装时自动生成**，你原来的方案含第三方主题都会原样恢复）；
没有备份时回落到 Windows 默认指针。

> `backup-cursors.reg` 是装之前的真实快照，别删。

---

## 三、文件结构

```
fps-crosshair-cursors/
├─ install.bat / restore-default.bat   双击即用
├─ install.ps1 / uninstall.ps1         带参数的安装/还原
├─ generate.py                         生成器（全部光标由它绘制）
├─ preview.png                         总览
├─ preview-pure-neon.png               pure 套 17 角色一览（cyan / red 同名）
├─ preview-arrow-neon.png              arrow 套一览
└─ cursors/
   ├─ pure/{neon,cyan,red}/{32,64}/*.cur
   └─ arrow/{neon,cyan,red}/{32,64}/*.cur
```

---

## 四、自己改

```powershell
python generate.py                       # 全部（2 样式 × 3 色 × 2 尺寸）
python generate.py --style pure --theme neon --size 32
```

- **换配色**：`THEMES` 里的 `accent`（本体色）/ `glow`（辉光）/ `fill`（内部深色）/ `danger`（禁止符号）。
- **改准星形状**：`xs_base()` 就是准星骨架，参数 `ring`（外环半径，None=不要环）、
  `lo/hi`（四段刻度内外半径）、`w`（线宽）、`center`（中心点半径）、`drop`（去掉某个方向）。
- **改角标**：`p_help` / `p_nwpen` / `p_hand` / `p_person` 各自的标记。
- **加尺寸**：改 `OUT_SIZES`；**加热区**：`ROLES_*` 里第三个元素（逻辑坐标，自动按尺寸缩放）。
- 坐标都在 **32×32 逻辑网格**上写浮点，渲染时 4 倍超采样再 LANCZOS 缩小，32/64 px 共用一份矢量描述。

---

## 五、技术细节

- 标准 `.cur`（ICONDIR type=2），单帧 32bpp BGRA + 1bpp AND mask，靠 alpha 合成，抗锯齿保留。
- 204 个文件全部通过 `user32!LoadCursorFromFileW` 加载校验（0 失败）。
- 安装只写 `HKCU\Control Panel\Cursors` 与其 `Schemes` 子键，再调
  `SystemParametersInfo(SPI_SETCURSORS, 0, NULL, SPIF_UPDATEINIFILE|SPIF_SENDCHANGE)` 即时刷新，无需注销。
- 准星的热区在正中心 `(16,16)`——点哪儿就是哪儿，不会像箭头那样偏左上。
- `tools\draw_check.ps1 -File xxx.cur -Out out.png`：用 Windows 自己的 `DrawIconEx(DI_NORMAL)`
  把光标画到白底上，看到的就是系统真正渲染的样子，改完可以立刻自检。

### 关于「边缘被切」的修复（v2）

第一版在 32px 下会出现直角块 / 断口，原因有三个，都已修掉：

| 原因 | 现象 | 修法 |
|---|---|---|
| 图形 + 辉光顶到 32×32 画布边界 | 四臂末端被切平，出现直角缺口 | 构图内缩（`render(pad=…)`），四周留 2–3px 空边 |
| AND mask 阈值取 `alpha < 8` 就裁 | 走 GDI 路径（远程桌面常如此）时，半透明辉光被当成完全不透明画出来 → 方块 | 阈值提到 `alpha < 128` |
| 32px 放不下外环 + 辉光 + 粗描边 | 环和四臂糊成一团「花」 | 32px 版去掉外环、去掉高斯辉光，改成粗臂 + 中心点，描边压到 0.45 |


## 六、注意

- 这是桌面指针皮肤，**不是游戏内准星**；全屏独占游戏会锁系统指针，桌面/窗口化下有效。
- 64 px 版在 100% 缩放下会被系统缩到 32 px 显示、略微发软；要最锐利用 32 px。
- 指针变成准星后，"点击点"在中心而非左上角——这是准星该有的行为，但前几分钟会有点不习惯。
