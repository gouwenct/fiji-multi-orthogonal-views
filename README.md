# Fiji 多图 Orthogonal Views

每个源图像独立保留一组 XY/XZ/YZ 视图。v0.3.0 支持在 `Synchronize Windows` 中选中多个堆栈，按 **Shift+H** [批量打开正交视图](#多图-orthogonal-views-同步)。

![Demo](assets/orthogonal-multi-demo.gif)

## 安装

### 1. 下载完整 ImageJ（Fiji，推荐）

**[下载完整 Fiji / ImageJ v0.3.0（Windows 64 位）](https://github.com/gouwenct/fiji-multi-orthogonal-views/releases/download/v0.3.0/fiji-multi-orthogonal-views-full-v0.3.0.zip)**

完整包内置 Java、多图正交视图和 Snapshot。下载后可用 [SHA256SUMS.txt](https://github.com/gouwenct/fiji-multi-orthogonal-views/releases/download/v0.3.0/SHA256SUMS.txt) 校验文件。解压到新文件夹，运行 `Fiji.app/ImageJ-win64.exe`，即可使用批量打开功能。

### Snapshot 快照

Fiji 副本中的 `Plugins > Snapshot` 可以把多张 TIFF 的图像状态保存成一个 `.zip`，之后一次恢复整批图像。具体操作和后续批量结果的生成约定见 [SNAPSHOT.md](SNAPSHOT.md)。

**[下载独立 Snapshot 插件包](https://github.com/gouwenct/fiji-multi-orthogonal-views/releases/download/snapshot-v0.1.0/Snapshot-standalone-v0.1.0.zip)**，或直接下载 [Snapshot.jar](https://github.com/gouwenct/fiji-multi-orthogonal-views/releases/download/snapshot-v0.1.0/Snapshot.jar)。将 JAR 放入 `Fiji.app/plugins/`，重启后使用 `Plugins > Snapshot` 常驻面板。依赖、旧版替换和拖放功能的区别见 [独立插件安装](SNAPSHOT.md#独立插件安装)。

### 2. 为现有 Fiji 安装补丁（可选）

升级已有 Fiji 时，请[下载 v0.3.0 独立补丁包](https://github.com/gouwenct/fiji-multi-orthogonal-views/releases/download/v0.3.0/fiji-multi-orthogonal-views-patch-v0.3.0.zip) 并解压。保存图像并关闭 Fiji，在含有 `tools` 的补丁目录运行以下命令，将路径改为你的 Fiji 安装路径。

```powershell
python tools/apply_patch.py "D:\Path\to\Fiji.app\jars\ij-1.54p.jar"
```

安装器需要 Python 3.8 或更高版本。对 v0.2.0 完整包和内置同步修复版，安装器先备份 JAR，再单独更新正交视图类。对原版和 v0.1.0，安装器还会更新 Snapshot 拖放类和恢复脚本。支持的 JAR 哈希和回退步骤见 [PATCH.md](PATCH.md)。

历史版本见 [Releases](https://github.com/gouwenct/fiji-multi-orthogonal-views/releases)。

## 让 Agent 安装

把下面提示词复制给有本地文件操作能力的 Agent：

```text
请帮我安装支持多图 Orthogonal Views 的 ImageJ（Fiji）：
https://github.com/gouwenct/fiji-multi-orthogonal-views/releases/tag/v0.3.0

下载 full 完整包，校验 Release 的 SHA256SUMS.txt 后解压到独立目录。
只有我明确要求更新已有 Fiji 时，才下载 patch 补丁包，按 PATCH.md 校验基础
JAR 哈希并使用 tools/apply_patch.py 安装，保留备份。需要关闭 Fiji 时先提醒我保存图像。
安装后在 Synchronize Windows 选中两个堆栈，验证 Shift+H 能一次打开两组
XZ、YZ 视图，并报告安装路径和结果。
```

## Git

```bash
git clone https://github.com/gouwenct/fiji-multi-orthogonal-views.git
```

这是非官方 Fiji 修改版。完整 Fiji 的原许可证和第三方声明保留在发行包中。

v0.2.0 支持把 Snapshot ZIP 直接拖到 ImageJ 主窗口、工具栏或状态栏，自动恢复快照。

## 多图 Orthogonal Views 同步

### 在 v0.3.0 中批量打开

1. 恢复 Snapshot ZIP 或打开多张堆栈。
2. 打开 `Analyze > Tools > Synchronize Windows`，按住 Ctrl 选中要比较的原始图像。
3. 按 **Shift+H** 或运行一次 `Image > Stacks > Orthogonal Views`，为选中且有多层 Z 的图像打开 XZ、YZ。再次执行只补开缺少的视图。

多选时以面板的选择为准，活动图像可以在选择之外。选中少于两项时，命令按原方式开关当前图像的正交视图。开启 `Sync cursor` 和 `Sync z-slices` 可联动交叉点和 Z 层。升级方法见[批量打开正交视图](PATCH.md#批量打开正交视图)。

### 使用 Fiji 插件 Sync Windows

v0.2.0 和 v0.3.0 都可以使用 Fiji 插件 `Sync Windows` 同步已打开的正交视图。

1. 打开 A、B、C 三个堆栈，并分别运行 `Image > Stacks > Orthogonal Views`。
2. 运行 `Analyze > Tools > Sync Windows`，按 Ctrl 在列表中选中 A、B、C 的原始图像名称。无需选派生的 XZ/YZ 窗口。
3. 保持 `Sync Cursor`、`Sync z-Slices` 和 `Image Coordinates` 开启，关闭 `Image Scaling`。

两个命令的打开顺序均可，也可以关闭后重新打开 Sync Windows。在任一已选源图像的 XY、XZ 或 YZ 视图中单击或按住左键拖动，其他已选源图像的三个正交视图会一起更新。单纯悬停不会切换截面。

没有加入 Sync Windows 列表的图像保持独立。关闭 `Sync Cursor` 可停止截面交叉点联动；关闭 `Sync z-Slices` 可保留各图像自己的 Z。`Unsynchronize All` 停止全部同步。

同步按像素坐标进行。不同图像尺寸会把交叉点裁剪到目标图像范围；精确配准仍要求图像使用相同像素几何。修复原因和鼠标回归检查见 [PATCH.md](PATCH.md)。

拖动和视图刷新限制为最多约 30 次/秒，并合并重复刷新。松开鼠标会提交最终位置，无需更改 Sync Windows 的设置。测试条件和前后测量见 [PATCH.md](PATCH.md#同步拖动性能v020)。
