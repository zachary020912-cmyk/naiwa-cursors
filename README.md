# 奶蛙 (Naiwa) 3D 动态鼠标指针套装 · Windows & macOS

一套软萌哑光 3D 风格的「奶蛙」鼠标指针套装（17 款状态），包含 **Windows 一键安装版（`.cur` / `.ani`）** 与 **macOS Mousecape 主题包（`.cape`）**。

> **⚠️ 授权与使用说明**：本套装**仅限个人免费自用**，请勿二次搬运/二传、倒卖、再分发或用于任何商业用途。

---

## 直接下载（Release `v1.0.0`）

| 平台 | 下载链接 | 大小 | 内含内容 |
| :--- | :--- | :--- | :--- |
| **Windows** | [下载 `YellowBuddy_Windows_Cursors_v3.zip`](https://github.com/zachary020912-cmyk/naiwa-cursors/releases/latest/download/YellowBuddy_Windows_Cursors_v3.zip) | ~490 KB | 15 个静态 `.cur` + 2 个动态 `.ani`（32/48/64px 三档高清层）+ `Install.inf` 一键安装脚本 |
| **macOS** | [下载 `Naiwa_macOS_Cursors.zip`](https://github.com/zachary020912-cmyk/naiwa-cursors/releases/latest/download/Naiwa_macOS_Cursors.zip) | ~3.6 MB | Mousecape `.cape` v2.0 主题（1x/2x/5x HiDPI，含 Sequoia/Tahoe 别名）+ 17 张 256×256 透明 PNG + 2 张 12 帧动效精灵图 + 中文说明 |

> 也可以直接去 [Releases 页面](https://github.com/zachary020912-cmyk/naiwa-cursors/releases/latest) 查看全部文件。

### 文件校验（SHA-256）

```text
06bef745fad191d3f931da6dc2914faca320b185e91bb20cb55e4264dd21ab24  YellowBuddy_Windows_Cursors_v3.zip
1c9f18a06d92bb1d9ff1698b1ab2606be75704623c663177b115d7031bf8ac27  Naiwa_macOS_Cursors.zip
```

---

## 预览

### 动态预览（Windows v3）

![奶蛙动态预览](./previews/windows_animated_preview.gif)

![后台忙碌跑步动画特写](./previews/working_in_bg_closeup.gif)

![跑步帧与 Move/Link Select 细节](./previews/windows_showcase.png)

### 全套总览（macOS `.cape` v2.0）

![奶蛙 macOS 版总览](./previews/macos_overview.png)

---

## 安装教程

### Windows（10 / 11）

1. **先完整解压** `YellowBuddy_Windows_Cursors_v3.zip`（不要直接在压缩包内点安装）。
2. 进入 `01_Cursors_Windows/`，右键 **`Install.inf` → 安装**（Windows 11 请先点「显示更多选项 → 安装」）。
3. 打开 **设置 → 蓝牙和其他设备 → 鼠标 → 其他鼠标设置 → 指针**。
4. 在「方案」下拉框选择 **`Yellow Buddy (3D)`** → 点击 **应用 → 确定**。
5. **恢复默认**：同一页面切回「Windows 默认（系统方案）」→ 应用。

> 备注：Windows v3 包已将 Link Select 手掌更新为与角色一致的渐变手，其余素材与动画保持定稿；包内附带说明文件 `README_Cursors.txt` 标题未改仍标 `v2`，以本页说明为准。

### macOS（需配合开源工具 Mousecape）

> 本压缩包**不包含**第三方软件安装包，请自行从官方开源仓库下载最新版 Mousecape。

1. 下载并安装开源工具 [Mousecape](https://github.com/alexzielenski/Mousecape/releases)（拖入「应用程序」后打开）。
2. 菜单栏点击 **Mousecape → Install Helper Tool**（输入密码授权）。
3. 打开 **系统设置 → 辅助功能 → 显示 → 指针**，点击 **「还原颜色」**，大小先保持默认。
4. 把 `01_Mousecape_Theme/Naiwa_macOS_Cursors.cape` 拖进 Mousecape 窗口（或 `File → Import Cape`）。
5. 双击 **`奶蛙 3D 动态光标 (Naiwa)`** 应用（建议勾选 `Apply at Login` 开机自动生效）。
6. **恢复默认**：在 Mousecape 中选中该主题 → 右键 `Unapply`（或 `Remove Cape`）。

> 兼容性说明：已预置旧版键（`Arrow` / `IBeam`）及新版系统兼容别名（`ArrowS` / `IBeamS`）。极少数系统弹窗/沙盒窗口会短暂闪回默认箭头，属 macOS 系统机制限制。

---

## 版权与声明

保留所有权利（All Rights Reserved）。详见 [`LICENSE`](./LICENSE)。
**仅限个人免费自用，禁止二传、倒卖、再分发或用于商业用途。**
