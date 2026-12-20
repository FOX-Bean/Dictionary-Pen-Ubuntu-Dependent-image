# Dictionary-Pen-Ubuntu-Dependent-image

X7P_DUALBOOT 2.0 的 Ubuntu 24.04 arm64 根盘镜像（B 槽）的**分片存放仓库**。这个仓库本身只有清单；2.2 GB 的 EROFS 镜像作为 GitHub Release 附件提供，以避开单个 git 文件的 100 MB 限制。

## 镜像清单

- 文件：`x7lab_b_ubuntu_wechat.erofs`
- 总大小：2,196,680,704 字节（2.2 GB）
- sha256：`e0398d7dd98437a38f6455d04309511f9335334068b6ce1df041fc55d34e8edb`
- 分片：21 个（`x7lab_b_ubuntu_wechat.erofs.part00` … `part20`，每片 100 MiB，最后一片 99,528,704 B）
- Release：https://github.com/FOX-Bean/Dictionary-Pen-Ubuntu-Dependent-image/releases/tag/v2.0.0
- 逐片校验：`parts.txt` / `manifest.json`
- 文件系统：Ubuntu 24.04 noble arm64，EROFS，卷标 `X7LAB_UBU_WECH`（15 字符；16 字符卷标会拒挂）
- 内含：Weston 10 运行时 + WeChat Linux arm64 4.1.13.29 + Python/GTK 依赖；放在 X7 Pro 的 system_b (p11)

## 设备上安装

X7P_DUALBOOT 2.0 的“启动 Ubuntu”会检查 `/userdisk/img/`，没有该镜像时会自动从本仓库的 Release 拉取并逐片校验。

手工安装等价于：
```sh
mkdir -p /userdisk/img
cd /userdisk/img
# 依次下载 21 个 part 文件到当前目录（浏览器或 curl 均可）
cat x7lab_b_ubuntu_wechat.erofs.part?? > x7lab_b_ubuntu_wechat.erofs
sha256sum x7lab_b_ubuntu_wechat.erofs
# 应为 e0398d7d...34e8edb
```

`part00`…`part20` 必须按序号拼接。每一片可对照 `parts.txt` 校验；全部拼好后必须得到上面的 sha256。

## 来源 / 恢复

- 对应的系统_b 槽从原厂 stock system_b 备份开始做；原厂整盘备份与脚本在设备的 `/userdisk/x7lab/backup/`。
- 要回原厂系统：在 Ubuntu 的悬浮 HUD 点“退出并还原原厂”，或 5 秒内按 5 次电源键。会切回 stock A 并关闭扩展 swap。
- 微信登录数据 HOME 在 `/userdisk/x7lab/home`，退出 Ubuntu 时不删除（2.0 起）。
