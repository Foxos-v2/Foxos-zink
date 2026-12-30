# Foxos-zink

OpenGL implementation on top of Vulkan.
基于 Vulkan 的 OpenGL 实现。

Upstream: https://gitlab.freedesktop.org/mesa/mesa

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
