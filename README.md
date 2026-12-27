# 唯寻团队版 · 本地部署

在自己的 Codex 桌面端登录。无需登录 GitHub，无需共享账号。请勿在公开仓库中放入业务文件、运行记录、口令或个人信息。

1. 在左侧「项目」旁点「＋」，选「本地」。名称填「唯寻团队版」，新建本机空文件夹并设为主文件夹。在这里新建聊天。
2. 复制下方整段发给 Codex。按需确认本机项目与安装所需的权限。正式安装包请从下方指定版本下载，仓库源码 ZIP 不含完整程序。
3. 展开该项目，点开五个聊天核对首条回复。若只有文件检查通过，请在原安装对话里要求继续补齐缺失的聊天，别重复安装。

```text
请在当前空白本地项目部署唯寻团队版 RC2，直接匿名下载，失败可重试。保留旧工程，同版只补缺项。
https://github.com/kuohao101-commits/weixun-team-setup/releases/download/team-v1.0.0-rc.2/Weixun-Team-1.0-RC2.zip
解压前核对 SHA-256，必须等于
c7eb3c6471cde11730925d7f13872bedab3f4c50c44f6b81c25225eaaf5955a0
将 Weixun 内的内容直接放到项目根目录，按 AGENTS.md 和部署说明.md 安装。请按桌面项目与聊天.md 在本项目左侧创建总控、选题、写作、剪辑、封面五个独立聊天，逐一回读归属和首轮回复。分开报告安装和聊天结果，缺项请说明。只部署，不创作、不发布。
```

[查看 RC2 发布附件](https://github.com/kuohao101-commits/weixun-team-setup/releases/tag/team-v1.0.0-rc.2) · [两页部署指南](https://github.com/kuohao101-commits/weixun-team-setup/releases/download/team-v1.0.0-rc.2/Weixun-Guide.pdf) · [可复制的指令](https://github.com/kuohao101-commits/weixun-team-setup/releases/download/team-v1.0.0-rc.2/Weixun-Deploy.txt)

## 环境和验收

建议 Windows x64 或 Apple 芯片的 Mac（macOS 15 及以上），至少预留 4 GB。安装依赖与中文转写模型需联网。桌面端还须支持管理本地项目和聊天。应用若无法创建或回读聊天，请保留项目，按指南处理。脚本只负责本机环境，无法单独创建左栏聊天。

预期入口为 00-唯寻总控、01-唯寻小红书选题、02-唯寻小红书写作、03-唯寻口播视频剪辑、04-唯寻封面制作。各自拥有独立对话，按本机文件交接。不会自动同步其他同事的聊天。业务原片、剪映修改导出和真人封面需在目标电脑另验。

已装 RC1 的同事请保留原目录。要完整试跑 RC2，请在新项目和新空目录开始。不要将别人安装后生成的文件夹当安装包。
