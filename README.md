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


## 许可

仅供个人学习与设备定制使用。
素材遵循各自仓库许可：AOSP 矢量（Tech-Tac/aosp-cursors，Apache-2.0）、material-cursors（varlesh）、apple_cursor（ful1e5，GPL-3.0）、Google_Cursor / BreezeX_Cursor（ful1e5）。
