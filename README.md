# KaiserreduXreduXreduxfiX

《kx部分国家微调（新）》（KXX）的优化替换版，适用于 Hearts of Iron IV + Kaiserredux。

## 版本

- 替换版：v1.16-opt（2026-12-06）
- 文件：45,296 个 / 880.9 MB
- 基于 Steam 创意工坊已发布内容重新打包，未合并任何上游开发分支

## 相关链接

-  Steam 替换版：https://steamcommunity.com/sharedfiles/filedetails/?id=3837199997
-  Steam 补丁版：https://steamcommunity.com/sharedfiles/filedetails/?id=3846729640
-  原模组《kx部分国家微调（新）》：https://steamcommunity.com/sharedfiles/filedetails/?id=3244364529
-  Kaiserredux 汉化：https://steamcommunity.com/sharedfiles/filedetails/?id=2142407679
-  AI 翻译工具 Modlingo：https://github.com/sdloghub/Modlingo

## 主要改动

- 全量贴图转为 DDS（BC1/BC3），非 2 次幂贴图去掉 mipmap，修复 `Expected more data in the texture mipmaps`
- 重复贴图合并、未引用资源隔离，保留仍被脚本/界面引用的文件
- 修复 56 个内容实为 PNG 的伪 DDS
- 整合 KX Performance Patch 1.2.0：递归保护、每周兵力上限计算、作用域修复、gfx 懒加载

## 使用方法

1. 订阅并启用 Kaiserredux 汉化
2. 启用本模组（替换版）
3. 在播放集中取消勾选原版 KXX 及其他替换版

与补丁版二选一，不要同时启用。
