# Android 设置界面自定义背景方案（LSPosed 无 Gradle 极简版）

通过极简 LSPosed（Xposed）模块在运行时为 Android 设置（`com.android.settings`）注入自定义背景图片与半透明磨砂卡片效果。无需 Android Studio、无需 Gradle，不修改系统 APK 签名，支持免重编、免重启热替换背景图片。

已验证环境：**Xiaomi Mi MIX 3 / LineageOS 22.2（Android 15）/ Magisk + LSPosed + Windows 11 (JDK 17 + Android SDK Build-Tools 35.0.0)**。

## 一、为什么选择 LSPosed（以及避坑记录）

在 Android 15（LineageOS 22.2 Material 3 Expressive）上实测对比了三种方案：

| 方案 | 实测结果 | 原因 | 
| ----- | ----- | ----- | 
| **Magisk + RRO Overlay（覆盖 `styles.xml`）** | 启动即闪退 | 覆盖 `Theme.Settings` 会破坏 `Theme.AppCompat` 继承链，触发 `ThemeEnforcement.checkAppCompatTheme` 异常 | 
| **Magisk + RRO Overlay（覆盖 `layout/*.xml`）** | 子页面闪退 | `idmap2` 重映射 `@*com.android.settings:id/main_content` 导致 `FragmentManager` 找不到容器 `0x7f0a03f9` | 
| **Magisk 直接替换 `Settings.apk`（`apktool b -c`）** | 易被防变砖模块自动禁用 | 改动系统包会破坏 `v2/v3` 签名校验（`android.uid.system`），且可能与 Iconify 等主题工具及 `/data/app/` 更新包冲突 | 
| **LSPosed 运行时 Hook（本方案）** | **稳定生效、零崩溃** | 不改系统文件、不破坏签名、不触发防变砖、兼容 Iconify、支持热换图 | 

## 二、目录结构

在电脑上新建工作目录 `SettingsBgLSPosed`，按如下结构存放文件：

```
SettingsBgLSPosed/
├── AndroidManifest.xml
├── assets/
│   └── xposed_init
├── res/
│   └── values/
│       └── arrays.xml
├── src/
│   └── com/custom/settingsbg/lsposed/
│       └── MainHook.java
├── stubs/
│   └── de/robv/android/xposed/
│       ├── IXposedHookLoadPackage.java
│       ├── XC_MethodHook.java
│       ├── XposedHelpers.java
│       └── callbacks/
│           └── XC_LoadPackage.java
└── build.ps1

```

> 所有文本文件必须使用 **UTF-8（无 BOM）** 编码保存，否则 Windows `javac` 会报错 `illegal character: '\\ufeff'` 或 `unmappable character for encoding GBK`。

## 三、完整源码

### 1. `AndroidManifest.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.custom.settingsbg.lsposed"
    android:versionCode="1"
    android:versionName="1.0.0">

    <uses-sdk android:minSdkVersion="29" android:targetSdkVersion="35" />

    <application
        android:allowBackup="false"
        android:label="Settings Background">

        <meta-data android:name="xposedmodule" android:value="true" />
        <meta-data android:name="xposeddescription" android:value="将设置界面背景替换为 /sdcard/Download/bg.png" />
        <meta-data android:name="xposedminversion" android:value="82" />
        <meta-data android:name="xposedscope" android:resource="@array/xposedscope" />
    </application>
</manifest>

```

### 2. `res/values/arrays.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string-array name="xposedscope">
        <item>com.android.settings</item>
    </string-array>
</resources>

```

### 3. `assets/xposed_init`

```
com.custom.settingsbg.lsposed.MainHook

```

### 4. `stubs/`（compileOnly Xposed API 存根，不打进 `classes.dex`）

> 关键点：`XposedHelpers.findAndHookMethod` 的返回类型**必须是 `XC_MethodHook.Unhook`**，写成 `Object` 会在运行时报 `NoSuchMethodError`。

`stubs/de/robv/android/xposed/IXposedHookLoadPackage.java`

```
package de.robv.android.xposed;
import de.robv.android.xposed.callbacks.XC_LoadPackage;
public interface IXposedHookLoadPackage {
    void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable;
}

```

`stubs/de/robv/android/xposed/callbacks/XC_LoadPackage.java`

```
package de.robv.android.xposed.callbacks;
public class XC_LoadPackage {
    public static class LoadPackageParam {
        public String packageName;
    }
}

```

`stubs/de/robv/android/xposed/XC_MethodHook.java`

```
package de.robv.android.xposed;
public abstract class XC_MethodHook {
    public static class MethodHookParam {
        public Object thisObject;
        public Object[] args;
    }
    public class Unhook {}
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {}
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {}
}

