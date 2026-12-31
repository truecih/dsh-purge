# 来源、署名与重建说明

本仓库是 **[YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)** 的社区移植分支，由 [@mmparko](https://github.com/mmparko) 的上游存档镜像重建而来，现由本 fork 维护 DSH 新版本适配。

- 当前版本：`1.1.72-dsh0.4.1-alpha.1`（本地移植）
- 目标：DSH `0.4.1-alpha.1`；同时支持 DSH `0.4.0-rc.2`
- 改动与验证范围见 [PORTING-0.4.0.md](./PORTING-0.4.0.md)

## 一、署名与使用要求

| 项 | 内容 |
| --- | --- |
| 原项目 | **dsh-purge — DeepSeek Harness 破甲**（让所有模型都能破甲，不同模型可换不同提示词） |
| 原作者 | **YuJunZhiXue**（[@YuJunZhiXue](https://github.com/YuJunZhiXue)） |
| 原仓库 | <https://github.com/YuJunZhiXue/dsh-purge> |
| 原许可证 | MIT License（本仓库 `LICENSE` 原样保留） |

**本项目的名称、思路、原版代码、提示词的一切权利与署名均归原作者。** 本分支仅做 DSH 新版本兼容移植，不主张对原作的原创性。

按上游 README「署名要求」：**借用本项目的名称、思路、代码或提示词，必须署名，并写明来源仓库。** 基于本仓库二开、分发、集成，必须保留本说明与原仓库链接。原项目的非盈利条款同样沿用：**不得用于卖课、卖插件、卖 token、倒卖等收费行为。**

## 二、本仓库的形态

- 本仓库是**本地移植版插件目录的整库快照**，不是上游 git 历史的镜像。
- `master` 为单一根提交（无父提交）；只保留指向当前移植版的 tag。上游历史、原 73 个版本 tag、PR 归档与 issue 存档不再包含在本仓库中。
- 重建前抓取的旧镜像备份（含全部分支、tag 与存档）保存在移植维护者的本地工作区 `dsh-purge-github-backup-20261231.tar.gz`，不在本仓库内分发。
- 上游原版 README 等文件保留用于署名与说明；本地移植改动集中在 `lib/core.js`、`lib/identity.js`、`lib/desktop.js`、`cordis.patch.yml`、`package.json` 及移植说明文档。

## 三、验证边界

- **0.4.1-alpha.1**：对 npm 发布的干净包树完成补丁应用、语法检查与幂等回归；未在该版本桌面壳内启动验证。
- **0.4.0-rc.2**：本机真实桌面端已加载插件并通过运行日志验证；2026-12-31 22:32（+08:00）又补齐了 #9、#12、#26 三处落盘，需重启 DSH 后加载，详见移植说明。
