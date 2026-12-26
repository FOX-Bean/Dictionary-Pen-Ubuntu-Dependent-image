# X7P_DUALBOOT 3.0.0 — 完整内嵌镜像版

交付文件: `X7P_DUALBOOT-3.0.0-store-both.amr`

- 大小: **1,068,006,382 bytes**
- sha256: `95cd23ebc721bbf2aa63d9072cb27d66ba150bb20921e993433c3597406b8593`
- APPID: 8009892108921203
- 内嵌: bootstrap/runtime、WeChat 4.1.13 arm64 .deb、QQ 3.2.28 arm64 .deb、617,459,712 B Ubuntu slim EROFS 镜像

## 修复
- 开机 Ubuntu logo 静态 splash 恢复（bootstrap runtime 补回 x7lab-splash/x7lab-early-powerd）。
- 新紫色 New_Desktop 五槽桌面，左右滑动；点槽只选中，点「点击启动」才运行。
- 设置/安装软件页可点按：安装 LinuxSoftware 中下一个未安装的 .deb；完成后回应用页。
- 安装 LinuxSoftware 的微信、QQ 后桌面显示两张卡（真机验证）。
- 右栏 HUD 仅图标：放大/缩小/拖动开关/退出；隐藏鼠标指针。
- 全新干净环境（无 /userdisk/x7lab、无镜像）安装启动：bootstrap 自动从 payload 复制并校验 617MB 镜像。

## miniapp_cli 大小实测
- 有效 ZIP 结构的 500MB、600MB、1.068GB 测试 AMR 均 `ret:0` 安装成功。
- 450,545,892 B 正式 AMR 成功；1,068,006,382 B 内嵌镜像正式 AMR 清洗环境安装启动成功。
- 因此本次 617MB 镜像完整内嵌，不再依赖 GitHub 下载。旧 release 已删除。

详见 manifest.json。