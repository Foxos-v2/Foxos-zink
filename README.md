# Foxos-zink

OpenGL implementation on top of Vulkan.
基于 Vulkan 的 OpenGL 实现。

Upstream: https://gitlab.freedesktop.org/mesa/mesa

## 最新自编译 Zink（glibc）

2026-12-31 按 FoxOS 的 mesa-zink 组件格式编译：

- 组件：`mesa-zink-27.0.0-devel-20261129-r2`
- 架构/目标：aarch64 / glibc（不是 bionic）
- 最低 GLIBC：2.38
- 源码：`lfdevs/mesa-for-android-container` tag `mesa-27.0.0-devel-20261129-r2`，commit `cfd685a26dce3646087e224a211accc6f9fc7268`
- 构建：Meson 交叉构建，Zink/Gallium、GLVND、GLX、EGL、GBM、libvulkan；`llvm=disabled`
- 资产：
  - [mesa-zink-27.0.0-devel-20261129-r2.tar.xz](https://github.com/Foxos-v2/Foxos-zink/releases/download/mesa-zink-27.0.0-devel-20261129-r2/mesa-zink-27.0.0-devel-20261129-r2.tar.xz)
  - [mesa-zink-27.0.0-devel-20261129-r2.tar.json](https://github.com/Foxos-v2/Foxos-zink/releases/download/mesa-zink-27.0.0-devel-20261129-r2/mesa-zink-27.0.0-devel-20261129-r2.tar.json)
- 大小：5,924,388 字节
- SHA-256：`9ae8ddb21a754cbaa0ec5ff49163d2657ac01c56d5953030070888a56a561a5c`
- 包内包含 `libGL`、`libEGL`、`libGLX`、`libgallium-27.0.0-devel.so`、`dri/zink_dri.so`、`libgbm`、`libvulkan` 及其依赖闭包；native XCB 已按 Termux 的 X11 socket 路径适配。

## 预构建包

本批资料日期：2026-12-31。Release：[zink-packages](https://github.com/Foxos-v2/Foxos-zink/releases/tag/zink-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

目标环境：**FoxOS glibc 版**（不是 bionic）。

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [zink-mesa-18.tar.gz](https://github.com/Foxos-v2/Foxos-zink/releases/download/zink-packages/zink-mesa-18.tar.gz) | 18 | 6,670,290 | `25ce741210808f80ea69abf9bbfc3d07125d0749475822ce11f26870191ff954` |
| [zink-mesa-19.tar.gz](https://github.com/Foxos-v2/Foxos-zink/releases/download/zink-packages/zink-mesa-19.tar.gz) | 19 | 7,109,382 | `4cf29f090293d66e5e0df1b9a9afab0c7918cc37218eecd01b9248c2309715ed` |

## 包结构

以下按包内文件集合分组；同一组内的包具有相同的目录/文件结构。表格中的 `<br>` 表示换行。

| 适用版本 | 目录与文件 |
| --- | --- |
| 18, 19 | `lib`: `libGL.so.1`, `libglapi.so.0`<br>`lib32`: `libGL.so.1`, `libglapi.so.0` |

## 上游与后续更新

上游：https://gitlab.freedesktop.org/mesa/mesa。

上游为 Mesa 的 Zink 驱动。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
