# 重新维护：从零把环境装回来

这个仓库只包含源码与配置，**构建工具链和签名密钥不在仓库里**。换机器或清空环境后，按下面顺序装回来即可继续开发。

## 需要装的东西（版本是当时验证过的）

| 组件 | 版本 | 用途 |
| --- | --- | --- |
| Flutter SDK | 3.50.0（Dart 3.14） | 编译 Android / Windows |
| Android SDK | platform 36 / build-tools 36 / platform-tools | 出 APK |
| JDK | 17（Microsoft Build of OpenJDK 17.0.20 可用） | Gradle 编译 Android |
| Visual Studio 生成工具 2022 | 17.14 + 「使用 C++ 的桌面开发」+ ATL | 编译 Windows 版 |
| Git | 任意较新版本 | 拉代码、推送 |

装完确认：

```powershell
flutter --version        # 期望 Flutter 3.50.0 / Dart 3.14
flutter doctor -v        # Android toolchain 与 Visual Studio 都要打勾
```

## 拉代码、跑起来

```powershell
git clone https://github.com/UFOXQ/Personal-Schedule-.git
cd Personal-Schedule-
flutter pub get
flutter analyze
flutter test
flutter build apk --release --target-platform android-arm64
flutter build windows --release
```

`android/key.properties` 与 keystore **不在仓库里**（已在 `.gitignore`）。没有它也能编译，会把包退回 debug 签名；要出正式包，按 `README.md` 的「正式签名」一节把 `key.properties` 放回 `android/`。

## 签名材料在哪

- keystore：`E:\TNT\keystore\tnt-release.jks`（alias `tnt`）
- 备份：本机 `backup-secrets/`（jks + key.properties + 说明），请单独保管
- **keystore 丢了就再也升不了级**（同一包名必须同一签名），换机前先备份这两个文件。

## 发版流程

```powershell
# 版本号在 pubspec.yaml（0.2.2+32 这种格式，versionCode 必须递增）
flutter test
flutter build apk --release --target-platform android-arm64
flutter build windows --release
# 然后把两个产物传到 GitHub Release，或推 tag 让 CI 构建
```

CI：`.github/workflows/ci.yml`，跑 analyze + test；配好 `KEYSTORE_BASE64` / `KEYSTORE_PASSWORD` / `KEY_PASSWORD` / `KEY_ALIAS` 四个 Secrets 后可在 CI 里出正式包。

## 一句话结论

可以。从 GitHub 重新 clone，装回上表的工具链，`flutter pub get` 就能继续维护；签名材料单独备份好即可无缝升级。
