![G-Bible · AL-1S Android 自动化](https://raw.githubusercontent.com/G-Bible/.github/main/profile/banner.svg)

**简体中文** · [English](https://github.com/G-Bible/.github/blob/main/profile/README.en.md)

G-Bible 维护 **[AL-1S](https://github.com/G-Bible/al1s-platform)**，一个可自托管的 Android 设备自动化平台。你可以在浏览器里查看手机画面、编写 Maa 脚本、安排定时任务，再通过执行截图和诊断记录排查失败原因。

设备可以通过 Linux 主机上的 ADB 接入，也可以在手机上安装 Android 终端，直接连接平台。按需部署 Bot 后，还可以使用 QQ 对话、绘图和搜图功能，或将符合规则的 Discord 消息转发到 QQ 和邮箱。

## 从哪里开始

| 我想做什么 | 仓库 | 入口 |
| --- | --- | --- |
| 自建平台，配置调度、存储和通知 | [al1s-platform](https://github.com/G-Bible/al1s-platform) | [部署指南](https://github.com/G-Bible/al1s-platform/blob/main/al1s-deployment/README.md) |
| 开发管理界面，修改脚本编辑器或任务中心 | [al1s-frontend](https://github.com/G-Bible/al1s-frontend) | [页面与源码对照](https://github.com/G-Bible/al1s-frontend/blob/main/README.md#从页面找到代码) |
| 接入设备，构建终端镜像或手机应用 | [al1s-terminal](https://github.com/G-Bible/al1s-terminal) | [Linux](https://github.com/G-Bible/al1s-terminal/blob/main/README.md#linux-终端容器) · [Android](https://github.com/G-Bible/al1s-terminal/blob/main/README.md#android-apk) |
| 验证代码改动，管理自动化用例 | [test-platform](https://github.com/G-Bible/test-platform) | [按变更选测](https://github.com/G-Bible/test-platform/blob/main/README.md#按变更选测) · [用例中心](https://github.com/G-Bible/test-platform/blob/main/README.md#用例中心) |

## 获取源码

递归克隆平台仓库会同时检出与它配套的前端和终端版本。

```sh
git clone --recurse-submodules https://github.com/G-Bible/al1s-platform.git AL1S
```

如果要运行自动化测试，在同一父目录下单独克隆测试平台，让 `AL1S/` 和 `test-platform/` 并排存放。

```sh
git clone https://github.com/G-Bible/test-platform.git test-platform
```

[开发指南](https://github.com/G-Bible/al1s-platform/blob/main/docs/README.md) · [系统架构](https://github.com/G-Bible/al1s-platform/blob/main/docs/design.md) · [反馈问题](https://github.com/G-Bible/al1s-platform/issues)
