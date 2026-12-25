<p align="center">
  <img src="./assets/icon.webp" width="104" alt="Duo Mockup Studio">
</p>

<h1 align="center">Duo Mockup Studio</h1>

<p align="center">
  一款为设计师打造的折叠屏三维样机工具，支持设计稿实时预览、自由视角调整、设备形态切换以及图片和动画视频导出。
</p>

<p align="center">
  <a href="./README.md">English</a> &nbsp; / &nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/latest/download/Duo-Mockup-Studio-v1.0.0-arm64.dmg"><img src="./assets/mac-zh.png" alt="下载 macOS 版" width="256"></a>
  <br>
  <sub>Apple Silicon · macOS 13 及以上 · <a href="https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/latest">版本说明</a> · <a href="https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/latest/download/Duo-Mockup-Studio-v1.0.0-arm64.dmg.sha256">SHA-256</a></sub>
</p>

![Solstice 时钟设计稿在左右折叠的内屏上展开](./assets/hero.png)

## 从手机到小型笔记本

从外屏开始，展开成横向平板，转至纵向，再折成小型笔记本。这段 10 秒演示由客户端的「多形态展示」预设直接导出。

[![多形态展示视频预览](./assets/showcase.gif)](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-demo.mp4)

[下载原始 MP4 演示视频](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-demo.mp4) · 1080p · 60 fps

## 在设备上预览自己的设计

- **整组替换设计稿。** 将外屏竖版、内屏横版和内屏竖版一起拖入，无需排序。应用会按尺寸和宽高比自动匹配，并保留单独上传的帐篷横版。只有匹配不明确或多份文件对应同一屏幕时，才会提示你指定位置或跳过。
- **一键清空。** 点击「管理设计稿」右侧的「一键清空」，即可移除全部设计稿和录屏，包括单独上传的帐篷横版。清空和整组替换都可以按 ⌘Z 一步撤销。
- **调整展示角度。** 拖动设备调节开合，用导航球旋转视角，或输入精确角度。也可以并排对比闭合与展开状态。
- **输出展示素材。** 复制透明 PNG、批量导出多种形态，或生成演示视频。编辑控件不会出现在成片中。

![macOS 客户端中的视角导航球、形态工具栏和属性面板](./assets/editor.png)

## 六种设备形态

完全闭合和外屏支撑默认共用一张外屏竖版设计稿。如需为支撑形态单独设置横版，在「管理设计稿 → 外屏」开启「帐篷模式独立适配」。关闭后仍会保留已上传的横版素材。其余四种形态使用内屏。

| 完全闭合 | 外屏支撑 | 横向展开 |
| :---: | :---: | :---: |
| ![完全闭合](./assets/closed.png) | ![外屏支撑](./assets/tent.png) | ![横向展开](./assets/landscape.png) |
| **左右折叠** | **纵向展开** | **上下折叠** |
| ![左右折叠](./assets/book.png) | ![纵向展开](./assets/portrait.png) | ![上下折叠](./assets/laptop.png) |

## 动画预设

| 预设 | 默认时长 | 动作 |
| --- | ---: | --- |
| 优雅展开 | 4 秒 | 从外屏缓缓展开，最终正面展示完整内屏。 |
| 左右摇摆 | 6 秒 | 向左右各偏转 25°，回到初始角度。 |
| 环绕展示 | 8 秒 | 匀速旋转一周，展示正面、边框与背面。 |
| 多形态展示 | 10 秒 | 从左侧翻开，转至纵向，再停在上下折叠形态。 |

还可选择轻盈悬浮、横竖切换、折叠悬停、镜头推进和形态对比。需要专注展示录屏时，选择「固定镜头」即可保持设备静止。

## 快捷操作

| 操作 | 手势或快捷键 |
| --- | --- |
| 折叠或展开 | 拖动设备 |
| 自由旋转 / 单轴旋转 | 按住空格 / 空格 + ⇧ 拖动 |
| 平面旋转 / 标准视图 | 拖动导航球外环 / 点击轴端点 |
| 缩放 / 适应画布 | 滚轮或双指捏合 / ⌘0 |
| 恢复正面 | 双击画布 |
| 播放或暂停视频 | 轻按空格 |
| 复制透明 PNG / 含背景复制 | ⌘C / ⇧⌘C |
| 粘贴设计稿 / 导出 | ⌘V / ⌘E |
| 撤销 / 重做 | ⌘Z / ⇧⌘Z |
| 纯净预览 / 取消操作 | Tab / Esc |
| 设置 | ⌘, |

## 安装说明

v1.0.0 适用于搭载 Apple Silicon 的 Mac，要求 macOS 13 或更高版本。此版本使用临时签名（ad hoc），未经 Apple 公证，系统可能阻止打开。

1. 将 [macOS 安装包](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-arm64.dmg) 和对应的 [SHA-256 校验文件](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/download/v1.0.0/Duo-Mockup-Studio-v1.0.0-arm64.dmg.sha256) 下载到同一文件夹。
2. 在该文件夹中打开终端，运行 `shasum -a 256 -c Duo-Mockup-Studio-v1.0.0-arm64.dmg.sha256`，确认结果为 `OK`。
3. 打开校验通过的 DMG，将 Duo Mockup Studio 拖入「应用程序」。

## 更新日志

本次新增「一键清空」和设计稿整组替换，修复了 H.264 和 HEVC 视频导出后画面发灰、饱和度偏低的问题，成片颜色更接近图片预览。

[查看 v1.0.0](https://github.com/ux-zuoyin/Duo-Mockup-Studio/releases/tag/v1.0.0) · [全部记录](./CHANGELOG.md)

## 问题反馈

请在 [Issues](https://github.com/ux-zuoyin/Duo-Mockup-Studio/issues) 中说明 macOS 版本、Mac 芯片和复现步骤。上传截图前，请隐去私人设计稿和本地文件路径。

---

© 2026 [Zuoyin](https://zuoyindesign.cn) · Duo Mockup Studio

三维模型由 [UnknownOrigin](https://sketchfab.com/UnknownOrigin) 在 Sketchfab 提供 · [Night Sky](https://sketchfab.com/3d-models/apple-iphone-duo-fold-night-sky-2026-animated-8dc41fb71bba4b99aa60f8186793f849) · [Star White](https://sketchfab.com/3d-models/apple-iphone-duo-fold-star-white-2026-animated-240492141edd4594ae13082a7fcbbb29) · [模型许可](https://sketchfab.com/licenses)

模型随应用分发的许可仍待确认。模型权利归各自权利人所有。禁止将模型作为独立文件提取、复制、重新发布、转发、分发或另作他用。设备效果图为非官方演示，本项目与 Apple 无关联。
