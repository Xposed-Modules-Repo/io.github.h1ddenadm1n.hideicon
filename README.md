# Hide-App-Icon

**隐藏桌面 App 图标** —— 无桌面图标的 LSPosed 模块（libxposed API 102）。勾选后点「应用」，桌面、抽屉、文件夹、搜索中的图标全部隐藏；应用本身保持安装，不被禁用或卸载。

| 下载 / 发布         | 链接                                                                               |
| --------------- | -------------------------------------------------------------------------------- |
| LSPosed 模块页     | <https://modules.lsposed.org/module/io.github.h1ddenadm1n.hideicon>              |
| 全部版本 / Releases | <https://github.com/Xposed-Modules-Repo/io.github.h1ddenadm1n.hideicon/releases> |
| 源码              | <https://github.com/H1DDENADM1N/Hide-App-Icon>                                   |

| 项目            | 值                                                         |
| ------------- | --------------------------------------------------------- |
| 应用 ID         | `io.github.h1ddenadm1n.hideicon`                          |
| 版本            | 1.3（versionCode 4）                                        |
| libxposed API | 102（不使用 Legacy API 93）                                    |
| 作用域           | `com.meizu.flyme.launcher`、`com.android.launcher`（静态声明）   |
| 实测环境          | LSPosed 2.2.3，Android 10（Flyme 8）与 Android 16（ColorOS 16） |

## 打开配置页

- **LSPosed 模块设置**：LSPosed → 模块 → 长按「隐藏桌面图标」卡片 →「模块设置」。
- **拨号代码**：拨号盘手动逐键输入 `*#*#44332774266#*#*`，输完最后一个 `*` 自动跳转（Intent 预填号码不触发）。`44332774266` 即九键拼音 **HideAppIcon**（H·I·D·E·A·P·P·I·C·O·N），好记。
- **Shell（直接启动）**：`adb shell am start -n io.github.h1ddenadm1n.hideicon/.ConfigActivity`
- **Shell（root 模拟秘密代码）**：`adb shell su -c "am broadcast -a android.telephony.action.SECRET_CODE -d android_secret_code://44332774266"`

> `SECRET_CODE` 是系统受保护广播，无 root 时 `am broadcast` 会被拒绝，且命令末尾不要加 `android`；Flyme HIPS 可能拦截普通 shell `am start`，此时用 root 广播或上面两种入口。

模块本身无桌面图标。桌面进程内也注册了同样的秘密代码接收器，即使模块 App 被强行停止，入口仍可用。

## 使用

1. 安装 APK，在 LSPosed 中启用模块（作用域自动生效），重启桌面。
2. 打开配置页，搜索并勾选目标应用，点击右下角「应用」。
3. 桌面自动重启，图标从桌面/抽屉/文件夹/搜索中消失；取消勾选并「应用」即可恢复。

> 取消隐藏后图标会回到抽屉/桌面，位置/页面可能变化，不保证回到原位。勾选「设置」或「系统界面」时会二次确认；隐藏后仍可经上述入口恢复。

## 实验性功能（可选）

配置页底部「实验性功能 ›」提供两个默认关闭的开关，可按需开启：

- **只隐藏应用图标**：隐藏时保留该应用创建在桌面的快捷方式和小部件。
- **取消隐藏后还原到桌面原位**：按隐藏前记录的页面与格位放回图标，位置被占用时自动找最近空位。

开关在下次点「应用」时生效；操作失败会自动回退默认行为。目前实测适配 Flyme 8 与 ColorOS 16 桌面，其他桌面可尝试。

## 原理

在桌面进程 Hook framework 层 `LauncherApps.getActivityList` / `isPackageEnabled` / `isActivityEnabled` 按包名过滤，不硬编码各厂商桌面私有类。配置通过 `XposedService.getRemotePreferences("config")` 在模块 App 与桌面进程间共享；配置变化后桌面进程自行重启，无需 root（有 root 时额外 `am force-stop` 加强）。实验性功能由桌面进程内的布局适配层实现（直读/回写桌面 favorites、快照与原位回插），失败自动回退到默认行为。

## 构建

```bash
bash module/build_module.sh
```

签名密钥从项目外读取（默认 `~/.hideicon`，可用 `HIDEICON_KEYSTORE_DIR` 指定），需包含 `release.keystore` 与 `keystore.properties`；仓库不含密钥，APK 仅通过 Releases 发布。

## 许可

Apache License 2.0；依赖 [libxposed](https://github.com/libxposed)。
