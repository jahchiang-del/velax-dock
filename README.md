# Velax Dock

Velax（光帆码头）为跨语言、跨网络办公的人做小体量的通信工具。

## CiaoCall

Windows / Linux 桌面通话台：

- 通话实时双语字幕与同声传译
- AI 寻呼机：语音留言、消息、提醒
- BYOK，自带 AI 与 SIP 凭据；我们不是电信运营商
- SIP 直连 / BYOC，蜂窝与卫星链路

当前 Windows 版本 1.5.3（安装包），Linux x64 1.5.3（tar.gz）；Android 1.6.1 APK 为预览版。
每台机器 14 天试用，一席位绑定一台设备。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 界面 | PySide6 6.12 |
| SIP | pjsua2（PJSIP 的 SWIG 绑定） |
| 打包 | Python 3.12（pjsua2 的 pyd 绑定 3.12） |
| 站点 | Cloudflare Pages + Worker |
| 发布 | GitHub Releases（主）+ Cloudflare R2（镜像） |

## 链接

- 官网 https://velax.space
- 文档 https://velax.space/docs/
- 下载 https://velax.space/downloads/
- 发行版 https://github.com/jahchiang-del/velax-dock/releases

本仓库用于公开发布说明、版本文档与问题反馈，不含商业源码。

