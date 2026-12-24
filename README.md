# 晴雨看板 · 在线更新

这里发布 Windows 电脑控制台和 Android 电视看板的签名更新包。

[查看最新版本说明](https://github.com/Eliauk0924/qingyu-updates/releases/latest) · [下载联合升级包](https://github.com/Eliauk0924/qingyu-updates/releases/latest/download/qingyu-update.qyp)

## 怎样更新

电脑和电视应已配对并连接到同一局域网。请在电视上开启「允许电脑控制」，退出设置和详情，回到看板主屏。

| 电脑控制台版本 | 操作 |
| --- | --- |
| 1.20.1 及以上 | 点击右上角「一键更新」，等待两端显示更新结果。 |
| 1.20.0 | 首次使用时点「一键更新 → 从 GitHub 更新」，填入 `Eliauk0924/qingyu-updates`，再点「检查并更新」。 |
| 早于 1.20.0 | 请先安装支持联合更新的电脑和电视应用。 |

电脑控制台升级后会自动重启。若只需更新看板页面，电视会自动加载新页面。若涉及电视应用安装，请按电视系统提示确认，安装后重新打开晴雨看板。

如果在线下载失败，可把上方的联合升级包下载到电脑，点「一键更新」中的本地升级入口，直接选择 `.qyp` 文件。

## 文件说明

- `qingyu-update.qyp` 供电脑校验并更新两端。
- `latest.json` 和版本对应的 `.qyu` 文件供电视页面更新使用。
- GitHub 生成的 Source code 压缩包只包含更新仓库文件，不能用作安装包。