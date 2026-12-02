# TNT 开发框架与执行步骤

> 项目：一天时间轴 + 方块事件管理（Android + Windows）
> 环境见 `E:\TNT\DEV_ENV.md`　工程位置建议 `E:\TNT\projects\tnt_app`

---

## 一、技术框架

### 1.1 选型

| 层 | 选型 | 理由 |
|---|---|---|
| UI 框架 | Flutter 3.50 / Dart 3.14 | 一套代码两端跑；CustomPainter 能做出 60fps 的时间轴 |
| 状态管理 | Riverpod 3.5（`flutter_riverpod`） | 编译期安全、可测试、不依赖 BuildContext |
| 数据库 | Drift 2.35（`drift` + `drift_flutter`） | 类型安全 SQL、支持迁移与复杂时间区间查询 |
| 时间轴渲染 | `CustomPainter` + `GestureDetector`（自绘） | 方块拖动/吸附/缩放需要逐帧控制，常规 Widget 树做不动 |
| 提醒 | `flutter_local_notifications` 23 + `timezone` | Android 定时通知 + Windows 通知 |
| 桌面小组件 | `home_widget` 0.10 + Kotlin/Glance | Android 侧唯一实用路线 |
| Windows 壳 | `window_manager` 0.7 + `tray_manager` 0.9 + `local_notifier` | 窗口尺寸、托盘常驻、系统通知 |
| 局域网同步 | `shelf` 1.4 + `shelf_web_socket` + `web_socket_channel` | 电脑开 HTTP/WS 服务，手机扫码连 |
| 扫码配对 | `mobile_scanner` 7.5 + `qr_flutter` 4.1 | 手机扫电脑屏上的二维码 |

### 1.2 分层

```
UI(features)  →  状态(providers)  →  领域(domain)  →  数据(data)  →  Drift/SQLite
                                                      ↑
                                            platform/（通知、小组件、窗口、同步）
```

规则：
- `domain/` 纯 Dart，不许 import flutter，便于单测。
- 优先级、重叠分列、顺延、物化 全部是**派生计算**，不落库，改规则不用迁移数据。
- `platform/` 只暴露接口，UI 不直接调插件。

### 1.3 目录结构

```
lib/
  main.dart
  app.dart                    # MaterialApp、主题、路由
  core/
    time_utils.dart           # 一天 → 分钟刻度换算（600 或 1440 刻度/天）
    ids.dart                  # uuid
  domain/
    models/                   # DayBlock / BlockTemplate / Collection / Plan / CompletionLog
    priority.dart             # A/B/C/D + 死线阈值 → 派生优先级、颜色、是否置顶
    layout/lane_layout.dart   # sweep + 贪心染色分列（重叠并列）
    materialize/
      recurring_source.dart   # 集合/长期计划 → 当天实例（幂等 sourceKey）
      carry_over.dart         # 未完成 → 弹窗 → 保留并顺延
  data/
    db/database.dart          # Drift 数据库
    db/tables.dart
    repositories/             # block / template / plan / log
    sync/                     # sync_server.dart / sync_client.dart / pairing.dart
  features/
    timeline/                 # timeline_page / timeline_painter / timeline_gestures
      widgets/block_card.dart, top_dock.dart, lane_header.dart
    calendar/                 # 区间总览、长期计划
    templates/                # 模块库、集合包
    settings/
  platform/
    notifications/
    widgets/                  # home_widget 桥
    window/                   # 桌面壳、托盘、自启
```

### 1.4 依赖清单（版本已在 pub.dev 核对，均兼容 Dart 3.14）

```yaml
dependencies:
  flutter_riverpod: ^3.5.0
  drift: ^2.35.4
  drift_flutter: ^0.3.1          # 自带 sqlite3 原生库，勿再单独加 sqlite3_flutter_libs（已 EOL）
  uuid: ^4.6.0
  intl: ^0.20.3
  collection: ^1.19.1
  crypto: ^3.0.8
  path_provider: ^2.1.6
  flutter_local_notifications: ^23.0.1
  timezone: ^0.11.2
  flutter_timezone: ^5.1.1
  home_widget: ^0.10.0
  permission_handler: ^13.0.2
  shelf: ^1.4.3
  shelf_web_socket: ^3.0.0
  web_socket_channel: ^3.0.3
  qr_flutter: ^4.1.0
  window_manager: ^0.7.0          # 要求 Flutter ≥3.50.0
  tray_manager: ^0.9.0            # 要求 Flutter ≥3.50.0
  local_notifier: ^0.1.6

dev_dependencies:
  build_runner: ^2.17.1
  drift_dev: ^2.35.3
  flutter_lints: ^6.0.0
```

> `mobile_scanner` 只在 Android 端需要扫码，可等做同步那一步再加。
> 版本兼容底线：`window_manager` / `tray_manager` 要求 **Flutter ≥3.50.0**，当前正好 3.50.0，别降级 Flutter。

### 1.5 平台能力与坑（提前知道）

