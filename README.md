<div align="center">

# 泥工 · 河南工学院校内学习生活 App

**河南工学院喜鹊儿平替：一个 App 直连青果（强智/Kingosoft）教务，查课表、成绩、考试、空闲教室全搞定**

原生 Android（Kotlin + Jetpack Compose + Chaquopy Python 桥接）打造，支持无验证码登录河南工学院教务系统与统一身份认证，集课表管理、成绩查询、考试安排、空闲教室、班级课表、调课消息、学校资讯、在线报修、倒数日、校内地图导航、校园网自动认证、三平台快递取件码与磨砂玻璃桌面小部件于一体。

![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B%20(arm64--v8a)-3DDC84?logo=android&logoColor=white)
![Kotlin + Compose](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-0EA5E9.svg)

</div>

## 简介

「泥工」是河南工学院版校内学习生活一站式 App，定位为**官方喜鹊儿客户端的开源平替**：

- 喜鹊儿只有课表/成绩等基础查询，「泥工」在覆盖教务全场景之外，还整合了校内导航、校园网认证、快递取件码、倒数日、桌面小部件等生活工具；
- 数据全部来自学校官方系统（教务系统 / 统一认证 / 学校官网），不经过任何第三方服务器；
- 账号密码只保存在本机（可选的记住密码走 Android Keystore 加密落盘），会话 Cookie 加密缓存在应用私有目录。

## 功能

| 模块 | 说明 |
| --- | --- |
| 课表 | 喜鹊儿通道直连 + 网页通道回退，双周/单双周/调课精确展示，支持课程笔记、手动加课、桌面小部件 |
| 学习通待办 | 「学习」Tab 角标直接显示未交作业/考试数量，点击进入分课程清单（可看限时任务、课表异动） |
| 成绩 | 具体分数 + 学分绩点统计 + 按学期过滤，支持成绩单长图导出 |
| 考试 | 考试安排按学期查询（时间/地点/座位号） |
| 空闲教室 | 全校 440 间教室实时空闲查询（数据来自教务官方页面） |
| 班级课表 | 按班级查全班课表（教务不开放按学号/姓名直查，此为官方「全校课表」通道） |
| 调课消息 | 教务调课通知实时同步 |
| 上课时间 | 教务官方作息时间一键同步（可手动微调） |
| 学校资讯 | 学校官网要闻分页浏览 |
| 在线报修 | 学校后勤官方报修表单内嵌 |
| 校园地图 | 平原路校区校内步行导航（教学楼/食堂/快递/宿舍/生活服务） |
| 校园网 | 深澜 srun 认证门户自动认证 + 断线自动重连 |
| 快递 | 淘宝菜鸟 / 拼多多 / 京东取件码聚合 |
| 倒数日 | 公历/农历正数倒数、置顶高亮、2×2 / 4×2 桌面小部件 |
| 更新检查 | 「关于 → 检查更新」直连本项目 Release 比对内部 build 号，有新版一键前往下载 |

## 下载

- 最新 APK：仓库 [Releases](https://github.com/Xery11/nigong-HAIT/releases) 页（`nigong-arm64.apk`，Android 8.0+ / arm64-v8a）
- 源码包：Releases 页 `source.zip`（已剔除签名密钥与本地配置）

> 版本号约定：应用内对外版本号随发布递增（当前 1.1.1），内部 build 号同步递增；「关于 → 检查更新」按内部 build 号判断新旧。历史版本在 Releases 页面保留可查。

## 数据来源与免责声明

- 本应用数据来自河南工学院教务系统（jwnew.hait.edu.cn）、统一身份认证（sfrz.hait.edu.cn）与学校官网公开页面；
- 本应用为**学习交流用途**的开源实现，与学校官方「喜鹊儿」App 及青果公司无关；
- 请勿高频调用教务接口或用于任何违反学校规定的用途，由此产生的一切后果由使用者自行承担；
- 登录教务会占用学校网关的单设备在线会话（登录本应用可能使手机上的官方喜鹊儿掉线，反之亦然）。

## 关于本项目与原作

本项目为开源项目 **[zzhouse666/nigong-HAUTers](https://github.com/zzhouse666/nigong-HAUTers)**（河南工业大学版「泥工」，MIT License）的**河南工学院适配版**：

- 原项目面向河南工业大学正方教务，本项目将教务接入层整体重写为河南工学院青果（强智/Kingosoft）协议（网页通道 + 喜鹊儿通道，纯 Python 实现），并完成河工院全量适配（教务地址、校历、作息、校内地图、文案等）；
- 遵循原项目 MIT License 开源，原作者版权声明保留于 [LICENSE](./LICENSE)；
- 尊重原作者：本项目不冒用原作者名义，仅作适配分支发布。

## 联系作者

- 反馈问题、功能建议：QQ **743570496**（App 内「我的 → 关于 → 联系作者」点击即可复制）。

## 自行构建

环境要求：JDK 17、Android SDK（compileSdk 36）、Python 3.13（Chaquopy 插件会自动下载对应版本）。

```bash
# 1. 配置签名（复制示例文件后填入你自己的 keystore）
cp keystore.properties.example keystore.properties
cp local.properties.example local.properties   # sdk.dir 指向你的 Android SDK

# 2. 构建（Linux）
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
./gradlew assembleRelease

# 产物：app/build/outputs/apk/release/app-release.apk
```

源码目录 `source.zip` 已排除签名密钥与本地配置，开箱即可按上述步骤构建（需自备签名）。

## 源码结构

```
app/src/main/java/com/hait/hegong/    # Kotlin UI 与业务（Jetpack Compose）
app/src/main/python/schedule_bridge.py      # 青果教务桥接层（网页协议 + 喜鹊儿协议，约 3100 行）
app/src/main/python/test/                   # 桥接层单元测试
```

## License

[MIT](./LICENSE) © 2026 原作者（Youwu contributors）与河工院适配版贡献者。
