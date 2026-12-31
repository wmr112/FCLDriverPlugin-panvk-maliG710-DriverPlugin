# FCLDriverPlugin — PanVK 26.3 for Mali-G710 (MT6983 / kbase)

本仓库 fork 自 [FCL-Team/FCLDriverPlugin](https://github.com/FCL-Team/FCLDriverPlugin)，
沿用其插件模板（Gradle 配置、Manifest 占位符、jniLibs 目录结构）把一份交叉编译好的
**Mesa panvk (panfrost)** Vulkan 驱动打包成
[Fold Craft Launcher (FCL)](https://github.com/FCL-Team/FoldCraftLauncher) 驱动插件 APK。
适配设备：**Mali-G710 MC10 / MediaTek MT6983（天玑 9000，OnePlus Ace 2V / PHP110，
Android 16，kbase UAPI 1.18）**。

> 本仓库不是 Mesa 源码仓库，也不是任何 Mesa 分支的 fork：源码改动以补丁形式放在
> `patches/`，`app/src/main/jniLibs/` 中放的是预编译好的 Android/Bionic 库。

## 下载与使用

- 成品 APK：从 [Releases](https://github.com/wmr112/FCLDriverPlugin-panvk-maliG710-DriverPlugin/releases/latest) 下载 `PanVK-26.3-G710-fcl-plugin.apk`（仓库代码树不再存放二进制）
  - 包名 `com.mio.plugin.renderer.panvk263g710`，驱动显示名 `PanVK 26.3 G710`，`driver_lib=libvulkan_panfrost.so`，`driver_gpu=mali`
  - 版本 v1.4（versionCode 5）；APK sha256 `8fb0ec3aacf2d4e1443c81b1029c5092a0f00a6f0f735437df8e24037a982457`，内嵌驱动 sha256 `392bdbc6f4fa74d085b021f5a0d59334587cca23fc0ace3377bd011effd40e29`
- 安装后打开 FCL →「版本设置 → 驱动」选 `PanVK 26.3 G710`，并确保**关闭**「使用系统 Vulkan 驱动」；
  图形后端选 Zink / Kopper（MC 26.x 也可直接用其 Vulkan 后端）。

## 实测结果（FCL 1.3.5.5，OnePlus Ace 2V / MT6983）

- **Minecraft 1.21.11 Fabric + Zink/Kopper**：进入主菜单和世界正常渲染，约 60 fps；
  GL 报告 `OpenGL 4.6 (Compatibility Profile) Mesa 23.0.4`、`zink (Mali-G710 MC10)`。
  长时间运行后偶发 device lost（已知问题，未继续排查）。
- **Minecraft 26.3 Fabric（RenderPearl Vulkan 后端）**：`Vulkan 1.4.0 panvk / Mesa 26.3.0-devel`，
  `Mali-G710 MC10`，超平坦世界 64–67 fps。
- 日志确认：`DriverSupp: Loaded custom driver (libvulkan_panfrost.so)`、
  `MESA: info: gralloc: using libui GraphicBufferMapper for buffer layouts`。

## 底层驱动来源与本地补丁

驱动本体来自开源 **Mesa** 的 `panvk`（`panfrost`）Vulkan 驱动，源码取自
[Alhkxsj/mesa](https://github.com/Alhkxsj/mesa) 的 `dimensity-9000` 分支（Mesa 26.3-devel
开发版，面向天玑 9000 / Mali-G710 的适配）。为使其在 Mali-G710 MC10 / MT6983
（`/dev/mali0` kbase，UAPI 1.18）上运行，在该源码基础上做了 8 个本地修复，并移植了
Android WSI（`VK_KHR_android_surface`、AHB/ANB swapchain、
`vkGetAndroidHardwareBufferPropertiesANDROID`、可被应用直接 `dlopen` 的 ICD 导出符号等），
再用 Android NDK（Bionic）工具链交叉编译成 `libvulkan_panfrost.so`。

8 个补丁都在 `patches/`：

| 补丁 | 内容 |
|---|---|
| 0001 | UAPI 1.18 无 CSG ioctl 58 时回退 1.6 CSG 布局 + CPU tiler-heap renewal（修 `vkCreateDevice` INITIALIZATION_FAILED） |
| 0002 | kbase 接受 SAME_VA 可执行 BO（修 pipeline 创建 OOM） |
| 0003 | tiler heap 续期前先 drain 旧帧（修异步提交 DeviceLost） |
| 0004 | `PANVK_KBASE_DIAG_CSF=1` 时打印 CSG group 错误详情 |
| 0005 | 默认关闭 `VK_EXT_multisampled_render_to_single_sampled`（MSRTSS 导致 Zink 显存暴涨 / LMK；`PANVK_KBASE_EXPERIMENT=msrtss` 可重新开启） |
| 0006 | 未设 `PANVK_KBASE_DEVICE` 且存在 `/dev/mali0` 时默认走 `/dev/mali0` + kbase 后端（FCL 只传 `DRIVER_PATH/LIB/GPU`，否则枚举 0 设备） |
| 0007 | kbase 设备能力表补上 `VK_ANDROID_external_memory_android_hardware_buffer` / `VK_ANDROID_native_buffer` / `VK_ANDROID_external_format_resolve`（Android 平台 loader 依赖其实现 `VK_KHR_swapchain`） |
| 0008 | 运行时 `dlopen("libui.so")` 查 `GraphicBufferMapper` 获取真实 fourcc / DRM modifier / plane 布局（MTK 为 ARM AFBC `0x0800000000000151`），MTK `private_handle_t` 解码作回退；按 `fstat` 选真正的 dma-buf fd；modifier 无效时返回错误而非空指针崩溃 |

汇总 diff 见 `patches/validated-driver-plus-android-wsi.patch`，验证记录见
`patches/G710-VALIDATION.md`（含源码快照 commit 与测试环境）。其中 0001–0005 为针对该机型的
驱动修复，已提交到 Alhkxsj/mesa 的 `dimensity-9000` 分支（前 4 个也已并入其 `main`）；
0006–0008 是打包成 FCL 插件后在真机上继续定位并补上的，目前只在本地 `patches/` 中。

## 从源码构建 APK

`app/src/main/jniLibs/arm64-v8a/` 已放入预编译好的 Bionic 驱动与依赖，直接用模板即可构建：

```bash
./gradlew assembleRelease
```

jniLibs 内容：

- `libvulkan_panfrost.so` — 交叉编译的 Android/Bionic 版 panvk ICD（含上述 0001–0008 与 Android WSI 修改）
- `libc++_shared.so`、`libandroid-shmem.so` — 驱动依赖的运行库
- `liblinkerhook.so` — 取自 Zalith Launcher 2.9.3，用于解决启动器进程「Vulkan 检测」在插件目录里
  找不到 `liblinkerhook.so` 的问题（FCL 使用自带的 linkerhook，不受影响）

`app/build.gradle.kts` 已配置：

```kotlin
resValue("string","app_name","PanVK 26.3 G710")
applicationIdSuffix = ".panvk263g710"
manifestPlaceholders["driver"] = "PanVK 26.3 G710"
manifestPlaceholders["driverLib"] = "libvulkan_panfrost.so"
manifestPlaceholders["driverGpu"] = "mali"
```

## 插件契约（FCLDriverPlugin）

FCL 通过插件 APK 的 manifest metaData 识别驱动插件（由 `app/build.gradle.kts` 的
`manifestPlaceholders` 写入，见 `app/src/main/AndroidManifest.xml`）：

| metaData | 说明 | 本插件取值 |
|---|---|---|
| `fclPlugin` | 固定 `true` | `true` |
| `driver` | 启动器内显示的驱动名 | `PanVK 26.3 G710` |
| `driver_lib` | 驱动库文件名（须在 APK jniLibs 中） | `libvulkan_panfrost.so` |
| `driver_gpu` | 驱动适配的 GPU 家族：`adreno` / `mali` / `any` | `mali` |

## 仓库结构

```
app/                      插件模板 app（build.gradle.kts、Manifest、jniLibs、图标等）
gradle/, gradlew*         模板 Gradle Wrapper
patches/                  驱动源码补丁 0001–0008、总 diff、验证记录
README.md
```

## 上游与参考

- 插件模板（本仓库 fork 来源）：[FCL-Team/FCLDriverPlugin](https://github.com/FCL-Team/FCLDriverPlugin)
- 驱动上游：[Mesa](https://gitlab.freedesktop.org/mesa/mesa)（`panfrost` / `panvk`）
- 相关移植参考：[zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android)、
  [FristOneRR/FristOneRR-Panvk-Driver](https://github.com/FristOneRR/FristOneRR-Panvk-Driver)