```

`stubs/de/robv/android/xposed/XposedHelpers.java`

```
package de.robv.android.xposed;
public class XposedHelpers {
    public static XC_MethodHook.Unhook findAndHookMethod(
            Class<?> clazz, String methodName, Object... parameterTypesAndCallback) {
        return null;
    }
}

```

### 5. `src/com/custom/settingsbg/lsposed/MainHook.java`

核心机制：

* Hook `Activity.onResume` 与 `Activity.onPostCreate`（仅对 `com.android.settings` 生效）；

* 从 `/sdcard/Download/bg.png` 读取图片并按 `lastModified()` 缓存，换图免重启；

* 构造 `LayerDrawable`（底图 + 浅色/深色遮罩）设为 `windowBackground`；

* 递归遍历视图树，将大容器纯色底设为透明，将圆角卡片（`RippleDrawable` / `GradientDrawable` / `LayerDrawable` / `StateListDrawable`）的 `alpha` 调为 `CARD_ALPHA` 实现磨砂半透明；

* 通过 `OnGlobalLayoutListener` 覆盖滚动/动态加载出来的新卡片；

* 全链路 `try/catch (Throwable)` 兜底，确保绝不拖垮设置进程。

```
package com.custom.settingsbg.lsposed;

import android.app.Activity;
import android.content.res.Configuration;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.graphics.Color;
import android.graphics.drawable.BitmapDrawable;
import android.graphics.drawable.ColorDrawable;
import android.graphics.drawable.Drawable;
import android.graphics.drawable.GradientDrawable;
import android.graphics.drawable.LayerDrawable;
import android.graphics.drawable.RippleDrawable;
import android.graphics.drawable.StateListDrawable;
import android.os.Bundle;
import android.view.Gravity;
import android.view.View;
import android.view.ViewGroup;
import android.view.ViewTreeObserver;
import android.view.Window;

import java.io.File;

import de.robv.android.xposed.IXposedHookLoadPackage;
import de.robv.android.xposed.XC_MethodHook;
import de.robv.android.xposed.XposedHelpers;
import de.robv.android.xposed.callbacks.XC_LoadPackage;

public class MainHook implements IXposedHookLoadPackage {
    private static final String TARGET_PKG = "com.android.settings";
    private static final String BG_PATH = "/sdcard/Download/bg.png";

    // 背景遮罩透明度（0x00=完全原图，0x33≈20%，0x80≈50%）
    private static final int SCRIM_LIGHT = 0x33FFFFFF;
    private static final int SCRIM_NIGHT = 0x55000000;

    // 卡片背景不透明度（0=完全透明，90≈35%磨砂，255=完全不透明）
    private static final int CARD_ALPHA = 90;

    private static Bitmap cachedBitmap = null;
    private static long cachedMtime = -1;

    @Override
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable {
        if (!TARGET_PKG.equals(lpparam.packageName)) return;

        XposedHelpers.findAndHookMethod(
            Activity.class,
            "onResume",
            new XC_MethodHook() {
                @Override
                protected void afterHookedMethod(MethodHookParam param) {
                    try {
                        applyBackground((Activity) param.thisObject);
                    } catch (Throwable ignored) {}
                }
            }
        );

        XposedHelpers.findAndHookMethod(
            Activity.class,
            "onPostCreate",
            Bundle.class,
            new XC_MethodHook() {
                @Override
                protected void afterHookedMethod(MethodHookParam param) {
                    try {
                        applyBackground((Activity) param.thisObject);
                    } catch (Throwable ignored) {}
                }
            }
        );
    }

    private static Bitmap loadBackgroundBitmap() {
        try {
            File f = new File(BG_PATH);
            if (!f.exists() || !f.canRead()) return null;
            long mtime = f.lastModified();
            if (cachedBitmap == null || cachedMtime != mtime || cachedBitmap.isRecycled()) {
                Bitmap decoded = BitmapFactory.decodeFile(BG_PATH);
                if (decoded != null) {
                    cachedBitmap = decoded;
                    cachedMtime = mtime;
                }
            }
            return cachedBitmap;
        } catch (Throwable ignored) {
            return null;
        }
    }

