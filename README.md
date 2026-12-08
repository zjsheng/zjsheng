# 玄谷 · Sheng Builds

I build Android apps, prototype with ESP32, and make open-source tools. I like turning a bug I can reproduce into a small patch and a test.

我是玄谷，做 Android 应用、ESP32 原型和开源工具。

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

## Selected work (closed source) · 精选作品（闭源）

- **Battery monitoring system · 电池监测系统**  
  Worked on the Android app, device management dashboard, and backend APIs for device binding and battery telemetry.  
  参与 Android 应用、设备管理后台，以及设备绑定和电池遥测接口的开发。
- **Interactive 3D product demos · 交互式 3D 产品展示**  
  Built browser-based demos with rotatable 3D models and interactive product details.  
  制作可在浏览器中旋转模型、查看产品细节的互动展台。
- **ESP32 camera prototype · ESP32 相机原型**  
  Prototyped camera firmware with a live browser preview over Wi-Fi.  
  用 ESP32 搭建相机原型，在浏览器里通过 Wi-Fi 实时预览。

## Open-source contributions

- [ESP32 Camera #876](https://github.com/espressif/esp32-camera/pull/876) · **Merged**. Updated the shared I²C bus test to use the camera’s configured driver.
- [last30days #1808](https://github.com/mvanhorn/last30days-skill/pull/1808) · **Merged**. Preserved escaped code in Hacker News excerpts and added a regression test.
- [Glide #5868](https://github.com/bumptech/glide/pull/5868) · **Open**. Moved report-directory creation into Gradle’s `violations` task so it works after `clean`.

[Browse my public pull requests](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Azjsheng+sort%3Aupdated-desc)

## Tech stack · 技术栈

- **Android** · Java, Android SDK, Gradle, Bluetooth LE
- **Embedded** · C, ESP32, ESP-IDF
- **Backend** · Java, Spring Boot, MyBatis, MySQL
- **Web & 3D** · JavaScript, React, Vue, Three.js, Vite
- **Windows & on-device inference** · Rust, Win32, ONNX Runtime
