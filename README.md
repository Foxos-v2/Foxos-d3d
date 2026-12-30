# Foxos-d3d

Direct3D is a set of APIs for rendering 3D graphics.
Direct3D 是一组用于渲染 3D 图形的 API。

Upstream: https://learn.microsoft.com/windows/win32/direct3d/

## 预构建包

本批资料日期：2026-12-31。Release：[d3d-packages](https://github.com/Foxos-v2/Foxos-d3d/releases/tag/d3d-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

### D3D 包

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [d3d-2.0.5.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d3d-2.0.5.tar.gz) | 2.0.5 | 2,331,382 | `ede0736e685622d15551a949e7a482df862443e6bf5ee6d149a13e74438440eb` |
| [d3d-2.13.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d3d-2.13.tar.gz) | 2.13 | 2,721,136 | `f6d2680d96014005854b76b76c10a3fef28955b4728dd07d469c16f278ab8c62` |
| [d3d-3.0.5.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d3d-3.0.5.tar.gz) | 3.0.5 | 2,380,666 | `2d115ef8298e8e70f00229c6b7f549c7b07e54c5e63054ea37ecc870466b8062` |
| [d3d-3.21.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d3d-3.21.tar.gz) | 3.21 | 2,096,724 | `df806c8f7e2dc5694b34b0d9c1364e4a03299bd47bd91395c2d1448d8531414a` |
| [d3d-4.13.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d3d-4.13.tar.gz) | 4.13 | 4,024,174 | `57bd520d0f6c6beaf81450c4310775209a6f33cdbf31adb4c7980ea49c58d917` |
| [d3d-4.18.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d3d-4.18.tar.gz) | 4.18 | 1,897,120 | `7cda07aa85ac414160021d8cf137b02b7d2ad6790336fd1d54bcefa3e9a25a82` |

### D7VK 包

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [d7vk-1.12.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d7vk-1.12.tar.gz) | 1.12 | 3,533,002 | `bdaab7eda9d841a311b0407d254576cff19619cda8f9efed8c19bad3ff447f81` |
| [d7vk-2.2.tar.gz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d7vk-2.2.tar.gz) | 2.2 | 3,473,764 | `8297579308a553b2a17c3985d03e2db9f5e5c7145dc61c53e63e5cc86d995538` |
| [d7vk-2.5.tar.xz](https://github.com/Foxos-v2/Foxos-d3d/releases/download/d3d-packages/d7vk-2.5.tar.xz) | 2.5 | 2,677,248 | `29090db7970d049d852f4dd49a9da03172cdfe514f6d41f01567aa2c0f9ddcf4` |


## 包结构

以下按包内文件集合分组；同一组内的包具有相同的目录/文件结构。

### D3D

| 适用版本 | 目录与文件 |
| --- | --- |
| 2.13, 3.21 | 根目录: `syswow64`  
`syswow64`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `libwine.dll`, `wined3d.dll` |
| 4.13 | 根目录: `system32`, `syswow64`  
`system32`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `wined3d.dll`  
`syswow64`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `wined3d.dll` |
| 2.0.5, 3.0.5 | 根目录: `syswow64`  
`syswow64`: `d3d10.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `libwine.dll`, `wined3d.dll` |
| 4.18 | 根目录: `syswow64`  
`syswow64`: `d3d10.dll`, `d3d10_1.dll`, `d3d10core.dll`, `d3d11.dll`, `d3d8.dll`, `d3d9.dll`, `ddraw.dll`, `dxgi.dll`, `wined3d.dll` |

### D7VK

| 适用版本 | 目录与文件 |
| --- | --- |
| 1.12, 2.2, 2.5 | 根目录: `syswow64`  
`syswow64`: `ddraw.dll` |

## 上游与后续更新

上游：https://gitlab.winehq.org/wine/wine。

`d3d-*` 来自 Wine / WineD3D 的 D3D DLL 集合；`d7vk-*` 上游为 [`WinterSnowfall/d7vk`](https://github.com/WinterSnowfall/d7vk)，是 D3D7/6/5/3 的 Vulkan 实现。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
