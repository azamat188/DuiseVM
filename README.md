# DroidVM-X70i

> 在荣耀 X70i（MediaTek Dimensity 7025 Ultra · 8 GiB RAM）上尝试以 KVM 直通运行 PC 虚拟机的**开发底座**。免 Root、可构建、可导入、可审计——**但不代表已可运行完整系统**。

![License](https://img.shields.io/badge/license-MIT-blue)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1.0-7F52FF)
![Gradle](https://img.shields.io/badge/Gradle-8.9-02303A)
![TargetSDK](https://img.shields.io/badge/targetSdk-35-3DDC84)
![Build](https://github.com/your-username/DroidVM-X70i/actions/workflows/android-build.yml/badge.svg)

---

> [!CAUTION]
> **「成功导入」不等于「能启动」。**
> 本项目当前实现的是「可构建、可导入、可审计」的底座，尚未实现完整的虚拟化运行。请勿将本仓库的构建或导入结果理解为「安卓运行 Windows / Linux 已经成功」。

---

## 目录

- [项目定位](#项目定位)
- [能力边界（当前版本）](#能力边界当前版本)
- [系统要求](#系统要求)
- [构建（手机端）](#构建手机端)
- [构建（开发者--ci）](#构建开发者--ci)
- [使用方式](#使用方式)
- [默认虚拟设备配置](#默认虚拟设备配置)
- [项目结构](#项目结构)
- [技术路线与路线图](#技术路线与路线图)
- [许可证](#许可证)

---

## 项目定位

DroidVM-X70i 是一个面向荣耀 X70i 的 Android 应用工程，目标是探索在 **MediaTek Dimensity 7025 Ultra** 平台上通过 **KVM 直通**运行 PC 虚拟机的可行性。当前阶段交付的是一个**免 Root 的开发底座**：你可以在手机上完成构建、安装、导入镜像，并对虚拟设备参数进行审计与调整。

**本仓库不包含可运行的 Windows / Linux 虚拟机，也不声称已经跑通完整系统。**

---

## 能力边界（当前版本）

| 能力 | 状态 |
|------|------|
| 免 Root 在手机上完成 Gradle 构建 | ✅ |
| APK 安装与基础 UI（Compose） | ✅ |
| 本地磁盘镜像导入（含 SHA-256 校验） | ✅ |
| 虚拟设备参数配置（CPU / 内存 / 磁盘） | ✅ |
| KVM 直通 / 完整虚拟机启动 | ❌ 未实现 |
| 图形、音频、输入设备直通 | ❌ 未实现 |

---

## 系统要求

- **设备**：荣耀 X70i（MediaTek Dimensity 7025 Ultra）
- **内存**：8 GiB RAM（设备默认给虚拟机分配 1536 MiB）
- **系统**：Android 8.0+（minSdk 26 / targetSdk 35）
- **构建环境（手机端）**：Termux 或类似终端 + 约 4 GiB 可用空间
- **构建环境（CI / PC）**：JDK 17、Gradle 8.9

---

## 构建（手机端）

本项目支持**纯手机构建**，无需 PC、无需 Root。

\`\`\`bash
# 1. 安装 Termux，并准备 JDK 17 与 Gradle 8.9
pkg install openjdk-17
# Gradle 8.9 可自行下载解压到 $PWD/gradle-8.9

# 2. 克隆仓库
git clone https://github.com/your-username/DroidVM-X70i.git
cd DroidVM-X70i

# 3. 构建 Debug APK
./gradlew :app:assembleDebug

# 4. 产物位置
# app/build/outputs/apk/debug/app-debug.apk
\`\`\`

安装后打开应用，即可在本地导入镜像并查看虚拟设备配置。

---

## 构建（开发者 / CI）

GitHub Actions 工作流见 [\`.github/workflows/android-build.yml\`](.github/workflows/android-build.yml)，使用 \`ubuntu-latest\` + JDK 17 + Gradle 8.9，执行 \`assembleDebug\` 并上传 APK 产物。

\`\`\`bash
# 本地（PC）构建
./gradlew :app:assembleDebug

# 运行 lint
./gradlew :app:lintDebug
\`\`\`

---

## 使用方式

1. 安装 \`app-debug.apk\` 并打开应用。
2. 在应用内选择本地磁盘镜像文件（支持格式见下）。
3. 应用会读取文件、计算 **SHA-256**，并生成一份虚拟设备配置预览。
4. 你可以在预览中查看/调整 CPU、内存、磁盘参数（**仅配置，不启动**）。

**支持的镜像格式**：\`.img\` / \`.qcow2\` / \`.iso\` / \`.raw\`
**单次导入上限**：16 GiB

> 导入完成后看到的「虚拟设备」只是配置描述，不代表虚拟机已经在运行。

---

## 默认虚拟设备配置

定义在 [\`app/src/main/java/com/droidvm/device/DeviceProfile.kt\`](app/src/main/java/com/droidvm/device/DeviceProfile.kt)：

| 项目 | 默认值 |
|------|--------|
| vCPU | 2 |
| 内存 | 1536 MiB |
| 磁盘 | 8 GiB（虚拟） |
| 架构 | x86_64 |
| 机器类型 | pc-q35 |
| 固件 | UEFI（OVMF） |
| 网络 | virtio-net（用户态 NAT） |
| 显示 | virtio-gpu（默认 1280×720） |

这些参数会在导入镜像时作为默认配置生成，可在应用内审计与调整。

---

## 项目结构

\`\`\`
DroidVM-X70i/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/droidvm/
│       │   ├── MainActivity.kt              # 主界面（Compose）
│       │   ├── device/DeviceProfile.kt      # 虚拟设备默认配置
│       │   └── importer/LocalImageImporter.kt # 本地镜像导入 + SHA-256
│       └── ...
├── docs/
│   ├── ROADMAP.md            # 路线图
│   └── X70I-DEVICE-PLAN.md   # X70i 设备适配计划
├── .github/workflows/
│   └── android-build.yml     # CI：构建 Debug APK
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── CONTRIBUTING.md
├── LICENSE
└── README.md
\`\`\`

---

## 技术路线与路线图

完整内容见 [\`docs/ROADMAP.md\`](docs/ROADMAP.md) 与 [\`docs/X70I-DEVICE-PLAN.md\`](docs/X70I-DEVICE-PLAN.md)。摘要：

1. **底座阶段（当前）**：可构建、可导入、可审计，免 Root。
2. **KVM 接入**：探索在 Dimensity 7025 Ultra 上通过 KVM 直通加速。
3. **设备直通**：逐步加入图形、输入、音频、网络等虚拟设备。
4. **系统运行**：目标是在前期基础上运行完整的 PC 操作系统。

> 路线图中的后续阶段均**尚未实现**，不代表当前可用能力。

---

## 贡献

欢迎 Issue 与 PR。提交前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并确保 \`./gradlew :app:assembleDebug\` 与 \`./gradlew :app:lintDebug\` 通过。

---

## 许可证

本项目基于 [MIT](LICENSE) 许可证开源。

---

## 致谢

- MediaTek KVM / virtio 相关上游工作
- Termux 社区提供的 Android 端构建环境
- QEMU / OVMF 等开源虚拟化组件
