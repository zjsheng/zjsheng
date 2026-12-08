# 玄谷 · Sheng Builds

I’m Sheng, a software developer with years of experience in Android smartwatches. I also build open-source tools and ESP32 prototypes.

我是玄谷，做了多年 Android 智能手表软件开发，也做开源工具和 ESP32 原型。

## Open-source projects

### Gloside

Translate English and Simplified Chinese on Windows and read the translation beside the original. The developer preview supports offline OCR and translation.

[Source code](https://github.com/zjsheng/Gloside) · [Windows preview](https://github.com/zjsheng/Gloside/releases) · [中文说明](https://github.com/zjsheng/Gloside/blob/main/README.zh-CN.md)

<a href="https://github.com/zjsheng/Gloside">
  <img src="https://raw.githubusercontent.com/zjsheng/Gloside/main/docs/preview.png" width="560" alt="Gloside showing the English original and Simplified Chinese translation in the Windows reading preview">
</a>

### PR Lantern

Find public pull requests across GitHub by username, filter the results, and export them to Markdown. It runs in the browser without a sign-in.

[Try it online](https://zjsheng.github.io/pr-lantern/) · [Source code](https://github.com/zjsheng/pr-lantern)

## Android smartwatch engineering · Android 智能手表开发

I spent years at a smartwatch ODM, adapting software for customer-specific devices. My work covered the watch’s Android source code, the companion app, and the server side.

我在智能手表 ODM 行业做了多年软件开发，参与按客户需求定制手表，工作覆盖手表端 Android 源码、手机配套 APP 和服务器端。

### Watch firmware · 手表端固件

I worked across the full Android smartwatch firmware cycle, from source changes and hardware adaptation through on-device debugging, iterative builds, and delivery of firmware and full OTA update packages. My packaging work included modem image signing and retaining the build artifacts needed for incremental updates.

我从修改 Android 系统源码做起，全程跟进硬件适配、真机调试和多轮构建验证，最终产出固件和 OTA 整包。打包工作包括 Modem 镜像签名，以及留存生成差分升级包所需的构建产物。

- **System customization · 系统定制**  
  Modified the Android framework, Settings, and Launcher to adapt system features and interactions to the watch. Enabled and tested Public Warning System (PWS) features in Android’s CellBroadcastReceiver, including alert settings, audio, and full-screen alerts.  
  修改 Android Framework、Settings 和 Launcher，按手表的产品需求调整系统功能和交互。启用并测试 Android CellBroadcastReceiver 的 PWS 公共预警功能，涉及预警设置、提示音和全屏告警。
- **Driver integration · 驱动适配**  
  Adapted the board support package (BSP) for hardware variants on UNISOC platforms, including U-Boot board settings, Linux kernel device trees, and storage configurations. Integrated ST7789 and 9851 display drivers, touch panels from 仁奇 and 达明, the GC05A3 camera driver, the PAH8009 heart-rate and SpO₂ driver, and 7a22h support for step counting and wrist-raise detection.  
  在展讯平台做 BSP 和多硬件版本适配，涉及 U-Boot 板级配置、Linux 内核设备树（DTS）与存储配置。适配 ST7789 和 9851 屏幕驱动、仁奇和达明触控屏（TP）、GC05A3 摄像头驱动、PAH8009 心率与血氧驱动，以及 7a22h 的计步与抬手检测。
- **Cellular connectivity · 蜂窝通信**  
  Followed up on Android Modem NV issues and integrated eSIM services from Redtea Mobile and Thales.  
  跟进处理 Android Modem NV 问题，接入 Redtea Mobile 和 Thales 的 eSIM 服务。
- **Certification support · 认证协作**  
  Supported T-Mobile carrier certification, GCF certification, Bluetooth qualification (BQB), and NCC certification.  
  参与 T-Mobile 运营商认证、GCF 认证、蓝牙 BQB 认证和 NCC 认证相关工作。

### Companion app · APP 端

Developed features in the companion app and worked through integration issues between the phone, the watch, and the backend.

开发手机配套 APP 功能，处理手机、手表和后台之间的联调问题。

### Server-side software · 服务器端

Worked on backend services and APIs used by the watch and companion app, including integration with third-party services.

开发和维护手表及配套 APP 使用的后台服务和接口，并接入第三方服务。

## Open-source contributions

- [ESP32 Camera #876](https://github.com/espressif/esp32-camera/pull/876) · **Merged**. Updated the shared I²C bus test to use the camera’s configured driver.
- [last30days #1808](https://github.com/mvanhorn/last30days-skill/pull/1808) · **Merged**. Preserved escaped code in Hacker News excerpts and added a regression test.
- [Glide #5868](https://github.com/bumptech/glide/pull/5868) · **Open**. Moved report-directory creation into Gradle’s `violations` task so it works after `clean`.

[Browse my public pull requests](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Azjsheng+sort%3Aupdated-desc)

## Tech stack · 技术栈

- **Android platform & firmware · Android 源码与固件**
  - **Platform customization · 系统定制** · Android Framework, Settings, Launcher
  - **BSP & hardware variants · BSP 与多硬件适配** · UNISOC, U-Boot, Linux kernel device trees (DTS), storage configuration
  - **Firmware packaging & OTA · 固件打包与 OTA** · Modem image signing, full OTA packages, build artifacts for incremental OTA
  - **Public Warning System · PWS 公共预警** · Android CellBroadcastReceiver enablement and testing
  - **Display & touch · 显示与触控** · ST7789 and 9851 display drivers, touch panels (TP) from 仁奇 and 达明
  - **Sensors & camera · 传感器与摄像头** · PAH8009 driver for heart rate and blood oxygen (SpO₂), 7a22h step counting and wrist-raise detection, GC05A3 camera driver
  - **Cellular & eSIM · 蜂窝通信与 eSIM** · Android Modem NV troubleshooting and follow-up, Redtea Mobile and Thales eSIM integration
  - **Certification support · 认证协作** · T-Mobile carrier certification, GCF certification, Bluetooth qualification (BQB), NCC certification
- **AI**
  - **Models & platforms · 模型与平台** · OpenAI, Anthropic Claude, Google Gemini, Grok Bot, DeepSeek, Hugging Face
  - **Frameworks & inference · 框架与推理** · PyTorch, ONNX Runtime for OCR, llama.cpp for offline machine translation
  - **Application patterns · 应用方法** · Retrieval-augmented generation (RAG)
- **Android apps · 安卓 APP** · Java, Android SDK, Gradle, Bluetooth Low Energy (BLE)
- **App publishing · 应用发布** · Google Play, App Store
- **Backend · 后端**
  - **Languages · 语言** · Java, Go, C#
  - **Frameworks & runtimes · 框架与运行时** · Spring Boot, Spring Security, .NET Framework, ASP.NET MVC, ASP.NET Web API
  - **APIs & data access · 接口与数据访问** · REST APIs, MyBatis, NPoco, pgx
  - **Messaging & real-time · 消息与实时通信** · Apache Kafka, RabbitMQ (legacy integration), MQTT, ASP.NET SignalR
  - **Job scheduling · 任务调度** · Quartz Scheduler
- **Databases & caching · 数据库与缓存** · MySQL, PostgreSQL, SQL Server, MongoDB, SQLite (Android), H2 (integration tests), Redis (caching)
- **DevOps · 部署与运维** · Linux (Ubuntu), Docker, Nginx, Cloudflare, GitHub Actions, GitHub Pages
- **Windows desktop · Windows 桌面开发** · Rust, Win32 API
- **Embedded · 嵌入式** · C, ESP32, ESP-IDF, 小智 (xiaozhi-esp32)
- **Third-party integrations · 第三方集成**
  - **Capabilities · 接入功能** · SMS APIs (短信), weather APIs (天气), video calling (视频通话)
  - **Service APIs · 服务平台** · Google APIs, Firebase Cloud Messaging (FCM), Microsoft APIs (including Microsoft Translator), Baidu APIs, Alibaba Cloud APIs
