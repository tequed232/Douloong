<div align="center">

<img src="previews/neutral.png" width="180" alt="豆龙">

# 豆龙 · Doulong

**一只在你工作时陪着你的软萌小龙。**

原版自定义宠物素材 · V2 动画图集 · 9 套动作 · 16 向视线

*An unofficial fan-made companion for ChatGPT and Codex.*

</div>

## 🐲 领养豆龙 / Adopt Doulong

| ChatGPT 网页版 / Web | ChatGPT / Codex 桌面端 / Desktop |
| :---: | :---: |
| [下载 V1 图集 PNG](https://raw.githubusercontent.com/tequed232/Douloong/33157443bbff6edc9bfc9215bf4cd87f08b9dfae/assets/spritesheet-v1.png) | [下载 V2 图集 PNG](https://raw.githubusercontent.com/tequed232/Douloong/33157443bbff6edc9bfc9215bf4cd87f08b9dfae/assets/spritesheet-v2.png) |
| 设置 → 个性化 → 宠物 → 上传宠物 | 支持 V2 的客户端可使用下方安装链接 |

**桌面端快捷安装 / Quick install**：复制下面完整链接，在 Windows 按 `Win + R` 粘贴并回车；macOS 可在浏览器地址栏粘贴完整链接并打开。已安装且支持此功能的客户端会打开宠物安装流程，确认预览后安装。

```text
codex://pets/install?name=%E8%B1%86%E9%BE%99&imageUrl=https%3A%2F%2Fraw.githubusercontent.com%2Ftequed232%2FDouloong%2F33157443bbff6edc9bfc9215bf4cd87f08b9dfae%2Fassets%2Fspritesheet-v2.png&spriteVersionNumber=2
```

无需重新生成形象。若 GitHub、浏览器或系统不允许打开 `codex://` 链接，请按下方的[手动安装教程](#如何导入--installation)操作。

原图直链已核对；实际安装需客户端支持，自定义宠物功能也可能因账号或工作区而不同。

## 动画预览 / Animation previews

![完整动作展示](previews/doulong-motion.gif)

### 九种状态 / Nine states

| 待机 Idle | 向右奔跑 Run right | 向左奔跑 Run left |
| :---: | :---: | :---: |
| ![待机](previews/idle.gif) | ![向右](previews/running-right.gif) | ![向左](previews/running-left.gif) |
| **挥手 Waving** | **跳跃 Jumping** | **失败 Failed** |
| ![挥手](previews/waving.gif) | ![跳跃](previews/jumping.gif) | ![失败](previews/failed.gif) |
| **等待 Waiting** | **工作中 Working** | **检查 Review** |
| ![等待](previews/waiting.gif) | ![工作中](previews/running.gif) | ![检查](previews/review.gif) |

### 额外动画 / Additional animations

| 待机 → 跳跃 → 待机 | 360° 视线（16 个方向） |
| :---: | :---: |
| ![跳跃过渡](previews/idle-jump-idle.gif) | ![视线预览](previews/look-loop.gif) |

[全部帧一览](previews/contact-sheet-final.png) · [16 向视线一览](previews/look-directions.png) · [动作静帧](previews/motion-stills.png) · [MP4 预览](previews/doulong-motion.mp4)

## 如何导入 / Installation

网页版可直接下载 PNG；手动安装桌面版时，请先下载并解压仓库文件。不需要重新生成豆龙，也不用运行第三方安装脚本。

### 方式一：ChatGPT 网页版（适合上传文件）

1. 打开 [ChatGPT](https://chatgpt.com/)，登录自己的账号。
2. 进入 **设置 Settings → 个性化 Personalization → 宠物 Pet**。
3. 选择 **Upload pet / 上传宠物**。
4. 选中 `assets/spritesheet-v1.png`，填写名称「豆龙」，完成上传。
5. 在宠物列表里选择豆龙。

官方网页上传尺寸为 **1536 × 1872**、透明 PNG 或 WebP、≤ 20 MiB。因此先使用 V1 兼容图集；它保留全部九套基本动画。V2 图集多了 16 向视线和静止头像帧，如果当前上传界面明确支持 V2，可改用 `assets/spritesheet-v2.png`。

参考：[ChatGPT 官方宠物指南](https://learn.chatgpt.com/docs/pets)。功能是否开放取决于账号、客户端版本及工作区设置。

### 方式二：ChatGPT / Codex 桌面客户端（推荐 V2）

**Windows：**

1. 按 `Win + R`，输入 `%USERPROFILE%\.codex\pets` 并回车；若文件夹不存在，手动创建。若自定义了 `CODEX_HOME`，使用对应的 `pets` 子目录。
2. 将解压得到的整个 `doulong` 文件夹复制进去。文件结构应为：

   ```text
   %USERPROFILE%\.codex\pets\doulong\
     pet.json
     spritesheet.webp
   ```

3. 打开 ChatGPT / Codex 桌面应用 → **Settings → Pets → Refresh**，找到「豆龙」并选择。
4. 输入 `/pet` 或点击 Show pet，显示桌面宠物。

**macOS：** 在 Finder 按 `Shift + Command + G`，输入 `~/.codex/pets/`，将 `doulong` 整个文件夹放入该位置，再按以上设置步骤刷新。自定义 `CODEX_HOME` 的用户使用其 `pets` 子目录。

如果已经存在同名文件夹，先备份；不要直接覆盖其他宠物。本地安装按官方 [hatch-pet 打包结构](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/SKILL.md) 和 V2 图集格式准备。不同版本的客户端可能尚未支持 V2，本包未在另一用户的客户端上实机导入。如无法识别，请升级客户端、确认工作区允许自定义宠物，或用方式一上传 V1。

### 方式三：桌面端快捷安装链接（可选）

使用页面顶部的 **领养豆龙** 安装链接。它指向本仓库的 V2 原版图集（固定提交版本），不需要手动复制素材文件。安装流程是否可用取决于客户端版本及账号设置；如无法打开，使用方式二。

参考：[官方命令及深度链接文档](https://learn.chatgpt.com/docs/reference/commands#pets)。

### Dot 形象

若账号具有 Dot 自定义宠物功能，导入到该账号后可尝试在 Dot 的外观/自定义形象中选择豆龙。桌面本地安装不必然同步到网页或 Dot；不同界面支持情况以实际账号为准。

## 文件说明 / Files

| 文件 | 用途 |
| --- | --- |
| `assets/spritesheet-v2.png` | 原版 V2 透明 PNG，1536 × 2288 |
| `assets/spritesheet-v1.png` | 由原图集提取的 V1 兼容 PNG，1536 × 1872 |
| `doulong/pet.json` | 桌面宠物配置 |
| `doulong/spritesheet.webp` | V2 无损 WebP，像素与原版 PNG 一致 |
| `previews/` | 12 个 GIF、MP4 和预览图 |
| `SHA256SUMS.txt` | 文件校验值 |

V2 为 8 列 × 11 行，单帧 192 × 208 px，共 73 个动画和视线帧，另有 1 个静止头像帧。V1 为 8 列 × 9 行，57 个动作帧。

## English quick start

- **Web:** Settings → Personalization → Pet → Upload pet. Upload `assets/spritesheet-v1.png`, name it Doulong and select it.
- **Desktop:** Copy the complete `doulong` directory into `%USERPROFILE%\.codex\pets\` (Windows) or `~/.codex/pets/` (macOS), or the pets directory under your custom `CODEX_HOME`. Refresh Settings → Pets, then select 豆龙 and run `/pet`. V2-compatible clients required.
- See the [official pet docs](https://learn.chatgpt.com/docs/pets) for compatibility and access.

## 关于原版 / Fan-work notice

这是非官方的个人同人宠物素材，不代表 OpenAI 或任何其他品牌的官方角色、赞助或认可。原版发饰参考了 OpenAI 的标志，形象亦有同人设计来源；本导出包不授予第三方标志或角色的使用权，也未声明开源许可。公开再分发、商用或发布前，请确认相关权利与 [OpenAI 品牌指南](https://openai.com/brand/)。