    private static void applyBackground(final Activity activity) {
        if (activity == null) return;
        Window window = activity.getWindow();
        if (window == null) return;

        Bitmap bmp = loadBackgroundBitmap();
        if (bmp == null) return;

        int nightMask = activity.getResources().getConfiguration().uiMode & Configuration.UI_MODE_NIGHT_MASK;
        boolean isNight = (nightMask == Configuration.UI_MODE_NIGHT_YES);

        BitmapDrawable bgDrawable = new BitmapDrawable(activity.getResources(), bmp);
        bgDrawable.setGravity(Gravity.FILL);

        ColorDrawable scrim = new ColorDrawable(isNight ? SCRIM_NIGHT : SCRIM_LIGHT);
        LayerDrawable layer = new LayerDrawable(new Drawable[]{ bgDrawable, scrim });
        window.setBackgroundDrawable(layer);

        final View decor = window.getDecorView();
        if (decor == null) return;

        decor.post(new Runnable() {
            @Override
            public void run() {
                try {
                    View content = decor.findViewById(android.R.id.content);
                    if (content != null) {
                        content.setBackgroundColor(Color.TRANSPARENT);
                        makeCardsTranslucent(content, 0);
                    }
                } catch (Throwable ignored) {}
            }
        });

        try {
            ViewTreeObserver vto = decor.getViewTreeObserver();
            if (vto != null && vto.isAlive()) {
                vto.addOnGlobalLayoutListener(new ViewTreeObserver.OnGlobalLayoutListener() {
                    @Override
                    public void onGlobalLayout() {
                        try {
                            View content = decor.findViewById(android.R.id.content);
                            if (content != null) {
                                makeCardsTranslucent(content, 0);
                            }
                        } catch (Throwable ignored) {}
                    }
                });
            }
        } catch (Throwable ignored) {}
    }

    private static void makeCardsTranslucent(View view, int depth) {
        if (view == null || depth > 10) return;

        String cls = view.getClass().getName();
        boolean isContainer = (view instanceof ViewGroup)
                && (cls.contains("CoordinatorLayout")
                || cls.contains("NestedScrollView")
                || cls.contains("ScrollView")
                || cls.contains("RecyclerView")
                || cls.contains("AppBarLayout")
                || cls.contains("CollapsingToolbarLayout")
                || cls.contains("FrameLayout")
                || cls.contains("LinearLayout")
                || cls.contains("RelativeLayout")
                || cls.contains("CardView"));

        if (isContainer) {
            Drawable bg = view.getBackground();
            if (bg != null) {
                if (bg instanceof ColorDrawable) {
                    int c = ((ColorDrawable) bg).getColor();
                    if (Color.alpha(c) > CARD_ALPHA) {
                        if (cls.contains("CoordinatorLayout")
                                || cls.contains("NestedScrollView")
                                || cls.contains("ScrollView")
                                || cls.contains("RecyclerView")
                                || cls.contains("AppBarLayout")
                                || cls.contains("CollapsingToolbarLayout")) {
                            view.setBackgroundColor(Color.TRANSPARENT);
                        } else {
                            view.setBackgroundColor((c & 0x00FFFFFF) | (CARD_ALPHA << 24));
                        }
                    }
                } else if (bg instanceof RippleDrawable
                        || bg instanceof GradientDrawable
                        || bg instanceof LayerDrawable
                        || bg instanceof StateListDrawable) {
                    try {
                        Drawable m = bg.mutate();
                        if (m.getAlpha() > CARD_ALPHA) {
                            m.setAlpha(CARD_ALPHA);
                        }
                    } catch (Throwable ignored) {}
                }
            }
        }

        if (view instanceof ViewGroup) {
            ViewGroup vg = (ViewGroup) view;
            int n = Math.min(vg.getChildCount(), 40);
            for (int i = 0; i < n; i++) {
                makeCardsTranslucent(vg.getChildAt(i), depth + 1);
            }
        }
    }
}

```

## 四、Windows PowerShell 一键编译与安装

### 前置依赖

1. **JDK 17**：`winget install --id EclipseAdoptium.Temurin.17.JDK -e`

2. **Android SDK Command-Line Tools**（解压至 `%LOCALAPPDATA%\Android\Sdk\cmdline-tools\latest`）

3. 安装 `build-tools;35.0.0` 与 `platforms;android-35`：

   ```
   $sdk = "$env:LOCALAPPDATA\Android\Sdk"
   "y" | & "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" --sdk_root="$sdk" "build-tools;35.0.0" "platforms;android-35"
   
   ```

### 编译、签名与安装（`build.ps1`）

```
$root = Get-Location
$jdk = (Get-Item "C:\Program Files\Eclipse Adoptium\jdk-17*" | Select-Object -First 1).FullName
$env:JAVA_HOME = $jdk
$env:PATH = "$jdk\bin;$env:PATH"

$sdk = "$env:LOCALAPPDATA\Android\Sdk"
$bt = "$sdk\build-tools\35.0.0"
$androidJar = "$sdk\platforms\android-35\android.jar"

$build = "$root\.build"
Remove-Item $build -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force "$build\stubs_out","$build\classes","$build\dex" | Out-Null

# 1. 编译（必须带 -encoding UTF-8）
$stubFiles = @(Get-ChildItem "$root\stubs" -Recurse -Filter "*.java" | ForEach-Object { $_.FullName })
& javac -encoding UTF-8 --release 11 -d "$build\stubs_out" $stubFiles
if ($LASTEXITCODE -ne 0) { throw "stubs 编译失败" }

