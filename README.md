# Luma · Netflix 简体与播放助手

[安装 Luma 用户脚本](https://raw.githubusercontent.com/Utosai/Netflix-Luma/main/Luma.user.js) · [版本记录](https://github.com/Utosai/Netflix-Luma/commits/main/)

在 Netflix 网页按 **Alt + N** 打开设置面板。界面和字幕可以分别开启繁体转简体，也可以单独调整字幕字号和颜色。转换依赖页面上可读取的中文文本，无法翻译外语或转换视频中烧录的字幕。

## 安装与更新

1. 在 Edge 或 Chrome 安装 [Tampermonkey](https://www.tampermonkey.net/)，按浏览器提示允许用户脚本运行。
2. 停用旧版 Luma 解压扩展，点击上方安装链接，在脚本管理器中确认安装。若只看到源码，可将完整内容复制到新建脚本并保存。
3. 刷新 [Netflix](https://www.netflix.com/)，按 **Alt + N** 或使用脚本菜单打开设置。原扩展的设置不会自动迁移。

脚本管理器保存脚本和设置，安装后无需保留下载文件。已手动安装 1.0.1 的用户请通过上方链接更新一次。自 1.0.2 起，管理器可从本仓库 main 分支检查更新，检查频率取决于管理器设置。

## 播放操作

| 操作 | 功能 |
| --- | --- |
| 轻按 ← / → | 快退或快进，步长可调 |
| 长按 → | 临时倍速，松开恢复 |
| 滚轮 | 调节音量 |
| Shift + 滚轮 | 调节亮度 |

可在面板中配置播放手势、右键菜单、播放统计和自动跳过片头。Netflix 更新页面结构可能影响部分功能。建议用桌面浏览器网页版，商店版兼容性未经验证。

## 第三方组件

脚本内嵌 [opencc-js 1.4.2](https://github.com/nk2028/opencc-js)（MIT）和 [opencc-data](https://github.com/nk2028/opencc-data) 衍生词典（Apache-2.0）。版权与许可全文保留在脚本末尾。繁简转换在浏览器本地完成。

这是独立开发的非官方工具，与 Netflix 无隶属关系。
