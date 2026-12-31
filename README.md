# FCLDriverPlugin — PanVK 26.3 for Mali-G710 (MT6983 / kbase)

Fork of [FCL-Team/FCLDriverPlugin](https://github.com/FCL-Team/FCLDriverPlugin), packaging a
**Mesa 26.3 panvk (panfrost)** Vulkan driver port for **Mali-G710 MC10 / MediaTek MT6983
(Dimensity 9000, OnePlus Ace 2V / PHP110, Android 16, kbase UAPI 1.18)** as an
[Fold Craft Launcher (FCL)](https://github.com/FCL-Team/FoldCraftLauncher) driver plugin APK.

## 下载与使用

- 成品 APK：仓库根目录的 `PanVK-26.3-G710-fcl-plugin.apk`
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

## 驱动修复（相对 Alhkxsj/mesa `dimensity-9000` 基线）

针对该机型的 8 个本地补丁，全部在 `patches/` 中：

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

此外还移植了 Android WSI（`VK_KHR_android_surface`、AHB/ANB AHB swapchain、
`vkGetAndroidHardwareBufferPropertiesANDROID`、应用可直接 `dlopen` 的 ICD 导出符号等），
汇总 diff 见 `patches/validated-driver-plus-android-wsi.patch`。更多验证细节见
`patches/G710-VALIDATION.md`。

> 这些补丁目前只存在于本 fork / 本地工作区，**未推送到 Alhkxsj/mesa 上游**。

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
PanVK-26.3-G710-fcl-plugin.apk   预编译成品 APK（v1.4 / versionCode 5）
README.md
```

## 上游与参考

- 模板：[FCL-Team/FCLDriverPlugin](https://github.com/FCL-Team/FCLDriverPlugin)
- 驱动源码基线：[Alhkxsj/mesa](https://github.com/Alhkxsj/mesa)（`dimensity-9000` 分支）
- 相关移植参考：[zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android)、
  [FristOneRR/FristOneRR-Panvk-Driver](https://github.com/FristOneRR/FristOneRR-Panvk-Driver)