$srcFiles = @(Get-ChildItem "$root\src" -Recurse -Filter "*.java" | ForEach-Object { $_.FullName })
& javac -encoding UTF-8 --release 11 -cp "$androidJar;$build\stubs_out" -d "$build\classes" $srcFiles
if ($LASTEXITCODE -ne 0) { throw "src 编译失败" }

# 2. 转为 classes.dex
$classFiles = @(Get-ChildItem "$build\classes" -Recurse -Filter "*.class" | ForEach-Object { $_.FullName })
& "$bt\d8.bat" --lib "$androidJar" --output "$build\dex" $classFiles
if (-not (Test-Path "$build\dex\classes.dex")) { throw "d8 未生成 classes.dex" }

# 3. 打包资源并塞入 classes.dex
& "$bt\aapt2.exe" compile --dir "$root\res" -o "$build\res.zip"
& "$bt\aapt2.exe" link -I "$androidJar" -A "$root\assets" --manifest "$root\AndroidManifest.xml" -o "$build\unsigned.apk" "$build\res.zip"
Push-Location "$build\dex"
& jar uf "$build\unsigned.apk" classes.dex
Pop-Location

# 4. 使用固定密钥签名（保留 mod.jks，后续更新直接覆盖安装，无需重勾 LSPosed）
$ks = "$root\mod.jks"
if (-not (Test-Path $ks)) {
    & keytool -genkeypair -keystore $ks -storepass android -keypass android -alias mod -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=SettingsBgLSP,O=Custom,C=CN" | Out-Null
}
& "$bt\apksigner.bat" sign --ks $ks --ks-pass pass:android --key-pass pass:android --out "$root\SettingsBgLSPosed.apk" "$build\unsigned.apk"
Remove-Item $build -Recurse -Force

# 5. 安装到手机
adb install -r "$root\SettingsBgLSPosed.apk"

```

## 五、启用与日常使用

1. **推送背景图**：准备一张与手机屏幕比例一致的图片（例如 `1080×2340`），推送至手机：

   ```
   adb push bg.png /sdcard/Download/bg.png
   
   ```

2. **启用模块**：打开 **LSPosed 管理器 → 模块 → `Settings Background`**，开启开关并勾选 **系统设置（`com.android.settings`）**。

3. **生效**：强行停止并重新打开设置：

   ```
   adb shell am force-stop com.android.settings
   adb shell am start -n com.android.settings/.Settings
   
   ```

4. **以后换图**：直接覆盖手机上的 `/sdcard/Download/bg.png`，划掉设置后台再重开即可生效，**无需重编、无需重装、无需重启**。

5. **调整透明度**：修改 `MainHook.java` 中的 `SCRIM_LIGHT` / `SCRIM_NIGHT`（背景遮罩）或 `CARD_ALPHA`（卡片透明度，推荐 `60`–`120`），重跑 `build.ps1` 覆盖安装即可。

## 六、常见报错速查

| 报错 | 原因 | 解决方法 | 
| ----- | ----- | ----- | 
| `illegal character: '\\ufeff'` | 文件带 UTF-8 BOM 头 | 用 `[System.IO.File]::WriteAllText($path, $text, (New-Object System.Text.UTF8Encoding($false)))` 写入 | 
| `unmappable character for encoding GBK` | Windows `javac` 默认 GBK | 加 `-encoding UTF-8` 参数 | 
| `NoSuchMethodError: findAndHookMethod(...)Ljava/lang/Object;` | 存根返回类型错误 | `XposedHelpers.findAndHookMethod` 返回类型改为 `XC_MethodHook.Unhook` | 
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | 签名密钥变了 | 先 `adb uninstall com.custom.settingsbg.lsposed` 再安装，并固定复用 `mod.jks` | 
| `INSTALL_FAILED_INVALID_APK: code is missing` | `classes.dex` 未打进 APK | 检查 `javac` 与 `d8.bat` 是否成功生成了 `classes.dex` | 
| 滚动后出现不透明白卡 | 深度或动态布局未命中 | 调大 `makeCardsTranslucent` 中的 `depth` 上限，或确认深色/定制 ROM 是否使用了自定义卡片类 | 

## 七、给其他 AI 的复现提示词

如果你把这份文档直接发给另一个 AI 帮忙复现或适配其他机型，可以附带这句话：

> 请严格按照文档中的 LSPosed + 无 Gradle 存根方案复现，不要改用 RRO Overlay 或直接替换 `Settings.apk`。我的手机型号是 `[机型]`，分辨率 `[宽×高]`，系统是 `[ROM 与 Android 版本]`，请按我的需求调整 `SCRIM_LIGHT` / `CARD_ALPHA` 并生成无 BOM UTF-8 文件和编译脚本。
