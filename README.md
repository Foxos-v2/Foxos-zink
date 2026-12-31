# Foxos-zink

OpenGL implementation on top of Vulkan.
基于 Vulkan 的 OpenGL 实现。

Upstream: https://gitlab.freedesktop.org/mesa/mesa

## 预构建包

本批资料日期：2026-12-31。Release：[zink-packages](https://github.com/Foxos-v2/Foxos-zink/releases/tag/zink-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

目标环境：**FoxOS glibc 版**（不是 bionic）。本批所有包都用于 glibc 运行时。

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [zink-mesa-18.tar.gz](https://github.com/Foxos-v2/Foxos-zink/releases/download/zink-packages/zink-mesa-18.tar.gz) | 18.3.0-devel | 6,670,290 | `25ce741210808f80ea69abf9bbfc3d07125d0749475822ce11f26870191ff954` |
| [zink-mesa-19.tar.gz](https://github.com/Foxos-v2/Foxos-zink/releases/download/zink-packages/zink-mesa-19.tar.gz) | 19.1.8 | 7,109,382 | `4cf29f090293d66e5e0df1b9a9afab0c7918cc37218eecd01b9248c2309715ed` |
| [zink-mesa-27.tar.gz](https://github.com/Foxos-v2/Foxos-zink/releases/download/zink-packages/zink-mesa-27.tar.gz) | 27.0.0-devel | 10,641,513 | `57dc1e74c4975904233c59ecd7e1c0c6196b98e346b42236e4806332814febd5` |

27 版由 Mesa 27.0.0-devel 源码为 glibc 编译，包含 aarch64 与 armhf 两套库；因 Mesa 27 的 Zink 与旧版布局不同，包内除 `libGL`、`libglapi` 外还带必需的 `libgallium` 与 `dri/zink_dri.so`。

## 包结构

| 适用版本 | 目录与文件 |
| --- | --- |
| 18, 19 | `lib`: `libGL.so.1`, `libglapi.so.0`<br>`lib32`: 同左 |
| 27 | `lib`: `libGL.so.1`, `libglapi.so.0`, `libgallium-27.0.0-devel.so`<br>`lib/dri`: `zink_dri.so`<br>`lib32`: 同左 |

## 上游与后续更新

上游：https://gitlab.freedesktop.org/mesa/mesa。

`zink-mesa-18` / `19` 对应 Mesa 18.3.0-devel / 19.1.8 的旧版 GL 库；`zink-mesa-27` 使用 `lfdevs/mesa-for-android-container` 的 `mesa-27.0.0-devel-20261129-r2`（commit `cfd685a26dce3646087e224a211accc6f9fc7268`）编译。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
