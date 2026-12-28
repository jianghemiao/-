# 个人课表 / SchedR 发布仓库

本仓库目前用于托管 SchedR（个人课表 Android 版）的 Release 安装包和更新说明。

- 下载安装包：https://github.com/jianghemiao/-/releases/latest
- 包名：com.schedule.rachelding.debug
- 当前版本：2.1.103（versionCode 259）
- 更新方式：2.1.102 及更早版本需手动安装一次 2.1.103；从 2.1.103 起，后续版本可在 App 内检查、下载并调起 Android 系统安装器（每次仍需在系统界面确认安装）。

## 发布规则

- Release 标签去掉前缀 v 后需等于 APK 的 versionName，例如 v2.1.104 ↔ 2.1.104；
- APK 的 versionCode 必须递增；
- 必须使用与已安装版本相同的签名证书，否则无法覆盖安装；
- Release 资源中上传一个以 .apk 结尾的安装包。

## 许可与来源

本项目基于 MIT 协议的 Youwu 修改而来，保留原项目版权与许可声明；作者额外声明禁止商用。具体以安装包和文档内的许可说明为准。