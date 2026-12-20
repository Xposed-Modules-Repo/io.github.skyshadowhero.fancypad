# FancyPad

面向小米平板（HyperOS 4 / Android 17）的 LSPosed 综合模块，包含输入法与随手写、系统光标、平板动画、分栏、小窗、截图及菜单增强。

---

## 功能域

- **小爱输入法ui与随手写** 作用域：com.xiaomi.type 
- **光标主题** 作用域：system 
- **平板动画修复** 作用域：com.android.systemui、system 
- **小窗控制器** 作用域：com.android.systemui 
- **柔光玻璃右键菜单** 需自行添加目标应用 
- **文件管理器右键菜单** 作用域:com.android.fileexplorer 
- **负一屏解锁** 作用域：com.miui.home、com.miui.personalassistant 
- **带壳截图** 作用域：com.miui.screenshot

## 安装

1. 安装 APK
2. LSPosed 管理器 → 模块 → 启用 **FancyPad**
3. 勾上推荐作用域
   「一镜到底」另需把目标 App 自身（`com.xingin.xhs`、`tv.danmaku.bili`）加进作用域
   「右键菜单」「分栏无级」另需把目标应用加进作用域，并**强停该应用**让它重新被注入（例如 `mark.via`）
4. `system` / `com.android.systemui` / 安全中心是开机注入的 → **重启一次平板**；输入法侧只需重启输入法进程

## 构建

需要 JDK 21+ 与 Android SDK `compileSdk 37` / `compileSdkMinor 2`。

| 组件 | 版本 |
|---|---|
| Gradle | 9.4.1 |
| AGP | 9.2.1 |
| Kotlin Compose 插件 | 2.4.20 |
| Miuix | 0.9.5-beta04 |

```bash
echo "sdk.dir=/path/to/Android/SDK" > local.properties
./gradlew :app:assembleDebug         # 或 assembleRelease
./gradlew :app:testDebugUnitTest     # 纯 JVM 单测
```

> Hook 与 UI 依赖系统环境，仍需真机验收。

## 工程结构

```
app/src/main/
├── java/io/github/skyshadowhero/fancypad/
│   ├── hooks/       # LSPosed Hook 与随手写引擎
│   ├── ui/          # Miuix 设置界面
│   └── data/        # 配置与持久化
├── res/             # Android 资源与光标素材
└── resources/META-INF/xposed/ # 模块入口和默认作用域
app/src/test/        # 纯 JVM 单测
tools/cursor/        # 光标素材生成工具
```

## 许可

仅供个人学习与设备定制使用。
素材遵循各自仓库许可：AOSP 矢量（Tech-Tac/aosp-cursors，Apache-2.0）、material-cursors（varlesh）、apple_cursor（ful1e5，GPL-3.0）、Google_Cursor / BreezeX_Cursor（ful1e5）。