| 能力 | 平台 | 坑 |
|---|---|---|
| 准点提醒 | Android 12+ | 需要 `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM`，否则被降级成不准时；还要 `POST_NOTIFICATIONS`（13+） |
| 后台存活 | Android | 国产 ROM 会杀后台，需要引导用户加白名单；提醒建议用 `AlarmManager` 精确闹钟而非纯 Dart 定时器 |
| 桌面小组件 | Android | 只能原生写（Glance/RemoteViews），Flutter 通过 `home_widget` 传数据；有 30s 刷新限制 |
| 通知/托盘 | Windows | `local_notifier` 依赖 Win Toast；托盘图标需 .ico |
| 数据库 | 双端 | Windows 用 `drift/native`，Android 用 sqlite3 原生库，`drift_flutter` 已统一 |

---

## 二、执行步骤

| 阶段 | 内容 | 工期 | 验收 |
|---|---|---|---|
| **S0** 骨架 | `flutter create`、目录分层、Drift 表结构、基础主题、lint | 3 天 | `flutter run -d windows` 与 `-d emulator-5554` 都能起空壳 |
| **S1** 手感原型 | 自绘时间轴 + 拖动放置 + 吸附 5 分钟 + 拖边改时长 + 惯性滚动 | **2 周** | 60fps（DevTools 帧图无红），手感主观满意；假数据 |
| **S2** 数据层 | Drift 表、仓储、Riverpod provider、一天视图读取真实数据 | 1 周 | 增删改查通过，重启数据不丢 |
| **S3** 时间轴核心 | 三泳道（日常/打卡/临时）、TOP 置顶投影 + 开关、优先级着色、重叠分列 | 1.5 周 | 造 10 个重叠块仍并列不遮挡；A/近死线自动上浮 |
| **S4** 日历与长期计划 | 日期区间规划视图、集合整包投放、多天任务复制、长期计划物化 | 1.5 周 | 11/1–12/31 的"学英语"能自动生成每日块 |
| **S5** 提醒与完成 | 本地通知调度、完成打勾→记录+暂时消除、未完成弹窗→保留顺延 | 1 周 | 灭屏也能准点响；顺延次数可追溯 |
| **S6** 桌面化 | Android 桌面小组件、Windows 托盘常驻/开机自启/窗口记忆 | 1.5 周 | 小组件显示今日 TOP 3 与时间轴摘要 |
| **S7** 局域网同步 | 电脑起 HTTP、手机扫码配对、增量同步 + LWW + 墓碑 + 冲突提示 | 1.5 周 | 两端同时在线，改一端另一端 5s 内同步 |
| **S8** 打磨与开源 | 动画、空态、i18n、图标、README、LICENSE、Release 打包 | 1 周 | 出 APK + 安装包，仓库可直接公开 |

合计 ≈ 11.5 周（含缓冲 ~13 周）。

**关键路径提示**：S1 是最该先做的，也是唯一可能推翻"Flutter 自绘"决定的地方。如果 S1 手感不达标，趁早改方案（比如换原生 Android + Compose），比做到 S5 才发现便宜得多。

---

## 三、工具配齐情况（2026-11-12 实测）

### 已配齐

| 工具 | 实测版本 | 用途 |
|---|---|---|
| Flutter | 3.50.0 stable（rev ab2912035e） | 主框架 |
| Dart | 3.14.0 | 语言 |
| JDK / javac | 17.0.20.1 LTS | Android 构建 |
| Android SDK | platform-tools 37.0.1 / platforms 35,36 / build-tools 35,36 | 打包 |
| adb | 1.0.41 | 装包调试 |
| emulator | 37.2.13 + AEHD 2.2 加速 | 模拟器 |
| AVD | `TNT_Pixel`（API 36） | 调试机 |
| VS Build Tools | 17.14.37906.3（cl.exe ✓） | Windows 端编译 |
| CMake / Ninja | 3.31.6-msvc6 / ✓ | Flutter Windows 构建链 |
| Git | 2.52.0 | 版本管理 |
| sqlite3 CLI | platform-tools 自带 | 查库调试 |
| Python | 3.12.14 | 脚本/数据迁移 |

**结论：构建链完整**，`flutter build windows` 与 `flutter build apk` 都已实测成功。

### 未装（非必需）

- **VS Code / Android Studio 都没装**。命令行能完成全部工作，但你自己改代码需要一个编辑器。
  建议装 **VS Code + Flutter 扩展**（约 500MB，轻量），不必装 Android Studio（约 5GB，且我们不用它的 Gradle 管理）。
- 模拟器当前**没在运行**（上次验证后已退出），用 `flutter emulators --launch TNT_Pixel` 启动。
- 真机未连接（`adb devices` 为空），要用手机时插 USB 开调试即可。

### 需要在建工程时勾的东西

- `android/app/build.gradle.kts` 里 `minSdk` 建议 **24**，`compileSdk 36`。
- `flutter_local_notifications` 需要 **core library desugaring**（`isCoreLibraryDesugaringEnabled = true` + `desugar_jdk_libs`），漏了会编译失败。
- Android 权限：`POST_NOTIFICATIONS`、`SCHEDULE_EXACT_ALARM`、`RECEIVE_BOOT_COMPLETED`。
- Windows 端首次运行需确认 VC++ 运行库随包分发（Flutter 默认已处理）。
